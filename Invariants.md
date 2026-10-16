# Invariants

⚠ **Read this before editing `capture`, `routing`, `playout`, `interpreter`,
`live` or the duck.**

Each entry says **what breaks if you violate it**, because "don't do X" reads as
a style preference and these are not. Several were violated during development
and found only on a real call.

```mermaid
mindmap
  root(("Invariants"))
    Audio
      16k in / 24k out
      No resampling in Python
      No numpy on the audio path
    Graph
      object.serial vs object.id
      Journal before you rewire
      Duck fails OPEN
    Threads
      Transitions on the pump thread
      Receive thread only records
    Model
      translation_config is TOP-LEVEL
      No region subtag
      Rotation is make-before-break
      Failed open to SUSPENDED
      Accepted then dropped is a failed open
      Half-dead is not quiet
      Say why on screen
    Stream
      activity observes, never gates
      Duck on ENERGY, not bytes
      has_speech, not inverted silence
    Playout
      Queue depth is latency
      Suppression discards, never queues
      A stalled sink is reported, not fixed
```

---

## Audio

### The audio contract is the model's, not ours

| | Rate | Format | Block |
|---|---|---|---|
| **Capture → model** | 16 kHz | s16 mono | 100 ms, `BLOCK_BYTES = 3200` |
| **Model → playout** | 24 kHz | s16 mono | — |

**No sample-rate conversion in Python, in either direction.** `pw-record` and
`pw-cat` already do it, and adding it here gets it wrong at the boundary where
the two rates meet.

> This is why the audio path carries **no numpy**. If you find yourself reaching
> for it to resample, you are about to introduce a bug that sounds like the
> model mispronouncing things.

---

## Graph

### Identify nodes by `object.serial` — except `wpctl`, which uses `object.id`

`Router.duck_id` and `Router.duck_serial` are two separate fields for exactly
this reason.

**Breaks:** the duck silently never closes. The original plays under every
translation for the whole call, with nothing on screen explaining why.

### Journal before you touch the graph

`Router` writes every planned link/unlink to
`~/.local/state/sidetap_live/routing-journal.json` **atomically, before** calling
the linker.

The temp file is fsynced before the rename and the directory after it.

**Breaks:** a `kill -9` in that window leaves the graph rewired with nothing on
disk to repair from. `doctor --repair` cannot help you. Without the fsyncs the
bar is only `kill -9` — the page cache outlives a dying process, but not a
power loss, and a journal that comes back reverted describes a graph that has
already changed.

### The duck defaults open and fails open

`DuckControl.close()` flips its flag only on a *successful* `wpctl` call.
`Playout.run()`'s `finally` opens it unconditionally, on every exit path.

**Breaks:** a duck stuck **closed** silences the person you are talking to and
leaves them speaking to nobody — worse than this program not working at all.

---

## Threads

### Every state transition happens on the pump thread; the receive thread only records

```mermaid
flowchart LR
    subgraph recv["Receive thread — RECORDS ONLY"]
        G["GoAway arrives"] --> GF["store: rotation wanted"]
        C["Closed arrives"] --> CF["set flag"]
        H["ResumptionHandle"] --> HF["store handle"]
    end
    subgraph pump["Pump thread — ACTS"]
        N["next block arrives"] --> ACT["read flags,<br/>transition state,<br/>open/close sessions"]
    end
    GF -.-> ACT
    CF -.-> ACT
    HF -.-> ACT

    style recv fill:#fff3bf
    style pump fill:#d0ebff
```

**Breaks:** transitioning from the receive thread closes a session out from under
the loop iterating it, and would need a second lock around the whole state
machine.

**Two deliberate exceptions**, both touching only `_pending` and the state,
never the session the pump is iterating:

| | Why it cannot wait for the pump |
|---|---|
| `note_goaway` opens the replacement | a fresh session emits nothing for ~3 s; waiting for the next block spends `time_left` that the rotation needs |
| `_drop_pending` clears a dead replacement | leaving it set means the switch is forced onto a corpse at `OVERLAP_MAX_S`, and nothing reports it dead again |

### A retired session's events are dropped

A session that is neither on air nor warming is retired. `close()` does not
discard what it already queued, so its last chunks arrive after the handover.

