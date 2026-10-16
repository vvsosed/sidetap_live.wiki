# Troubleshooting

**Verify the PipeWire toolchain before debugging anything in Python.**

```bash
pw-cli --version     # needs >= 0.3.60
pw-dump | head       # the graph, as JSON
wpctl status         # sinks/sources, including this program's nodes
pw-link -l           # every link
```

---

## Start here

```mermaid
flowchart TB
    S{"What is wrong?"}
    S --> A["I hear nothing"]
    S --> B["I hear the original<br/>UNDER the translation"]
    S --> C["The remote party<br/>hears nothing"]
    S --> D["It dies a second<br/>after connecting"]
    S --> E["The text looks<br/>like fragments"]
    S --> F["It falls further<br/>and further behind"]
    S --> G["The pane says<br/>suspended (bypass)"]
    S --> H["OUTPUT STALLING<br/>or DEAD AIR with<br/>a red line"]

    A --> A1["→ Nothing comes out"]
    B --> B1["→ The duck never closes"]
    C --> C1["→ The virtual mic"]
    D --> D1["→ 1007"]
    E --> E1["→ Expected. Not a bug."]
    F --> F1["→ Backlog climbing"]
    G --> G1["→ Expected. The billing guard."]
    H --> H1["→ The link, or the server's<br/>own reason"]

    style D1 fill:#ffe3e3
    style F1 fill:#ffd8a8
    style E1 fill:#d3f9d8
    style G1 fill:#d3f9d8
```

---

## `1007 Request contains an invalid argument`, a second into the call

**Cause, almost always: a region subtag in a language code.**

`target_language_code` rejects `ru-RU` / `en-US` — but **late**, after one or two
blocks. The connection opens fine, the first block goes through, then the socket
closes.

```
ru      20 blocks  OK        ru-RU   20 blocks  FAIL
en      20 blocks  OK        en-US   20 blocks  FAIL
ru-RU    1 block   OK        en-US    1 block   OK
```

`normalise_language()` in `live.py` handles this for the CLI path. If you are
calling `build_config` yourself, you must strip it. Keep a **script** subtag —
`zh-Hans` stays `zh-Hans`.

> This was misdiagnosed as transient roughly twenty times, because every probe
> sent a single block and every single block passes. **A health check that does
> less than the real thing does not check the real thing.**

---

## `1008 ... failed to close after receiving a GoAway signal`

The client overran the 50-second `GoAway` window. This is a client bug, not a
network event — the server honours the window to the second.

