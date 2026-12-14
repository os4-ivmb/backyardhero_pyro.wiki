# Subsystem: PC daemon

`host/pythings/pc_daemon/pc_daemon.py` is the Python process that:

- Holds the only TCP connection to the [serial bridge](Subsystem-TCP-Serial-Bridge), and through it the dongle (USB or an Omni hub over Wi-Fi).
- Reads show data and receiver definitions from SQLite.
- Loads shows onto receivers and runs the show schedule.
- Runs receiver OTA and dongle USB flashes.
- Publishes a JSON state snapshot for the WS server and the browser.

There is exactly **one** instance per install. In Docker it runs under supervisord as the `firework-daemon` program, as the unprivileged `node` user. In the desktop app it is the `daemon` service under the Electron supervisor.

## Runtime paths

All paths come from three env-overridable base dirs. The defaults are the container paths; the desktop app points them at per-user dirs.

| Env | Default | Used for |
|-----|---------|----------|
| `BYH_DATA_DIR` | `/data` | `backyardhero.db`, `state`, `byh_show_state`, `last_scan.json`, `host_preferences.json`, `ledstate`, `log/daemon.err` |
| `BYH_CONFIG_DIR` | `/config` | `systemcfg.json` + `systemcfg.user.json` |
| `BYH_RUN_DIR` | `/tmp` | `d_cmd/`, `fw_cursor`, `byh_state.sock` |
| `BYH_BRIDGE_HOST` / `BYH_BRIDGE_PORT` | `host.docker.internal` / `9000` | Serial bridge |
| `BYH_FLASH_HOST` / `BYH_FLASH_PORT` | `host.docker.internal` / `9001` | Bridge flash server |

## Threads

`FireworkDaemon.run()` starts:

