# Subsystem: Configuration

Configuration is two files. `host/config/systemcfg.json` is the git-tracked base (protocols, types, caps, default `system` block). `systemcfg.user.json` next to it is **not** git-tracked and holds only what the operator changed: dongle port and baud, per-protocol safety knobs, and `default_location`. Every reader deep-merges the user file on top of the base. The UI writes the user file; it does not rewrite the base. Everything else (shows, inventory, receivers) is in SQLite.

## Where the files live

| Install | Directory |
|---------|-----------|
| Docker / Pi | `host/config/`, mounted at `/config` |
| Desktop app | `BYH_CONFIG_DIR`: `~/Library/Application Support/Backyard Hero/config` (macOS) or `%APPDATA%\Backyard Hero\config` (Windows). The base file is copied from the bundle on first run. |

Every reader looks in `BYH_CONFIG_DIR` (default `/config`). The host-native bridge also falls back to the repo's `host/config`. The JS reader is `src/util/systemcfg.js` and the Python one is `pythings/pc_daemon/config_loader.py`.

## Schema

The base file, `host/config/systemcfg.json` (abridged):

```json
{
  "_README": "Git-tracked BASE config. Operator overrides ... live in systemcfg.user.json ...",
  "host_version": "0.30.27",
  "system": {
    "dongle_port": "/dev/tty.usbmodem01",
    "dongle_baud": 115200,
    "dongle_protocol": "BKYD_TS_HYBRID",
    "dongle_link": "usb",
    "dongle_hub_host": "192.17.76.1"
  },
  "protocols": {
    "BKYD_TS_HYBRID": {
      "label": "Backyard Hero v0.1",
      "config": {
        "min_battery_to_fire_pct": 30,
        "require_continuity": true,
        "show_end_grace_seconds": 5,
        "use_broadcast_control": false
      }
    }
  },
  "types": {
    "BILUSOCN_433_TX_ONLY": { "label": "Bilusocn 4ch", "isOneWay": true, "frequency": 0.4339, "...": "..." },
    "BKYD_TS_24_1": { "label": "BYH v0.2", "isOneWay": false, "frequency": 2.49, "...": "..." }
  },
  "caps": { "profile": "local", "hardware": true, "multiUser": false, "audioStore": "fs", "db": "sqlite" }
}
```

A typical `systemcfg.user.json`:

```json
{
  "system": {
    "dongle_port": "/dev/byh_dongle",
    "dongle_link": "usb",
    "hostAudio": { "enabled": true, "deviceId": "default", "deviceLatencyMs": 120 }
  },
  "protocols": { "BKYD_TS_HYBRID": { "config": { "min_battery_to_fire_pct": 40 } } },
  "default_location": { "lat": 40.0, "lng": -105.0, "zoom": 18 }
}
```

## Field-by-field

### Top level

- **`host_version`** (string): the host release, currently `"0.30.27"`. The release script (`deploy_host <version>`) writes it together with `host/desktop/package.json`. It tags the Docker image (`:v<version>`), names the desktop release, and is shown in the Settings version footer. In the desktop app, `BYH_HOST_VERSION` (the Electron app version) is what's reported.
- **`caps`**: deploy-profile flags. At runtime `/api/system/config` replaces them with the server's own `caps` (from `BYH_PROFILE`), so the file value is only a default.

### `system` block

