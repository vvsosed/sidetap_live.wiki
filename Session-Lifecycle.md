# Session Lifecycle

A Gemini Live connection **does not last a whole call.** It lasts about nine
minutes, then the server tells you to close it. Everything on this page exists
because of that fact.

## The state machine

```mermaid
stateDiagram-v2
    [*] --> SUSPENDED

    SUSPENDED --> OPENING: speech onset,<br/>or bypass/mute released
    OPENING --> RUNNING: session ready
    OPENING --> SUSPENDED: open failed<br/>REOPEN_BACKOFF_S = 2.0

    RUNNING --> OVERLAPPING: GoAway(time_left)
    OVERLAPPING --> RUNNING: replacement warm<br/>AND outgoing silent
    OVERLAPPING --> RUNNING: time_left nearly spent<br/>(forced switch)

    RUNNING --> SUSPENDED: idle > IDLE_SUSPEND_S = 45s
    RUNNING --> SUSPENDED: unwanted > SUPPRESSED_SUSPEND_S = 30s<br/>(bypass or mute)
    RUNNING --> SUSPENDED: died inside SESSION_PROBATION_S<br/>counts as a failed open
    RUNNING --> OPENING: died later<br/>reconnect at once on the last handle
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
| `SUSPENDED` | No connection. Billing stopped. The pane adds `(bypass)` or `(mute)` when a hotkey is what holds it there. | No — buffered into `PreRoll` |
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
gaps bills output the whole time — about **$2.21 an hour per direction**.
`IDLE_SUSPEND_S = 45` only catches gaps past 45 seconds — it is a runaway-cost
guard, not an optimisation. It keys on **input** silence, which is why a second
timer exists (below). `--no-idle-suspend` switches both off.

`PreRoll` is a bounded ring of the last `PREROLL_S = 3.0` seconds of capture. On
wake it is replayed into the new session so the first words of the sentence that
woke it are not lost to the ~500 ms cold start.

> **The waking chunk must not be sent twice.** `feed()` adds the block to
> `PreRoll` *before* dispatching on state; `_open(replay=True)` then replays it.
> This bug was introduced twice, on two separate paths, and both times the fix
> is a `return` rather than falling through to `_send()`.

---

## Suspended because nobody is listening

Bypass suppresses both directions' playout; mute suppresses OUT's. Suppression
alone throws the audio away *after paying for it* — the session stays open and
the model keeps translating. A ~30 minute mute on 2026-10-09 bought 2,129 s of
OUT audio discarded on arrival, about **$1.12**, and the idle timer could not
catch it because the user was still talking.

```mermaid
flowchart LR
    R["RUNNING"] -->|"b or m pressed"| G["RUNNING<br/><i>playout discards<br/>for 30 s</i>"]
    G -->|"SUPPRESSED_SUSPEND_S"| S["SUSPENDED<br/><i>pane: suspended (bypass)</i>"]
    S -->|"released"| O["OPENING<br/><i>at once, not on speech</i>"]
    G -->|"released inside 30 s"| R

    style S fill:#d3f9d8
