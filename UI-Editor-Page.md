# Editor

[App guide](App-Guide) · [First test](Getting-Started) · [Inventory](UI-Inventory-Page) · [Console](UI-Console-Page)

Use a wide window. To start fresh, unstage your own practice show on Console and open **Editor**. To continue an existing show, choose **Console → Stage** on its card first. The editor opens the current selection.

## Create a show

![Timeline and Stepped choices above Show name and Arm code](images/app/new-show.png)

Choose **Timeline** for a time-based plan with optional audio, or **Stepped** for ordered groups. Enter **Show name** and **Arm code**, then **Save show**. The first save creates and stages the show. You can save an empty plan. The message **Add a receiver to start building** means the editor needs a destination before you can place items.

## Read the workspace

![Editor with audio area at the top, colored timeline in the middle and Target Grid below](images/app/editor.png)

From top to bottom, look for the audio area, timeline and lower tabs. **Collapse** reduces the audio panel. **Hide** collapses the lower panel. Select its tab to reopen it. In the example, **Golden garden** appears twice at different times. The Target Grid shows which slot each occurrence occupies.

## Show Details and saving

![Show Details displaying the masked arm code, Save and Show statistics for Garden rehearsal](images/app/show-details.png)

- Edit the name and choose **Save** or press **Ctrl+S** (**⌘S** on Mac). A saved show also auto-saves after a short pause. Wait for **Saved** before leaving. Keep the tab open if you see **Save failed**.
- **Arm code** is masked. An authorized editor can reveal it or select **Edit**, enter a replacement and choose **Done**. Keep it out of screenshots. It is stored with the local show.
- Check **Show statistics** for duration, used zones, cues, concurrency and total cost. Cost depends on the inventory prices entered. Read **Warnings** before assuming the plan is complete.
- **Refresh inventory** retrieves the catalog of items on this host. **Clear** resets the workspace. To switch saved projects, return to the Console picker.
- To change show type, review the conversion dialog. Timeline to **Manual sequence** groups matching start times. Returning to Timeline removes step grouping. Items created only in steps can land at time zero.

**Source preview** — edits wait about 800 ms before an automatic save. On reopening a local show in the same tab you may see **Restore unsaved edits**. Accept to review the draft, then save. **Cancel discards the draft** and opens the saved copy. This is best-effort recovery for local records with an ID and creation time. It excludes the arm code and cannot replace a [backup](Library-and-Cloud).

## Target Grid

1. Select **Target Grid → Add Receiver / Zone**. The Native list uses enabled records from [Receivers](UI-Receivers-Page). Already assigned entries are unavailable. **+ New receiver** is for a new registry record. The **Bilusocn / 433 MHz** tab represents a show-specific zone.
2. Review the optional show label and cue count. A row represents a receiver or zone in this plan. An occupied cell shows its item. Compare the count with the registered device before relying on the assignment.
3. Select a free slot to begin an assignment or drag an existing item between cells to change its assignment. Review the new label and slot in [Loadout](UI-Loadout-Page). Resolve assignments before removing a row.

The grid is saved under `Show.show_receivers`. Changing a label here affects the plan. The top-level Receivers page manages the host registry.

## DMX lights

Add a DMX receiver under **Target Grid → Add Receiver / Zone → Native**. Check its fixtures and the free address ranges. Double-click the timeline and choose **DMX light** to schedule a look. Follow [Set up DMX lights](UI-DMX-Setup) to build the device type, assign addresses and add a two-second color change.

## Timeline

The horizontal scale is time. A bar's left edge marks the visual start and its width represents duration. Bars can stack when items overlap. Use **View** to change the display. Check the assignment in Target Grid instead of inferring it from a bar's vertical position.

| Task | Gesture |
| --- | --- |
| Add at a time | Double-click empty timeline space. Pick an item or use Generic for a placeholder. Check **Start at** and the free destination. |
| Insert and shift later items | Shift + double-click. Review the affected times afterward. |
| Use a library item | Drag a row from the lower **Inventory** tab onto the timeline. |
| Select or edit | Click to select. Right-click for **Edit**, time changes, **Swap with**, **Copy to**, lock and delete. |
| Choose several items | Ctrl/⌘ + click, drag a selection rectangle or Ctrl/⌘ + A for all unlocked items. |
| Move | Drag the selection. Hold Alt to bypass snap for fine positioning. Locked items stay put. |
| Zoom or pan | Use the toolbar buttons or Shift + scroll to zoom. Plain scroll pans by default. **Scroll zoom** swaps those actions. |
| Undo or redo | Ctrl/⌘ + Z, then Ctrl/⌘ + Shift + Z or Ctrl/⌘ + Y. **Tools → History** covers this editing session. |

**Tools → Controls** lists the shortcuts. **Tools → Test Show Builder** can replace the timeline with generated items. Keep it for disposable projects.

## Audio and beats

Choose **+ Add track** and select a local audio file. Wait for the waveform, choose the active track, then play, pause or seek to check alignment. Space toggles playback outside text fields. **Collapse** leaves more room for the timeline.

Use **Seconds** and **Snap** for a fixed time grid. For music, check the detected or tapped tempo, then try **Beats** and beat snapping. Rhythm matching uses available shot profiles. A track's position, the [show sync offset](UI-Console-Page#audio-offset-controls) and [device trim](UI-Settings-Page#show-config) have separate effects. Reopen the saved show and check playback before moving the library.

**Beat sync flashes** in Show Details uses the first track’s tempo and first beat to request a count of visual beat indicators on supported receivers. The range is 0–64. Leave it at 0 for the software walkthrough.

## Stepped shows

![A manual sequence showing four steps and the New step card and Show Details in place of the timed editor](images/app/sequence.png)

The setup choice **Stepped** appears as **Manual sequence** in Show Details. The step area replaces the audio timeline. Double-click a step or drag an inventory entry onto it. A new step appears at the end. Drag a header to change step order or drag an item to move it. Review simultaneous versus interval grouping on each card. A step ID links a cue to its group. See [Console sequences](UI-Console-Page#sequence-shows).

## Racks, inventory and layout

- **Racks** belongs to this show. Name and size a grid, then review cells, shell pack references and fuse paths. **Resize** previews affected cells and assignments. Check the preview before accepting a change. Compare the result with **Rack Loadouts**.
- **Inventory** in the lower panel is the palette for this show. The top-level [Inventory page](UI-Inventory-Page) manages reusable records, prices, pictures, sections and profiles.
- **Show Layout** opens the map. Search for a location or paste coordinates, review the pins and drag them to edit the layout. Use **Save Layout** when shown. Online map tiles and address lookup need connectivity. The default starting view is in **Settings → Show config**. Check the saved map under **Loadout**.

## Technical notes

`src/components/builder/ShowBuilder.jsx` owns the setup screen, add and edit dialogs, history and save logic. `ShowStateHeader.jsx` renders Show Details. `SequenceEditor.jsx`, `ShowTargetGrid.jsx`, `RacksTab.jsx` and `SpatialLayoutMap.jsx` own the other views.

The saved `display_payload` contains timeline items with `id`, `type`, `startTime`, `duration`, `delay`, `zone` and `target`. Inventory references use `itemId`, with `segmentId` for individual sections. Compound entries can include steps or rack data. The show save uses `audioFile` in the API and `audio_file` in SQLite. See [Database schema](Database-Schema) and [Show API](API-Reference#shows).
