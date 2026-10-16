# Architecture

Both directions are the same class, `DirectionInterpreter`, instantiated twice.
Everything below is that one class seen from two sides.

## Signal flow

```mermaid
flowchart TB
    subgraph IN["Direction IN — them → you"]
        direction LR
        M["Messenger<br/>Stream/Output"] -->|"additive pw-link<br/>(tap.py)"| R1["recorder<br/>16k s16 100ms"]
        R1 --> D1["DirectionInterpreter<br/>target = --my-lang<br/>echo = false"]
        D1 -->|"24k s16 chunks"| P1["playout"]
        P1 --> HP["Your headphones"]
        M -.->|"raw original"| DUCK["sidetap_live_duck"]
        DUCK --> HP
        P1 -.->|"closed while SPEECH flows"| DUCK
    end

    subgraph OUT["Direction OUT — you → them"]
        direction LR
        MIC["USB mic"] --> R2["recorder"]
        R2 --> D2["DirectionInterpreter<br/>target = --their-lang<br/>echo = true"]
        D2 --> P2["playout"]
        P2 --> SINK["sidetap_tts_sink"]
        SINK --> LOOP["loopback"]
        LOOP --> VM["sidetap_virtmic"]
        VM --> MSG["Messenger input"]
    end

    %% Dagre gives two subgraphs with no edge between them no rank order, so
    %% they land side by side. This invisible link forces IN above OUT.
    IN ~~~ OUT

    style D1 fill:#4c6ef5,color:#fff
    style D2 fill:#4c6ef5,color:#fff
    style DUCK fill:#f59f00,color:#000
```

Your real microphone is **never linked** to the messenger, except while bypassed.

### The echo asymmetry is a consequence, not a preference

`echo_target_language` differs between the two directions, and it is worth
understanding why before changing it:

| | IN (them → you) | OUT (you → them) |
|---|---|---|
| `echo` | `False` | `True` |
| If the speaker is already speaking the target language | Model stays silent | Model still synthesises |
| What the listener hears then | **The raw original**, because the duck opens | Nothing else exists to hear |

On IN, a remote party already speaking your language produces no output, the
duck opens, and you hear them raw — the degenerate case handles itself.

OUT has **no raw path to fall through to**. Your real microphone is never linked
to the messenger, so silence there means the remote party hears *nothing at
all*. Hence `--echo-out` defaults on.

---

## Concurrency: threads, with one asyncio island per session

`google-genai`'s Live API is asyncio-native; the ported capture and playout code
is subprocess-and-thread shaped. Rather than convert the tested foundation, the
asyncio island is **confined inside `live.py`**: each `GeminiLiveSession` owns
one thread running one event loop, and presents the *synchronous*
`InterpreterSession` Protocol outward.

```mermaid
flowchart TB
    subgraph main["Main thread"]
        TUI["tui.py — Textual<br/>polls at 10 Hz"]
    end

    subgraph shared["Shared state"]
        MET["Metrics<br/><i>lock-guarded snapshot</i>"]
    end

    subgraph perdir["Per direction × 2"]
        CAP["capture thread<br/>capture.py"]
        PUMP["interpreter pump thread<br/>interpreter.py"]
        PLAY["playout thread<br/>playout.py"]
    end

    subgraph island["live.py — asyncio island, per session"]
        LOOP["event loop thread"]
        SEND["_send_loop"]
        RECV["_recv_loop"]
        LOOP --- SEND
        LOOP --- RECV
    end

    subgraph sess["Session-wide"]
        WATCH["routing watcher"]
        HEALTH["capture health poller<br/><i>also samples overlap_pct</i>"]
    end

    CAP -->|"blocks"| PUMP
    PUMP -->|"send"| SEND
    RECV -->|"events"| PUMP
    PUMP -->|"chunks"| PLAY
    CAP --> MET
    PUMP --> MET
    PLAY --> MET
    HEALTH --> MET
    MET -.->|"read only"| TUI

    style island fill:#e7f5ff
    style TUI fill:#d3f9d8
```

Three rules hold this together:

1. **The pipeline never calls into Textual.** Workers write to a lock-guarded
   `Metrics` snapshot; `tui.py` polls it. That one-way dependency is what makes
   `--no-tui` and the headless test suite *the same code path*.
