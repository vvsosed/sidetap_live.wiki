# Audio Graph

Everything here happens in **PipeWire**, with no messenger integration of any
kind. The program links ports; the messenger never knows.

## The three things this program builds

```mermaid
flowchart LR
    subgraph perm["Permanent — installed once by doctor --install"]
        VMS["sidetap_tts_sink<br/><i>a sink you write to</i>"]
        VMSRC["sidetap_virtmic<br/><i>a source apps can select</i>"]
        VMS ---|"module-loopback"| VMSRC
    end

    subgraph percall["Per call — created at startup, torn down at exit"]
        DUCK["sidetap_live_duck<br/><i>pw-loopback, volume-controlled</i>"]
        CAPN["sidetap_live.&lt;track&gt;.&lt;uuid&gt;<br/><i>capture nodes</i>"]
    end

    subgraph ondisk["On disk"]
        CONF["~/.config/pipewire/pipewire.conf.d/<br/>90-sidetap-mic.conf"]
        JRN["~/.local/state/sidetap_live/<br/>routing-journal.json"]
    end

    CONF -.defines.-> perm
    JRN -.records.-> percall

    style perm fill:#d3f9d8
    style percall fill:#ffe3e3
```

---

## The tap is additive

`tap.py` does not steal the messenger's audio. It **adds** a link from the
messenger's `Stream/Output` ports to this program's capture node, alongside the
link that already carries it to your speakers.

```mermaid
flowchart LR
    APP["Zoom<br/>Stream/Output"]
    SPK["Your output device"]
    CAPTURE["sidetap_live.remote.&lt;uuid&gt;"]

    APP -->|"pre-existing link<br/>untouched"| SPK
    APP -->|"link we add"| CAPTURE

    style CAPTURE fill:#4c6ef5,color:#fff
```

If the program dies without cleaning up, the worst case is an extra link to a
node that no longer exists — not a messenger with no audio path.

---

## Routing: what actually gets rewired

Full replacement means the remote party's **original** must be silenceable. That
is what the duck is for, and it requires the messenger's output to be re-routed
*through* a loopback whose volume this program owns.

```mermaid
sequenceDiagram
    autonumber
    participant R as Router
    participant J as Journal on disk
    participant PW as PipeWire

    Note over R: engage()
    R->>PW: snapshot pw-dump (BEFORE the loopback exists)
    R->>PW: spawn pw-loopback → sidetap_live_duck
    R->>J: write every planned link/unlink, atomically
    J-->>R: fsynced
    R->>PW: unlink app → speakers
    R->>PW: link app → sidetap_live_duck
    R->>PW: link sidetap_live_duck_out → speakers
    Note over R,PW: duck now sits in the path,<br/>volume under our control

    Note over R: poll_once(), every few seconds
    R->>PW: new app streams appeared? route them too
```

**The snapshot is taken before the loopback is created**, deliberately: a
snapshot taken afterwards can race the loopback's node registration and every
`node_by_name("sidetap_live_duck")` lookup from it comes back empty.

### Journal before you touch the graph

Every planned change is written to
`~/.local/state/sidetap_live/routing-journal.json` **atomically, before** calling
the linker. A `kill -9` in that window is recoverable:

```bash
uv run sidetap-live doctor --repair
```

The other order — rewire first, record after — leaves the graph rewired with
nothing on disk to repair from, and your messenger's audio going nowhere.

---

## The duck

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Closed: has_speech(chunk)<br/>energy above SPEECH_PEAK
    Closed --> Closed: more speech<br/>hold timer resets
    Closed --> Open: DUCK_HOLD_S = 0.4s<br/>with no speech
    Closed --> Open: Playout.run finally<br/>ANY exit path
    Closed --> Open: bypass engaged<br/>stays open until released

    note right of Open
        Original audible.
        This is the safe state.
    end note
    note right of Closed
        wpctl set-volume on the duck node
        --duck-level, default 0.0
    end note
