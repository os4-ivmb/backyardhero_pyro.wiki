# Console and saved shows

[App guide](App-Guide) · [Editor](UI-Editor-Page) · [Loadout](UI-Loadout-Page)

## When no show is staged

![Console show picker with a search field, Import Show and a Stage button on the practice card](images/app/show-picker.png)

1. Enter part of the name in **Search shows**. Compare the duration, counts and creation time if names are similar.
2. Choose **Stage**. This selects the show, opens its timeline and reveals **Loadout**. The browser remembers the selection. On a local host, staging also tells the daemon which receivers to monitor.
3. To switch shows, choose **Unstage**, then **Stage** on another card. For a new show, go to **Editor** with nothing staged.
4. Clear the search and expand **Archived** if a show is missing. The trash icon deletes a show after confirmation. Use Unstage to leave it in the library.

## When a show is staged

![Staged Garden rehearsal showing Not loaded, Unstage, the preview controls and four show health counts](images/app/console.png)

Check the title and badge together. **Not loaded** with **Awaiting ARM** is expected in a hardware-free walkthrough. Leave the primary action alone. It changes with the state of the host.

The counts show **Receivers connected**, **Cues continuity**, **Receivers loaded** and **Receivers ready**. In this sample the plan contains eight assignments on two receivers. Neither receiver is connected. Use [Receivers](UI-Receivers-Page) for detail and [Loadout](UI-Loadout-Page) for the saved assignments.

## Preview a show

With an unloaded practice timeline, use the small **Play preview** triangle beside **Scrub**. Pause with the same button. Turn on **Scrub** to click or drag along the timeline and seek the preview. Check the cursor and duration. Use **Play videos** only if you want linked YouTube previews to open. These controls can be disabled once the show is loaded.

Console shows the plan read-only. For timing changes, open [Editor](UI-Editor-Page). To share the staged show with the separate [Android hub app](Mobile-Hub-App), **Export to app** downloads a `.byh.json` file with show data and steps where applicable. It excludes audio.

## Audio offset controls

When a track is present, the 50 ms controls shift it relative to the show's clock. Positive values advance the audio, negative values delay it. Save stores the offset with this show. [Host audio trim](UI-Settings-Page#show-config) affects the playback device.

### Sync test

A sync test lets you set the offset before you load the show. It plays an 80 bpm click track while the receivers flash on the beat.

1. Stage a timeline show that has a track. Unload every receiver, including any that are not part of this show.
2. Choose **Run sync test**, pick a time of up to 60 seconds and choose **Start**. The dialog lists the receivers that will flash, and why any others won't.
3. After a countdown of about ten seconds the clicks and flashes start. Use the 50 ms controls until each click lands on a flash.
4. Choose **Stop sync test**, or let the time run out. The receivers are unloaded and the offset is saved with the show. Then load the show as usual.

No cue can fire. The test is a blank show that runs through the same load, countdown, flash and audio steps as a real one, so the offset carries over. Receivers do not start a show that holds nothing, so each one gets a single placeholder, 23 days in, on an output with nothing connected. A receiver with something connected to every output is left out. Loading a show, starting one and manual fire are refused until the test ends.

The box does not need to be armed. DMX receivers do not take part.

## Show details and archive

Expand **Show details** below the timeline. **Currently Firing**, **Status** and **Pre-check errors** describe the active state. For the name, code, cost and authoring warnings use **Editor → Show Details**.

![Console Actions with Archive show, the Update inventory checkbox and a preview of stock changes](images/app/archive.png)

1. Open **Actions**. Review **Update inventory**, selected by default. The list previews non-shell quantity changes.
2. For a rehearsal, clear **Update inventory** before **Archive show**. Read the confirmation. Cancel if the quantities or title are wrong.
3. Find archived shows under **Archived** in the picker. **Un-archive** returns a show to the active list. It does **not** undo any inventory deductions.

## During and after a show

The primary control changes with loading, receiver checks, countdown and running status. The live cursor follows the daemon. A paused, finished or aborted show can remain loaded. **Unstage** changes the browser selection, while **Unload** concerns the host. The status of a request alone cannot confirm the state of each device. See [Show lifecycle](Show-Lifecycle) for the state transitions and [Status bar](UI-Status-Bar-and-Modes) for stale data.

## Sequence shows

A **Stepped** show replaces the scheduled timeline controls with a sequence of cards. Each card groups cues under **Fire All** or **Interval**. The active step and key binding belong to this sequence. This is a live control surface. Use the [Editor sequence view](UI-Editor-Page#stepped-shows) to review step order for a software test.

## Importing a show

![Import wizard displaying Select and upload, Resolve receivers, Match items and Confirm](images/app/show-import.png)

From the picker choose **Import Show**. Keep the original file so you can compare the result.

1. **Select & upload** — choose the matching source format, select the file and choose **Process**. The converters cover Finale 3D .fin, Finale 3D BRP CSV and COBRA script CSV.
2. **Resolve receivers** — compare the source modules and zones with the destination records. Review their cue lists.
3. **Match items** — search the library for each product. Review ambiguous matches by name and duration.
4. **Confirm** — review the summary, name, code and protocol before saving. Compare the resulting counts and timing with the original in Editor.

For a whole library, use [Settings → Data](Library-and-Cloud). This wizard expects a show script.

## Implementation

In `src/components/console/`, `ShowPicker.jsx` fetches the selected show, `ConsolePanel.jsx` switches views and `ShowControl.jsx` handles the main action and preview. `SyncTest.jsx` holds the sync test's dialog and state; the daemon side is `protocol_handler/sync_test.py`. `ShowHealthStrip.jsx`, `ShowDetails.jsx` and `ManualSequenceConsole.jsx` render the counts, drawer and step controls. See [Web app](Subsystem-Web-App) and [API](API-Reference#shows).
