# Operating Guide

## Requirements

- **Linux with PipeWire ≥ 0.3.60** — needed for `target.object` and
  `stream.capture.sink`.
- A **`GEMINI_API_KEY`** from [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
- `webrtcvad-wheels`, installed by `uv sync`. Without it the program still runs,
  but **every session rotation is forced and idle-suspend never fires** — a
  warning from `doctor`, not a failure.
- **Headphones.** Not a suggestion: your own speakers re-enter your microphone
  and get translated back at the other party.

```bash
# Arch / Manjaro
sudo pacman -S pipewire pipewire-audio wireplumber
```

### Credentials

**`GEMINI_API_KEY` and nothing else.** `gemini-3.5-live-translate-preview` is
**Gemini Developer API only** — it is not on Vertex AI.

Consequences worth internalising:

| | |
|---|---|
| No `--project` flag | there is no GCP project |
| No ADC, no service account | none is consulted |
| **No region pinning** | the network term in the latency budget is whatever Google's edge gives you |

> **Do not run `gcloud auth ...`** against this checkout. It is unnecessary and
> has broken a live GCP project attachment before.

---

## First-time setup

```mermaid
flowchart LR
    A["uv sync"] --> B["doctor --install"]
    B --> C["restart PipeWire<br/>or log out"]
    C --> D["select sidetap_virtmic<br/>as the mic in your app"]
    D --> E["done — once, forever"]

    style B fill:#ffd8a8
    style D fill:#ffd8a8
```

```bash
uv sync
uv run sidetap-live doctor --install
```

`--install` writes `~/.config/pipewire/pipewire.conf.d/90-sidetap-mic.conf`,
which defines the permanent `sidetap_tts_sink` → `sidetap_virtmic` pair. It
**never overwrites an existing config**, so it is safe to run alongside
`sidetap`'s installer — the two are byte-identical by design.

Then, in Zoom/Viber/Telegram, set your **microphone** to `sidetap Virtual Mic`.
That selection is saved by the messenger and persists.

---

## Running a call

```mermaid
sequenceDiagram
    participant You
    participant App as Messenger
    participant SL as sidetap-live

    You->>App: join the call
    Note over App: audio is now flowing —<br/>the node only exists now
    You->>SL: sidetap-live devices
    SL-->>You: node names to pass to --app
    You->>SL: sidetap-live run --app zoom ...
    SL->>App: additive tap + reroute through duck
    Note over SL: TUI comes up, both panes live
```

**`devices` must be run mid-call.** An application's `Stream/Output` node does
not exist until it is actually playing audio, so a pre-call listing shows
nothing useful.

```bash
uv run sidetap-live devices
uv run sidetap-live run --app zoom --their-lang ru-RU --my-lang en-US
```

### `run` flags

| Flag | Default | Notes |
|---|---|---|
| `--app NAME` | **required** | substring of the messenger's node name |
| `--their-lang BCP47` | **required** | what the remote party speaks, e.g. `ru-RU` |
| `--my-lang BCP47` | **required** | what you speak, e.g. `en-US` |
| `--mic NAME` | auto | microphone node name or substring |
| `--latency` | `100ms` | PipeWire stream latency |
| `--out PATH` | `transcripts` | where transcripts land |
| `--lag-cap SECONDS` | `30` | un-spoken translation allowed before dropping the oldest. **Must be greater than 0** — at or below, every chunk is instantly over the cap and playout drops to the first pause on every submit |
| `--duck-level 0.0-1.0` | `0.0` | how loud the original stays under the translation |
| `--echo-out` / `--no-echo-out` | on | synthesise even when you already speak their language |
| `--idle-suspend` / `--no-idle-suspend` | on | close after 45 s of silence |
| `--no-tui` | off | plain console logging |
| `-v`, `--verbose` | off | |

Full BCP-47 is accepted and **normalised internally** — the model rejects region
subtags. See [the invariant](Invariants#target_language_code-must-carry-no-region-subtag).

**`--duck-level 0.2`** holds the original underneath the way an interpreting
booth does, instead of replacing it. Worth trying if full replacement feels
disorienting.

> **There is no `--phrase` flag.** sidetap boosted recognition of names and
> jargon through Speech-to-Text phrase hints; this single speech-to-speech model
> exposes no equivalent. Names are at the model's mercy.

---

## The dashboard

`tui.py` polls a lock-guarded snapshot at 10 Hz. The pipeline never calls into
it, which is why `--no-tui` and the headless test suite are the same code path.

```
┌─ Them → you ──────────────┐┌─ You → them ──────────────┐
│ source:  …live fragments  ││ source:  …live fragments  │
│ target:  …live fragments  ││ target:  …live fragments  │
│ backlog  0.2s  offset 0.25││ backlog  0.1s  offset 0.22│
│ dropped  0.0s  RUNNING    ││ dropped  0.0s  RUNNING    │
└───────────────────────────┘└───────────────────────────┘
  overlap 4%          $0.18          [b]ypass [m]ute [f]lush [q]uit
```

| Field | Means | Watch for |
|---|---|---|
| `backlog` | translated audio queued but not yet played | **climbing = the headline finding** |
| `offset` | speech onset → first output chunk | ~0.25 s is normal |
| `dropped` | seconds the lag cap threw away | not a count of utterances — there are none |
| `overlap` | fraction of wall clock where **both** tracks carry speech | the measure of whether humans stopped taking turns. Shows `—`, not `0%`, when `webrtcvad` is missing and it cannot be measured at all |
| `dead air` | speech in, nothing out for `DEAD_AIR_S` = 6 s | |
| `no audio` | no capture at all for `NO_AUDIO_S` = 15 s | |

The live text panes show **fragments**, not sentences — the model sends no turn
boundary, so each event is a few words. They are appended with a rolling
`LIVE_TEXT_CHARS = 240` tail. This is expected behaviour, not a bug.

### Hotkeys

| Key | Action | What it actually does |
|---|---|---|
| `b` | **Bypass** | restores the original routing and links your real mic — the escape hatch when translation is making things worse |
| `m` | **Mute out** | suppresses OUT playout only |
| `f` | **Flush** | drops the current backlog |
| `q` | **Quit** | clean shutdown, restores the graph |

`m` and `b` are tracked separately even though both suppress OUT playout:
pressed while bypassed, mute changes *what you come back to*, not what bypass is
doing now.

---

## Transcripts

Four files per session in `--out` (default `transcripts/`, **gitignored**),
all sharing one stem:

| File | Content |
|---|---|
| `<stamp>.jsonl` | every transcription event, timestamped, unpaired |
| `<stamp>.md` | the same events rendered into readable paragraphs, both streams interleaved |
| `<stamp>.original.md` | only the `source` blocks — what was actually said |
| `<stamp>.translated.md` | only the `target` blocks — what each side heard |

**Neither split file is monolingual.** There are two directions, so the
originals are their language *and* yours, and the translations likewise; the
`**Them**` / `**You**` labels are what carries it. The three Markdown files are
one paragraph grouping filtered three ways, so their blocks share boundaries
and timestamps — `.original.md` and `.translated.md` can be read side by side,
block for block.

Only the `.jsonl` is written as the call runs. The Markdown is rendered at
close and nothing regenerates it, so a `kill -9` leaves the events and none of
the readable files.

The `.md` groups fragments into paragraphs of up to `PARAGRAPH_SPAN_S = 18` s
(hard cap `PARAGRAPH_MAX_S = 45` s), cutting the **source** at its sentence ends
and the **target** at its first sentence end at or after that time, within
`TARGET_SENTENCE_TOLERANCE_S = 3.0` s.

Source and target blocks **will not align perfectly.** They are two independent
streams from a model that emits no turn boundary; the renderer aligns them as
closely as the sentence structure allows and no closer.

---

## Cost

Rates for `gemini-3.5-live-translate-preview`, as configuration in `cost.py`:

| | |
|---|---|
| Audio in | **$3.50** / M tokens |
| Audio out | **$21.00** / M tokens |
| Tokens per second | **25** |

Unlike sidetap — which infers spend from character counts against prices that
render dynamically on Google's pages — **the quantity here is exact.** This
process sends and receives every byte it is billed for. Only the *rate* can
drift.

```mermaid
flowchart LR
    A["1 minute of<br/>open session"] --> B["1500 tokens in<br/>1500 tokens out"]
    B --> C["≈ $0.005 in<br/>≈ $0.032 out"]
    C --> D["≈ $0.037 / min<br/>per direction"]

    style D fill:#ffd8a8
```

> **Output billing does not stop during pauses.** The model streams output
> continuously while a session is open, so a call with ordinary conversational
> gaps bills output the whole time. `--idle-suspend` only catches gaps past
> 45 seconds. Leaving it off bills continuously for a session nobody is using.

The TUI's running total is there to catch a runaway session, not to reconcile an
invoice.

---

## Health checks

```bash
uv run sidetap-live doctor
```

| Check | Verifies |
|---|---|
| `tools` | `pw-cli`, `pw-dump`, `pw-record`, `pw-cat`, `pw-link`, `wpctl` present |
| `pipewire version` | ≥ 0.3.60 |
| `virtmic` | the config exists and the nodes are registered |
| `linking` | links can actually be made |
| `api key` | `GEMINI_API_KEY` is set |
| `activity` | `webrtcvad` importable |
| `live session` | **a real connection, with real audio** |

Add `--their-lang` / `--my-lang` to check those specific languages against the
model:

```bash
uv run sidetap-live doctor --their-lang ru-RU --my-lang en-US
```

That is not decoration. The region-subtag bug passed a one-block probe and
killed a real call — see [experiment 6](Experiments#experiment-6--the-1007-post-mortem).

> These two flags were parsed and read by nothing until a code review caught
> it: the probe always opened `en` whatever you passed, while the help text
> said "check this language too". The page described the behaviour it should
> have had. It now has it.

### After a crash

```bash
uv run sidetap-live doctor --repair
```

Replays the routing journal and restores the graph.