Check that `seconds_of()` is coercing the **string** `'50s'`, and that the
rotation actually closes the outgoing session rather than only opening the
replacement. See [Session Lifecycle](Session-Lifecycle#rotation-make-before-break).

---

## The pane says `suspended (bypass)` or `suspended (mute)` while people are talking

**Expected.** Bypass suppresses both directions' playout and mute suppresses
OUT's; 30 s later (`SUPPRESSED_SUSPEND_S`) the suppressed session is closed,
because holding it open costs about $2.21 an hour for audio nobody hears. The
voice you still hear under bypass is the remote party's own, through the
opened duck. Incoming speech cannot wake a suppressed direction; releasing the
key does, at once.

The 2026-10-16 call showed the cycle twelve times: every `bypass engaged` was
followed 30.0 s later by `in session closed (output suppressed)`, and every
release by a fresh session within 2–4 s. If you want the session held open
through a bypass — the transcript text keeps streaming, the audio is still
discarded — run with `--no-idle-suspend` and accept the bill.

There is no mode that sends your raw voice while still translating theirs.
`m` is the mirror image: OUT off, IN on.

---

## `OUTPUT STALLING`, then `DEAD AIR`, then it recovers on its own

`rate` fell under 0.5x: the session is up and delivering a fraction of a
stream that is meant to be continuous. Two causes have been seen, and the log
tells them apart.

**The link.** On 2026-10-16 both directions fell together three times, and
each episode ended with one of:

```
sent 1011 (internal error) keepalive ping timeout; no close frame received
timed out during opening handshake
live outbound queue full; dropped a block
```

The first is `websockets`' own doing — its ping got no pong — and is the only
automatic detection of a dead socket, arriving up to 40 s after the stream
stops. The second and third mean the socket is not accepting data at all. The
direction reconnects on its own once the link is back; nothing to do but wait,
and press `f` afterwards if the catch-up burst left a backlog (11 s on that
call).

**A half-dead session.** On 2026-10-13 the keep-alive stream stopped while
transcription text kept arriving, so the socket looked alive and only speech
came through, in bursts with holes between them. Nothing reconnects from that
on its own; quit and start again. Why the stream stalls is not answerable from
this side — see [experiment 6](Experiments#experiment-6--can-padding-be-told-from-speech).

In both cases `DEAD AIR` is the consequence, not a second fault.

---

## `DEAD AIR` on every session, with a red line under it

Read the red line. It is the server's own close reason, and under the TUI it
is the only place you will see it. The one seen so far:

```
1011 ... Your project has exceeded its monthly spending cap
```

Only the account holder can clear that, at the URL in the message; nothing in
this program can. Before this was wired the screen said `DEAD AIR`, the log
said `session closed (died)`, and the direction reconnected once every 0.51 s
for minutes. Now a death inside `SESSION_PROBATION_S = 10` of opening is paced
like a failed open, and after `FATAL_OPEN_FAILURES = 5` the direction reports
itself dead and its pump stops.

**`doctor` said `OK` and the call still died at once.** Its `live session`
check opens and closes a session without reading events, and a server-side
refusal arrives as an event. `OK` there proves the SDK constructs a client; it
does not prove the key works. Check 12 of `docs/manual-smoke.md` stages this
deliberately with a wrong key.

---

## I hear the original underneath every translation

The duck never closed. Three candidates, in order of likelihood:

### 1. `object.serial` used where `object.id` was needed

`wpctl` — and **only** `wpctl` — resolves against `object.id`. Everything else
uses `object.serial`. `Router` carries both as separate fields for this reason.
Conflating them produces exactly this symptom, with nothing in the logs.

```bash
wpctl status                      # find the duck's id
pw-dump | grep -A5 sidetap_live_duck   # compare against its serial
```

### 2. The duck is keyed on bytes instead of energy

If the duck closed once and never reopened, you would hear the *opposite*
symptom. If it never closes at all, check that `SPEECH_PEAK = 2000` is actually
being compared against chunk peaks and that `has_speech()` is what is being
called.

### 3. `--duck-level` is not 0.0

`--duck-level 0.2` holds the original under deliberately. That is the flag doing
its job.

---

## The remote party is muted for the entire call

The duck closed and never reopened — the mirror image of the above. The classic
cause is **triggering on byte presence rather than energy**: the model emits a
continuous 24 kHz stream whether or not it is translating, so the first chunk
closes the duck forever.

→ [Invariant](Invariants#the-duck-triggers-on-audio-energy-not-byte-presence)

**Immediate escape hatch: press `b` for bypass.** It restores the original
routing and links your real microphone.

---

## The remote party hears nothing

```mermaid
flowchart TB
    A{"Does the messenger list<br/>'sidetap Virtual Mic'?"}
    A -->|no| A1["doctor --install,<br/>then restart PipeWire"]
    A -->|yes| B{"Is it SELECTED<br/>as the input device?"}
    B -->|no| B1["Select it. Messengers<br/>silently revert on update."]
    B -->|yes| C{"Is OUT muted?<br/>(m in the TUI)"}
    C -->|yes| C1["Press m"]
    C -->|no| D{"Is --echo-out off?"}
    D -->|yes| D1["Your real mic is NEVER<br/>linked to the messenger.<br/>Silence means silence."]
    D -->|no| E["Check the OUT pane:<br/>dead air? no audio?<br/>session state?"]

    style D1 fill:#ffc9c9
```

**`--no-echo-out` is the sharp edge.** On IN, a remote party speaking your
language produces no output and the duck opens so you hear them raw. OUT has
**no raw path to fall through to** — your real microphone is never linked to the
messenger. Silence on OUT means they hear *nothing at all*.

Under `--no-tui` this is no longer silent in the log either: both `DEAD AIR`
and `NO AUDIO` are reported per direction. A deaf capture node delivers zero
bytes rather than silence, which looks healthy at every stage downstream, so
`NO AUDIO` is the only thing that sees it.

---

## A direction goes quiet and never comes back

Check its `session_state` in the TUI.

| State shown | Meaning |
|---|---|
| `suspended` | normal if idle — it wakes on speech |
| `suspended (bypass)` / `suspended (mute)` | held there by the hotkey; it wakes when you release it |
| `opening`, and stuck | **a bug.** Nothing re-wakes an `OPENING` direction and nothing sends from one. A failed open must fall back to `SUSPENDED`. |
| `overlapping`, and stuck | the replacement never went warm, or the outgoing output never read as silent |
| `running` with `rate` under 0.5x | the stream is half-dead — see `OUTPUT STALLING` above |

A stuck `OVERLAPPING` past `OVERLAP_MAX_S = 15` s is usually the
`find_silence_boundary(...) is None` mistake — it makes continuous speech read
as never-silent, so the switch condition never fires.
→ [Invariant](Invariants#use-has_speech-never-find_silence_boundary-is-none)

**`RUNNING`, and stuck, is the newer shape.** Three ways a direction used to
end up on air and mute, all found by a code review and all now handled — if you
see one of these again, the handling has regressed:

| Log line to look for | What had happened |
|---|---|
| nothing at all | the replacement was force-promoted after `OVERLAP_MAX_S` onto a session that had already died, so the direction accepted audio and produced silence with nothing left to report it |
| `could not open a replacement session` | the replacement never opened, the rotation was never retried, and the server ended the session with 1008 at `time_left` |
| `replacement session died before taking over` | expected, and healthy — it stays on the outgoing session and retries |

If a direction is `running`, its `backlog` is flat at zero and no audio is
playing, look at `rate`: a dead stream reads `—` or a fraction, and a mid-call
death now reconnects at once on its own. If `rate` reads `1.00x` and you still
hear nothing, that is the case `SINK STALLED` was built for and has never
caught; note what the pane says and what you hear before toggling anything.
There is no hotkey that reopens a session; quit and start again.

---

## `backlog` climbs and keeps climbing

`backlog` is the delay you hear. The model holds its audio channel open
continuously and delivers at 1.089x realtime on IN and 1.123x on OUT, so
without the drain the queue grows until `--lag-cap` starts cutting speech.
The drain removes exact silence above `--target-latency` (default 1 s) and
reports it as `pad`, which runs to hundreds of seconds in a long call and is
not a fault.

Expectation on a real call: `backlog` **1–3 s and flat**, `dropped 0.0s/0` for
the whole call. Then rule out the mundane:

- **A network stall just ended.** The server's buffered output arrives in a
  burst at 2–3x and the drain sheds only silence, so speech stays queued —
  11 s on 2026-10-16. Press `f`.
- **`pad` is not moving** while `backlog` climbs: the drain is not running.
  `--target-latency` above `--lag-cap`? `-v` logs every drain.
- **`dropped` is rising** at the same time: the cap *is* working, and
  sentences are being lost. That used to be the suppression bug — 325 drops
  on 2026-10-08, all inside two bypass windows — which is fixed; a recurrence
  after a bypass is a regression.
- **It climbs through one long uninterrupted stretch** and falls at the next
  pause: that is the model running ahead, the queue holding real speech, and
  the delay tracking that lead. The drain bounds the padding only.

If none of those, **this is the headline finding, not a display bug**: the
single-box approach inherits the problem this project was built to escape.
Experiment 4's "lag is flat, 0.894x" was measured over 96 s of a fed clip and
describes a different quantity; see
[experiment 6](Experiments#experiment-6--can-padding-be-told-from-speech).

---

## The text in the TUI is two words at a time

**Expected.** The model sends no turn boundary; each transcription event is a few
words. The panes append with a rolling 240-character tail rather than replacing,
so you see a running line rather than a flickering pair of words.

The **transcript** groups these into paragraphs. If your `.md` is hundreds of
lines of two-word fragments, you are on a build from before that fix.

---

## Source and target blocks in the transcript do not line up

They are two independent streams that drift relative to each other **by design**.
The renderer cuts the source at its sentence ends and the target at its first
sentence end at or after that time, within `TARGET_SENTENCE_TOLERANCE_S = 3.0` s.
Outside that tolerance it does not force an alignment that the sentence
structure does not support.

---

## After a crash

```bash
uv run sidetap-live doctor --repair
```

Replays `~/.local/state/sidetap_live/routing-journal.json`.

If a `kill -9` landed between journalling and linking, the journal is *ahead* of
the graph and repair is a no-op — which is the safe direction. The journal is
always written first, atomically, precisely so that this is true.

**An orphaned duck** with a call routed through it at volume zero is the reason
`sidetap_live_duck` is *not* a shared name: a shared name would let either
program's `--repair` tear down the other's live duck.

---

## `rot N (N forced)`, and idle-suspend never fires

`webrtcvad` is not importable. `uv sync` installs `webrtcvad-wheels`.
`doctor` reports this as a warning rather than a failure — the program still
works, it just costs more and rotates worse: rotation can no longer wait for
a gap in the output, and the idle timer has no speech signal to key on.

---

## After I released bypass, the other party heard what I said while muted

That must not happen, and if it does it is a serious bug, not a tuning
problem. Release clears the pre-roll precisely so that `_open(replay=True)`
cannot send the model the last `PREROLL_S = 3` s of what was said while
suppressed. Likewise ~28 s of stale translation playing *at* the remote party
after a bypass was the 2026-10-08 suppression bug: playout queued while
suppressed and handed it all back on release. Both are covered by
[the invariant](Invariants#suppression-must-discard-not-queue); a recurrence
is a regression.

---

## The call went silent the moment the program started

The duck sits between your messenger and your speakers, so a half-built route
takes the audio with it. `_route_locked` decides the unlink from the speakers
and the link into the duck separately, and PipeWire announces a node before its
ports finish registering — so a poll landing in that window used to cut the
call loose and join it to nothing, mark the stream routed, and never retry.

Fixed by deferring the whole poll until the duck has input ports. If it recurs:

```bash
pw-link -l | grep -i zoom        # is the stream linked to anything at all?
wpctl status | grep sidetap      # did sidetap_live_duck register ports?
```

Quitting restores the speaker links from the journal, so a clean exit gets your
audio back even when this happens.
→ [Invariant](Invariants#routing-defers-until-the-duck-has-ports-not-merely-a-node)

---

## Ctrl-C does nothing, or the graph is still rewired after exit

Textual clears the terminal's `ISIG` flag while it owns the screen, so **Ctrl-C
is not delivered as a signal at all** during a call. Use **`q`**.

`SIGTERM` (`kill <pid>`, `systemctl stop`) does work: the TUI polls
`session.stop` at 10 Hz and exits, which is what lets `shutdown()` and
`router.restore()` run. If a process was killed with `SIGKILL`, or died before
restore finished:

```bash
uv run sidetap-live doctor --repair
```

---

## Nothing at all happens, no nodes appear

Run `devices` **during** a call:

```bash
uv run sidetap-live devices
```

An application's `Stream/Output` node does not exist until it is actually
playing audio. A pre-call listing shows nothing useful, and `--app` matching
against a node that does not exist yet finds nothing.

---

## What to grep for

The log is small on a healthy call, so anything in it is worth reading.

| Line | Means |
|---|---|
| `bypass engaged` / `bypass released`, `mute out engaged` | when you pressed them — the reference for everything below |
| `<dir> session closed (idle)` | 45 s of input silence; wakes on speech |
| `<dir> session closed (output suppressed)` | 30 s of bypass or mute; wakes on release |
| `<dir> session closed (died: ...)` | the server's or the socket's reason, verbatim |
| `<dir> output arriving at 0.22x realtime; ... half-dead` | `OUTPUT STALLING` |
| `live outbound queue full; dropped a block` | the socket is not accepting data |
| `sent 1011 (internal error) keepalive ping timeout` | `websockets` closed a dead socket — ours, not the server's |
| `<dir> could not open a session` | a *local* error; a server refusal arrives as `died:` instead |
| `<dir> replacement session died before taking over` | healthy — the outgoing session stays on air and retries |
| `<dir> playout 12.3s behind; dropped 4.0s at a pause` | the lag cap cut translated speech |
| `drained` (at `-v`) | the padding drain working |
| `SINK STALLED`, `DUCK FAILING`, `DEAD AIR`, `NO AUDIO` | under `--no-tui`, the pane alarms as log errors |
