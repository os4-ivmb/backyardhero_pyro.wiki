# Receivers

[App guide](App-Guide) · [Status bar](UI-Status-Bar-and-Modes) · [Editor Target Grid](UI-Editor-Page#target-grid)

Use **Receivers** to compare the records the host knows with the devices named in a show. A saved card can appear even when the device has never contacted this host.

![Receivers showing Garden left and Garden right, the Show Health counts and Refresh Offline](images/app/receivers.png)

## Read the page

1. Check **Show Health**. With a staged show the page highlights its receivers. Without a selection, review the host registry. In the example both records are offline.
2. Match a card's label and ID to the [Target Grid](UI-Editor-Page#target-grid). A missing or disabled record can produce a red mark on the Receivers tab. A count mismatch and an offline device are different problems. Record the exact message.
3. Check **Freshness** and the latest battery, cue and connection data when available. **Debug Display** exposes additional details. **View Show Loadout** opens the saved assignments for the staged show.
4. For a host with equipment, **Retry** asks the host to register a receiver again. **Refresh Offline** does this for the listed offline group. **Fetch cfg** requests the connected device's reported configuration. These controls do not change a show's saved assignments.

## Ignore, hide or disable

- **Hide Ignored** is a display filter. In the locked view it moves ignored records into a collapsed **Ignored Receivers** group. Expand the group or clear the filter to find them.
- **Ignore** changes host communication with the device. The affected record remains in the registry, drops out of polling and totals, and shows **Ignored**. The change is unavailable while a show is staged or loaded.
- **Enabled (poll from base)** is part of the saved registry record. Disabling an entry can make it unavailable to shows that reference it.

## Edit mode

![Receivers after selecting Edit, with the Add Receiver and Lock buttons and per-card label fields](images/app/receiver-edit.png)

**Edit** in the header unlocks the page. It is unavailable while a show is loaded.

1. To change an existing entry, confirm its ID first. Review **Label** and **Enabled** on the card. For a new registry entry use **Add Receiver** and the assigned device ID. A cue count may be unknown until a configuration response arrives.
2. **Force zones** is an optional count override. Leave **Don't force** selected to use the reported count. Do not guess a count to hide a mismatch.
3. Use **Save & Lock** when edits are pending. With no changes, the button reads **Lock**. Recheck the label after reopening the page. **Delete receiver** removes a saved entry and can leave references in older plans.

A native receiver can appear in multiple shows. Per-show labels and the legacy **Bilusocn / 433 MHz** zones belong to Editor. For version information see [Settings → Flash](UI-Settings-Page#flash) or Debug on older builds.

## DMX receivers

For a lighting receiver, choose **Edit → Receiver type → DMX receiver**. Under **DMX fixtures**, choose **+ Add fixture**. Check the mode and address on the light itself before saving. The [DMX walkthrough](UI-DMX-Setup) shows how to assign two lights to the same receiver and check their address ranges.

**Identify** sends a live lighting command. On a fixture with multiple color groups it can turn on all of them, including lasers.

## What online means

The freshness color reflects time since last contact. It is green through four seconds, orange through eight, then red, including an unknown contact time. The UI online count uses the host's **Receiver timeout** (30 seconds by default). A red freshness indicator can therefore coexist with an online count. The daemon uses a separate eight-second threshold for certain operations.

For a software-only test, leave disconnected records alone. If a connected test host looks wrong, [report the screen](Testing-and-Reporting) with the staged title, counts, ID and time.

## Implementation

`ReceiverDisplay.jsx` renders the page. `useShowReceiverVerification.js` compares the plan and registry. `useReceiverScopeSync.js` informs the daemon when the selection changes. See [Receiver API](API-Reference#receivers) and [PC daemon](Subsystem-PC-Daemon).
