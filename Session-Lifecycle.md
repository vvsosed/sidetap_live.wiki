# Session Lifecycle

A Gemini Live connection **does not last a whole call.** It lasts about nine
minutes, then the server tells you to close it. Everything on this page exists
because of that fact.

## The state machine

```mermaid
stateDiagram-v2
    [*] --> SUSPENDED

    SUSPENDED --> OPENING: speech onset
    OPENING --> RUNNING: session ready
    OPENING --> SUSPENDED: open failed<br/>REOPEN_BACKOFF_S = 2.0

    RUNNING --> OVERLAPPING: GoAway(time_left)
    OVERLAPPING --> RUNNING: replacement warm<br/>AND outgoing silent
    OVERLAPPING --> RUNNING: time_left nearly spent<br/>(forced switch)

    RUNNING --> SUSPENDED: idle > IDLE_SUSPEND_S = 45s
    OVERLAPPING --> SUSPENDED: session died

    note right of OVERLAPPING
        TWO sessions are live
        and fed the same audio.
        The replacement's output
        is discarded until it
        takes over.
    end note
```

| State | Meaning | Is audio being sent? |
|---|---|---|
| `SUSPENDED` | No connection. Billing stopped. | No — buffered into `PreRoll` |
| `OPENING` | Connecting. | No |
| `RUNNING` | One session, normal operation. | Yes, to one session |
| `OVERLAPPING` | Two sessions, mid-rotation. | Yes, **to both** |

---

## Why a session ends: GoAway is an instruction, not a warning

