# Experiments

Six measurements, all in [`docs/experiments/`](https://github.com/vvsosed/sidetap_live/tree/main/docs/experiments).

> **Prefer a number from here over a claim from memory.**
> **Four of the six contradicted either Google's documentation or the original
> design**, and two of those would have produced code that passed every offline
> test and failed only on a live call.

```mermaid
flowchart LR
    E1["1 · Connect<br/>cold start"] --> V1{"?"}
    E2["2 · Voice stability<br/>across a seam"] --> V2{"?"}
    E3["3 · Session limits<br/>GoAway"] --> V3{"?"}
    E4["4 · Pacing<br/>does lag grow?"] --> V4{"?"}
    E5["5 · Detection<br/>accented English"] --> V5{"?"}
    E6["6 · Region subtags<br/>1007 post-mortem"] --> V6{"?"}

    V1 -->|"⚠ config shape wrong"| C1["translation_config<br/>is top-level"]
    V2 -->|"⚠ unplanned finding"| C2["continuous output stream<br/>→ duck on ENERGY"]
    V3 -->|"⚠ stricter than docs"| C3["GoAway is an<br/>instruction; 1008"]
    V4 -->|"✅ as hoped"| C4["lag FLAT<br/>0.19–0.31 s"]
    V5 -->|"✅ as hoped"| C5["accent detected<br/>cleanly"]
    V6 -->|"⚠ silent trap"| C6["no region subtag"]

    style C1 fill:#ffe3e3
    style C2 fill:#ffe3e3
    style C3 fill:#ffe3e3
    style C6 fill:#ffe3e3
    style C4 fill:#d3f9d8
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

→ [Session Lifecycle](Session-Lifecycle#why-a-session-ends-goaway-is-an-instruction-not-a-warning)

---

## Experiment 4 — does lag grow under continuous speech?

**Verdict: FLAT.** This is the headline result of the project.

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

## Experiment 6 — the 1007 post-mortem

Not a planned experiment. It came out of a real call dying a second in, and it
is recorded because **the method matters more than the finding.**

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