- **`dongle_port`** (string): the dongle's serial path.
  - macOS: `/dev/tty.usbmodem01` (or `/dev/tty.usbmodem1101` etc.)
  - Linux / Pi: `/dev/byh_dongle` (the install script's udev symlink) or `/dev/ttyACM0`
  - Windows: `COM5` (or whatever Device Manager reports)
  If the port can't be opened, the bridge follows the dongle by USB vendor ID, so a stale value often still works.
- **`dongle_baud`** (number): fixed at `115200`.
- **`dongle_protocol`** (string): only `BKYD_TS_HYBRID` is supported.
- **`dongle_link`** (string): `usb` (default) or `wireless` (an [Omni hub](Omni-Host-Dongle) over Wi-Fi). Receiver OTA and dongle flashing need `usb`.
- **`dongle_hub_host`** (string): the hub's IPv4 or hostname, with no scheme or port. Default `192.17.76.1`. Only used when `dongle_link` is `wireless`.
- **`hostAudio`** (object, user file only): host-device show audio for the [audio player](System-Architecture#host-audio-player-python-docker-only). `enabled` (bool), `deviceId` (`"default"` or an ALSA device string from `/api/system/audio_devices`), `deviceLatencyMs` (start this many ms early to hide player startup). While it's enabled, the browser console mutes its own playback during a live show.

### `protocols` block

A map of available protocols. Each protocol has:
- **`label`**: name shown in the UI.
- **`config`**: runtime parameters the daemon re-reads on every `run_precheck`:
  - **`min_battery_to_fire_pct`** (0–100): receivers below this are rejected by precheck. Default 30.
  - **`require_continuity`** (bool): if true, every cue's continuity bit must be set before the show can run. The base file ships `true`.
  - **`show_end_grace_seconds`** (number): how long the host keeps the show "running" after the last cue's content ends, so audio and the cursor don't stop early. Base file ships `5`.
  - **`use_broadcast_control`** (bool): send one broadcast `bcast` frame before the per-receiver stop / pause / play / showstart fan-out. Needs a dongle that advertises the broadcast cap. Off by default until every receiver in the fleet has been bench-tested with no-ACK frames.

### `types` block

A map of receiver types. Each type advertises:
- **`label`** — human-readable name in the UI.
- **`supported_protocols`** — which protocols this type can speak.
- **`isOneWay`** — true for receivers without uplink (e.g. Bilusocn).
- **`checks`** — list of pre-fire checks the system can apply (`TX`, `CONTINUITY`, `MIN_POWER`).
- **`frequency`** — radio frequency in GHz (used for UI display).
- **`canTransmit`** — whether the type can transmit back to the dongle (false for one-way).
- **`addressable`** — whether the type has an addressable identity (false for broadcast-only systems).
- **`capabilties`** [sic, typo preserved] — feature flags the UI uses to show/hide controls. `CONTINUITY`, `POWER`, `MESH`, `PRELOAD`, `SYNC`.

## Editing

Change the dongle connection, host audio, safety knobs and default map location from the UI. Those land in `systemcfg.user.json`. The writer keeps only `system`, `default_location` and each protocol's `config` block, and drops everything else. Edit the base `systemcfg.json` only for what the UI doesn't own (`types`, `caps`, `host_version`).

- **`system.dongle_port` / `dongle_link` / `dongle_hub_host`**: take effect right away. Settings → Base → Connection saves them and also posts `select_serial`, so the bridge switches without a restart. The bridge also reads them at startup, so its first open goes to the right device.
- **`system.hostAudio`**: the audio player re-reads it for each show.
- **`protocols.<x>.config.*`** — re-read on every `run_precheck`. No restart needed.
- **`types.*`** — live in the base file. The UI does not modify them.

`GET /api/system/config` returns the merge plus the live `Receivers` table. `POST` writes the user subset only.

## The legacy `receivers` block

Old configs had a block like this:

```json
{
  "receivers": {
    "RX161": { "label": "Main Receiver", "type": "BKYD_TS_24_1", "cues": { "RX161": [1,2,3,4,5,6,7,8] } },
    "BSC1": { "label": "Bilusocn 1", "type": "BILUSOCN_433_TX_ONLY", "cues": { "1": [1,2,3,4] } }
  }
}
```

This is the **legacy format** from before the `Receivers` SQL table existed. It's only used to **seed** the SQL table the very first time the database is empty (`seedReceiversFromSystemCfgIfEmpty()` in `sqldb.js`). After that:
- All edits go through the UI (which writes to `Receivers`).
- `POST /api/system/config` strips this block.
- Adding a receiver to the file by hand has no effect on a database that already has any rows.

To bulk-import receivers on a fresh start, add the block to `systemcfg.json`, delete `backyardhero.db`, and start the system. The seed runs once. Bilusocn zones are no longer receiver rows; they're stored on each show (`show_receivers` entries with `kind: "bilusocn"`).

## Files in this directory

| File | Purpose |
|------|---------|
| `systemcfg.json` | Git-tracked base. Protocols, types, caps, default `system` block. |
| `systemcfg.user.json` | Operator overrides. Created by the UI and the install script. Not in git. |



## Other configurable knobs (not in this file)

These live in the SQL `Receivers` table or the daemon's settings file (`$BYH_DATA_DIR/leddata`) and are edited from the UI:

- **LED brightness** — `Settings → Base → Brightness`.
- **Fire repetition count** — `Settings → Base → Transmit repetition`. How many times to send each `433fire` to overcome 433 MHz noise.
- **Receiver inactivity timeout** — `Settings → Debug → Daemon → Receiver timeout`. The dongle's "no contact = offline" threshold (default 30 s).
- **Command response timeout** — `Settings → Debug → Daemon → Response timeout`.
- **Clock sync interval** — `Settings → Debug → Daemon → Clock sync`. Default 2000 ms.
- **Debug mode** — `Settings → Base → Debug mode`. Enables verbose logging on both daemon and dongle.
- **Per-receiver fire duration** — `Receivers → (edit)` and `Settings → Receivers → Broadcast`. Default 1000 ms; range 50–5000 ms.
- **Default map location** — `Settings → Show config → Default location`. Top-level `default_location` in the user overrides, not a `show` block. Used as the initial center of the spatial layout map for new shows.
