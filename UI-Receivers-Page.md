# UI: Receivers page

The fleet view. Every receiver in the global `Receivers` table renders as a card with live telemetry. This is where you edit receiver metadata, retry stuck receivers, fetch their config, and start an OTA flash.

> 📷 *Screenshot placeholder: the Receivers page with a fleet of 3-4 receivers in a card grid, varying status colors.*

## Header and fleet health

The header has:

- A segmented **fleet bar**, one segment per enabled receiver, colored by freshness, plus fleet **Freshness** and **Success Rate** read-outs.
- **Retry offline**: re-registers every enabled receiver that is currently offline, in one click.
- A **details** toggle that shows or hides each card's Cues / FW / Board / Fire row. It is remembered per browser.
- **Show Loadout**, a shortcut to the [Loadout](UI-Loadout-Page) when a show is staged.
- The **Lock / Edit** toggle (see [Edit mode](#edit-mode)).

When a show is staged, the page lists **the show's own receivers**. A receiver the show references that doesn't exist, or that is disabled, appears as a red placeholder tile ("Not on this system." / "Disabled."). That makes the fix obvious: add or enable the receiver. These are the same checks `useShowReceiverVerification` runs, and they block **Load show** on the Console.

## Per-receiver card

Each card shows:

- **Header**: ident (e.g. `RX146`), label, type, and a three-tone freshness dot from `lmt`: **green** ≤ 4 s, **orange** ≤ 8 s, **red** > 8 s or never seen. An **Update vN** badge appears when the receiver's firmware is older than the latest published for its board type (receiver or Omni). Update it from Settings → Debug → OTA.
- **Battery** — current battery percent + a small bar.
- **Cues** — a 1×N or 2×N grid of cue buttons with continuity colors:
  - **Red** — cue is in the loaded show but no continuity.
  - **Green** — cue is in the loaded show and has continuity.
  - **Blue** — cue has continuity but isn't in the loaded show.
  - **Off** — neither.
- **Telemetry**: latency, a success-percent health bar, and loading / start-ready indicators during a load. The details row adds cues, FW version, board version and fire duration.
- **Show overlay** (only when a show is loaded) — which cues this receiver is responsible for, count of items, etc.

## Edit mode

A **Lock / Edit** toggle on each card. When unlocked:

- Edit the **label**.
- Toggle **enabled** off. The receiver is then left out of the dongle's poll list, which frees a poll slot.
- **Cue count** is not typed in. It comes from the receiver's own board detection (`cues_available` in its config response). **Force zones** (8, 16, … 64, or *Don't force*) overrides it. The value is stored as `config_data.force_cues_available`, and the card shows "(forced)".
- **Delete receiver** removes the row permanently, after a confirmation, and reloads the daemon.

The lock is disabled while a show is loaded.

**Bilusocn 433 MHz rows** are legacy. 433 MHz zones are now set up per show in the editor (Add Receiver/Zone → *Bilusocn / 433 MHz*). An old `BILUSOCN_433_TX_ONLY` row shows as **Deprecated Bilusocn row** and can only be deleted.

Save calls `updateReceiver` (PATCH `/api/receivers/[id]`) and then `reloadReceiversOnDaemon` (POST `/api/receivers/reload`), which causes the daemon to re-read the table and reconcile the dongle's poll list.

> The daemon refuses `reload_receivers` while a show is loaded, so a stray edit can't break a loaded show. Unload before editing.

## Retry button

Per-card **Retry** (re-register with base). POSTs to `/api/receivers/[id]/retry`, which drops `{ "type": "retry_receiver", "ident": "<id>" }` for the daemon. The daemon re-issues `sync <ident>` to the dongle, which re-registers the receiver in the poll list. Useful when one receiver is stuck offline but everything else is fine.

## Fetch config button

Per-card **Fetch config** (shown on connected cards). POSTs to `/api/receivers/[id]/rxcfg`, which drops `{ "type": "fetch_receiver_config", "ident": "<id>" }`. The daemon sends `rxcfg <ident>` to the dongle, which queues a `RECEIVER_CONFIG_QUERY` for the next poll. The receiver replies via ACK payload with its `RECEIVER_CONFIG_RESPONSE`; the daemon persists the new values to `Receivers.fw_version`, `board_version`, `board_type`, `cues_available` and `config_data`. Unless the cue count is forced, `cues_data` is rebuilt from `cues_available`.

Optionally, you can write a new `fire_duration_ms` (50–5000 ms range). The daemon includes it in the query and the receiver writes it to its own NVS before responding.

## Adding a receiver

In edit mode, **+ Add receiver** opens an inline form:

- **ID**: `RX` plus up to three digits (e.g. `RX163`). It must match the node ID flashed into the receiver's (or Omni's) NVS. Full-width and other non-ASCII digits are normalized.
- **Label**: defaults to the ID.
- **Type**: shown as *BYH Receiver* (`BKYD_TS_24_1`).

Cue count fills in after the first config fetch.

## OTA flash

OTA isn't on this page. It's under **Settings → Debug → OTA firmware flash**: pick a receiver, then either **Flash latest** (downloads the right image for its board type) or upload a `.bin`, and watch progress. See [OTA flashing](OTA-Flashing).

## What "online" means

There are three thresholds, all based on `lmt` (last contact):

- **Daemon** (`LATENCY_TO_CONSIDER_ONLINE_MS`, 8 s): used for OTA gating and start-ready checks.
- **Card freshness:** green ≤ 4 s, orange ≤ 8 s, red after that.
- **Status-bar count:** online if under 10 s, by the server clock.

These are generous on purpose. A few dropped packets shouldn't turn a receiver red.

If a receiver goes offline mid-show:
- The card goes orange, then red.
- The fleet health strip drops the online count.
- The show **continues** (preloaded receivers fire from their own clocks; see [Receiver firmware → adaptive disconnect](Receiver-Firmware#adaptive-host-loss-detection)).

## Implementation

- `host/byh_app/backyardhero/src/components/receivers/ReceiverDisplay.jsx` — the page itself.
- `host/byh_app/backyardhero/src/store/useAppStore.js` — receiver CRUD methods (`createReceiver`, `updateReceiver`, `deleteReceiver`, `reloadReceiversOnDaemon`, `retryReceiver`, `fetchReceiverConfig`).
- `host/byh_app/backyardhero/src/util/useShowReceiverVerification.js` — the cross-check between staged show and global receivers.
