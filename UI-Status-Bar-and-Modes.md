# UI: Status bar and modes

Two pieces of chrome appear on every page: the **mode badge** in the top bar and the **status bar** at the bottom. Together they tell the operator whether the system is healthy and what it's doing, from any page.

> 📷 *Screenshot placeholder: the full Backyard Hero shell with the mode badge top-right and the status bar across the bottom.*

## The mode badge (top right)

A one-word summary of the whole system. `TopBar.jsx` renders it through `ModeBadge.jsx`. The `useAppMode` hook (`src/design/useAppMode.js`) computes it from **daemon state only**.

The rules are checked in this order, and the first match wins:

| Mode | Condition | Tone |
|------|-----------|------|
| **Disconnected** | No WS frame for 4.5 s (browser clock), or `daemon_active` false | warn |
| **LIVE** | Protocol status `START_PENDING`, `START_CONFIRMED` or `STARTED`, or `show_running`. Covers precheck, countdown, run and pause | live rail + animated barber-pole |
| **ARMED** | ARM key on **and** a show loaded | armed rail |
| **Manual Fire** | Manual-fire key on | armed rail |
| **Ready** | Show loaded, no fire-check failures | ok |
| **Standby** | Show loaded, fire-check failures present | neutral |
| **Design** | Everything else (nothing loaded) | neutral |

`APP_MODES` also defines **Fault**, but the hook never returns it. The finer states (loading, countdown, paused, finished) appear on the Console's main button, not on the badge. See [Console](UI-Console-Page).

The hook adds `mode-<id>` to `<html>`, and `globals.css` switches the accent tokens from that. The **armed rail** is a thin barber-pole strip on the edge of the window in armed / live / manual-fire modes. You can see the system is "hot" out of the corner of your eye while working on another page.

The hook re-evaluates every second. If the daemon goes quiet without the socket closing, the badge still drops to **Disconnected** after 4.5 s.

## The status bar (bottom of every page)

Two groups of indicators, plus banners above them.

### Link

The WebSocket from this browser to the WS server. It shows **Link** when connected and receiving frames, and a disconnected state otherwise. Clicking it disconnects or reconnects. Reconnects back off exponentially from 0.5 s up to 5 s.

### Daemon

`Active` (ok) or `Down` (danger), from `fw_state.daemon_active` (a daemon heartbeat within 10 s). It shows `—` while the link is down.

### Base

The dongle, or an Omni acting as the host dongle. An icon shows the link (USB or wireless hub) and the target (port or hub address).

| Label | Meaning |
|-------|---------|
| Protocol name (e.g. `BKYD_TS_HYBRID`), ok | Dongle heard in the last 10 s and a protocol handler is bound |
| **Unbound** (warn) | Dongle heard, but no protocol handler yet |
| **Silent** (danger) | No dongle status for 10 s. A **Restart** button appears. It re-sends `select_serial` with the current port/link, so the bridge reopens the USB port or the hub WebSocket |
| `—` | Link or daemon down, so it can't be known |

Also in this group:

- A **TX** dot that pulses while the daemon is sending (`device_is_transmitting`).
- An **Update vN** badge when the running dongle firmware is older than the latest published one. Flash it from Settings → Debug → Base firmware update.
- An 8-segment **command-queue** bar (`dongle_cmd_queue.depth / capacity`), shown when the dongle reports `qmax`.

If **Restart** doesn't help, see [Connecting the dongle](Connecting-the-Dongle).

### Receivers

`online / total`. Only pollable receivers count: enabled rows that aren't a TX-only type, so Bilusocn units are left out. A receiver is online if its `lmt` is under 10 s old, by the server clock. The tone is ok when all are online, warn when some are, and danger when none are.

### Show

`—` (nothing loaded), **Loaded**, or **Running**.

### Cursor

`fw_cursor` as `m:ss`, updated about once a second. The Console timeline cursor is the main view; this is a quick read-out.

### Manual fire

A pulsing **Manual fire active** badge while the mode is Manual Fire.

### Override banner

`GpioOverrideBar` sits right above the status bar while any switch input (arm, start, manual fire) is forced in software from Settings → Base → Switch input overrides. It offers a one-tap **Clear**. It's loud on purpose: an override replaces the box's real switch readings.

## Toasts

New entries in `fire_check_failures`, `proto_handler_errors`, `fw_error` and `fw_d_error` become toasts in the bottom-left corner, at most 5 at a time. Each stays for 30 s unless dismissed. Only daemon-log lines from the last 5 minutes are toasted, so a reconnect doesn't replay old errors.

## Mobile

Below 768 px the status bar becomes `MobileStatusBar`: a compact strip (Link, Receivers, Show) with a swipe-up sheet for the rest. It opens the same WebSocket.

## Behavior during disconnect

If the WebSocket drops:

- The mode badge shows **Disconnected** within 4.5 s.
- Daemon and Base show `—`.
- Components keep the last good payload.
- The browser reconnects with backoff.

The Editor, Inventory and most of Settings keep working, because they don't need live state. Console actions still POST successfully (the command file is written), but nothing happens until the daemon is back.

## Implementation files

- `src/components/shell/TopBar.jsx`: top bar with the mode badge and tab list.
- `src/components/shell/StatusBar.jsx`: the bottom strip, the WebSocket loop, and the error-to-toast pipeline.
- `src/components/shell/GpioOverrideBar.jsx`: the override banner.
- `src/components/shell/AppShell.jsx`: the 3-row grid and the armed rail.
- `src/components/shell/ModeBadge.jsx`: the badge itself.
- `src/design/useAppMode.js`: the mode rules.
- `src/components/mobile/MobileStatusBar.jsx`: the mobile variant.