**Breaks:** dispatching them replays a sentence the listener has already heard
— the same artefact discarding the replacement's early output exists to
prevent, arriving from the other side. Its `Closed` is dropped too: a session
retired on purpose must not read as the live one dying.

### The TUI polls `session.stop`; the pipeline never calls into it

The SIGINT/SIGTERM handler does nothing but set that flag.

**Breaks:** a TUI that does not read it means `App.run()` never returns, so
`shutdown()` never runs and `router.restore()` never runs — the call stays
routed through the duck, silenced, until somebody presses a key. Ctrl-C cannot
stand in: Textual clears the terminal's `ISIG` flag while it owns the screen,
so no SIGINT is delivered at all. Anything slow behind a hotkey belongs on a
worker for the same reason — `b` reaches `pw-dump` and `pw-link`, which froze
every key including quit.

---

## Model

### `translation_config` is a TOP-LEVEL field of `LiveConnectConfig`

**Never** nested under `generation_config`.

```python
# ✅ correct
types.LiveConnectConfig(
    response_modalities=["AUDIO"],
    translation_config=types.TranslationConfig(...),
    input_audio_transcription=types.AudioTranscriptionConfig(),
    output_audio_transcription=types.AudioTranscriptionConfig(),
)

# ❌ type-checks, connects, emits only a DeprecationWarning —
#    and gives you a CHATBOT instead of an interpreter
types.LiveConnectConfig(
    generation_config=types.GenerationConfig(
        translation_config=types.TranslationConfig(...),
    ),
)
```

`GenerationConfig` also exposes a `translation_config` field as a back-compat
pass-through, so the nested form is *valid Python that connects successfully*.

**Breaks:** you get a conversational agent with its own turn-taking instead of an
interpreter, with **nothing in the logs to say so**. Every offline test still
passes.

Guarded by `test_translation_config_is_top_level_not_under_generation_config`.

### `target_language_code` must carry no region subtag

```
ru      20 blocks  OK        ru-RU   20 blocks  FAIL
en      20 blocks  OK        en-US   20 blocks  FAIL
ru-RU    1 block   OK        en-US    1 block   OK
```

**The failure mode is nasty.** `"ru-RU"` is accepted at connect time and survives
the first block or two, then the server closes the socket with
`1007 Request contains an invalid argument` once it actually tries to use the
code. **A probe that connects and sends a single chunk passes; a real call dies
a second in** — which is exactly how this shipped and how it was first
misdiagnosed as transient.

`normalise_language()` in `live.py` strips it, and **keeps a script subtag**:
BCP-47 is `language[-script][-region]`, script is four letters (`Hans`, `Cyrl`)
and region is two letters or three digits. Cutting blindly at the first hyphen
turns `zh-Hans` into `zh` and quietly picks the wrong script.

The CLI still takes full BCP-47 (`--their-lang ru-RU`) because that is what a
user naturally types. The accommodation lives in the one module that talks to
Gemini.

### Rotation is make-before-break

Open the replacement on `GoAway`, feed it the same audio with its output
discarded, switch when it is warm **and** the outgoing output is silent.

**Breaks:** serial rotation was measured to produce a **3.12 s hole** against the
0.80 s pause it was placed in, because a fresh session emits nothing for ~3 s.
Closing inside `time_left` is **mandatory** — the server aborts with 1008
otherwise.

### A failed open falls back to SUSPENDED, not OPENING — and gives up eventually

**Breaks:** nothing re-wakes an `OPENING` direction and nothing sends from one,
so leaving it there makes the direction **silently dead for the rest of the
call**, noticed only by the dead-air alarm.

`REOPEN_BACKOFF_S = 2.0` paces the retry so a revoked key does not become a
rate-limit ban — but retrying forever is its own failure. A blip clears; a
rejected language code fails identically every time. After
`FATAL_OPEN_FAILURES = 5` the direction reports itself dead once through
`Session._on_direction_fatal`, which stops that direction's pump and stops the
call when both are gone. **The pump must watch both stop flags** —
`run._EitherEvent(stop, direction_stop[direction])`. Handed `stop` alone, the
fatal set a flag nothing read, and the reconnects went on at about 24 a minute
for the whole call.

### A session the server accepts and then drops is a failed open

