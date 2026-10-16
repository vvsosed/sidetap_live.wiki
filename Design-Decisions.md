# Design Decisions

What was chosen, what was **reversed**, and what it cost to find out. A decision
with its reasoning attached can be revisited; a decision without one gets
re-litigated from scratch.

```mermaid
timeline
    title How the design changed under measurement
    Design written : single-box speech-to-speech
                   : full replacement routing
                   : rotate at a pause
                   : duck on output present
    Experiment 1   : config shape was WRONG
                   : translation_config is top-level
    Experiment 2   : output stream is CONTINUOUS
                   : duck must key on ENERGY
    Experiment 3   : GoAway is an INSTRUCTION
                   : 50 s window, 1008 on overrun
    Experiment 4   : lag is FLAT, 0.894x
    Experiment 5   : accent detected cleanly
    Reversal       : rotate-at-a-pause to make-before-break
    Scope change   : head-to-head comparison DROPPED
    Real call 1    : 1007 on region subtags
    Real call 2    : fragments, not sentences
    Real call 3    : 89% of IN discarded by the lag cap
                   : the raw-byte ratio governs the queue
    Experiment 6   : padding is EXACT SILENCE
                   : suppression queued 28 s of bypass
                   : drain at 64, discard while suppressed
    Real calls 4-5 : a mute billed $1.12
                   : suspend what nobody hears
    Real call 6    : spending cap, one reopen per 0.51 s
                   : probation, reason on screen
    Real call 7    : a half-dead stream nothing could see
                   : delivery rate per window
    Real calls 8-9 : bypass's suspend read as a fault
                   : the pane says why
```

---

## Decisions that held

### One WebSocket per direction, not one shared

Two independent `DirectionInterpreter` instances. A shared session would have to
disambiguate who is speaking, and the model offers no channel concept to do it
with. Two sessions doubles the bill and buys complete independence — including
the ability for one direction to be `SUSPENDED` while the other is `RUNNING`.

### Full replacement, not a mix

Each party hears only the translation. `--duck-level` exists to soften this
toward an interpreting-booth mix, but the default is replacement.

**The consequence is the theme of this whole project:** pipeline health is not a
diagnostic detail, it is the only thing standing between the conversation and
silence. That is why the duck fails open, why `--echo-out` defaults on, why
there are dead-air and no-audio alarms, and why `b` for bypass is a single
keystroke.

### The PipeWire layer is ported, not imported

Copied and adapted **with its tests**, from `sidetap`. The repositories share no
runtime dependency and nothing here writes to sidetap.

An import would have coupled two programs whose lifecycles have nothing in
common — one has a VAD gate and a segmenter, the other must never gate. The
duplication is the cheaper of the two costs.

### Threads outside, one asyncio island inside `live.py`

`google-genai` is asyncio-native; the ported foundation is thread-shaped.
Converting the tested foundation to asyncio would have put every ported test at
risk to accommodate one module.