2. **Every state transition happens on the pump thread; the receive thread only
   records.** `GoAway` opens a replacement, `Closed` sets a flag, a handle is
   stored — and the pump acts on them when the next block arrives.
   ([why](Invariants#every-state-transition-happens-on-the-pump-thread-the-receive-thread-only-records))
3. **The pump judges health, every block, suspended included.** Dead air, the
   output delivery rate and the playout sink's write are all checked from the
   pump rather than from the thread that would notice, because a stream that
   stops dead delivers no event to judge, and a thread stuck in a write cannot
   report itself. Each check **only reports** — to the pane, and to the log
   under `--no-tui`.

The capture health poller samples `overlap_pct` because overlap is a property of
the **two tracks together**, and neither pump can see the other.

---

## Modules

| Module | Role | Origin |
|---|---|---|
| `types.py` | value types, constants, the session event alphabet; stdlib only | ported, trimmed |
| `ports.py` | every `Protocol` — one real impl, one fake each | ported + `InterpreterSession` |
| `graph.py` | parses `pw-dump` into a `PwGraph`; pure, never spawns | ported |
| `recorder.py` | builds `pw-record` argv, frames stdout into blocks | ported |
| `tap.py` | `AppTap` — links a matching application's ports | ported |
| `capture.py` | owns recorders, queues and capture threads | ported |
| `routing.py` | duck loopback lifecycle, re-route, journal, restore | ported |
| `adapters.py` | the real ports — every subprocess on the audio path | ported |
| `activity.py` | `SpeechActivity` observes speech; `OverlapWatch` | **new** |
| `live.py` | `GeminiLiveSession` — the only module that talks to Gemini | **new** |
| `interpreter.py` | `DirectionInterpreter` — lifecycle, rotation, send/receive | **new** |
| `preroll.py` | `PreRoll` — bounded ring of recent capture | **new** |
| `cost.py` | audio-token rates as configuration | **new** |
| `probe.py` | `AudioProbe` — per-frame output energy and playout-side records to `.audio-probe.jsonl`, behind `--probe-audio`; diagnostic only | **new** |
| `playout.py` | chunk queue, `DuckControl`, `has_speech` | rewritten |
| `metrics.py` | backlog, offset, overlap, rotations, cost | ported, reshaped |
| `transcript.py` | event-stream `.jsonl` + three `.md` renderings (interleaved, original, translated) | rewritten |
| `tui.py` | Textual dashboard, hotkeys | ported, reshaped |
| `doctor.py` | environment checks, virtual-mic config | ported, API checks replaced |
| `run.py` | `Session` — builds every stage, startup/shutdown | ported, rewired |
| `cli.py` / `__main__.py` | argparse, `doctor` / `devices` / `run` | ported, flags changed |

### Dependency direction

```mermaid
flowchart TB
    CLI["cli.py"] --> RUN["run.py"]
    RUN --> CAP["capture.py"]
    RUN --> INT["interpreter.py"]
    RUN --> PLAY["playout.py"]
    RUN --> ROUTE["routing.py"]
    RUN --> TUI["tui.py"]
    RUN --> TR["transcript.py"]
    INT --> LIVE["live.py"]
    INT --> PRE["preroll.py"]
    INT --> ACT["activity.py"]
    INT --> PROBE["probe.py"]
    CAP --> REC["recorder.py"]
    CAP --> TAP["tap.py"]
    TAP --> GRAPH["graph.py"]
    ROUTE --> GRAPH
    LIVE --> PORTS["ports.py"]
    PLAY --> PORTS
    CAP --> PORTS
    ROUTE --> PORTS
    PORTS --> TYPES["types.py"]
    ADAPT["adapters.py"] -.implements.-> PORTS
    TUI -.reads.-> MET["metrics.py"]

    style PORTS fill:#ffd8a8
    style TYPES fill:#ffd8a8
    style LIVE fill:#4c6ef5,color:#fff
```

`types.py` and `ports.py` are the floor: stdlib only, no third-party imports, no
I/O. Everything above them can be faked at that boundary, which is how
[457 tests run with no hardware](Testing).

---

## The transcript is an event stream, not a pairing

The model emits **no turn boundary**. Source and target transcriptions arrive as
two independent streams of a few words each, drifting relative to one another.

```mermaid
sequenceDiagram
    participant M as Model
    participant T as transcript.py
    M->>T: SourceText "sounds that humans"
    M->>T: TargetText "звуки, которые"
    M->>T: SourceText "could make. And"
    M->>T: TargetText "могли бы издавать люди."
    Note over T: appended as timestamped<br/>events, never paired
    Note over T: rendered into paragraphs<br/>cut at sentence ends
```

So `transcript.py` writes **timestamped events** to `.jsonl` and only groups them
into readable paragraphs when rendering `.md`. It cuts the *source* at its
sentence ends, and the *target* at its first sentence end at or after that time,
bounded by `TARGET_SENTENCE_TOLERANCE_S = 3.0`.

The same grouping feeds all three renderings, and `.original.md` /
`.translated.md` are that one grouping **filtered afterwards**. Filtering the
events first would hand `_paragraphs` a target-only list, which makes the
boundary the last fragment of the call and renders an entire hour as a single
paragraph — `test_the_split_files_share_the_interleaved_file_s_block_boundaries`
guards it.

Writing the naive thing — one transcript line per event — produced a 611-line
file of two-word fragments on a real call. See
[Design Decisions](Design-Decisions#transcript-rendering).
