# Subsystem: TCP-to-serial bridge

`host/tcp_serial_bridge/` holds the dongle link. `tcp_serial_bridge.py` exposes the dongle as a line-oriented TCP service on port **9000**. The same process also runs `flash_server.py`, an HTTP endpoint on port **9001** that flashes the dongle over USB. It runs **outside Docker** so it can open the host's USB devices.

| File | Role |
|------|------|
| `tcp_serial_bridge.py` | TCP :9000 ↔ dongle forwarder, auto-reconnect, control messages |
| `hub_link.py` | Stdlib-only WebSocket client for an [Omni hub](Omni-Host-Dongle) (the "wireless" link) |
| `flash_server.py` | HTTP :9001 flasher that pauses the forwarder, runs `esptool`, and resumes |
| `requirements.txt` | `pyserial`, `esptool>=4.9` |

## Why it exists

Docker Desktop on macOS and Windows runs the engine in a Linux VM with no easy USB passthrough. The bridge runs natively on the host instead. The daemon in the container connects to it at `host.docker.internal:9000`.

Who starts it depends on the install:

| Install | How the bridge starts | Daemon dials |
|---------|-----------------------|--------------|
| macOS Docker (`host/run/osx/start.sh`) | Background process from `tcp_serial_bridge/venv` | `host.docker.internal:9000` |
| Windows Docker (`host/run/windows/start.bat`) | Separate console window titled **BYH-Bridge** | `host.docker.internal:9000` |
| Raspberry Pi (`host/run/pi/start.sh`, via `byh-host.service`) | Background process, bound to the docker bridge gateway | `host.docker.internal:9000` |
| Desktop app (Electron) | `bridge` service under the app's supervisor | `127.0.0.1:9000` (`BYH_BRIDGE_HOST`) |
| Dev container (`supervisord.devcontainer.conf`) | Not started; `pythings/mock_bridge/mock_bridge.py` fakes a healthy dongle on :9000 | `127.0.0.1:9000` |

## What it does

```
    Container / desktop                  Host
   ┌──────────┐   TCP :9000 (lines)   ┌────────────────────┐   USB-CDC 115200
   │  daemon  │ ◄───────────────────► │ tcp_serial_bridge  │ ◄──────────────► dongle / Omni
   └──────────┘                       │                    │   or
        │        HTTP :9001           │   flash_server     │   ws://<hub>/ws ─► Omni hub (Wi-Fi)
        └───────────────────────────► │                    │
                                      └────────────────────┘
```

- One TCP server on port 9000, `listen(1)`. The daemon is the only client and keeps one persistent connection.
- Two threads per client: `serial_to_tcp` and `tcp_to_serial`. `serial_lock` serializes writes and closes on the USB handle.
- Traffic is **newline-delimited**. Each line from the daemon either is a JSON control message (starts with `{` and parses) or goes to the dongle unchanged.

## Bind address

Anything that reaches port 9000 can write raw commands to the dongle (`fire RX146 3`), so the bridge never binds `0.0.0.0`.

- Default: `127.0.0.1`. That works for Docker Desktop, where `host.docker.internal` forwards to the host loopback, and for the desktop app.
- On the Pi, `start.sh` sets `BYH_BRIDGE_BIND` to the docker bridge gateway (usually `172.17.0.1`). The container can reach it; Wi-Fi AP clients on `wlan0` cannot.

The flash server on 9001 uses the same `BYH_BRIDGE_BIND` address.

## Startup port selection

Before the daemon connects, the bridge reads the merged `system` block of `systemcfg.json` + `systemcfg.user.json`. It looks in `BYH_CONFIG_DIR`, then `/config`, then the repo's `host/config`. The first USB open goes to the right device instead of a hard-coded default.

Precedence for the port: `system.dongle_port` → `SERIAL_PORT` env → `/dev/tty.usbmodem01`. Baud: `system.dongle_baud` → `SERIAL_BAUD` → 115200. The link is `system.dongle_link` (`usb` or `wireless`, default `usb`). The hub host is `system.dongle_hub_host` (default `192.17.76.1`).