```

- **The 30 s grace** is what stops a short bypass churning the session: a
  fresh one emits nothing for ~3 s, so closing around a 3 s bypass trades dead
  air on return for a fifth of a cent.
- **Release reopens at once**, not on the next word, so unmuting does not cost
  the cold start on top of your reaction time. The debt is owed only if the
  session was actually suspended — a bypass shorter than the grace left it
  `RUNNING`.
- **Release clears the pre-roll and the dead-air clock.** The pre-roll because
  `_open(replay=True)` would otherwise send the model up to `PREROLL_S` of what
  was said *while muted* — mute means do not transmit this. The dead-air clock
  because nothing clears it while suspended, so the first block after release
  would read as six seconds of speech with silence out and sound the earcon.
- **A suppressed direction never wakes on speech.** The 2026-10-16 call showed
  the whole cycle twelve times: every `bypass engaged` was followed 30.0 s later
  by `in session closed (output suppressed)`, and every release by a fresh
  session delivering within 2–4 s. The pane label exists because that looked
  like a fault to the person watching it, twice.

---

## A session the server accepts and then drops is a failed open

`sessions.open()` returns the moment the thread starts, **before it has
connected**. So every server-side refusal — a revoked key, a rejected language
code, a quota, a monthly spending cap — arrives later as a `Closed` on the
receive thread, never as an exception from `open()`.

On 2026-10-12 a Gemini spending cap made the server accept every connection and
close it with 1011 inside a second. `_open` reported success, reset the give-up
accounting, and the direction reconnected **once every 0.51 s** for minutes:
193, 27, 202 and 31 reopens over five runs, with neither `REOPEN_BACKOFF_S` nor
`FATAL_OPEN_FAILURES` able to engage. `"could not open a session"` has never
appeared in a log this project produced; until this fix the backoff and the
give-up were, in production, unreachable.

So a death inside `SESSION_PROBATION_S = 10` of opening is counted and paced
like a failed open, and only a session that outlives that window clears the
accounting. A **mid-call** death is untouched: it reconnects at once, on the
last resumption handle, because a blip must cost one phrase and not two
seconds.

The server's own close reason — which names the cause and sometimes carries the
URL that clears it — is published as `session_error` and rendered **in red on
its own line in the pane**, because under the TUI the log is a file nobody is
watching. A startup failure is written to the log as well as stderr for the
same reason: four of the thirteen runs that day left a zero-byte log file.

> Making `open()` wait for the handshake would be the deeper fix. It is not
> done, deliberately: `_open_pending` runs on the receive thread during a
> rotation, so blocking there stalls the outgoing session's audio for the
> connect duration — 477–549 ms on a good network, unbounded on a bad one — in
> the one path make-before-break exists to protect.

---

## A session that delivers a fraction of its stream is half-dead, not quiet

Because the output stream is continuous, a healthy session delivers audio at
**0.97–1.05x realtime over every 10 s window** — 133 consecutive windows of a
22-minute call. On 2026-10-13 two sessions in one morning did not: one
delivered 9.5 s of audio over 33.7 s with 0.4% exact silence against the
11.9–31.3% the healthy probes carry. The keep-alive stream had stopped and only
speech arrived, in bursts with multi-second holes. Transcription text kept
arriving, so the socket was alive; the client's keepalive declared it dead 20 s
later, after the user had given up.

**Nothing else can see this.** The direction stays `RUNNING` with health `OK`
until a `Closed` arrives, and the dead-air alarm cannot fire because the bursts
that do arrive keep clearing it. So the pump judges `STARVED_WINDOW_S = 10` of
wall clock against `STARVED_RATIO = 0.5` and publishes `rate` and `starved` —
`OUTPUT STALLING` on the pane.

Three things about it are deliberate: it runs on the pump, because a stream
that stops dead delivers no chunk to judge; it is skipped during probation,
because a fresh session emits nothing for ~3 s; and it **only reports**.
**Never average over a whole call**: the other bad session that morning reads
0.909x overall and swings 0.20x→2.08x per window, because averaging over a
stall hides the stall.

On 2026-10-16 the same alarm fired three times for a different reason: both
directions fell together, and each episode ended in a `websockets` keepalive
timeout or a handshake timeout. That is the link, not the model, and the
direction reconnected on its own each time.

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
stops that direction's pump and stops the call when both are gone.

Until this was wired, `_on_direction_fatal` had no production caller at all:
the method and its `direction_stop` events were reachable only from tests, so a
permanently misconfigured `--their-lang` retried against the API every two
seconds for the entire call and the "both directions are dead" stop could never
fire. And after it was wired, **the pump watched the wrong flag**: it was handed
`stop` alone, so `direction_stop` was set by the fatal and read by nothing —
the report latched once and the reconnects went on for the whole call, about
24 a minute. The pump now watches both (`run._EitherEvent`); watching only
`direction_stop` would be equally wrong, because Ctrl-C sets `stop` and nothing
else.

**The languages are crossed, and the hint has to say so.** IN translates into
`--my-lang` and OUT into `--their-lang`. The fatal report's hint had it the
other way round, so a rejected `--my-lang` sent the user to inspect the flag
that was fine.

Similarly, `_reopen` **promotes a pending replacement** rather than orphaning it.
Opening a third session while `_pending` keeps being fed forever leaks a socket,
a thread and a bill.

---

## Constants that govern the lifecycle

All in `sidetap_live/types.py`.

| Constant | Value | What it governs |
|---|---|---|
| `IDLE_SUSPEND_S` | 45.0 | Close the session after this much input silence |
| `SUPPRESSED_SUSPEND_S` | 30.0 | Close a direction nobody is listening to (bypass or mute) after this long |
| `PREROLL_S` | 3.0 | How much recent capture is replayed on wake |
| `REOPEN_BACKOFF_S` | 2.0 | Pace between failed open attempts |
| `FATAL_OPEN_FAILURES` | 5 | Consecutive failed opens before the direction reports itself dead |
| `SESSION_PROBATION_S` | 10.0 | A death inside this window of opening counts as a failed open |
| `OVERLAP_MAX_S` | 15.0 | Hard cap on how long two sessions may both run |
| `STARVED_WINDOW_S` / `STARVED_RATIO` | 10.0 / 0.5 | Delivery rate judged per window; under the ratio → `OUTPUT STALLING` |
| `SINK_STALL_S` | 1.0 | One playout write blocked this long → `SINK STALLED` |
| `LAG_CAP_S` | 30.0 | Un-spoken translation allowed before dropping the oldest at a pause |
| `TARGET_LATENCY_S` | 1.0 | Queue depth above which the model's padding is drained |
| `DEAD_AIR_S` | 6.0 | Speech in, nothing out for this long → alarm |
| `NO_AUDIO_S` | 15.0 | No capture at all for this long → alarm |
| `DUCK_HOLD_S` | 0.4 | Duck stays closed this long after the last speech |
| `BLOCK_BYTES` | 3200 | 100 ms of 16 kHz s16 mono |

And in `sidetap_live/playout.py`, the ones the drain and the duck key on:

| Constant | Value | What it governs |
|---|---|---|
| `CHUNK_MS` | 20 | One playout write; `pw-cat` paces each at realtime |
| `SPEECH_PEAK` | 2000 | The duck closes on a frame above this |
| `DRAIN_PEAK` | 64 | A frame at or below this is silence the drain may remove |
| `MIN_DRAIN_RUN_MS` | 200 | Only runs of silence this long are touched — a dip inside a word is one or two frames |
| `KEEP_PAUSE_MS` | 100 | Left behind from every drained run, so sentences stay separated |
