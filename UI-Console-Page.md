# UI: Console page

The operator's view during a show. Pre-show, this is where you stage and load. During a show, this is where you watch the timeline cursor sweep, monitor receiver health, and abort if needed.

> 📷 *Screenshot placeholder: the Console with a staged show. Show controls top, timeline middle, receiver health strip, and show details below.*

## When no show is staged

You see a **Show Picker**:

- A search box that filters the list of shows by name.
- A scrollable list of active shows. Each row has the show's name, duration, and **Stage** / **Delete** buttons. Imported shows are marked.
- An **Archived** section, collapsed, below the list. Archived shows can be un-archived from here.
- **Import Show** — Finale3D `.fin`, Finale3D BRP CSV, or COBRA script CSV (`src/util/showImport/registry.js`). The wizard resolves receivers and matches cues to inventory. Imported shows still get an arm code (`authorization_code`).
- Clicking **Stage** writes `stagedShowId` to localStorage and re-renders the page with the staged show.
- Clicking **Delete** confirms then DELETEs the show from SQLite (this is irreversible — there's no trash).

> 📷 *Screenshot placeholder: the show picker.*

## When a show is staged

The Console rebuilds itself around the staged show. Top to bottom:

### 1. Show controls (`ShowControl.jsx`)

The large action area. The primary button always shows **one** next action. The rules below are checked top to bottom, and the first match wins:

| State | Primary button | Notes |
|-------|----------------|-------|
| Show running (`START_PENDING` / `START_CONFIRMED` / `STARTED`) | **Abort** (red) | Sends `stop_show` |
| Loading | **Cancel load** | Sends `abort_show_load` |
| Not loaded, ARM key off | **Awaiting ARM** (disabled) | Arm before loading |
| Not loaded, start switch on | **Start switch is ON** (disabled) | Turn it off, then load |
| Not loaded, receiver verification errors | **Resolve receivers** (disabled) | Fix on the Receivers page or in the editor |
| Not loaded | **Load show** | Prompts for the auth code |
| Loaded, fire-check failures | **Resolve errors** (disabled) | Count shown in the hint |
| Loaded, protocol `STOPPED` / `ABORTED` | **Show finished** / **Show aborted** (disabled) | Turn the start switch off and on to run again, or Unload |
| Loaded, daemon waiting for client start | **Launch** (live styling) | Sends `start_show` |
| Loaded, ARM off with start switch on | **ARM switch is OFF** (danger) | |
| Loaded, not armed | **Awaiting ARM** | "Turn the key on the box" |
| Loaded, armed, start switch off | **Awaiting start switch** | |
| Anything else | **Standby** (disabled) | Transient states |

The staged-show header also has **Unstage**, **Unload** (when loaded), and **Play/Pause preview**.

**Load show** asks for the show's auth code. The browser checks it against the staged show and then sends `{ "type": "load_show", "id": <showId> }`.

With `dstc` (delegate-to-client) on, which is the default, launching takes two steps:

1. Turn the box's **start switch ON**. The daemon enters `DELEGATE_WAIT` and the button turns into **Launch**.
2. Click **Launch**. The daemon starts `run_show` (precheck, then the T-25 s countdown).

See [Show lifecycle](Show-Lifecycle) for the whole flow.

### 2. Show health strip (`ShowHealthStrip`)

A compact row showing each receiver's online state, battery level, and any continuity warnings. Clicking a receiver opens a tooltip with detail; clicking through goes to the Receivers page filtered to that receiver.

**Export to app** on this strip downloads the staged show as `<name>.byh.json` (`format: byh-app-show`). That is the file the [mobile hub app](Mobile-Hub-App) imports. The export has cues, times, and — for a manual sequence — the steps. It does not include audio.

On a manual sequence the same strip shows **Bind hardware button**. With the arm switch open, the next press of host-module inputs 5–8 is stored in this browser and later fires the current step. The buttons themselves are on the [Omni host module](Omni-Host-Dongle#binding-inputs-58). The phone has the same control and keeps its own binding.

### 3. Timeline

A scrollable, zoomable view of every item in the staged show (`common/Timeline.jsx`, shared with the editor). During Preview Play (a non-firing playback for reviewing the timeline against music), the cursor sweeps through and items light up at their start times. During a real show run, the cursor is driven by `fw_cursor` from the daemon and items light up as they actually fire.

Before the show is live you can scrub the cursor. Scrubbing seeks the preview audio to the same time so you can rehearse a section without firing. You cannot edit items here. To change anything, go to the Editor.

### 4. Show details (`ShowDetails`)

Show metadata: name, total duration, item count, and total cost (inventory `unit_cost` × references). The **arm code** (`authorization_code`) field is masked, with a reveal button and inline edit. Below that are the show's audio tracks and a summary of the optional spatial layout map.

**Archive** moves the show out of the active list. By default it also deducts the non-shell inventory the show used from each item's `available_ct`; untick that to archive without touching inventory. The confirmation says how many items will change. An archived show can be un-archived here or from the picker.

### 5. Optional video preview popup (`VideoPreviewPopup`)

If you've ticked **Use YouTube previews** (gear icon top-right of timeline), each shell with a YouTube link will play its video at the corresponding moment during preview playback. Useful for visualizing a complex pyromusical without firing anything.

## Audio offset controls

A small ±50 ms cluster lets you nudge the audio relative to the cues. Save persists to the show row's `audio_file.audioOffsetMs` field via `updateShow`. This is the right place to dial in the latency between "audio plays in your speakers" and "cues actually fire" — every venue has different audio setup latency.

## During the show

The Console becomes mostly informational:
- The mode badge shows `LIVE` from the start handshake onward.
- A big `T-NN.N` countdown takes over the top during pre-launch.
- The timeline cursor moves at real-time speed.
- The big red **Abort** button stays prominently available. Clicking it sends `{ "type": "stop_show" }` to the daemon, which broadcasts `stop` to all receivers. The receivers immediately quit firing.

> If both the start switch and the abort button are unreachable, **turn the ARM key off**. The daemon's switch interlock stops the show. Turning the manual-fire key on also stops a running schedule.

## Pause / resume

The Console has no Pause button for a live show. Pause from the box: turn the **start switch OFF** mid-show.

1. The daemon sends `pause <stamp>` to the show's receivers, and they freeze their local schedules.
2. The host adds the paused time to `pause_offset`.
3. Turn the start switch back **ON**. In delegate mode, then click **Launch** to confirm the resume.
4. With timed-pause-capable firmware, all receivers resume at the same scheduled instant about 1.5 s out. Older receivers resume when the `play` command reaches them.

**Abort** also works on a paused show.

## After the show

The protocol handler settles on `STOPPED` (or `ABORTED`) and the button reads **Show finished** (or **Show aborted**). The show stays loaded. Turn the start switch off and back on to run it again, or **Unload** to send `reset` to every receiver and clear local state.

## Sequence shows

When the staged show is a **manual sequence** (`show_config.showType = "manual_sequence"`, set in the editor), the Console replaces the load/launch flow with `ManualSequenceConsole`:

- A carousel of steps. Each card lists its cues and shows **Fire All** (simultaneous) or **Interval · N ms apart** (staggered).
- **Preconditions:** ARM key, start switch and manual-fire key all on, the same as [manual fire](UI-Manual-Fire-Page). The console shows which ones are missing.
- **Start** makes the show's fire key live. The key is set in the editor (`fireKey`, e.g. Space or a presentation clicker). Each press fires the current step and moves to the next. Presses within 250 ms of each other are ignored.
- **Stop**, a lost precondition, or leaving the console disarms the fire key and cancels any staggered cues not yet sent.
- **Jog** disarms the fire key and lets ←/→ pick a step. Press **Start** again before firing.
- **Bind hardware button** (Omni host module inputs 5–8) fires steps from the box. See [Omni host dongle](Omni-Host-Dongle#binding-inputs-58).

Each cue goes out as a `manual_fire` command. While the fire key is live, the console sends `sequence_run` every 2 s, so the dongle's run LED shows RUNNING. There is no preload and no countdown.

## Importing a show

**Import Show** in the picker opens a four-step wizard (`components/console/import/`):

1. **Select & upload**: a Finale 3D `.fin` (a ZIP archive, also accepted as `.zip`), a Finale 3D BRP CSV, or a COBRA script CSV.
2. **Resolve receivers**: map the file's modules and zones to your receivers or Bilusocn zones. You can open each one's cue list.
3. **Match items**: match each imported product to inventory or the shell catalog, with search.
4. **Confirm**: name the show, set its auth code and protocol, and review the summary.

## Implementation

- `host/byh_app/backyardhero/src/components/console/ShowControl.jsx` — primary action ladder + load/launch/abort flow.
- `host/byh_app/backyardhero/src/components/console/ConsolePanel.jsx` — the page container; gates show picker vs. staged view; handles preview play.
- `host/byh_app/backyardhero/src/components/console/ShowDetails.jsx`
- `host/byh_app/backyardhero/src/components/common/Timeline.jsx` (used read-only here).
- `host/byh_app/backyardhero/src/components/console/ManualSequenceConsole.jsx`, `HardwareStepButton.jsx`: sequence shows.
- `host/byh_app/backyardhero/src/components/console/ShowPicker.jsx`, `import/`: show list, archive, import wizard.
- `host/byh_app/backyardhero/src/components/console/ShowHealthStrip.jsx`
- `host/byh_app/backyardhero/src/store/useAppStore.js` — `stagedShow`, `hydrateStagedShowFromId`.
