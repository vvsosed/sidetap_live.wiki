# Operating Guide

## Requirements

- **Linux with PipeWire ≥ 0.3.60** — needed for `target.object` and
  `stream.capture.sink`.
- A **`GEMINI_API_KEY`** from [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
- `webrtcvad-wheels`, installed by `uv sync`. Without it the program still runs,
  but **session rotation can no longer wait for a gap in the output and
  idle-suspend never fires** — a warning from `doctor`, not a failure. It costs
  more and rotates worse.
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
systemctl --user restart pipewire pipewire-pulse
```

`--install` writes `~/.config/pipewire/pipewire.conf.d/90-sidetap-mic.conf`,
which defines the permanent `sidetap_tts_sink` → `sidetap_virtmic` pair. It
**never overwrites an existing config**, so it is safe to run alongside
`sidetap`'s installer — the two are byte-identical by design.

Then, in Zoom/Viber/Telegram, set your **microphone** to `sidetap Virtual Mic`.
That selection is saved by the messenger and persists.

Confirm with both languages named:

```bash
uv run sidetap-live doctor --their-lang ru-RU --my-lang en-US
```

Every check `OK`, or at worst `WARN` on `speech activity`. **An `OK` on
`live session` is not proof the key works**: `sessions.open()` returns before
the socket has connected, so a server-side refusal — revoked key, exhausted
spending cap, a language the model will not take — arrives afterwards as a
close event that `doctor` is no longer listening for. It fails only on a local
error. The refusal shows up in the call instead, in red, in that direction's
pane.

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
| `--app NAME` | **required** | substring of the name or binary shown by `devices` |
| `--their-lang BCP47` | **required** | what the remote party speaks, e.g. `ru-RU` |
| `--my-lang BCP47` | **required** | what you speak, e.g. `en-US` |
| `--mic NAME` | default source | an exact `node.name`, or a case-insensitive substring of its name or description |
| `--latency` | `100ms` | PipeWire stream latency; the capture block is 100 ms regardless |
| `--out PATH` | `transcripts` | where transcripts and the log land |
| `--lag-cap SECONDS` | `30` | un-spoken translation allowed before dropping the oldest at a pause. A safety valve that may cut speech, so reaching it is a loss. **Must be greater than 0** and above `--target-latency` |
| `--target-latency SECONDS` | `1` | queue depth above which the model's keep-alive padding is drained. Queue depth is the delay you hear; lower it for a shorter delay, raise it if pauses between sentences sound clipped |
| `--duck-level 0.0-1.0` | `0.0` | how loud the original stays under the translation; `0.2` is interpreting-booth mode |
| `--echo-out` / `--no-echo-out` | on | synthesise even when you already speak their language. Off, your real mic is never linked, so silence means they hear nothing |
| `--idle-suspend` / `--no-idle-suspend` | on | close the session after 45 s of input silence **or 30 s of bypass or mute**, and reopen when it is wanted again. Off bills continuously — about $2.21 an hour per direction |
| `--probe-audio` | off | diagnostic: every output chunk's per-frame energy, and once a second the playout side, to `<session>.audio-probe.jsonl`. Energies and timings only, no audio or text. Analyse with `scripts/analyse_audio_probe.py` |
| `--no-tui` | off | plain console logging. Reports `DEAD AIR`, `NO AUDIO`, `OUTPUT STALLING`, `SINK STALLED`, `DUCK FAILING` and the server's own refusal reason to the log, and is the only path that sounds the dead-air earcon |
| `-v`, `--verbose` | off | debug logging, including every drain of keep-alive padding |

Full BCP-47 is accepted and **normalised internally** — the model rejects region
subtags. See [the invariant](Invariants#target_language_code-must-carry-no-region-subtag).

**The source language is not configured, and cannot be.** The model
auto-detects it; only the target is settable. That is why the flags are
crossed: IN translates into `--my-lang`, OUT into `--their-lang`.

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
┌─ THEM → you ─────────────────────────────────────────────────────────────┐
│ …live source fragments                                                   │
│ …live target fragments                                                   │
│ session ● running   backlog 1.2s   offset 0.3s   rot 2   rate 1.00x      │
│ dropped 0.0s/0   pad 184.0s                                              │
└──────────────────────────────────────────────────────────────────────────┘
┌─ YOU → them ─────────────────────────────────────────────────────────────┐
│ …                                                                        │
│ session ○ suspended (mute)   backlog 0.0s   offset —   rot 1   rate —    │
│ dropped 0.0s/0   pad 92.3s                                               │
└──────────────────────────────────────────────────────────────────────────┘
  BYPASSED  overlap 4%  est. $0.18          Bypass  Mute out  Drop backlog  Quit
```

| Field | Means | Watch for |
|---|---|---|
| `session` | health marker (`●` ok, `◐` retrying, `○` failed) and state. `suspended (bypass)` or `suspended (mute)` means a hotkey is what holds it there — expected, not a fault | `opening` that never leaves is a bug |
| `backlog` | translated audio queued but not yet played — **the delay you hear** | 1–3 s and flat. Climbing is the headline finding |
| `offset` | speech onset → first output chunk | ~0.25 s is normal |
| `rot` | rotations, and how many were forced | `rot 6` over an hour is expected; `rot 6 (5 forced)` means the join rule needs revisiting |
| `rate` | output audio per second of wall clock | a healthy session is a rock at 0.97–1.05x. `—` means nothing to measure yet |
| `dropped` | seconds of **translated speech** the lag cap cut, then capture blocks lost on the way in | both should read zero for the whole call |
| `pad` | seconds of the model's keep-alive padding drained to hold the latency | hundreds of seconds in a long call is the drain working, not a fault |
| `overlap` | fraction of wall clock where **both** tracks carry speech | the measure of whether humans stopped taking turns. Shows `—`, not `0%`, when `webrtcvad` is missing |
| `est. $` | spend estimate from the bytes actually sent and received | a runaway-session guard, not an invoice |

A pane turns red and names its alarm at the end of the stats line. Each means
a different fix:

| Alarm | Means | Do |
|---|---|---|
| `NO AUDIO ARRIVING` | no capture at all for 15 s — a deaf node delivers zero bytes, which looks healthy downstream | check the tap: `pw-link -l` |
| `DEAD AIR` | speech in, nothing out for 6 s | read the red line under it: the server's own reason, if there is one |
| `SINK STALLED` | the model is delivering and the playout thread has been stuck in one write to `pw-cat` for over a second | never seen on a real call; note what you hear before toggling anything |
| `OUTPUT STALLING` | the session is up and delivering under half of its continuous stream | usually the link; it reconnects on its own if the socket dies. Quit and restart if it persists |
| `DUCK FAILING` | `wpctl` cannot set the duck's volume, so the original plays at full volume under the translation | never seen on a real call; `wpctl status` |

When a direction cannot keep a session at all, the server's own close reason
is printed in red on its own line in that pane — a monthly spending cap, for
instance, arrives there with the URL that clears it.

The live text panes show **fragments**, not sentences — the model sends no turn
boundary, so each event is a few words. They are appended with a rolling
`LIVE_TEXT_CHARS = 240` tail. This is expected behaviour, not a bug.

### Hotkeys

| Key | Action | What it actually does |
|---|---|---|
| `b` | **Bypass** | the escape hatch when translation is making things worse — three effects, below |
| `m` | **Mute out** | stops sending your translated voice; IN keeps running |
| `f` | **Drop backlog** | throws away everything queued but not yet handed to `pw-cat`, both directions, at once. It cannot cut the audio already inside `pw-cat`'s buffer, so expect a short tail |
| `q` | **Quit** | clean shutdown, restores the graph. Ctrl-C does nothing under the TUI |

**Bypass has three effects, and all three matter** — describing only one is
how someone ends up with translated speech talking over the unmediated
conversation it was meant to replace:

1. The duck opens and stays open: you hear the remote party's own voice.
2. Your real microphone is linked straight into the virtual mic: they hear
   your own voice, untranslated.
3. Playout on both directions is suppressed, and **after 30 s the sessions
   close**: the pane reads `suspended (bypass)` until you release it, at which
   point a fresh session opens at once. Nothing is translated while bypassed.

`m` and `b` are tracked separately even though both suppress OUT playout:
pressed while bypassed, mute changes *what you come back to*, not what bypass
is doing now. **A lit key means you pressed it**, not that its effect happens
to be in force — bypass does not light `Mute out`.

Both keys hand their work to a thread, because bypass holds the session lock
across `pw-dump` and `pw-link`. A hotkey that fails leaves the dashboard up and
says so in the subtitle (`bypass FAILED`).

---

## Transcripts

Four transcript files per session in `--out` (default `transcripts/`,
**gitignored**), all sharing one stem, plus the log and an optional probe:

| File | Content |
|---|---|
| `<stamp>.jsonl` | every transcription event, timestamped, unpaired — flushed per event |
| `<stamp>.md` | the same events rendered into readable paragraphs, both streams interleaved |
| `<stamp>.original.md` | only the `source` blocks — what was actually said |
| `<stamp>.translated.md` | only the `target` blocks — what each side heard |
| `<stamp>.log` | written as the call runs — the file to grep afterwards for a rotation, a bypass, or a session the server refused |
| `<stamp>.audio-probe.jsonl` | with `--probe-audio` only: per-frame output energy and the playout side, no audio or text |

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
> gaps bills output the whole time — about **$2.21 an hour per direction**.
> `--idle-suspend` governs two timers: 45 s of input silence, and 30 s of
> bypass or mute. The second exists because the first keys on *input* and
> never fires while you are muted and still talking — a ~30 minute mute on
> 2026-10-09 bought 2,129 s of OUT audio discarded on arrival, about $1.12.
> A measured figure for a whole real two-way call has not been taken.

The TUI's running total is there to catch a runaway session, not to reconcile an
invoice.

---

## Health checks

```bash
uv run sidetap-live doctor
```

| Check | Verifies |
|---|---|
| one per tool | `pw-cli`, `pw-dump`, `pw-record`, `pw-cat`, `pw-link`, `wpctl` present |
| `pipewire version` | ≥ 0.3.60 |
| `virtual mic` | the config exists and `sidetap_tts_sink` + `sidetap_virtmic` are registered |
| `linking` | `pw-link` can reach the session |
| `api key` | `GEMINI_API_KEY` is set |
| `speech activity` | `webrtcvad` importable — `WARN`, not `FAIL`, without it |
| `live session` | opens and closes one session per language named; **fails only on a local error** |

Add `--their-lang` / `--my-lang` to probe those specific languages:

```bash
uv run sidetap-live doctor --their-lang ru-RU --my-lang en-US
```

That is not decoration: without them the probe opens `en` only, which proves
the key and not the codes you are about to call with. The region-subtag bug
passed a one-block probe and killed a real call — see
[the 1007 post-mortem](Experiments#the-1007-post-mortem). `--no-api-check`
skips the live session entirely.

> These two flags were parsed and read by nothing until a code review caught
> it: the probe always opened `en` whatever you passed, while the help text
> said "check this language too". The page described the behaviour it should
> have had. It now has it.

### After a crash

```bash
uv run sidetap-live doctor --repair
```

Replays the routing journal and restores the graph.

---

## Reading a call afterwards

The log is the first stop. It is small on a healthy call — 25 lines over 40
minutes — so anything in it is worth reading:

```bash
grep -E "bypass|mute out" transcripts/<session>.log      # when you pressed them
grep -c "closed (output suppressed)" transcripts/<session>.log
grep -E "died:|could not open|arriving at|STALL" transcripts/<session>.log
```

With `--probe-audio`, `scripts/analyse_audio_probe.py` reads the probe and
reports delivery rate per 10 s window, the share of exact silence, and the
frame-energy percentiles split by the model's own speaking signal — the
numbers in [experiment 6](Experiments#experiment-6--can-padding-be-told-from-speech)
came from it. The probe carries energies and timings only, so unlike the
transcripts it holds no conversation content.
