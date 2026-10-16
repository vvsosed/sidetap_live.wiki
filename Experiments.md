# Experiments

Seven measurements in six files, all in
[`docs/experiments/`](https://github.com/vvsosed/sidetap_live/tree/main/docs/experiments)
— the 1007 post-mortem is an addendum to `01-connect.md`, because a real call
found it rather than an experiment.

> **Prefer a number from here over a claim from memory — and prefer one taken
> from a real call over one taken from a fed clip.** Five of the seven
> contradicted either Google's documentation, the original design, or an
> earlier experiment, and three of those produced code that passed every
> offline test and failed only on a live call. **Experiment 6 corrects
> experiments 2 and 4**: both were calibrated on sessions with nothing to
> translate, and neither described a live call.

```mermaid
flowchart LR
    E1["1 · Connect<br/>cold start"] --> V1{"?"}
    E2["2 · Voice stability<br/>across a seam"] --> V2{"?"}
    E3["3 · Session limits<br/>GoAway"] --> V3{"?"}
    E4["4 · Pacing<br/>does lag grow?"] --> V4{"?"}
    E5["5 · Detection<br/>accented English"] --> V5{"?"}
    E6["6 · Padding<br/>on a real call"] --> V6{"?"}
    E7["1007 post-mortem<br/>region subtags"] --> V7{"?"}

    V1 -->|"⚠ config shape wrong"| C1["translation_config<br/>is top-level"]
    V2 -->|"⚠ unplanned finding"| C2["continuous output stream<br/>→ duck on ENERGY"]
    V3 -->|"⚠ stricter than docs"| C3["GoAway is an<br/>instruction; 1008"]
    V4 -->|"✅ for 96 s"| C4["speech lag FLAT —<br/>but the queue is fed bytes"]
    V5 -->|"✅ as hoped"| C5["accent detected<br/>cleanly"]
    V6 -->|"⚠ corrects 2 and 4"| C6["padding is exact silence;<br/>inflow 1.09–1.12x;<br/>a healthy stream is 0.97–1.05x"]
    V7 -->|"⚠ silent trap"| C7["no region subtag"]

    style C1 fill:#ffe3e3
    style C2 fill:#ffe3e3
    style C3 fill:#ffe3e3
    style C6 fill:#ffe3e3
    style C7 fill:#ffe3e3
    style C4 fill:#fff3bf
    style C5 fill:#d3f9d8
```

Common setup unless stated: SDK `google-genai` **2.24.0**, model
`gemini-3.5-live-translate-preview`, fed at wall-clock speed in 100 ms blocks of
3200 bytes.

---

## Experiment 1 — connect + cold-start latency

**Question:** how long does opening a Live session take?

```
n=10   min=477   median=500   max=549 ms
```

A tight ~72 ms spread across all ten rounds, with **no distinct "first ever
connection" penalty**. At ~500 ms per cold start, both an idle-suspend wake and
a forced rotation would each cost roughly half a second of lost audio or added
latency **unless something is done to hide it** — which is the origin of both
`PreRoll` and make-before-break.

### The finding that mattered more

The plan, written from REST docs, nested `translation_config` inside
`generation_config`. In SDK 2.24.0 it is a **top-level field of
`LiveConnectConfig`**. The nested form still connects and emits only a
`DeprecationWarning` — while producing a chatbot.

| REST doc name | SDK 2.24.0 | Where it lives |
|---|---|---|
| `translationConfig` | `translation_config` | **top-level on `LiveConnectConfig`** |
| `targetLanguageCode` | `target_language_code` | on `types.TranslationConfig` |
| `echoTargetLanguage` | `echo_target_language` | on `types.TranslationConfig` |
| `inputAudioTranscription` | `input_audio_transcription` | top-level |
| — | `output_audio_transcription` | top-level |

→ [Invariant](Invariants#translation_config-is-a-top-level-field-of-liveconnectconfig)

---

## Experiment 2 — does the voice survive a rotation?

**Verdict: the voice survives** — the speaker sounds like the same person on both
sides of the seam. Settled by *listening*; no objective signal can detect a
timbre change.

The rotated audio does carry defects:

| | continuous | rotated |
|---|---|---|
| mid-speech dropouts | 3 | 9 |
| discontinuities (jump > 12000) | 15 | 26 |
| clipping | 0% | 0% |

Seven of the rotated run's 26 discontinuities fall within 1.5 s of the seam —
roughly **9× baseline** and genuinely seam-local. Two conclusions of different
kinds:

1. **The model drops audio mid-speech on its own.** The continuous run, with no
   rotation anywhere, dropped at 2.5 s, 48.9 s and 57.7 s. Baseline synthesis
   quality, not a rotation artifact.
2. **Rotation roughly triples the defect rate.**

### The unplanned finding

**The model emits a continuous 24 kHz output stream almost the entire time a
session is open, whether or not it has anything to say.**

This is the single most consequential measurement in the project. It means any
duck keyed on *bytes arriving* closes once and never reopens.

| Condition | 20 ms frames peaking above 1000 |
|---|---|
| Nothing to translate | **0.04%** |
| Actively translating | **75.5%** |

→ [Invariant](Invariants#the-duck-triggers-on-audio-energy-not-byte-presence)

> **Corrected by experiment 6.** The idle level here — a worst peak of 1078 —
> came from a session fed prerecorded audio already in the target language, so
> it described a model with nothing to do. On a real call the inter-utterance
> output is *exact digital silence*. The finding that output arrives whether or
> not there is anything to translate stands; the level did not transfer, which
> is why the playout drain keys on `DRAIN_PEAK = 64` rather than on this floor.

### A fixture footnote worth knowing

`tests/fixtures/speech_en_16k.raw` is **Russian speech**, despite its name — a
documentary narration about the historical geography of Yemen. The first run
targeted `ru`, the model saw source == target, and suppressed output almost
entirely. Use `tests/fixtures/accented_en_16k.raw` when you want English.

---

## Experiment 3 — session limits

**Verdict: yes to GoAway, yes to resumption, and GoAway is an instruction.**

| Question | Answer | Evidence |
|---|---|---|
| Does `go_away` arrive? | **Yes** | `[t=540.5s] go_away: time_left='50s'` |
| How long in? | **540.49 s** (~9 min) | — |
| Usable window? | **50 s** | — |
| What TYPE is `time_left`? | **`str`** | `'50s'`, not a number |
| How did it end? | **Server abort, 1008** at t=591.3 s | see below |
| Resumption handles? | **320** across the run, first at 4.8 s | ~one every 2 s |
| Reconnect with a handle? | **Yes** | phase 2 succeeded |
| `context_window_compression` accepted? | **Yes** | — |

```
APIError('1008 None. Connection aborted because the client failed to close
the connection after receiving a GoAway signal once the session durat…')
```

540.5 + 50 = 590.5, abort at 591.3. **The window was honoured to the second.**
This experiment deliberately did not close, to find out what happens. The real
implementation must.

### Unplanned finding: output never stops

The receiver logged **28.2 MB of 24 kHz audio returned in response to 591 s of
pure digital silence** — about 587 s of audio, 99.36% of the connection's
lifetime. This is the number behind "the model never closes its audio
channel", and with experiment 2's content measurement it is why the duck
triggers on energy. Qualified by experiment 6's 2026-10-13 addendum:
continuous is what a *healthy* session does, not a guarantee.

→ [Session Lifecycle](Session-Lifecycle#why-a-session-ends-goaway-is-an-instruction-not-a-warning)

---

## Experiment 4 — does lag grow under continuous speech?

**Verdict: flat, for 96 s, on the speech-time measure.** It was read as the
headline result of the project, and the addendum below is why it is not.

Across 96.2 s of dense (88.5%-density) continuous narration, event-by-event lag
holds in a **0.19–0.31 s band** from the first bucket to the last.

```mermaid
xychart-beta
    title "Event lag by 10 s bucket (s)"
    x-axis ["0-10", "10-20", "20-30", "30-40", "40-50", "50-60", "60-70", "70-80", "80-90", "90-100"]
    y-axis "lag (s)" 0 --> 0.5
    line [0.24, 0.31, 0.22, 0.19, 0.25, 0.23, 0.26, 0.25, 0.24, 0.28]
```

First-half mean **0.24 s** vs second-half mean **0.25 s** — noise, not drift.

Speech-bearing seconds out vs in settle by t=30 s and stay there:

```mermaid
xychart-beta
    title "Cumulative output/input speech-seconds ratio"
    x-axis ["0-10", "10-20", "20-30", "30-40", "40-50", "50-60", "60-70", "70-80", "80-90", "90-100"]
    y-axis "ratio" 0 --> 1.2
    line [0.60, 0.85, 0.90, 0.88, 0.86, 0.88, 0.88, 0.88, 0.87, 0.89]
```

Total **77.08 s** of speech-bearing input vs **68.92 s** of output — ratio
**0.894**. The translated speech occupies *less* wall-clock time than its
source, on average, not more. The system drained within ~2 s of the last input,
not the tens of seconds a real backlog would take to flush.

### The plan's metric would have lied

The plan specified bytes-out / bytes-in as a backlog proxy. Because the model
emits a continuous stream (experiment 2), that ratio **sits near 1.0 regardless
of whether the model is keeping pace**. Raw output bytes here: 99.50 s — the
number the original metric would have reported, obscuring everything above.

> **Caveat.** One language pair, one speaker, one clip, no overlap. This is
> evidence that the turn-free approach dissolves progressive backlog *under the
> one condition tested*. Two humans interrupting each other is
> [manual smoke check 10](Testing#the-manual-checklist), and it is not done.

### Addendum, 2026-10-05: the raw-byte ratio is the one that governs backlog

The 0.894 speech-time ratio is correct and still the right answer to "does
the model translate faster than it is spoken". It is the wrong number for
"does the playout queue grow", and that distinction cost a real call.

The figure set aside above as uninformative — **raw output 99.50 s against
98.29 s of sending, a ratio of 1.012** — is the only one the playout queue
responds to. The interpreter enqueues every output byte, speech or not, and
playout drains at exactly realtime, so any raw ratio above 1.0 accumulates as
queue depth, and **queue depth is latency**. Every translating run on record
is above 1.0 on that measure.

A 31.7-minute Teams call that day discarded **1,688 s of IN audio at the lag
cap — 89% of the stream** — and 44% of OUT. The inflow inferred from that
log, 1.89x, was the first explanation; experiment 6 showed it was wrong
attribution, because most of the discard came from a suppression bug
refilling the queue. The lesson stands either way: **a backlog is not visible
in a 96-second test.** Report both ratios, and run for minutes.

---

## Experiment 5 — is accented English detected as English?

**Verdict: YES, cleanly.** The risk being probed was the model card's warning
that language detection "can struggle with non-native accents", which would make
the OUT direction mistranslate or go silent.

- Clip: 64.0 s of Slavic-accented English, 93% speech density, peak 67% FS
- `input_transcription` came back coherent and grammatical **throughout** — no
  Cyrillic, no transliteration, no stretch misdetected
- `output_transcription` produced matching Russian for the entire clip
- **73.9%** of 20 ms output frames cleared the speech threshold, 51.70 s total
- Connected in 531 ms, no warnings, no exceptions, no drops

`finished=True` never fired on either stream — the model treated all 64 s as one
continuous, still-open turn, the same behaviour experiment 4 saw. **This is why
the transcript is an event stream and not a source/target pairing.**

> **Caveat, and it is the whole caveat.** The clip is a YouTube speaker with a
> comparable accent, **not this user's own voice.** A rerun with the real
> microphone is a five-minute job and the only way to settle it.

---

## Experiment 6 — can padding be told from speech?

**Date:** 2026-10-08, a real 30.5-minute ru↔en Teams call recorded with
`--probe-audio`; addenda from 40-minute and 22-minute calls after it. The
first experiment taken from a live call rather than a fed clip, and the one
that corrects 2 and 4.

**Question:** the model's keep-alive padding makes the queue grow; can it be
told from speech reliably enough to drain?

### Delivery rate, measured properly

| | audio | wall clock | rate | worst 10 s window |
|---|---|---|---|---|
| IN | 2,844.2 s | 2,611.4 s | **1.089x** | 2.08x |
| OUT | 2,129.5 s | 1,896.9 s | **1.123x** | 2.07x |

About 9–12% over realtime with short bursts at 2x — not the 1.89x inferred
from logs, and comfortably inside what the drain can shed. Chunks are
**12,000 bytes = 250 ms**, every one, both directions.

### What the model emits between utterances

Exact digital silence, not a hiss: **21.2% of the IN stream and 48.0% of OUT**
are runs of zeros, almost all in runs long enough to act on. Frame peaks split
by the model's own speaking signal (seconds since the last output
transcription, which does not depend on amplitude):

| | p25 | p50 | p75 | p90 | p99 |
|---|---|---|---|---|---|
| IN speaking | 179 | **5480** | 14478 | 19761 | 24166 |
| IN idle | 0 | **0** | 0 | 37 | 18492 |
| OUT speaking (corrected, 2026-10-09) | — | **3475** | — | 15875 | — |
| OUT idle | 0 | **0** | 29 | 79 | 584 |

The first pass put OUT's speech median at 591 — a labelling artefact from a
call where OUT carried ~40 s of speech. The 2026-10-09 sample of 11,323 frames
is the one to trust. Whether OUT's level is *stable* across calls is still
open.

### Conclusions

1. **`DRAIN_PEAK = 64`, separate from `SPEECH_PEAK`.** The drain needs "is
   this silence"; the duck needs "is the model translating". A drain keyed on
   2000 cut most genuine OUT speech on the quieter call, and OUT has no raw
   path to fall back to.
2. **The queue-depth problem is small and solvable**: ~10% to shed, ~20%
   available at zero risk.
3. **The 30 s backlogs were suppression, not inflow.** Every one of the 325
   lag-cap drops on 2026-10-08 fell inside two bypass or mute windows, with 17
   minutes of zero drops between them. Playout consumed nothing while
   suppressed but kept queueing; reproduced: 80 s of bypass left 27.92 s
   queued. Fixed by discarding on submit and flushing on both edges — the
   2026-10-09 call, with four bypasses and a 30-minute mute, dropped **zero**.

### Addendum, 2026-10-13: the continuous stream is not always continuous

Read by **10-second window** rather than whole-call average:

| session | length | overall | windows min / median / max | n |
|---|---|---|---|---|
| 2026-10-12, 22.3 min | healthy | 1.001x | **0.97 / 1.00 / 1.05** | 133 |
| 2026-10-13, 1.7 min | degraded | 0.909x | **0.20 / 1.00 / 2.08** | 10 |
| 2026-10-13, 33.7 s | half-dead | 0.282x | **0.20 / 0.30 / 0.35** | 3 |

**A healthy session is a rock.** The half-dead one delivered 9.5 s of audio
over 33.7 s with 0.4% exact silence against the 11.9–31.3% the healthy probes
carry: the keep-alive stream had stopped, only speech arrived, and
transcription text kept the socket looking alive. Nothing in the program
noticed. The degraded one reads healthy on the whole-call average and is not —
**averaging over a stall hides the stall.**

So delivery rate is judged at runtime: `STARVED_WINDOW_S = 10`,
`STARVED_RATIO = 0.5`, reported as `OUTPUT STALLING` and never acted on.
Replayed against all probes, the healthy call produces 79 verdicts and never
alarms; both bad sessions alarm at their first verdict, 23 s before the user
gave up on one of them.

### Still open

- **Why the stream stalls.** Server, edge or network is not answerable from
  this side. On 2026-10-16 three more stalls were the link: both directions
  fell together and each ended in a keepalive or handshake timeout.
- **OUT's speech level across calls.** One call at 591 and one at 3475 is not
  a distribution.

→ [Invariants: Playout](Invariants#playout)

---

## The 1007 post-mortem

Not a planned experiment — an addendum to `01-connect.md`. It came out of a
real call dying a second in, and it is recorded because **the method matters
more than the finding.**

```
ru      20 blocks  OK        ru-RU   20 blocks  FAIL
en      20 blocks  OK        en-US   20 blocks  FAIL
ru-RU    1 block   OK        en-US    1 block   OK
```

`target_language_code` rejects a region subtag — but **late**, after one or two
blocks, with `1007 Request contains an invalid argument`.

The opening probe in `doctor` sent a single block. It passed. **The bug was
first misdiagnosed as transient after roughly twenty such probes**, and only
proved deterministic when the probe was extended to twenty blocks.

The lesson written into the code: a health check that does less than the real
thing does not check the real thing.

→ [Invariant](Invariants#target_language_code-must-carry-no-region-subtag)

---

## What the experiments did not cover

| | |
|---|---|
| **Personal names** | Experiment 5 covered technical vocabulary only. There is no `--phrase` flag here — sidetap boosted names via Speech-to-Text phrase hints, and this model exposes no equivalent. Names are at the model's mercy. |
| **Your own voice on OUT** | See experiment 5's caveat. |
| **Two people overlapping** | The central question. Needs a second human. |
| **More than two parties**, 5.1 audio | Port pairing is stereo/mono only. |
| **A call longer than an hour** | One rotation is measured. Six consecutive ones are not. |
| **A whole call's cost** | The per-direction rate is exact; a measured figure for a real two-way call has not been taken. |
| **A playout sink that stops draining** | `SINK STALLED` exists for it and has never fired; the longest write on record is 0.14 s. |