→ [Architecture](Architecture#concurrency-threads-with-one-asyncio-island-per-session)

### The virtual mic keeps sidetap's name; the duck does not

| | Decision | Why |
|---|---|---|
| `sidetap_virtmic` | **shared** | a messenger's saved input selection is tied to the node name — two names means re-selecting your mic in Zoom every time you switch programs |
| `sidetap_live_duck` | **ours** | after a crash left an orphaned duck at volume zero, a shared name would let either program's `doctor --repair` tear down the other's **live** duck |

The same fact — a shared name means shared fate — argues opposite ways for a
permanent device and an ephemeral one.

### `activity.py`, not `vad.py`

The module observes speech; it **never** removes a byte from the stream. The
rename is load-bearing: `vad.py` invites someone to reinstate gating, which
would change what a model reasoning over continuous audio actually hears.
`test_it_is_not_a_gate` guards it.

### `rotation.py` was deleted with no successor

Its whole job was mapping a recognition offset back onto the session timeline
*through gated silence*. With no gate there are no offsets to correct. sidetap's
"audio time is not elapsed time" invariant **has no successor here, and its
absence is deliberate.**

---

## Reversals

### Session continuity: rotate-at-a-pause → make-before-break

| | Original | Final |
|---|---|---|
| On `GoAway` | wait for a pause, close, reopen | open the replacement immediately, feed both |
| Cost | **3.12 s hole** in a 0.80 s pause | ~0 |
| Why | a fresh session emits nothing for ~3 s | the replacement is warm before it takes over |

Experiment 2 initially *settled the question in the original design's favour* —
the voice survives a rotation, so rotate-at-a-pause was acceptable. The reversal
came later from the hole measurement, not from voice quality. Both facts are
true; they answer different questions.

→ [Session Lifecycle](Session-Lifecycle#rotation-make-before-break)

### Duck trigger: output present → output energy

The design said "close the duck while translated audio is flowing". Experiments
2 and 3 discovered the model emits a continuous stream whether or not it has
anything to say — **~587 s of audio returned for 591 s of pure digital silence
in.**

Keyed on byte presence, the duck closes on the first chunk and never reopens,
**muting the remote party for the entire call**. Every offline test would have
passed.

| Condition | 20 ms frames above threshold |
|---|---|
| Idle | 0.04% |
| Translating | 75.5% |

→ `SPEECH_PEAK = 2000`

### Pacing: "lag is flat, no backlog management needed" → drain the padding

Experiment 4 measured the speech-time ratio at 0.894 over 96 s and concluded
no backlog management was needed. The raw-byte ratio it set aside as
"uninformative" was 1.012, and that is the one the playout queue responds to:
inflow is every byte, outflow is realtime, and the difference is delay.

A 31.7-minute call on 2026-10-05 discarded **89% of the IN stream** at the lag
cap. The figure inferred from that log, 1.89x, was itself wrong — most of the
discard came from a suppression bug refilling the queue — and experiment 6
measured the real surplus on a live call at 1.089x on IN and 1.123x on OUT,
with the padding between utterances being exact digital silence.

| | Original | Final |
|---|---|---|
| The queue | grows until `--lag-cap` cuts speech | drained of exact silence above `--target-latency` |
| Threshold | `SPEECH_PEAK = 2000` for everything | `DRAIN_PEAK = 64` for the drain, `SPEECH_PEAK` for the duck |
| While bypassed | queued 28 s and handed it back on release | discarded on submit, flushed on both edges |
| Evidence | a 96 s fed clip | 30- and 40-minute ru↔en calls |

→ [Experiments](Experiments#experiment-6--can-padding-be-told-from-speech)

### Idle-suspend: one timer → two

`IDLE_SUSPEND_S` keys on input silence, so it never fires while you are muted
and still talking. A ~30 minute mute on 2026-10-09 bought 2,129 s of OUT audio
discarded on arrival. `SUPPRESSED_SUSPEND_S = 30` closes a direction nobody is
listening to, with a grace period so a short bypass does not churn a session
that emits nothing for its first ~3 s. The pane says `suspended (bypass)` or
`suspended (mute)` because a bare `suspended` was reported as a fault on two
consecutive days.

### Alarms report; nothing repairs

`OUTPUT STALLING`, `SINK STALLED` and `DUCK FAILING` all publish a judgement
and change nothing. The thresholds rest on four probes and one call
respectively, and this project's history is three fixes that passed every
offline test and failed on a live one. A watchdog that respawns `pw-cat` or
replaces a session on a guess would be a fourth.

### Scope: head-to-head comparison → evaluated on its own terms

The project began as an evaluation of `sidetap_live` **against** `sidetap`,
measured on one axis: does turn-free translation dissolve the half-duplex
cadence?

**Dropped 2026-09-23.** This program is now evaluated on whether it is a usable
interpreter, which is answerable without a baseline. The comparison framing was
removed from the design entirely.

### Transcript rendering

The model sends no turn boundary. Rendering each transcription event as its own
transcript line produced, on a real call, **611 lines of two-word fragments**:

```
**Them** _00:00:10_
and then we

**Them →** _00:00:10_
и затем мы

**Them** _00:00:11_
decided to

**Them →** _00:00:11_
решили
```

…for six hundred more lines. Illustrative, not a real capture —
`transcripts/` is gitignored precisely because it holds real conversation.

Two fixes, in two rounds:

1. **Group into paragraphs per stream** — `PARAGRAPH_SPAN_S = 18`, hard cap
   `PARAGRAPH_MAX_S = 45`.
2. **Cut on shared boundaries** — cut the *source* at its sentence ends, and the
   *target* at its first sentence end at or after that time, bounded by
   `TARGET_SENTENCE_TOLERANCE_S = 3.0`.

Round 1 alone produced readable paragraphs that **described different spans** on
each side. Round 2 aligned them as closely as sentence structure allows, and no
closer — forcing an alignment the streams do not have would be a fiction.

The same problem in the TUI got a different fix: `append_text` with a rolling
`LIVE_TEXT_CHARS = 240` tail, rather than `set_text`, which left the dashboard
showing the last two words.

---

## Things deliberately not done

| Not done | Why |
|---|---|
| **Resample in Python** | `pw-record` and `pw-cat` already do it. Doing it again gets it wrong at the boundary where 16 kHz meets 24 kHz. This is why the audio path carries no numpy. |
| **VAD gating of input** | The model reasons over continuous audio. Cutting silence changes what it hears. |
| **A `--phrase` flag** | sidetap boosted names and jargon via Speech-to-Text phrase hints. This model exposes no equivalent. Names are at the model's mercy — stated plainly in `run --help` rather than silently absent. |
| **Region pinning** | The model is Gemini Developer API only, not Vertex. No `--project`, no ADC, no region. The network term in the latency budget is whatever Google's edge gives us. |
| **Pairing source and target text** | There is no turn boundary to pair on. The transcript is an event stream. |
| **Sharing the duck node with sidetap** | See above. |
| **Making `open()` wait for the handshake** | It would make `"could not open a session"` mean something. But `_open_pending` runs on the receive thread during a rotation, so blocking there stalls the outgoing session's audio for the connect duration — 477–549 ms on a good network, unbounded on a bad one — in the one path make-before-break exists to protect. `SESSION_PROBATION_S` covers both channels instead. |
| **Acting on an alarm automatically** | See "Alarms report; nothing repairs" above. |
| **Speaker diarization** | `AudioTranscriptionConfig(diarization=True)` is silently ignored by this model. Tried on a branch that was closed unmerged. |

---

## Open questions

| Question | Status |
|---|---|
| **Does overlap rise while backlog stays flat?** | The central one. Needs [manual smoke check 10](Testing#check-10-is-the-experiment) and a second human. |
| Experiment 5 with the user's own voice | Five-minute job, not done |
| Six consecutive rotations | One is measured; a full-hour call is not |
| Is OUT's speech level stable across calls? | 591 on one call, 3475 on the next. One of each is not a distribution; `has_speech` on OUT is a thing to watch, not to change |
| Why does the output stream stall? | Two half-dead sessions on 2026-10-13 and three link outages on 2026-10-16. Server, edge or network is not answerable from this side; the program reports it |
| What does a whole real two-way call cost? | The per-direction rate is known; a measured whole-call figure has not been taken |
| `doctor` cannot see a server-side refusal | Its live-session check opens and closes without reading events, so a revoked key still reads `OK`. Check 12 of the smoke list stages the refusal in a call instead |
| Shutdown latency | Recorder and sink teardown is sequential, ~2 s each before the join budget starts. Needs a subprocess-lifecycle change on the audio path, so it wants the smoke checklist, not a batch |

Three entries left this table by being resolved rather than answered, and all
are worth recording:

- **A LICENSE.** MIT, since 2026-10-12.

- **`_on_direction_fatal` is dead code.** It was, and is not any more — a code
  review wired `_open()`'s consecutive-failure count to it. See
  [Session Lifecycle](Session-Lifecycle#a-failed-open-falls-back-to-suspended-not-opening).
- **A config-shape test driving `build_config`.** This was never actually
  open: `tests/test_live.py` has called `build_config` directly, including with
  `ru-RU`, since v1. The gap that let the region-subtag bug through was the
  *probe* sending one block where the real thing sends thousands.

---

## Where the primary sources live

| | |
|---|---|
| Design spec | `docs/superpowers/specs/2026-09-20-sidetap-live-design.md` |
| Implementation plan + execution record | `docs/superpowers/plans/2026-09-20-sidetap-live-v1.md` |
| The seven measurements, in six files | `docs/experiments/` — the 1007 post-mortem is an addendum to `01-connect.md` |
| Manual checklist | `docs/manual-smoke.md` |
| License | `LICENSE` — MIT |

The plan carries an execution-status block recording completion and **the 14
plan bugs found by the implementers** — worth reading before writing another
plan, because most of them are the same class of mistake.
