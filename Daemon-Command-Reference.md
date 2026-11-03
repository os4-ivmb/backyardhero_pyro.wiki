# Daemon command reference

The daemon receives commands by polling **`$BYH_RUN_DIR/d_cmd/*.json`** (default `/tmp/d_cmd`) every **50 ms**. Each file is one command — a single JSON object. The web app's `/api/system/cmd_daemon` route is the standard way to drop these. That route allowlists `type` and checks the body; it does not write arbitrary JSON. `db_query` is rejected with 403. The file name is `<epoch-ms>-<uuid>.json` so two commands in the same millisecond do not overwrite each other. A 200 means the file was written. If the body includes `cmd_id`, the daemon echoes it on `state.last_command_ack` once it has consumed the file.

```bash
echo '{"type":"reload_receivers"}' > /tmp/d_cmd/$(date +%s%N).json
```

(works fine from inside the container if you want to test directly).

The daemon reads, deletes the file, dispatches by `type`, and runs the matching handler. Unknown types are logged and ignored. All values not marked optional are required.

## Show lifecycle

### `load_show`

Load a show from SQLite onto the receivers.

```json
{ "type": "load_show", "id": 42 }
```

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | The `Show.id`. |

Side effects: starts `BYHProtocolHandler.load_show(id)`. Sets `LOAD_STATE` to `LOADING`, then `LOADED` once all async receivers report `loadComplete`.

### `unload_show`

Clear the loaded show from receivers and local state.

```json
{ "type": "unload_show" }
```

### `start_show`

Begin running the loaded schedule. Subject to delegate-to-client (DSTC) gating.

```json
{ "type": "start_show" }
```

If `delegate_start_to_client` is on (default) and not currently waiting for client start: enters `DELEGATE_WAIT`.
If already waiting: actually begins `run_show` via `start_schedule(from_delegate=True)`.

### `stop_show`

Stop the running schedule. Sends `stop` to all receivers.

```json
{ "type": "stop_show" }
```

### `pause_show`

Pause the running schedule. In delegate mode also sets `waiting_for_client_start`.

```json
{ "type": "pause_show" }
```

### `abort_show_load`

Cancel a load that is waiting on receivers to report `loadComplete`. Ignored if nothing is loading.

```json
{ "type": "abort_show_load" }
```

The Console's Cancel button during load sends this.

### `manual_fire`

Fire one cue immediately. The daemon still requires the arm switch, the start switch, and the manual-fire switch.

```json
{ "type": "manual_fire", "data": { "zone": "RX146", "target": 1, "kind": "native" } }
```

| Field | Type | Notes |
|-------|------|-------|
| `data.zone` | string | Receiver ident, or a Bilusocn zone number as a string. |
| `data.target` | int | 1-based cue number. |
| `data.kind` | string, optional | `native` or `bilusocn`. Selects which daemon path fires the cue. |

### `delegate_launch`

Toggle the delegate-to-client flag.

```json
{ "type": "delegate_launch", "do_it": true }
```

When `do_it = false`, clicking Launch in the UI starts the show immediately without waiting for hardware confirmation.

### `schedule`

Override the current schedule (debug; rare).

```json
{ "type": "schedule", "schedule": [ ... ] }
```

### `stop_schedule`

Same as `stop_show`.

```json
{ "type": "stop_schedule" }
```

## Receivers

### `reload_receivers`

Re-read the `Receivers` table; reconcile the dongle's poll list (`forget` removed; `sync` new).

```json
{ "type": "reload_receivers" }
```

Refused while a show is loaded (silently — the UI gates this with the unlock button).

### `retry_receiver`

Re-send `sync` to one receiver.

```json
{ "type": "retry_receiver", "ident": "RX146" }
```

### `fetch_receiver_config`

Request a `RECEIVER_CONFIG_RESPONSE` for one receiver, or broadcast to all.

```json
{ "type": "fetch_receiver_config", "ident": "RX146", "fire_duration_ms": 250 }
```

| Field | Type | Notes |
|-------|------|-------|
| `ident` | string\|null | If null/missing, broadcasts to all connected `BKYD_TS_24_1` receivers. |
| `fire_duration_ms` | int (50–5000), optional | If present, the receiver writes this to NVS before responding. |

Refused for `BILUSOCN_433_TX_ONLY` (no uplink) or offline receivers.

## OTA

### `ota_flash_start`

Begin OTA flash for one receiver.

```json
{
  "type": "ota_flash_start",
  "ident": "RX146",
  "image_path": "/tmp/ota_staging/os4_receiver_v25.bin",
  "rate": 2
}
```

| Field | Type | Notes |
|-------|------|-------|
| `ident` | string | Target receiver. |
| `image_path` | string | Path to the .bin file inside the container. The Next.js handler stages this. |
| `rate` | int (0–2) | 0 = 250 kbps, 1 = 1 Mbps, 2 = 2 Mbps. |

Refused if a show is loaded, the system is armed, the receiver is offline, the receiver is `BILUSOCN_433_TX_ONLY`, or the image file is unreadable.

### `ota_flash_abort`

Abort an in-flight OTA flash.

```json
{ "type": "ota_flash_abort" }
```

## RF

### `set_rf_channel`

