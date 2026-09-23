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
    Stream
      activity observes, never gates
      Duck on ENERGY, not bytes
      has_speech, not inverted silence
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

**Breaks:** a `kill -9` in that window leaves the graph rewired with nothing on
disk to repair from. `doctor --repair` cannot help you.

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

### A failed open falls back to SUSPENDED, not OPENING

**Breaks:** nothing re-wakes an `OPENING` direction and nothing sends from one,
so leaving it there makes the direction **silently dead for the rest of the
call**, noticed only by the dead-air alarm.

### Third-party imports are lazy

`google.genai` in `live.py`, `cli.py` and `run.py`; `webrtcvad` in `activity.py`
— all inside the function bodies that need them.

**Breaks:** without this, the package cannot be imported with no credentials
configured, and [the whole offline suite](Testing) stops working.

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
translating — ~151 s of audio returned for 154 s of pure digital silence in.
Keyed on bytes arriving, the duck closes on the first chunk and **never
reopens**, muting the remote party for the entire call.

Measured distributions that set `SPEECH_PEAK = 2000`:

| Condition | 20 ms frames above threshold |
|---|---|
| Idle | 0.04% |
| Translating | 75.5% |

### Use `has_speech()`, never `find_silence_boundary(...) is None`

**Breaks:** `find_silence_boundary` reports where the *first quiet frame* is —
right for the lag cap, wrong for "is this speech". A 250 ms chunk of clear
speech routinely contains a quiet 20 ms frame inside a word. Inverting it makes
the outgoing session read as silent during continuous speech and switches
sessions **mid-word on every rotation**.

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