`sessions.open()` returns before it has connected, so a server-side refusal —
revoked key, rejected language code, quota, spending cap — never raises out of
it; it arrives as a `Closed` on the receive thread. `_open` used to take the
success path on every attempt.

**Breaks:** on 2026-10-12 a spending cap made the server accept every
connection and close it with 1011 inside a second: **one reopen every 0.51 s**
for minutes, with neither the backoff nor the give-up able to engage — the
rate-limit-ban hazard above, reached through a door it did not cover. So a
death inside `SESSION_PROBATION_S = 10` of opening is counted and paced like a
failed open, and only a session that outlives that window clears the
accounting. A mid-call death still reconnects at once, on the last handle.

### A session delivering a fraction of its stream is half-dead, not quiet

A healthy session sits at 0.97–1.05x realtime over every 10 s window. On
2026-10-13 two did not: the keep-alive stream stopped and only speech arrived,
in bursts with multi-second holes, while transcription text kept the socket
looking alive.

**Breaks:** nothing else can see it. The direction stays `RUNNING` with health
`OK` until a `Closed` arrives, and the dead-air alarm cannot fire because the
bursts keep clearing it. `_check_output_rate` judges `STARVED_WINDOW_S` of wall
clock against `STARVED_RATIO` on the pump, skips probation, and **only
reports** as `OUTPUT STALLING`. Never average over a whole call: the second
bad session reads 0.909x overall and swings 0.20x→2.08x per window.

### A direction that cannot keep a session says why on screen

The server's close reason names the cause and sometimes carries the URL that
clears it. It is published verbatim as `session_error` and rendered in red on
its own line in the pane; a startup failure is written to the log as well as
stderr.

**Breaks:** under the TUI the log is a file nobody is watching, so the screen
said `DEAD AIR`, the log said `session closed (died)`, and the reason reached
nobody. A startup failure left a zero-byte log file and its explanation on a
terminal the next run cleared — four of thirteen runs on 2026-10-12.

### Routing defers until the duck has ports, not merely a node

PipeWire announces a Node before its Ports finish registering, and
`pw-loopback` is a freshly-forked process when the first `poll_once()` runs.

**Breaks:** `_route_locked` decides the unlink from the speakers and the link
into the duck separately, so a snapshot caught in that window cuts the call
loose and joins it to nothing. Every unlink *succeeds*, so the stream is marked
routed and **never retried**, with nothing logged — the failure warning is
gated on something having failed, and nothing did.

### `resolve()` refuses a port of the wrong direction

**Breaks:** retrying a missed lookup across every port of the node hands
`pw-link` a backwards port and journals it as the link that was asked for.
Returning `None` makes `restore()` and `repair()` report a ref they cannot
resolve, which is something a user can act on.

### Third-party imports are lazy

`google.genai` in `live.py`, `cli.py` and `run.py`; `webrtcvad` in `activity.py`
— all inside the function bodies that need them.

**Breaks:** without this, the package cannot be imported with no credentials
configured, and [the whole offline suite](Testing) of 457 tests stops working.

---

## Stream

### `activity.py` observes, it never gates

**Nothing may remove a byte from the audio stream.**

```mermaid
flowchart LR
    C["capture"] --> S["SpeechActivity<br/><i>observes</i>"]
    C --> L["live session"]
    S -.->|"a boolean,<br/>never the audio"| I["interpreter"]

    X["❌ VAD gate"] -.->|"forbidden"| L

    style S fill:#d3f9d8
    style X fill:#ffc9c9
```

**Breaks:** handing a model that reasons over *continuous* audio a stream with
the silence cut out changes what it hears. This is why the module is not called
`vad.py` — the old name invites someone to reinstate gating. Guarded by
`test_it_is_not_a_gate`.

### The duck triggers on audio ENERGY, not byte presence

**Breaks:** the model emits a continuous 24 kHz stream whether or not it is
translating — ~587 s of audio returned for 591 s of pure digital silence in,
99.36% of the connection's lifetime. Keyed on bytes arriving, the duck closes
on the first chunk and **never reopens**, muting the remote party for the
entire call. "Continuous" is what a *healthy* session does, not a guarantee —
see the half-dead invariant above.

Measured distributions that set `SPEECH_PEAK = 2000`, at a peak of 1000:

| Condition | 20 ms frames above threshold |
|---|---|
| Idle | 0.04% |
| Translating | 75.5% |

