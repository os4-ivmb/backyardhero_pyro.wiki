# Daemon command reference

The daemon receives commands from **`$BYH_RUN_DIR/d_cmd/*.json`** (default `/tmp/d_cmd`). A `watchfiles` watcher wakes it on every new file; without `watchfiles` it polls every **50 ms**. It skips dotfiles and `*.tmp`, and the API writes each file under a temp name and then renames it into place, so the daemon never reads half a file. Each file is one command — a single JSON object. The web app's `/api/system/cmd_daemon` route is the standard way to drop these. That route allowlists `type` and checks the body; it does not write arbitrary JSON. `db_query` is rejected with 403. The file name is `<epoch-ms>-<uuid>.json` so two commands in the same millisecond do not overwrite each other. A 200 means the file was written, not that the daemon has run it. The route stamps every command with a `cmd_id` (or keeps one you send) and returns it. The daemon echoes it on `state.last_command_ack` (`{cmd_id, type, ts}`) once it has consumed the file.

```bash
echo '{"type":"reload_receivers"}' > /tmp/d_cmd/$(date +%s%N).json
```

(works fine from inside the container if you want to test directly).

The daemon reads and deletes the file, dispatches by `type`, and runs the matching handler. Long commands (`receiver_usb_start`, `load_show`, `unload_show`, `sync_test_start`, `reload_receivers`, `ota_flash_start`, `dongle_flash_start`, and `fetch_receiver_config` with no `ident`) go to a one-at-a-time **slow lane**, so `stop_show`, `abort_show_load` and `manual_fire` never wait behind them. A second `load_show` while one is queued or running is refused. Unknown types are logged and ignored. All values not marked optional are required.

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

Stop the running schedule. Always honored, including on a show paused from the box switch. Clears the delegate wait. Sends `stop` to every nRF receiver right away, then again at +0.3 s and +1.0 s. Receivers that still report `playing` 2 s later are named in an error.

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

### `sync_test_start`

