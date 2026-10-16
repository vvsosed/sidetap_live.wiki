# Testing

```bash
env -u GOOGLE_APPLICATION_CREDENTIALS -u GEMINI_API_KEY uv run pytest -q
# 457 passed in 56s
```

That command is the point. **457 tests run with no audio hardware, no network
and no credentials**, in about a minute — and the `env -u` prefix is how you
verify that property still holds after a change. CI runs exactly that, with
both variables unset, plus `uvx ruff check .`.

---

## How that is possible: ports and fakes

Every subprocess, socket and clock sits behind a `Protocol` in `ports.py`, with
a real implementation in `adapters.py` and a fake in `tests/conftest.py`.

```mermaid
flowchart TB
    subgraph prod["Production"]
        CODE1["capture / routing / playout / live"]
    end
    subgraph ports["ports.py — Protocols"]
        P1["ProcessRunner"]
        P2["Linker"]
        P3["VolumeControl"]
        P4["LoopbackFactory"]
        P5["InterpreterSession"]
        P6["Clock"]
    end
    subgraph real["adapters.py"]
        R1["subprocess<br/>pw-link / wpctl / pw-cat"]
        R2["google.genai<br/>WebSocket"]
    end
    subgraph fake["tests/conftest.py"]
        F1["FakeProcessRunner"]
        F2["FakeLinker"]
        F3["FakeVolumeControl"]
        F4["FakeSession"]
        F5["FakeClock"]
    end

    CODE1 --> ports
    ports -.->|"at runtime"| real
    ports -.->|"under test"| fake

    style ports fill:#ffd8a8
    style fake fill:#d3f9d8
```

`types.py` and `ports.py` import **stdlib only**. Third-party imports are lazy —
`google.genai` inside the functions in `live.py`, `cli.py` and `run.py`;
`webrtcvad` inside `activity.py`. That is precisely what lets the package be
imported with no credentials configured at all.

### The test files

```
test_activity   test_adapters   test_analyse_audio_probe   test_capture
test_cli        test_cost       test_doctor     test_graph    test_interpreter
test_live       test_metrics    test_playout    test_ports    test_preroll
test_probe      test_recorder   test_routing    test_run      test_smoke
test_tap        test_transcript test_tui        test_types
```

---

## What the suite structurally cannot catch

> **Every fake agrees with the code by construction.**
>
> `FakeVolumeControl` records that `set_volume(42, 0.0)` was called. It cannot
> tell you that PipeWire accepted it, that node 42 was the duck, or that
> anything got quieter.

Real calls keep producing bugs that **the suite and the experiments did not
catch between them**, and the list is the best argument for the manual
checklist:

| Date | Bug | Why the suite missed it |
|---|---|---|
| 2026-09-23 | `1007` on region subtags | the fake session accepts any language string |
| 2026-09-23 | errors never reaching the app | `asyncio.wait` returns the done task rather than raising; the fake never raised |
| 2026-09-23 | a thread leaked per failed session | the fake never parked on a blocking `queue.get` |
| 2026-09-24 | the TUI showing two words; the transcript as 611 lines of fragments | no fake emits a realistic fragment cadence |
| 2026-10-05 | 89% of the IN stream discarded by the lag cap | the fake session delivers at whatever rate the test feeds it; the real one runs 1.1x over realtime |
| 2026-10-08 | bypass queued 28 s of unmediated conversation and spoke it at the remote party on release | the fake clock made "suppressed for 80 s" a no-op |
| 2026-10-09 | a half-hour mute billed $1.12 of audio nobody heard | cost is a counter; nothing in a test waits half an hour |
| 2026-10-12 | a spending cap produced one reconnect every 0.51 s, with the reason on no screen | `sessions.open()` returning before connecting is invisible when the fake connects instantly |
| 2026-10-13 | a session delivering 0.28x of its stream, read as healthy | the fake stream is as continuous as the test makes it |
| 2026-10-15/16 | bypass's own 30 s suspend read as a fault, twice | not a bug in the code — in what the pane said |

### The pattern worth naming

```mermaid
flowchart LR
    M["A mistaken<br/>mental model"] --> C["the code"]
    M --> T["its tests"]
    C <-->|"agree ✅"| T
    C -->|"disagree ❌"| R["reality"]
    T -->|"disagree ❌"| R

    style M fill:#ffc9c9
    style R fill:#d3f9d8
```

**When one author writes both the code and its tests from the same mistaken
model, they agree with each other and both disagree with reality.** This
produced the `check_live_session` bug — the test doubles matched the wrong
implementation rather than the `Protocol` — and both double-send bugs.

The countermeasures that actually worked:

1. **A real fixture.** `tests/fixtures/pw_dump_real.json` is a real `pw-dump`,
   scrubbed. Every other graph fixture was hand-written from the same
   assumptions `graph.py` was written from, so they share those assumptions and
   cannot falsify them. That one can.
2. **Running tests as written**, rather than adjusting them until they pass.
3. **Measuring before implementing.** Five of seven experiments contradicted
   the design, the docs, or an earlier experiment — and three of those
   produced code that passed every offline test and failed only on a live
   call.
