# Mobile hub app

`mobile/android/` is an Android app (`com.backyardhero.hub`, min SDK 29, version 0.1.0) that fires a show from a phone joined to an [Omni hub dongle](Omni-Host-Dongle). The phone takes the place of the laptop daemon for that session. There is no Docker stack, no database, and no web UI on the show site — the Omni's Wi-Fi access point is the whole network, and the app speaks the dongle line protocol directly.

Build it in Android Studio from `mobile/android`, or from that directory:

```bash
./gradlew :app:assembleDebug
```

The debug APK is what contributors are running. There is no store listing yet.

## What you need on the Omni

1. An Omni running current `byh_omni` firmware, with the **host module** plugged into the output header.
2. The **hub switch (input 4) closed before power-up**, so the board boots as a hub dongle. The three on-board LEDs breathe yellow at the end of the startup sequence, then pulse yellow while the AP is waiting.
3. Receivers (other Omnis, or `os4_receiver` boards) already provisioned and on the same nRF24 mask. The phone registers them by ident (`RX12`). It does not flash them.

The stock network is `BYH-Hub-` plus four hex characters, password `backyardhero`, at `192.17.76.1`. Change the password from the app once you are connected; it takes effect on the next power-up. The recovery if you lock yourself out is in [Omni host dongle](Omni-Host-Dongle#changing-the-ssid-and-password): boot with the hub switch open and send `wifi_reset` over USB.

## How the phone connects

The app treats "find the hub" and "talk to the hub" as two steps.

### Joining the Wi-Fi

The connect screen lists nearby networks. Names that start with `BYH-Hub-` sort first and are drawn as hubs. **Show all** lists every scanned network, which is how you reach a hub you renamed.

Tap a network. The default password is filled in for a stock hub; type the custom one if you changed it. Android then shows its own join confirmation (`WifiNetworkSpecifier`). The join lasts while the app holds it, and the app asks for a network **without** the internet capability so Android does not hide the Omni for having no upstream route.

You can also join from the system Wi-Fi panel (**Open WiFi settings** on the connect screen). The app watches every Wi-Fi network the phone is on, including ones it did not request itself.

Scanning needs permission: **Nearby Wi-Fi devices** on Android 13 and later, **fine location** (and location services switched on) on older releases. The screen explains the denial and offers the system settings. Android throttles scans to about four per two minutes in the foreground; a refused scan still shows the cached results. **Refresh** asks for another.

### Finding the hub and opening the socket

On each Wi-Fi network the phone is using, the app probes:

```
GET http://192.17.76.1/api/info
```

A hub answers JSON with `"role":"hub_dongle"`. Anything else is ignored, so a phone that is also on a normal network does not mistake that network for a firing system. The probe prefers the network the app just joined.

When the probe succeeds the app opens:

```
ws://192.17.76.1/ws
```

using the `ip`, `ws_port`, and `ws_path` from `/api/info` (stock values are the ones above). Every text frame from the hub is one dongle protocol line. Every command the app sends is one text frame, with no extra newline required — the hub splits on CR/LF if a frame happens to contain several lines.

```
[ Phone ]
   │  Wi-Fi association to BYH-Hub-XXXX
   │  GET /api/info          role == hub_dongle
   │  WebSocket /ws          dongle line protocol
   ▼
[ Omni hub dongle ] ── nRF24 ──► receivers
                  └── 433 MHz ─► Bilusocn zones (timed by the phone)
```

The connect screen stays up until the WebSocket is open. After that the main screen takes over, and the status bar tracks the link:

| Status | Meaning |
|--------|---------|
| Hub, green, SSID | WebSocket open. |
| Connecting… | `/api/info` succeeded; the socket is opening. |
| Reconnecting… | The socket dropped. Backoff runs from 1 s to 8 s. |
| No hub | No current Wi-Fi network answered as a hub. |
| Dongle "Silent" | The socket is open but no status tick has arrived for 3 seconds. |
| Dongle `q N/M · ch C` | Command-queue depth and the nRF24 channel from the latest status tick. The queue goes yellow above 75% full. |

On every fresh connection the app sends, 30 ms apart:

1. `msync 0 <phone epoch ms>` so the hub's clock matches the phone.
2. `sync <ident> 0 1` for every receiver ident saved on the phone.
3. `wifi_get`.
4. A JSON line that drives the host module's status pixels (daemon activity, show state, arm).

Saved receivers, Bilusocn zones, imported shows, and the step-button binding all live in the app's private storage. They survive leaving the app. They do not survive uninstalling it.

The hub keeps two WebSocket clients and closes the oldest when a third arrives. A laptop joined to the same AP ([wireless link](Omni-Host-Dongle#laptop-on-the-hub)) counts as a client. Run the show from one of them.

## Status bar

Under the link and the dongle queue:

| Chip | Meaning |
|------|---------|
| Arm | From `gpio_status`. Grey until the first report, then armed or disarmed. |
| Receivers `online/known` | Known is the union of idents you added and idents the hub has reported. Online means a contact in the last 8 seconds, the same window the daemon uses. |
| Show | Idle, Loading, Loaded, Load error, Starting, the T-minus countdown, Running with a clock, Paused, or Complete. |
| Mode "Manual fire" | Shown while the manual switch is closed. |

The gear opens hub settings.

## Show

The Show tab is the firing console.

### Getting a show onto the phone

Build and stage the show on a laptop with the full host app, then on the Console health strip click **Export to app**. That downloads a `<showname>.byh.json` file. Transfer it to the phone (drive, cable, mail — anything that can hand the app a JSON file) and tap **Import**.

The file the exporter writes:

```json
{
  "format": "byh-app-show",
  "version": 1,
  "id": 42,
  "name": "Front yard",
  "durationSec": 186.5,
  "type": "timeline",
  "cues": [
    { "zone": "RX12", "target": 1, "timeMs": 1500, "name": "Mine", "kind": "native" }
  ]
}
```

`type` is `timeline` or `manual_sequence`. A sequence also has `steps`: `{ "id", "fireMode": "simultaneous"|"staggered", "intervalMs" }`, and each cue may carry `stepId`. `timeMs` is `(startTime − delay)` in milliseconds, minimum 1 — the same instant the receivers are programmed with. `kind` is `native` (2.4 GHz, ident like `RX12`) or `bilusocn` (a numeric zone). Targets are 1-based, matching the editor.

The importer also accepts a raw show row (`display_payload`, optional `show_config` / `show_receivers`) and a file this app saved earlier. It rejects a file with no cues, a sequence with no steps, a show id outside 1–65535, or more than 255 native cues aimed at one receiver (that is the receiver's schedule limit).

Imported shows stay on the phone. **Delete** removes one from the phone and does not touch receivers. The list is local; there is no account sync.

The export has no audio. A timeline show still fires on the receivers' clocks from the start time the phone broadcasts. Play the soundtrack from wherever you usually play it, and start it when the countdown hits zero. Cue times are relative to that start, the same as on the laptop. 433 MHz cues are the exception: the phone transmits those itself, on its own clock, and the phone has to stay connected for them to go out.

### Timeline shows

**Load** is refused while the start switch is closed, and while another show is live. Loading:

1. Adds every native ident and every Bilusocn zone in the file to the phone's receiver list.
2. Sends `startload <ident> <cueCount> <showId>`, then `showloadn` in chunks of 6 cues, for each native receiver.
3. Waits until every receiver reports that show id with `loadComplete`. Resends a receiver's cues every 5 seconds if it has not. Gives up at 60 seconds, sends `reset` to the ones still pending, and marks the show **Load error**. **Reload** tries again.

A show that is only 433 MHz cues is "loaded" immediately. Nothing is written to a receiver; the phone will transmit those cues when the clock reaches them.

**Start** (the button, after a confirm dialog) requires the arm switch closed, the manual switch open, and a loaded show. The dialog warns when a receiver is offline, a battery is under 20%, or a cue in the show has continuity reported as open. **Start anyway** proceeds with those warnings. Closing the physical start switch while a show is loaded and the system is armed also starts it — the same gesture the laptop's delegate-to-client mode waits for.

The start itself matches the daemon:

1. `msync` to the hub.
2. A start time 25 seconds in the future (`SHOW_LEAD_IN_MS`).
3. `showstart <ident> <epoch ms> 0 <showId> 6` to each receiver, retried until each reports `startReady`. If any receiver is still not ready inside the last 10 seconds before the start time, the show aborts.
4. `play` repeated through the countdown.
5. At T-0 the receivers fire their preloaded cues on their own. The phone keeps the link up for telemetry and, if the show has Bilusocn cues, transmits each `433fire` when show-time reaches it. Those cues are not stored on a receiver. The status line says how many of them fire from the phone; leave the app in the foreground.

Opening the arm switch, or closing the manual switch, during the countdown or the show sends `stop` and ends the run. Opening the start switch during the countdown aborts. Opening it once the show is running **pauses** (`pause` to each receiver). Closing it again **resumes**. **Stop** in the UI aborts outright. **Unload** sends `reset` and returns the tab to the show list.

**Replace** on a receiver chip moves every cue aimed at that ident (or 433 zone) onto another. A timeline show reloads onto the new receiver and `reset`s the old one. The start switch has to be open.

### Manual sequences

A sequence loads without writing a schedule. The tab says so: steps fire from the phone, one at a time, and the receivers only see ordinary `fire` commands.

The step button requires arm, start, and manual all closed, a loaded sequence, and a step that has not been fired yet. **Fire step** sends that step's cues. `simultaneous` sends them back to back, 30 ms apart. `staggered` waits `intervalMs` between cues. Opening any of the three switches mid-step drops the cues not yet sent. **Cancel** drops the rest of the current step. The jog controls move the step cursor without firing.

**Bind hardware button** uses host-module inputs 5–8. The arm switch has to be open. The next press within 15 seconds is remembered on the phone, and later presses of that input fire the step. Details, including the 50 ms debounce in the firmware and the 400 ms lockout, are in [Omni host dongle → Binding inputs 5–8](Omni-Host-Dongle#binding-inputs-58).

## Receivers

The Receivers tab is who the hub polls, and which 433 MHz zones exist.

**Add → nRF receiver.** Type one or more idents (`RX12`). The app stores them and sends `sync <ident> 0 1`. The hub starts polling that address. Loading a show does this automatically for every ident in the file.

**Add → Bilusocn zone.** A zone number from 1 to 123. Zones are transmit-only. They are never registered with the hub's poll list. The phone sends `433fire` at the moment of the cue. Each zone has 12 cues in the grid, which is what the Bilusocn packet can address.

Each native card shows online/offline (8-second window), battery percent (the receiver's 0–256 level scaled), firmware, board version, cue-board count, fire duration, link success, latency, and a continuity grid. Cues that belong to the loaded show are marked on that grid. The card menu can **refresh config** (`rxcfg <ident>`, which updates board count, fire duration, and firmware from the receiver) or **remove** the ident (`forget`, and it is dropped from the phone's saved set). A Bilusocn card can be removed; there is no telemetry to show.

An ident the hub reports that you did not add still appears, marked as not registered, with an action to register it.

## Manual fire

A cue grid for one receiver or one 433 zone at a time. Chips across the top switch the target; a dot on the chip is green when that receiver is online. Bilusocn zones are listed as "Zone N".

The grid is live only when all of these are true:

* The WebSocket is open and a `gpio_status` has arrived.
* No show is loaded. Unload first. A loaded sequence counts as a loaded show; use the step button on the Show tab for those cues.
* Arm closed, start closed, manual closed.

Otherwise a banner says which gate is shut (`Arm switch is off`, `Unload the show to use manual fire`, …). A tap sends `fire <ident> <target−1>` for a native receiver, or `433fire >>…:8<<` for a zone. The 433 packet matches the daemon's Bilusocn encoder, eight repetitions. Zones above 123 cannot be encoded.

## Hub settings

The gear in the status bar.

| Section | What it does |
|---------|----------------|
| Network, Wi-Fi channel, hub firmware, nRF channel | From `/api/info` and the latest status tick. |
| **Disconnect / find another hub** | Drops the app's Wi-Fi join request and returns to the connect screen. The Omni keeps broadcasting. |
| Hub Wi-Fi network | Shows the stored SSID (and whether it is still the default) and whether the password is still the default. The password itself is never sent back. **Save** sends `wifi_set` with a changed name and/or a new password (8–63 characters; leave the password blank to keep the current one). **Reset to defaults** sends `wifi_reset`. Either one applies on the next power-up; the sheet says when a reboot is still pending. |
| Console | A scrolling log of lines the app sent and lines the hub sent, with timestamps. The same view the laptop's debug log is for a USB dongle. |

## What the app does not do

The laptop host app is still where a show is written.

* No show editor, inventory, racks, catalog, or audio playback. Export from the Console, import here.
* No receiver OTA, no dongle firmware update, and no `SETID`. Identity and flashing stay on USB. See [Flashing an Omni](Flashing-an-Omni).
* No GPIO overrides. The switches on the host module are the interlock.
* No cloud sync and no copy of the SQLite database. Shows on the phone are the JSON files you imported.
* Soundtrack playback is outside the app. Native cues do not need the phone after the start time has been accepted; 433 MHz cues do.

## Command reference

The app sends the same commands as `BYHProtocolHandler`, with the same timings. Positions on the wire are 0-based; the UI is 1-based. Times in `showloadn` are milliseconds from show t = 0. `showstart` and `msync` use epoch milliseconds.

| Command | When |
|---------|------|
| `msync 0 <epochMs>` | On connect, and again just before a show start. |
| `sync <ident> 0 1` | Register a receiver so the hub polls it. |
| `forget <ident>` | Stop polling a receiver. |
| `rxcfg <ident>` | Ask the receiver for its config. |
| `startload <ident> <cueCount> <showId>` | Begin a preload. |
| `showloadn <ident> <n> <t> <target0> … <repeat>` | Up to 6 cues. Repeat is 2. |
| `showstart <ident> <epochMs> 0 <showId> <repeat>` | Arm the preloaded schedule. Repeat is 5 or 6. |
| `play` / `pause` / `stop <ident> 0 <repeat>` | Show run control. Repeat is 5. |
| `reset <ident> 0` | Drop a loaded schedule. |
| `fire <ident> <target0>` | One native cue. Manual fire and sequence steps. |
| `433fire >>bits:8<<` | One Bilusocn cue. |
| `wifi_get`, `wifi_set {…}`, `wifi_reset` | Hub Wi-Fi settings. |
| `{daemon_act, web_act_state, tx_active, show_load_state, show_run_state, error_state, arm_state}` | Host-module status pixels, about once a second. |

Inbound lines the app acts on: the once-a-second status object, `rxupd`, `rxcfg`, `gpio_status` (including `inputs`), `wifi_cfg`, `hello`, and `hub_warn`. Other text (`C+`, `CV`, `ERR`) is kept in the console log.

Constants, so a show started here matches one started on the laptop:

| Constant | Value |
|----------|-------|
| Show lead-in | 25 s |
| Abort if not `startReady` | inside the last 10 s of that lead-in |
| Load timeout | 60 s, resend every 5 s |
| Gap between commands | 30 ms |
| Receiver "online" | last contact under 8 s ago |
| Dongle "silent" | no status tick for 3 s |
| Step-button lockout | 400 ms |
| Bind listen | 15 s |
| Battery warning | under 20% |

## Related

* [Omni host dongle](Omni-Host-Dongle) — the host module, the hub switch, the buttons, and the laptop wireless link.
* [BYH Omni](BYH-Omni) — the board and the three boot roles.
* [Show lifecycle](Show-Lifecycle) — the same load / start / pause story on the laptop.
* [Wire protocol reference](Wire-Protocol-Reference) — the full command catalog.
* [UI: Console](UI-Console-Page) — **Export to app**, which produces the file this app imports.