The desktop app also auto-detects the dongle at launch (Espressif VID `0x303A` first) and exports `SERIAL_PORT`.

## USB vs wireless link

The bridge has two mutually exclusive transports. A `config_serial` that changes `link` closes the old one before it opens the new one.

- **`usb`**: pyserial on the configured port.
- **`wireless`**: `hub_link.HubLink`, a stdlib RFC 6455 client. It checks `GET http://<host>/api/info` first, so a laptop on the wrong network gets a clear error rather than a hung socket. Then it upgrades to `ws://<host>/ws`. Each WebSocket message is one protocol line. The hub keeps at most two clients and evicts the older one. The bridge holds a connect lock so it never opens two sockets at once. If the hub sends nothing for a while, the bridge drops it and reconnects with the same backoff as USB.

Receiver OTA and dongle flashing still need USB. See [Omni host dongle](Omni-Host-Dongle).

## Auto-reconnect

The dongle reboots when its task watchdog fires or when the operator unplugs it. The bridge recovers on its own:

- Backoff from 1 s to 5 s (`RECONNECT_BACKOFF_S`, `RECONNECT_BACKOFF_MAX_S`). One log line per failure burst.
- **Port re-detection by VID.** After 3 consecutive failures (`PORT_REDETECT_AFTER_FAILURES`) it re-resolves the dongle by USB vendor ID with `devices/utils/dongle_flasher.resolve_dongle_port` and follows it to the new port. ESP32-S2 native USB-CDC often comes back on a new port, and on Windows it always gets a new COM number. Operator-triggered reconnects (`config_serial`) also fall back to the VID lookup.
- **Stale-handle watchdog.** The dongle sends a status frame about once a second. If an "open" handle delivers no bytes for 10 s (`SERIAL_SILENCE_TIMEOUT_S`), the bridge closes it, re-resolves the port, and reopens. This fixes the Windows sleep/resume case, where the handle survives suspend but never delivers data or raises.
- After any transparent reopen, the bridge sends `serial_event` (below). The daemon re-runs `msync` and re-registers receivers, so a loaded show still fires after a replug.

`devices/utils` is found via `BYH_DEVICES_UTILS_DIR` (set by the desktop app), `<repo>/devices/utils`, or a bundled copy. If it is missing, VID re-detection is disabled and the plain reconnect still works.

## Control messages (daemon → bridge)

### `config_serial`

```json
{ "type": "config_serial", "port": "/dev/tty.usbmodem01", "baud": 115200,
  "link": "usb", "host": "192.17.76.1" }
```

The daemon sends this right after connecting, from the `system` config. The Status bar's **Restart** action sends it again. `link` defaults to the current link, so older daemons that send only `port`/`baud` stay on USB.

Success (or hub-connect result):

```json
{ "tcpstatus": true,
  "serial_config": { "port": "...", "baud": 115200, "link": "usb", "host": "192.17.76.1" } }
```

On a hub failure, `tcpstatus` is `false` and an `error` string is included. A USB open failure replies:

```json
{ "type": "config_response", "error": "could not open port ..." }
```

### `get_status`

```json
{ "type": "get_status" }
```

```json
{ "type": "status_response", "connected": true,
  "config": { "port": "...", "baud": 115200, "link": "usb", "host": "192.17.76.1" } }
```

## Events (bridge → daemon)

The bridge sends these JSON lines alongside dongle traffic:

| Message | When | Daemon action |
|---------|------|---------------|
| `{"type":"serial_event","event":"reopened","port":"...","link":"usb"}` | The bridge reopened the transport without the TCP session dropping | Re-`msync`s the dongle clock and re-polls receivers |
| `{"type":"bridge_event","event":"tx_dropped","count":3,"reason":"hub offline"}` | Outbound lines were dropped because the link was down or a flash was running (rate-limited to 1/s) | Writes an error to the daemon error log, which shows in the UI |

Possible `reason`s: `dongle offline`, `dongle write error`, `dongle is being flashed`, `hub offline`, `hub write failed`.

## Read and write paths