4. **Recording the probe on real calls.** `--probe-audio` costs nothing and
   holds no conversation content; every figure in experiment 6 and every
   answer since came from a probe file, not from memory of the call.

### A concrete trap

`tests/test_ports.py` once contained **two functions with the same name**. The
second rebound the first; pytest silently collected one and reported a pass.
Duplicate test names are a silent coverage hole, not a style nit.

---

## The manual checklist

[`docs/manual-smoke.md`](https://github.com/vvsosed/sidetap_live/blob/main/docs/manual-smoke.md)
— checks 0 through 14. **Run it before trusting a change to `capture`,
`routing`, `playout`, `interpreter` or the duck.**

Record what you observe, not whether it "seemed fine". Several checks have a
measured expectation to compare against, and a vague note is how a regression
survives.

```mermaid
flowchart TB
    subgraph before["Before the call"]
        C0["0 · doctor passes<br/><i>FAIL live session is the one that matters</i>"]
    end
    subgraph during["During the call — needs a second human"]
        C1["1 · virtual mic enumerated AND still selected"]
        C2["2 · ducking actually silences the original"]
        C3["3 · the duck does not flap"]
        C4["4 · the duck reopens when there is nothing to say"]
        C5["5 · a rotation is inaudible"]
        C6["6 · idle-suspend wakes fast enough"]
        C7["7 · a remote party speaking your language falls through"]
        C8["8 · dead air on OUT is noticed"]
        C9["9 · the remote party hears something intelligible"]
        C10["10 · OVERLAP ACTUALLY RISES"]
        C11["11 · latency stays flat past ten minutes:<br/>backlog, pad, dropped, rate"]
        C12["12 · a direction that cannot get a session<br/>says why, and gives up"]
    end
    subgraph after["After the call"]
        C13["13 · the transcript is readable and complete"]
        C14["14 · the graph is restored"]
    end
    before --> during --> after

    style C10 fill:#4c6ef5,color:#fff
    style C0 fill:#ffd8a8
```

### Check 10 is the experiment

> Deliberately talk over each other for a minute. Interrupt. Finish each other's
> sentences. **Do not take polite turns.**
>
> Then record `overlap`, `backlog` and `offset` in both panes — and whether the
> conversation remained followable.
>
> *This is the question the whole project exists to answer.* An interpreter that
> forbids interruption has dictated the cadence, whether or not anyone noticed.

Expectation from real calls: `backlog` **1–3 s and flat**, `dropped 0.0s/0`,
`pad` climbing steadily, `rate` at 1.00x. Experiment 4's lab figure — lag
holding at 0.24 s → 0.25 s over 96 s — measured a different quantity and is
not the one to compare against.

**If `backlog` climbs while you overlap, that is the headline finding**, and it
is not a display bug. It means the single-box approach inherits the problem
this project was built to escape.

### Checks that have never been run

The checklist ends with a list of changes no run has exercised. As of
2026-10-16: check 12 with a deliberately wrong key, the one-minute mute step
in check 11, watching `rate` by eye, and `SINK STALLED` / `DUCK FAILING` —
which ran 38 minutes on a real call without a false alarm, but have never had
a true one to catch.

---

## Known-untested

Recorded so nobody assumes otherwise:

- **Personal names.** Experiment 5 covered technical vocabulary only.
- **Your own voice on OUT.** Experiment 5 used a YouTube speaker with a
  comparable accent, not yours. A rerun with your own microphone is a
  five-minute job and the only way to settle it.
- **More than two parties**, and any call with 5.1 audio — port pairing is
  stereo/mono only.
- **A call longer than an hour.** One rotation is measured to work; six
  consecutive ones are not.
> **Corrected.** An earlier version of this page listed "a config-shape test
> driving `build_config`" as an open gap. It is not, and was not when this was
> written: `tests/test_live.py` calls `build_config` directly, including with
> `ru-RU`, and asserts the region subtag is stripped. The gap that let the
> region-subtag bug through was the *probe*, which sent one block where the
> real thing sends thousands — see [Experiments](Experiments#the-1007-post-mortem).

---

## Contributing

- **`uv` only.** Never `pip install`, never activate `.venv` by hand.
- **`uvx ruff check .` must pass.** The ruleset in `pyproject.toml` is
  deliberately narrow and documents what it leaves out and why — the watchers'
  blind excepts, the transcript's long-lived handle, hand-wrapped comments. A
  linter that flags the design is a linter that gets switched off.
- **CI runs the suite with `GEMINI_API_KEY` and `GOOGLE_APPLICATION_CREDENTIALS`
  unset.** That is the assertion behind "no credentials", not a precaution: a
  test that quietly started reaching for real ones would pass locally and fail
  nowhere until it mattered.
- **`main` is only ever updated through a pull request.** Every change — a
  one-line bug fix found mid-conversation included — goes on its own branch.
- **Read [Invariants](Invariants) first** if you are touching the audio path.
- **Nothing here writes to `sidetap`.**
- `transcripts/` is gitignored and holds real conversation content. Do not
  commit it, and check `git add -A` did not sweep it in.