Run a [sync test](UI-Console-Page#sync-test): a blank show with beat flashes and a click track, loaded and started like any other show. Runs on the slow lane. Needs no switches.

```json
{ "type": "sync_test_start", "id": 42, "duration_s": 60, "offset_ms": 0 }
```

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | The staged show the offset is for. Its cues are not read. |
| `duration_s` | number | At most 60. |
| `offset_ms` | number | Optional. Audio offset to begin with. |

Refused, with the reason in the error stream, while any connected receiver holds a show, a cue is switched on by hand, a firmware update is running, or no receiver can take part. `fw_state.sync_test` holds the running test as `test`, or the reason one can't start as `problem`. Receivers know the blank show as ID 16383, which `loaded_show_id` also reports during a test.

`load_show`, `start_show`, `pause_show` and `manual_fire` do nothing during a test.

### `sync_test_offset`

Move the click track during a test. The daemon does not save the offset; the Console does when the test ends.

```json
{ "type": "sync_test_offset", "offset_ms": 50 }
```

### `sync_test_stop`

Stop the test and unload the receivers.

```json
{ "type": "sync_test_stop" }
```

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

### `sequence_run`

Heartbeat from the manual-sequence console while its fire key is live. Repeated about every 2 s.

```json
{ "type": "sequence_run", "active": true }
```

While the last `active: true` is under 5 s old and arm, start and manual fire are all on, the dongle's run LED shows RUNNING. `active: false`, or letting it expire, returns the LED to the manual-fire indication. The steps themselves are fired with `manual_fire`.

### `delegate_launch`

Toggle the delegate-to-client flag.

```json
{ "type": "delegate_launch", "do_it": true }
```

When `do_it = false`, clicking Launch in the UI starts the show immediately without waiting for hardware confirmation.

### `schedule`

Override the current schedule (debug; rare).

```json
{ "type": "schedule", "schedule": [] }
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

### Receiver selection

| Command | Fields | Meaning |
| --- | --- | --- |
| `set_receiver_scope` | `{ idents, show_id? }` | Array of nonempty ID strings, or null to clear. An empty array selects none. Optional integer show ID. |
| `set_receiver_ignored` | `{ ident, ignored }` | String ID and boolean. Changes host polling. Locked while scoped, loading or loaded. |

[Staging](Show-Lifecycle#phase-2-stage) can change the receiver scope for all clients on the same host. [Hide Ignored](UI-Receivers-Page#ignore-hide-or-disable) only changes the display.

### `fetch_receiver_config`

Request a `RECEIVER_CONFIG_RESPONSE` for one receiver, or broadcast to all.

```json
{ "type": "fetch_receiver_config", "ident": "RX146", "fire_duration_ms": 250 }
```

| Field | Type | Notes |
|-------|------|-------|
| `ident` | string\|null | If null/missing, broadcasts to all connected `BKYD_TS_24_1` receivers. |
| `fire_duration_ms` | int (50–5000), optional | If present, the receiver writes this to NVS before responding. |

The optional `tx_power_dbm` and `rx_gain` fields accept integers on supported radios.

Refused for `BILUSOCN_433_TX_ONLY` (no uplink) or offline receivers.

## OTA

### `ota_flash_start`

Receiver OTA job. The following examples show the core fields. In the source preview the [firmware job API](API-Reference#firmware) also supplies an `expected` record with product, version, radio, digest and job ID for transfer and [version confirmation](Subsystem-PC-Daemon#version-confirmation).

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

Refused if the dongle link is `wireless` (receiver OTA needs USB), a show is loaded, the system is armed, the receiver is unknown, offline, or `BILUSOCN_433_TX_ONLY`, or the image file is unreadable. The image must also be a valid ESP32 app image whose descriptor `project_name` matches the receiver's board type: `os4_receiver` for a dedicated receiver, `byh_omni` for an Omni. The source preview requires a known product for this job.

### `ota_flash_abort`

Abort an in-flight OTA flash.

```json
{ "type": "ota_flash_abort" }
```

## RF

### Radio capabilities and tracing

These are the input checks in `cmd_daemon.js`. Availability depends on the connected board, radio and firmware. A question mark marks an optional field.

| Command | Fields | Meaning |
| --- | --- | --- |
| `set_rf_trace` | `{ level }` | Trace level 0, 1 or 2. |
| `set_dongle_radio_power` | `{ tx_power_dbm?, rx_gain? }` | At least one integer. TX −18 to 0, gain 0 to 31. |
| `set_radio_power_cap` | `{ cap_dbm }` | System cap, integer −18 to −3. |
| `provision_dongle_key` | No extra fields | USB only. The daemon reads the key locally. |
| `stage_rf_settings` | `{ channel, profile }` | Pending RF settings. Channel 0–100, profile 0–3, both integers. |
| `commit_rf_switch` | `{ delay_ms?, force? }` | Optional integer delay 600–10000 ms and boolean flag. |
| `cancel_rf_stage` | No extra fields | Discard the pending RF change. |

The daemon timestamps trace records on receipt. `$BYH_DATA_DIR/log/rf_trace.log` rotates to `.1` at 8 MiB. See [API reference](API-Reference) for the log endpoints.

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

Read effective values from `fw_state.settings`. UI fallback values apply while the host value is missing.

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
| `timeout_ms` | number | UI minimum 1000 ms. Fallback 30000 ms. |

### `set_command_response_timeout`

Set the per-command response window on the dongle.

```json
{ "type": "set_command_response_timeout", "timeout_ms": 100 }
```

| Field | Type | Notes |
|-------|------|-------|
| `timeout_ms` | number | UI minimum 25 ms, fallback 100 ms. The daemon starts at 50 ms. |

### `set_clock_sync_interval`

Set the dongle's clock-sync poll cadence.

```json
{ "type": "set_clock_sync_interval", "interval_ms": 2000 }
```

| Field | Type | Notes |
|-------|------|-------|
| `interval_ms` | number | UI minimum 100 ms, fallback 200 ms. The daemon starts at 2000 ms. |

### `set_debug_mode`

Toggle debug verbosity on both daemon and dongle.

```json
{ "type": "set_debug_mode", "debug_mode": 1 }
```

| Field | Type | Notes |
|-------|------|-------|
| `debug_mode` | int (0 or 1) | |

### `set_rf433_repeat`

The numeric field `repeat_ct` applies to 433 MHz. The daemon clamps the count to 1–10 and defaults to 8.

### `select_serial`

Reconfigure the serial bridge: a different USB port, or a switch between USB and an Omni hub over Wi-Fi.

```json
{ "type": "select_serial", "device": "/dev/tty.usbmodem01", "baud": 115200 }
```

```json
{ "type": "select_serial", "device": "/dev/tty.usbmodem01", "baud": 115200, "link": "wireless", "host": "192.17.76.1" }
```

| Field | Type | Notes |
|-------|------|-------|
| `device` | string | Port path. Still required with `link: wireless`, and kept for switching back. |
| `baud` | int | Always 115200. |
| `link` | string, optional | `usb` (default) or `wireless`. |
| `host` | string | Required for `wireless`: hub IPv4 or hostname, no scheme or port. Usually `192.17.76.1`. |

The bridge's reply shows up as `settings.rf.link_error` when the hub can't be reached. See [Omni host dongle](Omni-Host-Dongle).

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

The [Flash panel](UI-Settings-Page#flash) tracks the base job. `mode` is `app` or `full`. `files` maps a flash offset to a staged path inside the daemon's filesystem (written by `/api/system/dongle_flash` under `/tmp/ota_staging`). Refused while a show is loaded, the system is armed, or a receiver OTA is in flight.

```json
{ "type": "dongle_flash_start", "mode": "app", "files": { "65536": "/tmp/ota_staging/job/os4_dongle_v29.bin" } }
```

```json
{ "type": "dongle_flash_continue", "port": "/dev/tty.usbmodem01" }
```

`file_names` (optional, `{offset: name}`) gives display names. The daemon reads each file and sends it to the bridge as base64. `dongle_flash_continue` takes an optional `port` for when the dongle came back on a different one after a manual BOOT+RESET. Progress is published as `dongle_ota`.

`db_query` used to run raw SQL from this drop box. It is gone. `/api/system/cmd_daemon` returns 403 if a client still sends it.

### Internal jobs

These types enter the command directory from the desktop supervisor or firmware job handlers. They are separate from the generic `cmd_daemon` allowlist.

| Type | Source and purpose |
| --- | --- |
| `resync_dongle` | After sleep, the desktop supervisor requests clock synchronization and receiver registration on the existing link. |
| `receiver_usb_start` | Source preview [wired receiver job](API-Reference#firmware). The daemon checks the expected job ID, queues the work on the slow lane and publishes `fw_state.receiver_usb`. |
| `receiver_usb_abort` | Requests cancellation only for the matching active job ID. |

## State the daemon publishes (not commands)

The daemon publishes a JSON snapshot to `$BYH_DATA_DIR/state`. The WebSocket server also gets datagrams via `$BYH_RUN_DIR/byh_state.sock` on Unix or loopback UDP port 8091 on Windows. See [State publishing](Subsystem-PC-Daemon#state-publishing).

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
| `receivers` | Per-receiver dict (label, type, cues, status). The WS server sends static config separately as `_rcfg`. |
| `ota` | Receiver OTA job snapshot. |
| `dongle_ota` | Dongle USB flash job snapshot. |
| `gpio` | `effective` / `hardware` / `overrides` switch states, plus Omni header `inputs` and `stepPress`. |
| `dongle_fw_version`, `dongle_board_type`, `dongle_cmd_queue` | Dongle identity and queue depth/capacity. |
| `last_command_ack` | `{cmd_id, type, ts}` of the last consumed command. |
| `settings` | LED brightness, timeouts, RF info (`link`, `hub_host`, `link_error`, channel), last scan summary. |