That was lab audio. On a real call the inter-utterance output is exact digital
silence, and OUT's speech level was measured at a median peak of 591 on one
call and 3475 on the next — the first a labelling artefact. Whether OUT's level
is stable across calls is a **watch item, not a known bug**.

### Use `has_speech()`, never `find_silence_boundary(...) is None`

**Breaks:** `find_silence_boundary` reports where the *first quiet frame* is —
right for the lag cap, wrong for "is this speech". A 250 ms chunk of clear
speech routinely contains a quiet 20 ms frame inside a word. Inverting it makes
the outgoing session read as silent during continuous speech and switches
sessions **mid-word on every rotation**.

---

## Playout

### Queue depth is latency, so playout must drain near-silence

Inflow is raw bytes at over realtime — 1.089x on IN and 1.123x on OUT, bursts
at 2x — and outflow is exactly realtime, paced by `pw-cat`. What the model
emits between utterances is exact digital silence: 21.2% of the IN stream,
48.0% of OUT. So the drain has roughly an order of magnitude of headroom.

**`DRAIN_PEAK = 64` is deliberately not `SPEECH_PEAK`.** The drain asks "is
this silence"; the duck asks "is the model translating". OUT's measured speech
level moved between calls, so a drain keyed on 2000 cut most genuine OUT speech
on the quieter one, and OUT has no raw path to fall back to.

**Breaks:** without the drain the delay climbs until `--lag-cap` starts
cutting speech; with the wrong threshold the remote party simply never hears
part of what you said. Touch only runs of at least `MIN_DRAIN_RUN_MS`, leave
`KEEP_PAUSE_MS` behind, count it as `pad` and never `dropped`, and keep
`--lag-cap` above `--target-latency` or the cap fires first and reports padding
as lost audio.

### Suppression must discard, not queue

`tick()` consumes nothing while suppressed. `submit()` discards while
suppressed, and `set_suppressed` flushes on **both** edges. Bypass and mute
log at INFO.

**Breaks:** queueing filled the buffer to `LAG_CAP_S` with audio nobody can
want — the conversation during bypass is unmediated — and leaving bypass
handed back ~28 s of it to speak at the remote party. On 2026-10-08 this
accounted for every one of the 325 lag-cap drops. Discarding is not enough on
its own: the session is still open and billing, so `Session` tells the
interpreter through `set_output_wanted`, and **release must clear the pre-roll
and the dead-air clock** — otherwise the model is sent what was said while
muted, and the first block after release sounds the earcon.

### A playout sink that stops draining would be invisible for 30 s

`pw-cat` paces playout by blocking `sink.write()` ~20 ms a chunk. A stream
PipeWire stopped driving would block the thread for good, and the first sign
would be the lag cap — unless bypass flushed the queue first.

So `_check_sink` reads, on the pump every block, how long the playout thread
has been inside its current write and reports past `SINK_STALL_S` as
`SINK STALLED`; the same pass publishes the duck's counters as `DUCK FAILING`.
**Neither has fired on a real call.** They were built for the 2026-10-15
report of translation stopping after bypass, which the next day's probe showed
was `SUPPRESSED_SUSPEND_S` doing its job. They only report: respawning
`pw-cat` on a guess is the kind of fix this project's history warns about.

---

## Repository conventions

- **`uv` only.** Never `pip install`, never activate `.venv` by hand. `uv run`
  does both.
- **`main` is only ever updated through a pull request.** Every change — a
  one-line bug fix included — goes on a branch.
- **Nothing here writes to `sidetap`.** The port is provenance, not coupling.
- **Do not run `gcloud auth ...`** against this checkout. It is unnecessary —
  this project uses no GCP credentials — and the machine is attached to a live
  GCP project that re-authenticating has broken before.
- **`transcripts/` is gitignored.** It holds real conversation content.
- **`uvx ruff check .` must pass**, and CI runs it. The ruleset is deliberately
  narrow and `pyproject.toml` records what it leaves out and why — the
  watchers' blind excepts, the transcript's long-lived handle, hand-wrapped
  comments. A linter that flags the design is a linter that gets switched off.
- **CI runs the suite with the credential variables unset.** That is the
  assertion behind "no credentials", not a precaution.