```

Three details that are each a bug if you get them wrong:

**1. It triggers on energy, not on bytes arriving.** The model emits a continuous
24 kHz stream whether or not it is translating — measured at ~587 s of audio
returned for 591 s of pure digital silence in, 99.36% of the connection's
lifetime ([experiment 3](Experiments#experiment-3--session-limits)). Keyed on
byte presence, the duck closes on the first chunk and **never reopens**, muting
the remote party for the entire call.

| Condition | 20 ms frames above a peak of 1000 |
|---|---|
| Session open, nothing to translate | **0.04%** |
| Actively translating | **75.5%** |

Hence `SPEECH_PEAK = 2000`, above the worst idle peak the lab ever saw (1078).
On a real call what the model emits between utterances is **exact digital
silence**, not a hiss — 21.2% of the IN stream and 48.0% of OUT
([experiment 6](Experiments#experiment-6--can-padding-be-told-from-speech)) —
so the threshold has more margin than it was designed with. The one watch
item is OUT's speech level, measured at a median peak of 591 on one call and
3475 on the next; the first was a labelling artefact, and whether the level is
*stable* across calls is still open.

**`DRAIN_PEAK = 64` is deliberately a different number.** The duck asks "is
the model translating"; the playout drain asks "is this frame silence", and
it removes the model's padding so that queue depth does not become delay. A
drain keyed on 2000 cut most genuine OUT speech on the quieter call, and OUT
has no raw path to fall back to. 64 is an order of magnitude below either
measured level.

**If `wpctl` fails, the pane says so.** A failed volume call used to return
`False` in silence and be retried every 20 ms. The duck now counts its
transitions and failures, and `DUCK FAILING` on the pane means the original is
playing at full volume under the translation. Never seen on a real call: 879
transitions and 0 failures on 2026-10-16.

**2. It defaults open and fails open.** `DuckControl.close()` flips its flag only
on a *successful* `wpctl` call, and `Playout.run()`'s `finally` opens it
unconditionally. A duck stuck **closed** silences the person you are talking to
and leaves them speaking to nobody — worse than this program not working at all.

**3. `object.serial` vs `object.id`.** `Router` carries `duck_id` **and**
`duck_serial` as two separate fields:

| Used by | Resolves against |
|---|---|
| `pw-link`, graph parsing, the journal | `object.serial` |
| **`wpctl`** — and only `wpctl` | `object.id` |

Conflate them and the duck silently never closes: the original plays under every
translation for the whole call, with nothing on screen explaining why.

---

## Playout: pw-cat sets the pace

The playout thread hands `pw-cat` one 20 ms chunk at a time. Once `pw-cat`'s
16 KiB pipe is full, each `write()` blocks for about one chunk, so the thread
runs at exactly realtime and the queue in front of it is the delay you hear.

```mermaid
flowchart LR
    M["model<br/>250 ms chunks<br/>~1.09–1.12x realtime"] --> Q["queue<br/><i>depth = delay</i>"]
    Q -->|"drain exact silence<br/>above --target-latency"| Q
    Q -->|"20 ms chunks<br/>paced by the pipe"| PW["pw-cat"]
    PW --> DEV["headphones or<br/>sidetap_tts_sink"]

    style Q fill:#ffd8a8
```

Three consequences, each measured on a real call:

- **Inflow runs over realtime** — 1.089x on IN and 1.123x on OUT, with bursts
  at 2x — so without a drain the queue grows until the lag cap starts cutting
  speech. The drain discards runs of exact silence of at least
  `MIN_DRAIN_RUN_MS = 200` once the queue is deeper than `--target-latency`
  (default 1 s), keeps `KEEP_PAUSE_MS = 100` of each pause, and reports what
  it removed as `pad`, never `dropped`.
- **Suppression must discard, not queue.** While bypassed or muted the thread
  consumes nothing, so queueing filled the buffer to the cap and handed ~28 s
  of unmediated conversation back on release. `submit()` discards while
  suppressed and `set_suppressed` flushes on both edges.
- **A sink that stopped draining would be invisible for 30 s**, because the
  blocked thread cannot report itself and the first sign would be the lag cap
  — or nothing, if bypass flushed the queue first. So the pump reads how long
  the thread has been inside its current write and reports past
  `SINK_STALL_S = 1 s` as `SINK STALLED`. Never fired on a real call; the
  longest write seen is 0.14 s.

---

## Graph identity: shared with sidetap, or not

**Anything this process creates gets this program's name. The one permanent
shared device keeps sidetap's.**

| Node / file | Owner |
|---|---|
| `sidetap_virtmic`, `sidetap_tts_sink`, `90-sidetap-mic.conf` | **shared, byte-identical** |
| `sidetap_live_duck` | ours |
| `sidetap_live.<track>.<uuid>` capture nodes | ours |
| `~/.local/state/sidetap_live/routing-journal.json` | ours |

The virtual mic is shared **deliberately**: a messenger's saved input-device
selection is tied to the node name, so two names would mean re-selecting your
microphone in Zoom every time you switched programs. `doctor --install` never
overwrites an existing config, so the two installers are compatible.

The duck is *not* shared for the opposite reason. After a crash left an orphaned
duck with a call routed through it at volume zero, a shared name would let
either program's `doctor --repair` tear down the other's **live** duck.

---

## Inspecting the graph by hand

Verify the PipeWire toolchain **before** debugging anything in Python:

```bash
pw-cli --version            # needs >= 0.3.60
pw-dump | head              # the graph, as JSON
wpctl status                # sinks/sources, including this program's nodes
pw-link -l                  # every link, both directions
```

`tests/fixtures/pw_dump_real.json` is a **real `pw-dump`, scrubbed**. Every other
graph fixture was hand-written from the same assumptions `graph.py` was written
from, so they cannot catch a wrong assumption — they share it. That one can.