Hot-swap the dongle's RF channel.

```json
{ "type": "set_rf_channel", "channel": 76 }
```

| Field | Type | Notes |
|-------|------|-------|
| `channel` | int (0–125) | The new channel. |

Refused if a show is loaded or the system is armed (mid-show channel changes would deafen all receivers — they don't auto-rediscover the channel).

### `scan_radio`

Trigger an RF spectrum scan.

```json
{ "type": "scan_radio", "passes": 10, "ch_start": 0, "ch_end": 125 }
```

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| `passes` | int | 10 | Capped at 50 by the dongle. |
| `ch_start` | int | 0 | |
| `ch_end` | int | 125 | |

Refused if a show is loaded or armed (the scan blocks RF for ~250 ms – 1 s).

## Settings

### `set_brightness`

Set the dongle's LED brightness.

```json
{ "type": "set_brightness", "brightness": 50 }
```

| Field | Type | Notes |
|-------|------|-------|
| `brightness` | int (1–100) | 0 is silently bumped to 1. |

### `set_receiver_timeout`

Set the dongle's "no contact = offline" threshold.

```json
{ "type": "set_receiver_timeout", "timeout_ms": 30000 }
```

| Field | Type | Notes |
|-------|------|-------|
| `timeout_ms` | int (60000–21600000) | Default 30000. Clamped by the dongle. |

### `set_command_response_timeout`

Set the per-command response window on the dongle.

```json
{ "type": "set_command_response_timeout", "timeout_ms": 100 }
```

| Field | Type | Notes |
|-------|------|-------|
| `timeout_ms` | int (5–500) | Default 100. |

### `set_clock_sync_interval`

Set the dongle's clock-sync poll cadence.

```json
{ "type": "set_clock_sync_interval", "interval_ms": 2000 }
```

| Field | Type | Notes |
|-------|------|-------|
| `interval_ms` | int (50–30000) | Default 2000. |

### `set_debug_mode`

Toggle debug verbosity on both daemon and dongle.

```json
{ "type": "set_debug_mode", "debug_mode": 1 }
```

| Field | Type | Notes |
|-------|------|-------|
| `debug_mode` | int (0 or 1) | |

### `set_fire_repeat`

Set the per-cue fire-repeat count for 433 MHz cues.

```json
{ "type": "set_fire_repeat", "repeat_ct": 6 }
```

| Field | Type | Notes |
|-------|------|-------|
| `repeat_ct` | int | 0 is silently set to 6 (the default). |

### `select_serial`

Reconfigure the serial bridge to use a different port.

```json
{ "type": "select_serial", "device": "/dev/tty.usbmodem01", "baud": 115200 }
```

| Field | Type | Notes |
|-------|------|-------|
| `device` | string | New port path. |
| `baud` | int | Always 115200. |

## Debug / raw

### `serial`

Send a raw serial line to the dongle. Mostly for low-level debugging.

```json
{ "type": "serial", "data": "scan 10 0 125" }
```

### `reboot_dongle`

Ask the dongle firmware to `esp_restart()`, then force the serial bridge to reopen the port.

```json
{ "type": "reboot_dongle" }
```

### `set_gpio_override`

Force one physical switch in software. `key` is `arm`, `switch` (start/stop), or `manfire`. `active: false` clears the override and returns that input to the real switch.

```json
{ "type": "set_gpio_override", "key": "arm", "active": true, "on": true }
```

The status bar shows an override strip while any override is active. This is a bench/service control.

### `dongle_flash_start` / `dongle_flash_continue` / `dongle_flash_abort`

Drive a USB flash of the dongle from the Debug tab. `mode` is `app` or `full`. `files` maps a flash offset to a path the bridge can read (staged by `/api/system/dongle_flash`). Refused while a show is loaded, the system is armed, or a receiver OTA is in flight.

```json
{ "type": "dongle_flash_start", "mode": "app", "files": { "65536": "/tmp/ota_staging/job/os4_dongle_v29.bin" } }
```

`db_query` used to run raw SQL from this drop box. It is gone. `/api/system/cmd_daemon` returns 403 if a client still sends it.

## State the daemon publishes (not commands)

Independent of the command interface, the daemon publishes a JSON state snapshot to `/data/state` (and to the WS server via `/tmp/byh_state.sock`). The full schema is documented in [Subsystem: PC daemon → State publishing](Subsystem-PC-Daemon#state-publishing).

Top-level keys consumed by the UI:

| Key | Meaning |
|-----|---------|
| `device_running` | Has the daemon seen serial traffic in the last 10 s? |
| `show_loaded`, `loaded_show_id`, `loaded_show_name` | Show load state. |
| `show_running` | Are any timer threads alive? |
| `device_is_armed`, `manual_fire_active`, `start_sw_active` | Switch states. |
| `fire_check_failures` | List of pre-fire check error strings. |
| `proto_handler_status` | Protocol handler's `Status` enum name. |
| `dstc`, `waiting_for_client_start` | Delegate-to-client state. |
| `sst` | Show start time (epoch ms). |
| `receivers` | Per-receiver dict (label, type, cues, status). |
| `ota` | OTA flash state snapshot. |
| `settings` | LED brightness, timeouts, RF info, last scan summary. |