| Thread | What it does |
|--------|--------------|
| `poll_command_dir` | Reads JSON command files from `$BYH_RUN_DIR/d_cmd/`. Wakes when `watch_command_dir` signals a change, and otherwise polls every 50 ms. Deletes each file and calls `handle_command`. Records `last_command_ack` (`{cmd_id, type, ts}`) so the UI can clear its "pending" spinner. |
| `watch_command_dir` | `watchfiles` watcher that wakes the poller immediately. Without `watchfiles`, intake is plain 50 ms polling. |
| `slow_lane_worker` | Runs long commands one at a time (`receiver_usb_start`, `load_show`, `unload_show`, `reload_receivers`, `ota_flash_start`, `dongle_flash_start`, and `fetch_receiver_config` with no ident), so stop, abort and manual fire never wait behind them. A second `load_show` while one is queued or running is refused. |
| `read_from_tcp` | Reads lines from the bridge. Handles bridge control replies and events (`tcpstatus`, `serial_event`, `bridge_event`), `gpio` status, and passes the rest to the protocol handler. |
| `monitor_switch` | At 10 Hz, reads start/stop, arm and manual-fire from `gpio_handler` (fed by the dongle's `gpio_status`) and enforces the interlocks. Also drives the run LED for sequence shows. |
| `state_flusher` | Turns state-dirty signals into snapshot pushes. See [State publishing](#state-publishing). |
| `run_show` worker | Started on demand by `start_schedule`. Runs precheck → start handshake → countdown → schedule. |

### Background receiver updates

In the source preview, the metadata writer queues updates including board type and radio outside the status reader. It merges pending changes for the same board, drops stale work from replaced handlers and reports a backlog error at the limit of 256 distinct pending receivers.

## Command intake

The web app's `POST /api/system/cmd_daemon` validates the body and writes it to `d_cmd/<ts>-<id>.json`. `handle_command(cmd)` dispatches on `cmd['type']`:

| Type | Body | Effect |
|------|------|--------|
| `serial` | `{ data }` | Send `data` straight to the dongle (debug). |
| `manual_fire` | `{ data: { zone, target, kind? } }` | Fire one cue. Needs arm + start + manual-fire. `kind` is `native` or `bilusocn`. |
| `sequence_run` | `{ active }` | Heartbeat from the [sequence console](UI-Console-Page#sequence-shows). While it is fresh (5 s TTL) and every manual-fire gate is on, the dongle's run LED shows RUNNING. |
| `delegate_launch` | `{ do_it }` | Toggle `delegate_start_to_client`. |
| `start_show` | — | Start the loaded schedule. In delegate mode, only while waiting for the client. |
| `stop_show` | — | Always honored, including on a paused show. Clears the delegate wait and stops. |
| `pause_show` | — | In delegate mode: pause and enter `DELEGATE_WAIT`. |
| `schedule` | `{ schedule: [...] }` | Replace the in-memory schedule (debug). |
| `stop_schedule` | — | Stop the schedule. |
| `load_show` | `{ id }` | Load a show onto the receivers (slow lane). |
| `abort_show_load` | — | Drop a queued load and cancel one that is waiting on `loadComplete`. |
| `unload_show` | — | Reset receivers and clear local show state. |
| `select_serial` | `{ device, baud, link?, host? }` | Switch the bridge to another port, or between `usb` and `wireless`. |
| `reboot_dongle` | — | Send `reboot`, then reissue `config_serial` so the bridge drops a stale handle. |
| `set_brightness` | `{ brightness }` | Dongle LED brightness. |
| `set_receiver_timeout` | `{ timeout_ms }` | Dongle "no RX ⇒ offline" threshold. |
| `set_command_response_timeout` | `{ timeout_ms }` | Dongle per-command response timeout. |
| `set_clock_sync_interval` | `{ interval_ms }` | Dongle clock-sync cadence. The dongle clamps it and reports the value it used. |
| `set_debug_mode` | `{ debug_mode }` | Dongle debug verbosity. |
| `set_rf433_repeat` | `{ repeat_ct }` | 433 MHz repeat count, clamped to 1–10, default 8. |
| `set_gpio_override` | `{ key, active, on }` | Software override for `arm`, `switch` or `manfire`. Memory only, never persisted. |
| `reload_receivers` | — | Re-read the `Receivers` table and reconcile the dongle's poll list. Refused while a show is loaded. |
| `retry_receiver` | `{ ident }` | Re-send `sync` for one receiver. |
| `set_receiver_scope` | `{ idents, show_id? }` | Array of nonempty ID strings, or null to clear. An empty array selects none. Optional integer show ID. |
| `set_receiver_ignored` | `{ ident, ignored }` | String ID and boolean. Changes host polling. Locked while scoped, loading or loaded. |
| `fetch_receiver_config` | `{ ident?, fire_duration_ms?, tx_power_dbm?, rx_gain? }` | Read or update one receiver or the group. The host stores results in `Receivers`. |
| `set_rf_trace` | `{ level }` | Trace level 0, 1 or 2. |
| `set_dongle_radio_power` | `{ tx_power_dbm?, rx_gain? }` | At least one integer. TX −18 to 0, gain 0 to 31. |
| `set_radio_power_cap` | `{ cap_dbm }` | System cap, integer −18 to −3. |
| `provision_dongle_key` | No extra fields | USB only. The daemon reads the key locally. |
| `stage_rf_settings` | `{ channel, profile }` | Pending RF settings. Channel 0–100, profile 0–3, both integers. |
| `commit_rf_switch` | `{ delay_ms?, force? }` | Optional integer delay 600–10000 ms and boolean flag. |
| `cancel_rf_stage` | No extra fields | Discard the pending RF change. |
| `set_rf_channel` | `{ channel }` (0–125) | Hot-swap the dongle channel. Refused while loaded or armed. |
| `ota_flash_start` | `{ ident, image_path, rate }` | Start a receiver OTA. Refused on a wireless link. |
| `ota_flash_abort` | — | Abort the OTA. |
| `dongle_flash_start` | `{ mode, files, file_names? }` | Start a USB dongle flash through the bridge. `mode` is `app` or `full`. |
| `dongle_flash_continue` | `{ port? }` | Resume after a manual BOOT+RESET. |
| `dongle_flash_abort` | — | Abort the dongle flash. |
| `scan_radio` | `{ passes, ch_start, ch_end }` | RF spectrum scan. Refused while loaded or armed. Full results go to `$BYH_DATA_DIR/last_scan.json`. |

`db_query` was removed; the API rejects it. Exact JSON shapes are in [Daemon command reference](Daemon-Command-Reference).

### Internal jobs

These types enter the command directory from the desktop supervisor or firmware job handlers. They are separate from the generic `cmd_daemon` allowlist.

| Type | Source and purpose |
| --- | --- |
| `resync_dongle` | After sleep, the desktop supervisor requests clock synchronization and receiver registration on the existing link. |
| `receiver_usb_start` | Source preview [wired receiver job](API-Reference#firmware). The daemon checks the expected job ID, queues the work on the slow lane and publishes `fw_state.receiver_usb`. |
| `receiver_usb_abort` | Requests cancellation only for the matching active job ID. |

## Bridge link

On connect the daemon sends `config_serial` with `system.dongle_port`, `dongle_baud`, `dongle_link` and `dongle_hub_host`, then resets its [command window](#command-window).

- `tcpstatus` replies update `link_error` and recreate the protocol handler. A running show is halted first, so nothing fires against a stale handler.
- `serial_event: reopened` means the dongle rebooted without the TCP session dropping. The daemon re-`msync`s the clock and re-registers receivers. Bursts within 2 s (`DONGLE_RESYNC_DEBOUNCE_S`) collapse into one resync.
- `bridge_event: tx_dropped` is written to the error log, so the operator knows a stop or fire may have been lost.

## BYHProtocolHandler

`protocol_handler/BYHProtocolHandler.py` holds most of the show logic.

### Receiver registration

On init and on `reload_receivers`:

1. Read every enabled row from `Receivers`.
2. Build the `receivers` dict keyed by ident: `{ label, type, cues, enabled, metadata, configuration_version, ... }`.
3. For each nRF receiver, send `sync <ident> 0 1` to add it to the dongle's TDMA poll list. Removed receivers are forgotten on the dongle.
4. Bilusocn 433 MHz zones are not rows. They are stored on each show (`show_receivers`) and added as ephemeral receivers at load time (`_materialize_show_bilusocn_receivers`), then cleared on unload.

### Command window

`protocol_handler/CommandWindow.py`. A dongle that sets bit 0 of `caps` in its status frame accepts `#<seq> ` prefixes and answers each with `K <seq> <result> <queue_depth>`. Results: 1 delivered, 0 not delivered, 2 dropped (queue full / scrubbed by STOP), 3 rejected.

The window keeps up to 16 commands in flight (2 s ack timeout), so loads go out at the dongle's real throughput instead of fixed sleeps. Priority commands (stop, pause, manual fire) skip the window. Older dongles fall back to bare lines with 30 ms spacing.

### Per-receiver telemetry

Each receiver has:

- **`status`**: live telemetry. Battery, `lmt`, `loadComplete`, `startReady`, `playing`, continuity, latency, `successPercent`, `fwVersion`, `boardVersion`, `numBoards`, `cuesAvailable`, `fireDurationMs`, `rxCaps`, `showId`, ...
- **`drift`**: latest host-vs-dongle clock offset.

`process_status_msg` merges the dongle's per-second aggregate `status`. `process_rxupd_msg` handles the per-receiver fast path. If the latency sample `x` is missing, the dongle failed to reach that receiver, so `lmt` is **not** advanced. That prevents a failing link from looking fresh.

`receiver_is_connected(ident)` is true when `now - lmt < 8000 ms` (`LATENCY_TO_CONSIDER_ONLINE_MS`).

### Loading a show

The daemon's `load_show(id)` refuses if the start switch is active or the show's `protocol` doesn't match. It then reads `display_payload` and `show_receivers`, turns the timeline into a firing array, saves that as `runtime_payload`, and calls the handler's `load_show`:

1. Add the show's Bilusocn zones as ephemeral receivers.
2. Resolve each `(zone, target)` to a device and annotate it with `device_id`, `type` and `async_fire` (true for everything except Bilusocn).
3. Group the async items by device. **Duplicate positions** on one device are collapsed, keeping the earliest, and a warning is written. A t=0 cue is clamped to 1 ms, because the receiver ignores time 0.
4. Send `startload <ident> <count> <show_id>` and then `showloadn <ident> <n> t1 p1 … [repeat]` frames of up to 6 cues each. Times are ms; positions are `target - 1`. With acks this is one windowed batch plus one retry of failed frames. A receiver whose `startload` failed gets its whole load again.
5. Set `load_waiting`. The load supervisor checks every 250 ms. It waits the longer of 3 seconds and twice the reported clock-sync interval (fallback 2000 ms) before retrying a quiet receiver. The limit is four attempts per receiver. The overall deadline is the greater of 60 seconds and 2 seconds per asynchronous target. A retry skips `startload` if the receiver already reports this `showId`.
6. When every async target reports `loadComplete` for this show, the state flips to `LOADED`.

`abort_show_load` sends `reset` to receivers that were part-way through a load.

### Running a show

`run_show()`:

1. **Precheck** (`run_precheck`). Re-reads `protocols.BKYD_TS_HYBRID.config` every time.
   - Battery: every cue's receiver must report `battery >= min_battery_to_fire_pct`.
   - Continuity (if `require_continuity`): bit `target-1` must be set in the receiver's two 64-bit `continuity` masks.
   - Any error aborts the start.
2. **Re-`msync` the dongle**, then wait 0.2 s. This fixes a dongle that rebooted unnoticed and has a boot-relative clock, where receivers would arm but never fire.
3. `show_start_time = now_ms + 25 s` (`SHOW_START_TIME_SECONDS`). All local waits use the **monotonic** clock, so a wall-clock step mid-show can't shift cues.
4. Clear any old `startReady`, then send `showstart <ident> <epoch_ms> 0 <showId> 6` (the last argument is the dongle's repeat count). If the dongle supports broadcast and `use_broadcast_control` is on, a `bcast` goes out first.
5. Wait for `startReady` from every preloaded receiver, re-sending to stragglers about every 6 s. If any are still not ready 10 s before T-0 (`ABORT_PRE_START_SECONDS`), abort and `stop_all`.
6. **Countdown:** `play <ident> 0 5` to every preloaded receiver every 3 s until T-0.
7. **Schedule loop**, anchored at T-0. For each item, wait until `elapsed >= startTime + pause_offset`, then `fire_item`. Native cues do nothing here, because the receiver fires them from its preload. Bilusocn cues send `433fire`. `fw_cursor` is written about once a second.
8. **Tail:** stay "running" until the latest `startTime + duration` across all cues, plus `show_end_grace_seconds` from the protocol config. Then go back to `LOADED`.

### Pause, resume, stop

- **Pause** (start switch off mid-show): `pause <ident> <stamp> 5` to the show's receivers. If the dongle has the timed-pause cap (`0x02`), the stamp is the synchronized pause time, so delivery delay doesn't become a permanent offset.
- **Resume:** if every show receiver also has `rxCaps & 0x02`, resume is scheduled 1.5 s plus 5 ms per receiver ahead (`RESUME_LEAD_S`). Receivers and host resume at the same show instant. Otherwise receivers resume when the command arrives.
- **Stop** (`stop_all`): independent of the show thread, so it works if `run_show` died. Optional broadcast, then a unicast `stop <ident> 0 5` to every nRF receiver at 5 ms spacing, repeated at +0.3 s and +1.0 s. Receivers still reporting `playing` 2 s later are named in an error. A stop from inside `run_show` is skipped if `stop_all` ran in the last 2 s.

### Sequence shows

Manual-sequence shows (`show_config.showType = "manual_sequence"`) never load or run on the daemon. The [console](UI-Console-Page#sequence-shows) fires each step's cues with `manual_fire`, either all at once or staggered by `intervalMs`, and keeps `sequence_run` alive for the run LED.

For hardware step buttons, the daemon tracks Omni header inputs 1–8 from `gpio_status.inputs` (Omni FW 34+). A press on inputs 5–8 increments `gpio.stepPress.seq`, with a 0.4 s lockout per input (`STEP_INPUT_LOCKOUT_S`). The UI binds and fires steps from that edge.

## OTA flash driver

`protocol_handler/OtaFlashDriver.py`, started by `start_ota_flash(ident, image_path, rate)`.

Refused if the link is wireless, a show is loaded, the system is armed, the receiver is unknown, offline, or a Bilusocn TX, or the image can't be read.

1. The host checks the image against the expected product and radio. Type 0 is the dedicated receiver, type 1 the Omni. The source preview also checks the staged file against the digest supplied with the job. See [Firmware API](API-Reference#firmware).
2. `flash_begin <ident> <size> <chunks> <crc32_hex> <rate>`. `rate` is 0 = 250k, 1 = 1M, 2 = 2M (default).
3. `flash_data` sends one chunk at a time with a 5 s acknowledgement timeout. The driver accepts advertised chunk sizes from 29 to 4096 bytes and defaults to 29.
4. Up to 12 attempts per chunk. Attempts 3, 6 and 9 send `flash_recover <idx> <level>` (0 REPLAY, 1 SOFT, 2 FULL). When a chunk's budget runs out, the driver rewinds to the receiver's `lastChunk + 1` and resumes, up to 6 times.
5. `flash_end`, then wait for `done`. The rejoin deadline is 33 s.
6. Wait for [version confirmation](#version-confirmation) after the transfer.

If the dongle is silent for 20 s mid-job, the driver assumes it rebooted and aborts cleanly.

## Dongle flash driver

`protocol_handler/DongleFlashDriver.py` passes `dongle_flash_*` commands to the bridge's HTTP flash server. It sends firmware as base64, polls `/flash_dongle/status` at about 5 Hz, and reflects it as `dongle_ota` in state. See [Flashing a dongle](Flashing-a-Dongle).

### Version confirmation

In the source preview, `protocol_handler/firmware_confirmation.py` checks a fresh report from the same target after transfer. Receiver OTA allows eight seconds and requests fresh configuration. The base driver allows twelve seconds. The expected board, radio and firmware version must agree. Reporting the same version as before cannot distinguish two builds. Missing or mismatched reports and same-version transfers end in an error with the update unconfirmed. Retain the job ID, expected version, reported version and message when reporting an issue.

## Host preferences

The source preview stores receiver scope and ignored IDs in `$BYH_DATA_DIR/host_preferences.json`, migrating legacy state where available. The browser keeps the selected show separately. See [Stage](Show-Lifecycle#phase-2-stage).

## State publishing

`update_state_file()` builds the snapshot. Main keys:

| Group | Keys |
|-------|------|
| Health | `device_running` (dongle heard in last 10 s), `device_found`, `device_address`, `daemon_lup` |
| Show | `show_loaded`, `loaded_show_name`, `loaded_show_id`, `show_running`, `sst`, `dstc`, `waiting_for_client_start` |
| Switches | `device_is_armed`, `manual_fire_active`, `start_sw_active`, `gpio` (`effective`, `hardware`, `overrides`, `inputs`, `stepPress`) |
| Errors | `fire_check_failures`, `proto_handler_errors`, `proto_handler_status`, `active_protocol` |
| Dongle | `dongle_cmd_queue` (`depth`, `capacity`), `dongle_clock_sync_interval_ms`, `dongle_backed_off_receivers`, `dongle_fw_version`, `dongle_board_type`, `dongle_board_type_reported`, `dongle_board_version` |
| Jobs | `ota`, `dongle_ota`, `receiver_usb`, `last_command_ack` |
| Receivers | `receivers` (per ident; the WS server splits config from live status) |
| Settings | `led_brightness`, `fire_repeat_ct`, `receiver_timeout_ms`, `command_response_timeout_ms`, `clock_sync_interval_ms`, `debug_mode`, `rf` (`addr`, `baud`, `link`, `hub_host`, `link_error`, `current_channel`, `scan_pending_since_ms`, `last_scan`) |

Delivery:

1. **Live updates** — coalesced over about 10 ms, via `$BYH_RUN_DIR/byh_state.sock` on Unix or loopback UDP port 8091 on Windows.
2. **File:** atomic write of `$BYH_DATA_DIR/state` (`mkstemp` + `os.replace`), at most every 1.5 s (`STATE_FILE_MIN_INTERVAL_S`) to limit SD-card wear. A show-state change or clean shutdown forces a write.
3. **Show-state marker:** `$BYH_DATA_DIR/byh_show_state` holds `idle`, `loaded` or `running`. On the Pi, `byh-timesync-guard.path` watches it and pauses `systemd-timesyncd` while a show is loaded or running, so the clock can't step mid-show.

## Configuration

`config_loader.load_system_config()` reads `systemcfg.json` with `systemcfg.user.json` laid over it. The daemon uses:

- `system.dongle_port`, `dongle_baud` (115200), `dongle_link` (`usb`/`wireless`), `dongle_hub_host`.
- `protocols.BKYD_TS_HYBRID.config`: `min_battery_to_fire_pct`, `require_continuity`, `show_end_grace_seconds`, `use_broadcast_control`. Re-read at every precheck.

The `Receivers` table is the **source of truth** for receivers. The legacy `receivers` block in `systemcfg.json` only seeds the table when the database is empty (`seedReceiversFromSystemCfgIfEmpty()` in `sqldb.js`). See [Configuration files](Subsystem-Config).
