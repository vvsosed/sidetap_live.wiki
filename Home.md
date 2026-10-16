# sidetap_live

**A real-time, two-way voice interpreter for any call on Linux** — Zoom, Viber,
Telegram, Discord, Slack huddles — built by tapping **PipeWire** instead of
integrating with each platform's API.

It runs **one WebSocket per direction** against `gemini-3.5-live-translate-preview`,
a model purpose-built for continuous speech translation: audio in, translated
audio out, **no turn-taking**. There is no ASR stage, no MT stage and no TTS
stage — one box, one model, one stream.

```mermaid
flowchart LR
    A["Remote party<br/>speaks Russian"] -->|"messenger audio"| B["PipeWire tap"]
    B -->|"16 kHz s16<br/>100 ms blocks"| C["Gemini Live<br/>session IN"]
    C -->|"24 kHz s16"| D["Your headphones<br/>in English"]

    E["You<br/>speak English"] -->|"USB mic"| F["PipeWire capture"]
    F -->|"16 kHz s16<br/>100 ms blocks"| G["Gemini Live<br/>session OUT"]
    G -->|"24 kHz s16"| H["Virtual mic<br/>messenger hears Russian"]

    style C fill:#4c6ef5,color:#fff
    style G fill:#4c6ef5,color:#fff
```

Routing is **full replacement** — each party hears only the translation. That
single decision is why this wiki spends so much time on health, ducking and
failure modes: pipeline health is not a diagnostic detail here, it is the only
thing standing between the conversation and silence.

---

## Start here

| If you want to… | Read |
|---|---|
| Get it running on your machine | **[Operating Guide](Operating-Guide)** |
| Understand how the pieces fit | **[Architecture](Architecture)** |
| Understand the PipeWire side | **[Audio Graph](Audio-Graph)** |
| Know why a session rotates mid-call | **[Session Lifecycle](Session-Lifecycle)** |
| Change code without breaking a call | **[Invariants](Invariants)** ← read before editing |
| See the numbers behind the design | **[Experiments](Experiments)** |
| Fix something that is misbehaving | **[Troubleshooting](Troubleshooting)** |
| Know what the test suite does and does not cover | **[Testing](Testing)** |
| Know why a choice was made — or reversed | **[Design Decisions](Design-Decisions)** |

---

## The thirty-second version

```bash
uv sync
uv run sidetap-live doctor --install        # once: writes the virtual-mic config
# ... join your call, select "sidetap_virtmic" as the microphone ...
uv run sidetap-live devices                 # MID-CALL, to find your app's node
uv run sidetap-live run --app zoom --their-lang ru-RU --my-lang en-US
```

Credentials are **`GEMINI_API_KEY` and nothing else**. There is no GCP project,
no ADC, no `--project` flag. See [Operating Guide](Operating-Guide#credentials).

---

## What makes this different from a cascade

The same author's earlier program, `sidetap`, does the same job through
**ASR → MT → TTS**. A cascade must decide when an utterance has *ended* before
it can translate it, which imposes a half-duplex cadence on the humans: one
speaks, waits, hears, replies.

This program has **no segmenter, no VAD gate and no turn boundary.** Audio flows
continuously into the model and translated audio flows continuously out. The
files that made a cascade work were deleted outright with no successor:

```mermaid
flowchart TB
    subgraph gone["Deleted, no successor"]
        direction LR
        A1["asr.py"] ~~~ A2["segment.py"] ~~~ A3["translate.py"]
        A4["tts.py"] ~~~ A5["vad.py"] ~~~ A6["rotation.py"]
    end
    subgraph new["Replaced by"]
        direction LR
        B1["live.py<br/><i>one model</i>"] ~~~ B2["interpreter.py<br/><i>lifecycle</i>"] ~~~ B3["activity.py<br/><i>observes, never gates</i>"]
    end
    gone --> new
```

`rotation.py` went because its whole job was mapping a recognition offset back
onto the session timeline *through gated silence*. With no gate there are no
offsets to correct, so sidetap's "audio time is not elapsed time" invariant has
**no successor here — its absence is deliberate.**

> **The two programs are not compared.** A head-to-head was the original goal
> and was dropped on 2026-09-23. This program is evaluated on whether it is a
> usable interpreter, which is answerable without a baseline.
>
> The PipeWire layer was **ported** from `sidetap` — copied and adapted with its
> tests, not imported. The repositories share no runtime dependency and nothing
> here writes to sidetap. The port is provenance, not coupling.

---

## Project status

| | |
|---|---|
| **Automated tests** | 457, running with no audio hardware, no network, no credentials |
| **Experiments** | 7 measurements in 6 files, [recorded with their numbers](Experiments) — experiment 6 corrects 2 and 4 |
| **Real calls** | on record from 2026-09-23 to 2026-10-16, ru↔en Teams calls of 30–40 minutes among them; most surfaced a bug the suite could not ([see why](Testing#what-the-suite-structurally-cannot-catch)) |
| **Next milestone** | [`docs/manual-smoke.md`](Testing#the-manual-checklist) — 15 checks that need a second human, and a list at its end of changes no run has exercised yet |
| **License** | MIT |

The single most important unanswered question is **check 10**: deliberately talk
over each other and watch whether `overlap` rises while `backlog` stays flat.
That is the question the whole project exists to answer, and it cannot be
answered without another person on the call.

Three things a first-time reader should know before the pages below make
sense:

- **The model never closes its audio channel.** It streams output whether or
  not it is translating, a little faster than realtime. Everything about the
  duck, the playout drain and the cost model follows from that.
- **A connection lasts about nine minutes.** Rotation is make-before-break,
  and the voice survives it.
- **Pressing `b` or `m` closes the session after 30 s.** The pane then reads
  `suspended (bypass)` or `suspended (mute)`. That is the billing guard
  working, not a fault — it was reported as one twice.