Measured in [experiment 3](Experiments#experiment-3--session-limits):

```
[t= 540.5s] go_away: time_left='50s'
[t= 591.3s] APIError('1008 ... client failed to close the connection
            after receiving a GoAway signal ...')
```

540.5 s + 50 s = 590.5 s. The abort landed at 591.3 s. **The window was honoured
to the second.**

```mermaid
flowchart LR
    A["t = 0 s<br/>connect<br/><i>≈500 ms</i>"] --> B["0 → 540 s<br/>normal operation"]
    B --> C["t = 540.5 s<br/>GoAway<br/>time_left = '50s'"]
    C --> D["540 → 590 s<br/>YOUR WINDOW<br/>rotate and close"]
    D --> E["t = 591.3 s<br/>server aborts, 1008"]

    style D fill:#ffd8a8
    style E fill:#ffc9c9
```

Two consequences that are easy to get wrong:

- `time_left` arrives as the **string** `'50s'` — not a float, not an int, not a
  duration object. `seconds_of()` must coerce it.
- Closing inside that window is **mandatory**, not polite.

---

## Rotation: make-before-break

The naive approach — wait for a pause, close, reopen — was implemented,
measured, and **reversed**. A fresh session emits nothing for roughly 3 seconds,
so a serial rotation produced a **3.12 s hole** against the 0.80 s pause it was
placed in.

```mermaid
sequenceDiagram
    autonumber
    participant P as Pump thread
    participant A as Session A (outgoing)
    participant B as Session B (replacement)
    participant O as Playout

    A-->>P: GoAway(time_left='50s')
    Note over P: state → OVERLAPPING
    P->>B: open (≈500 ms cold start)
    B-->>P: ready

    loop every 100 ms block
        P->>A: send block
        P->>B: send the SAME block
        A-->>O: audio (played)
        B-->>P: audio (DISCARDED)
    end

    Note over P: switch when B is warm<br/>AND has_speech(A output) is false
    P->>A: close (inside time_left)
    Note over P: state → RUNNING, B is now primary
    B-->>O: audio (played)
```

The replacement is **fed the same audio from the moment it opens**, so by the
time it takes over it already has context — that is what removes the 3-second
hole rather than merely relocating it. It is also billed from that moment:
two live sessions are being fed, and a rotation is the one stretch of a call
where the input cost genuinely doubles.

### Two ways the replacement can fail

**It never opens.** `_open_pending` runs on the receive thread, whose loop logs
and swallows, so an unguarded refusal there cancelled the rotation in silence —
`_pending` stayed `None`, the state stayed `RUNNING`, and since `GoAway` does
not arrive twice, nothing tried again. The session then ran past `time_left`
into a server 1008, mid-conversation. `_goaway_at` records the debt, and the
pump retries on the next block, paced by `REOPEN_BACKOFF_S`.

**It opens and then dies.** A `Closed` from `_pending` used to be discarded, so
the replacement never warmed, `OVERLAP_MAX_S` expired, and the switch was forced
onto a session whose `events()` had already ended — after which nothing reported
it dead again and the direction was silent for the rest of the call. It is now
dropped, the outgoing session stays on air, and the rotation stays owed.

### The outgoing session's last words

`close()` does not discard what a session already queued. Its final chunks
arrive after the handover, and dispatching them replays a sentence the listener
has already heard — the same artefact discarding the replacement's early output
exists to prevent, arriving from the other side. Events from a session that is
neither on air nor warming are dropped, including its `Closed`: one retired on
purpose must not read as the live one dying.

### The silence test is not the silence test you would write first

The switch waits for the outgoing session's output to fall silent. The obvious
implementation is wrong:

```python
find_silence_boundary(chunk) is None   # ❌ "no quiet frame found" ≠ "is speech"
has_speech(chunk)                      # ✅
```

`find_silence_boundary` reports where the *first quiet frame* is, which is right
for the lag cap and wrong for "is this speech". A 250 ms chunk of clear speech
routinely contains a quiet 20 ms frame **inside a word**. Inverting it makes the
outgoing session read as silent during continuous speech, and switches sessions
**mid-word on every rotation**.

---

## Idle suspend

```mermaid
flowchart LR
    R["RUNNING<br/><i>billing output<br/>continuously</i>"] -->|"45 s with no speech"| S["SUSPENDED<br/><i>billing stopped</i>"]
    S -->|"speech onset"| O["OPENING<br/><i>≈500 ms</i>"]
    O --> R
    S -.->|"meanwhile"| PR["PreRoll ring<br/>PREROLL_S = 3.0"]
    PR -.->|"replayed on open"| O

    style S fill:#d3f9d8
    style R fill:#ffe3e3
```

**Output billing does not stop during pauses.** The model streams output
continuously while a session is open, so a call with ordinary conversational
gaps bills output the whole time. `IDLE_SUSPEND_S = 45` only catches gaps past
45 seconds — it is a runaway-cost guard, not an optimisation.

`PreRoll` is a bounded ring of the last `PREROLL_S = 3.0` seconds of capture. On
wake it is replayed into the new session so the first words of the sentence that
woke it are not lost to the ~500 ms cold start.

> **The waking chunk must not be sent twice.** `feed()` adds the block to
> `PreRoll` *before* dispatching on state; `_open(replay=True)` then replays it.
> This bug was introduced twice, on two separate paths, and both times the fix
> is a `return` rather than falling through to `_send()`.

---

## A failed open falls back to SUSPENDED, not OPENING

```mermaid
flowchart TB
    O["OPENING"] -->|"connect raises"| Q{"Where do we land?"}
    Q -->|"❌ stay at OPENING"| DEAD["Silently dead direction.<br/>Nothing re-wakes it.<br/>Nothing sends from it.<br/>Noticed only by the<br/>dead-air alarm, 6 s later."]
    Q -->|"✅ fall back"| SUS["SUSPENDED<br/>True AND recoverable.<br/>Next speech onset retries,<br/>paced by REOPEN_BACKOFF_S."]

    style DEAD fill:#ffc9c9
    style SUS fill:#d3f9d8
```

`REOPEN_BACKOFF_S = 2.0` paces the retry so that a revoked API key does not turn
into a rate-limit ban.

**Retrying forever is its own failure.** A network blip clears; a rejected
language code or a revoked key fails identically every time. After
`FATAL_OPEN_FAILURES = 5` consecutive failures — about ten seconds — the
direction reports itself dead once through `Session._on_direction_fatal`, which
stops that direction's pump and stops the call when both are gone. Retries
continue; only the report is latched, so a direction that recovers still
recovers.

Until this was wired, `_on_direction_fatal` had no production caller at all:
the method and its `direction_stop` events were reachable only from tests, so a
permanently misconfigured `--their-lang` retried against the API every two
seconds for the entire call and the "both directions are dead" stop could never
fire.

Similarly, `_reopen` **promotes a pending replacement** rather than orphaning it.
Opening a third session while `_pending` keeps being fed forever leaks a socket,
a thread and a bill.

---

## Constants that govern the lifecycle

All in `sidetap_live/types.py`.

| Constant | Value | What it governs |
|---|---|---|
| `IDLE_SUSPEND_S` | 45.0 | Close the session after this much silence |
| `PREROLL_S` | 3.0 | How much recent capture is replayed on wake |
| `REOPEN_BACKOFF_S` | 2.0 | Pace between failed open attempts |
| `FATAL_OPEN_FAILURES` | 5 | Consecutive failed opens before the direction reports itself dead |
| `OVERLAP_MAX_S` | 15.0 | Hard cap on how long two sessions may both run |
| `LAG_CAP_S` | 30.0 | Un-spoken translation allowed before dropping the oldest |
| `DEAD_AIR_S` | 6.0 | Speech in, nothing out for this long → alarm |
| `NO_AUDIO_S` | 15.0 | No capture at all for this long → alarm |
| `DUCK_HOLD_S` | 0.4 | Duck stays closed this long after the last speech |
| `BLOCK_BYTES` | 3200 | 100 ms of 16 kHz s16 mono |
