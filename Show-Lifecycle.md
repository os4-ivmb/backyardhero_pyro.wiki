# Show lifecycle

A walk through everything between picking a show and the last cue going off. If any term is unclear, see [Glossary and terms](Glossary-and-Terms) first.

This page covers **timeline shows**. Manual-sequence shows skip load and countdown entirely and fire step by step. See [Sequence shows](#sequence-shows) at the end.

## The phases

```
 ┌────────┐  ┌───────┐  ┌───────────┐  ┌────────┐  ┌──────────────┐  ┌────────────────────┐  ┌─────┐
 │ Design │→ │ Stage │→ │ Arm (key) │→ │  Load  │→ │ Start switch │→ │ Launch → precheck  │→ │ Run │
 └────────┘  └───────┘  └───────────┘  └────────┘  │  (delegate)  │  │ → T-25 countdown   │  └──┬──┘
                                                   └──────────────┘  └────────────────────┘     │
                                                                  Pause / Stop / Abort  ◄────────┘
```

The Console's main button always shows the **one** next action, worked out from the staged show and the daemon state (`ShowControl.jsx`). The top-bar mode badge (`useAppMode`) is driven only by daemon state.

---

## Phase 1: Design

You build the show in the **Editor**. You place inventory on a timeline (optionally synced to audio tracks), give each cue a `zone:target` (a receiver and a cue number), and set the show's name, authorization code, receiver list, and optional rack and spatial layout.

**Save show** creates the `Show` row and stages it. Later changes can also exist in a browser draft. Wait for **Saved** before checking from another browser. Saving does not preload equipment.

**Mode badge:** `Design`.

---

## Phase 2: Stage

On the **Console**, pick the show and click **Stage**. The browser saves `stagedShowId` in localStorage and the Console switches to the show's timeline (read-only), receiver health, and the load workflow. You can **Preview** the timeline and its audio here, scrubbing the cursor. A [sync test](UI-Console-Page#sync-test) sets the audio offset against the receivers before the load.

You can stage with no dongle connected. On a local host, `useReceiverScopeSync` sends `set_receiver_scope` with unique native receiver IDs, falling back to item zones for older shows. Unstaging or selecting a show with no qualifying IDs clears scope with `null`. Opening a browser with no selection sends nothing initially. A host can retain scope across restarts. See [Host preferences](Subsystem-PC-Daemon#host-preferences).

---

## Phase 3: Arm the box

Before loading, the box must be in this state:

| Switch | Required |
|--------|----------|
| **ARM key** | ON |
| **Start switch** | OFF |

The Console holds the load button until both are true. It shows **Awaiting ARM** or **Start switch is ON**. The daemon refuses a load with the start switch on (`Cannot load a show when the START button is active`). Loading while disarmed would fail precheck straight away. The daemon gets the switch states from the dongle's `gpio_status` (`monitor_switch`, 10 Hz).

A receiver problem also blocks loading: a missing or disabled receiver, or too few cues. The button shows **Resolve receivers**, based on `useShowReceiverVerification`.

Before loading, the mode badge reads `Design` or `Manual Fire`. The manual-fire key can stay in either position for load and launch.

---

## Phase 4: Load

Click **Load show** and enter the show's **auth code**. The browser checks the code against the staged show, then POSTs `{ "type": "load_show", "id": <showId> }`. The daemon runs it on its slow lane.

What happens on the daemon:

1. Read the `Show` row and turn `display_payload` into a sorted firing array (`process_display_payload`), saved as `runtime_payload`.
2. Add the show's Bilusocn 433 MHz zones as ephemeral receivers.
3. Group 2.4 GHz cues by receiver. Duplicate positions are collapsed, keeping the earliest.
4. Per receiver, send `startload <ident> <count> <showId>`, then `showloadn` frames of up to 6 cues each. With a dongle that acks commands this goes out as one windowed batch.
5. The load supervisor checks every 250 ms. It waits the longer of 3 seconds and twice the reported clock-sync interval (fallback 2000 ms) before retrying a quiet receiver. The limit is four attempts per receiver. The overall deadline is the greater of 60 seconds and 2 seconds per asynchronous target.
6. The show is **loaded** when every receiver reports `loadComplete` for this `showId`.

While receivers confirm, the button changes to **Cancel load** (`abort_show_load`). A failure shows as a red banner and in `daemon.err`.

> **433 MHz cues are not preloaded.** Bilusocn receivers are TX-only, with no memory and no clock. The host times them during the run and sends `433fire` to the dongle.

**Mode badge:** `Ready` (loaded, prechecks passing) or `Standby` (loaded, fire-check failures). Once loaded and armed, `ARMED`.

---

## Phase 5: Start switch and Launch

`delegate_start_to_client` (`dstc`) is **on** by default:

1. Turn the box's **start switch ON**. The switch monitor calls `start_schedule()`. With delegation on, the daemon doesn't start yet. It sets `waiting_for_client_start`, lights `DELEGATE_WAIT`, and waits.
2. The Console's button turns into **Launch** (live styling).
3. Click **Launch**. That POSTs `start_show`, and the daemon runs `start_schedule(from_delegate=True)`.

Both the hardware and the operator have to agree: the hand on the box, then the click.

If delegation is off (`delegate_launch` with `do_it: false`), the start switch alone starts the show.

The start runs on its own thread (`run_show`):

1. **Precheck.** Every cue's receiver needs `battery ≥ min_battery_to_fire_pct`. With `require_continuity`, bit `target-1` of the receiver's continuity mask must be set. Any failure aborts (`ABORTED`) and is listed in the UI.
2. **Re-`msync`** the dongle clock, so a dongle that rebooted unnoticed doesn't leave the receivers counting from boot.
3. **Pick `show_start_time` = now + 25 s** and send `showstart <ident> <epoch_ms> 0 <showId> 6` (dongle repeat 6) to every preloaded receiver.
4. **Wait for `startReady`** from all of them. Stragglers get the command again about every 6 s. If any aren't ready 10 s before T-0, the show aborts and sends `stop`.
5. **Countdown:** `play <ident> 0 5` every 3 s as a keepalive. The Console shows `T-NN.N`.

**Mode badge:** `LIVE` from `START_PENDING` onward.

---

## Phase 6: Run

At T-0:

- **2.4 GHz cues** fire from each receiver's preloaded schedule on its synchronized clock. The host sends nothing per cue.
- **433 MHz cues** are timed by the host's schedule loop on the monotonic clock. Each one sends `433fire <pkg> x`.

During the show:

- Receiver telemetry keeps flowing back, and continuity on the cue strip changes as cues fire.
- The daemon writes `fw_cursor` about once a second, and the Console cursor sweeps the timeline.
- Show audio plays in the browser, or on the host's own output if host audio is enabled (then the browser mutes).

**Pause:** turn the start switch OFF mid-show. The daemon sends `pause <stamp>` to the receivers, which freeze their schedule. Turning it back ON, plus **Launch** in delegate mode, resumes. With timed-pause-capable firmware, every receiver resumes at the same scheduled instant about 1.5 s out. The host adds the paused time to `pause_offset`.

**To stop the show**, use **Abort** on the Console or turn the ARM key off. `stop_all` sends `stop` to every receiver immediately, and again at +0.3 s and +1.0 s. Receivers still reporting `playing` after 2 s are named in an error. Abort works on a paused show too.

**Manual Fire does not stop the host timeline.** You can use the [Manual tab](UI-Manual-Fire-Page) during a show. Firing a cue there leaves its scheduled time unchanged.

**Lost host:** a receiver that stops hearing the dongle keeps firing its show on schedule. Once preloaded and started, the show is committed. A dropped radio is not a reason to leave half a show sitting in mortar tubes. Stopping takes a deliberate operator action.

---

## Phase 7: End

The host keeps the show "running" until the last cue's content ends (`startTime + duration`) plus `show_end_grace_seconds` (default 5). Then the protocol handler returns to its loaded state. The Console shows **Show finished** (or **Show aborted**).

The show stays loaded. To run it again, turn the start switch off and back on. **Unload** clears it from the receivers.

---

## Mode badge reference

`useAppMode` checks these in order. The first match wins:

| Condition | Badge | Accent |
|-----------|-------|--------|
| No WS frame for 4.5 s, or `daemon_active` false | `Disconnected` | warn |
| Protocol status `START_PENDING` / `START_CONFIRMED` / `STARTED`, or `show_running` | `LIVE` | live rail + barber-pole |
| Armed and a show is loaded | `ARMED` | armed rail |
| Manual-fire key on with no show loaded | `Manual Fire` | armed rail |
| Show loaded, no fire-check failures | `Ready` | ok |
| Show loaded, fire-check failures | `Standby` | neutral |
| Otherwise | `Design` | neutral |

`Fault` exists in `APP_MODES` but this hook never selects it. The hook also puts `mode-<id>` on `<html>` to switch the palette.

---

## Sequence shows

A show whose `show_config.showType` is `manual_sequence` is fired by hand, one step at a time:

1. Stage it. The Console shows the **sequence console** instead of the load/launch flow.
2. Put the box in manual-fire posture: **ARM key**, **start switch** and **manual-fire key** all on.
3. Press **Start** to make the fire key live. Each press of the show's fire key (or a bound Omni step button) fires the current step's cues with `manual_fire`, either all at once or staggered by `intervalMs`. Then it moves to the next step.
4. **Jog** (←/→) moves between steps without firing. Press Start again afterwards before the fire key is live.

There is no preload, no countdown and no receiver-side schedule. See [Console → Sequence shows](UI-Console-Page#sequence-shows).

---

## See also

- [Garden rehearsal](Example-Show-End-to-End) follows eight sample assignments through Editor, Console and Loadout.
- [UI Console page](UI-Console-Page): the operator's view of every phase.
- [PC daemon](Subsystem-PC-Daemon): `load_show`, `run_show`, stop and pause.