**Read.** The USB reader polls `serial_conn.in_waiting` (1 ms idle poll) instead of blocking in `read(N)`. pyserial's `read(N)` with `timeout=1` can hold the lock for almost a second while it waits to fill the buffer, which stalled the write thread and slowed OTA to about 2 Hz. With polling, the lock is held for microseconds and OTA runs at radio speed: about 3 ms per round-trip, or about 22 ms after maxing out the nRF24's retries.

**Write.** Lines are written as they arrive. If the link is down, the line is **dropped** (not queued) and counted in `tx_dropped`. The OTA driver's retries and the daemon's protocol handler don't assume delivery.

In the source preview, the daemon and bridge limit buffered TCP input without a complete line to 1 MiB. The hub WebSocket client limits reassembled frames to 64 KiB.

## Flash server (port 9001)

`flash_server.py` runs inside the bridge process because the bridge owns the USB port. To flash, it closes its own handle (`flashing = True`), runs `esptool`, and hands the port back. The normal auto-reconnect then picks the dongle up after the post-flash reset. While a flash runs, outbound lines are dropped with reason `dongle is being flashed`.

| Route | Purpose |
|-------|---------|
| `POST /flash_dongle` | Start a job. Body: `mode` (`app`/`full`), `files` `{offset: path or content_b64}`, optional `port`. 202 with `job_id`; 409 if a job is running. |
| `GET /flash_dongle/status` | Snapshot: `phase`, `pct`, `error`, `log_tail`, ... |
| `POST /flash_dongle/continue` | The operator did the BOOT+RESET dance; retry with `--before no_reset` |
| `POST /flash_dongle/abort` | Kill `esptool` and tear down the job |

The daemon's `DongleFlashDriver` calls these at `BYH_FLASH_HOST:BYH_FLASH_PORT` (default `host.docker.internal:9001`) and polls status at about 5 Hz. The firmware is sent inline as base64, so the bridge never needs to see the container's `/tmp/ota_staging`. See [Flashing a dongle](Flashing-a-Dongle).

If `esptool` or `dongle_flasher` can't be imported, the flash server logs a warning and stays down. The forwarder still runs.

### Health and serial monitor

The bridge HTTP service also provides `GET /healthz`. The app proxies the monitor through `/api/system/serial_monitor`. Its bridge routes are implemented in `serial_monitor.py` and the HTTP handler.

| Method | Bridge routes |
| --- | --- |
| GET | `/serial_monitor/ports`, `/serial_monitor/list`, `/serial_monitor/tail` |
| POST | `/serial_monitor/start`, `/serial_monitor/send`, `/serial_monitor/stop` |

See [Settings → Debug](UI-Settings-Page#debug) for the UI and [API reference](API-Reference) for request details.

### Wired receiver jobs

The source preview adds `GET /flash_receiver/ports`, `POST /flash_receiver` and `POST /flash_receiver/abort` for a separate wired receiver path. See [API reference](API-Reference#firmware). These endpoints require matching host components.

## Bootstrap

The Docker launchers create `host/tcp_serial_bridge/venv` and `pip install -r requirements.txt` on first run. The Pi launcher checks the venv's imports first and works offline once it's populated. To rebuild:

```bash
rm -rf host/tcp_serial_bridge/venv
host/run/osx/start.sh        # or run/pi/start.sh / run/windows/start.bat
```

The desktop app ships its own embedded Python with these packages, so no venv is needed.

## Logs

Docker installs: the bridge logs to stdout. That's the `start.sh` terminal on macOS, the **BYH-Bridge** window on Windows, and `journalctl -u byh-host` on the Pi. Desktop app: `bridge.log` in the app's log directory.

Clean startup:

```
Serial connected: /dev/tty.usbmodem01 at 115200 baud
TCP server listening on 127.0.0.1:9000
Accepted connection from ('127.0.0.1', 53114)
Client connected
Acking success
```

A dongle reboot:

```
serial_to_tcp: read error (...); will auto-reconnect
Serial auto-reconnect attempt 1 failed: ...
Serial auto-reconnected: /dev/tty.usbmodem01 after 4 failed attempt(s)
```
