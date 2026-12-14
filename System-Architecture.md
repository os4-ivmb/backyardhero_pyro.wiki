# System architecture

A high-level map of every process and every piece of hardware in a running Backyard Hero install. If a section sparks a question, the [Subsystems](Home#subsystems) and [Hardware](Home#hardware-deep-dives) pages have the deep dives.

## The stack at a glance

```
┌──────────────────────────────────────────────────────────────────────────┐
│  HOST COMPUTER                                                           │
│                                                                          │
│  ┌──────────────┐  HTTP :1776  ┌──────────────────────┐                  │
│  │   Browser    │◄────────────►│  Web app (Next.js)   │──► SQLite        │
│  │  (operator)  │              │  UI + /api/*         │   $DATA/backyard…│
│  └──────▲───────┘              └──────────┬───────────┘        ▲         │
│         │ WS :8090                        │ $RUN/d_cmd/*.json  │         │
│  ┌──────┴───────┐  byh_state.sock  ┌──────▼──────────────┐     │         │
│  │  WS server   │◄─────────────────│     PC daemon       │─────┘         │
│  │ ws_server.py │  + $DATA/state   │  pc_daemon.py       │               │
│  └──────▲───────┘                  │  + BYHProtocolHandler│              │
│         │ WS (local)               │  + OtaFlashDriver   │               │
│  ┌──────┴───────┐                  │  + DongleFlashDriver│               │
│  │ audio-player │ (host output)    └──────┬──────┬───────┘               │
│  │  ffplay/ALSA │                         │      │ HTTP :9001 (flash)    │
│  └──────────────┘                         │ TCP :9000 (lines)            │
│                                    ┌──────▼──────▼───────┐               │
│                                    │ tcp_serial_bridge   │ host-native   │
│                                    │  + flash_server     │ (outside      │
│                                    │  + hub_link         │  Docker)      │
│                                    └──────┬──────────┬───┘               │
└───────────────────────────────────────────┼──────────┼───────────────────┘
                          USB-CDC 115200 8N1 │          │ ws://192.17.76.1/ws
                                             ▼          ▼  (Wi-Fi)
                          ┌────────────────────────────────────────┐
                          │ Dongle: os4_dongle (ESP32-S2 + nRF24 + │
                          │ 433 MHz TX) or Omni as host dongle/hub │
                          └──┬───────────────┬──────────────────┬──┘
                   2.4 GHz nRF24     2.4 GHz nRF24      433 MHz one-way
                             ▼               ▼                  ▼
                       ┌──────────┐    ┌──────────┐    ┌──────────────────┐
                       │ Receiver │    │  Omni    │    │ Bilusocn 4-ch    │
                       │ RX146    │... │ receiver │    │ (TX-only legacy) │
                       └────┬─────┘    └────┬─────┘    └──────────────────┘
                            ▼               ▼
                      8-cue modules    8-cue modules
```

## Ways to run the host

The same application runs under several supervisors. Desktop confines its browser and status listeners to loopback. A network-accessible Docker or Pi host can serve the [phone layout](UI-Mobile-Web).

| Install | Supervisor | Services | Data / config / run dirs |
|---------|-----------|----------|--------------------------|
| **Desktop app** (macOS / Windows), see [installers](Host-Installer-Downloads) | Electron main process (`host/desktop/src/supervisor.js`) | `app`, `ws`, `daemon`, `audio`, `bridge` | Per-user app-data dir (`BYH_DATA_DIR`, `BYH_CONFIG_DIR`, `BYH_RUN_DIR`) |
| **Docker** on macOS / Windows (`host/run/osx`, `host/run/windows`) | supervisord in `os4ivmb/backyardhero` + host-native bridge | `websock`, `firework-daemon`, `audio-player`, `byh-app` | `host/data` → `/data`, `host/config` → `/config`, `/tmp` |
| **Raspberry Pi** (`host/run/pi`, `byh-host.service`) | Same image + host-native bridge, started by systemd | Same as Docker | Same as Docker, plus AP / update / time-sync systemd helpers |
| **Dev container** (`.devcontainer/`) | supervisord with `supervisord.devcontainer.conf` | Same, with `mock-bridge` in place of the real bridge | Bind-mounted source with Next.js HMR |

In Docker, every program runs as the unprivileged `node` user except `audio-player`, which needs `/dev/snd`. `healthcheck.js` checks HTTP on port 1776, a TCP connection to 8090 and a daemon state file no more than 15 seconds old. `docker-entrypoint.sh` keeps one old copy of `command.log`, `firing_profiles.log` and `daemon.err` (`.1`) instead of truncating them.

## Each component, what it does

### Web app (Next.js, port 1776)

`host/byh_app/backyardhero/`

A single-page React app. Every "page" (Console, Receivers, Editor, Loadout, Inventory, Manual, Settings) is a tab inside `MainNav.jsx`. Below 768 px it switches to a mobile layout. The same code also builds the hosted **Cloud Builder** (`BYH_PROFILE=cloud`: Supabase, no hardware).

The browser talks to it over HTTP for `/api/*` (shows, inventory, racks, receivers, daemon commands, firmware staging, sync). It opens a WebSocket to `ws://<host>:8090` for live state. See [Subsystem: Web app](Subsystem-Web-App).

### PC daemon (Python)

`host/pythings/pc_daemon/pc_daemon.py`

The core of the system. It:

- Holds the TCP connection to the bridge and parses dongle status, per-receiver updates and command acks.
- Loads shows from SQLite, turns the timeline into firing arrays, and preloads them onto receivers.
- Runs the start handshake, countdown and schedule. It also times 433 MHz cues itself.
- Reads commands from `$BYH_RUN_DIR/d_cmd/` (file watcher plus 50 ms poll), and runs long ones on a separate slow lane.
- Enforces the start/stop, arm and manual-fire interlocks reported by the dongle.
- Runs receiver OTA and dongle USB flashes.
- Pushes state to the WS server's datagram listener on every change, and writes `$BYH_DATA_DIR/state` at most every 1.5 s.

See [Subsystem: PC daemon](Subsystem-PC-Daemon).

### WebSocket server (Python, port 8090)

`host/pythings/websock_server/ws_server.py`

A thin fan-out. It takes state from the daemon's socket (with a file-watch fallback), adds the playback cursor/firing files, the daemon error tail and host CPU/memory/temperature, and sends to every browser at up to 30 Hz. Static receiver config goes as a separate `_rcfg` message. See [Subsystem: WS server](Subsystem-WS-Server).

### Host audio player

`host/pythings/audio_player/audio_player.py`

Docker uses the `audio-player` service and Electron starts `audio`. The player follows the status stream, reads the show manifest and schedules playback when `system.hostAudio.enabled` is set. Default output uses `ffplay`. A specific ALSA output uses `ffmpeg`. Availability depends on the host binaries and output devices. Check `GET /api/system/audio_players` and [Settings → Show config](UI-Settings-Page#show-config). With host output disabled the Console handles playback.

### TCP-to-serial bridge (Python, ports 9000 / 9001)

`host/tcp_serial_bridge/`

Runs outside the container so it can hold the USB serial port. It forwards newline-delimited lines between TCP :9000 and either the dongle's USB-CDC or an Omni hub's WebSocket. It reconnects on its own, following the dongle by USB VID. It also serves the dongle flasher on HTTP :9001. Both ports bind loopback, or the docker gateway on a Pi, never the LAN. See [Subsystem: Serial bridge](Subsystem-TCP-Serial-Bridge).

### SQLite database

`$BYH_DATA_DIR/backyardhero.db`

Tables: `Show`, `inventory`, `inventoryFiringProfile`, `racks`, `Receivers`, plus `sync_state` for Cloud Sync. Created and migrated by `src/util/sqldb.js` when Next.js starts. See [Subsystem: Database](Subsystem-Database).

### Configuration files

`systemcfg.json` (git-tracked defaults: protocols, types, base `system` block) and `systemcfg.user.json` (operator overrides: dongle port/link, safety knobs, host audio, default map location). Every service deep-merges the user file over the base. See [Subsystem: Config](Subsystem-Config).

### Catalog crawl and firing-profile generator

`host/pythings/inv_crawl/crawl_catalog.py` and `host/pythings/fp_gen/process_firing_profiles.py`. Optional; launched on demand from API routes.

- The crawl pulls a curated shell catalog from `backyard-hero.com` into `$BYH_DATA_DIR/catalog.json`.
- The firing-profile generator downloads a YouTube clip's audio and finds shot timings with `librosa` and `scipy.signal.find_peaks`. Desktop builds made with `BYH_INCLUDE_AUDIO=0` leave this out.

### Dev-only helpers

- `host/pythings/mock_bridge/mock_bridge.py`: fakes a healthy dongle on :9000 for the dev container. It acks `config_serial`, sends a 1 Hz status, and drops every command, so nothing fires.
- `host/pythings/light_daemon/l_daemon.py`: legacy NeoPixel status-LED driver for a Pi-mounted LED strip. Not started by any supervisor config.

## How a click in the UI becomes a fired cue

1. Operator clicks **Launch** in the Console.
2. Browser POSTs `{ "type": "start_show" }` to `/api/system/cmd_daemon`.
3. The Next.js handler validates it, stamps a `cmd_id`, and atomically writes `$BYH_RUN_DIR/d_cmd/<ms>-<uuid>.json`.
4. The daemon's command watcher wakes `poll_command_dir`. It reads the file, deletes it, records `last_command_ack`, and starts `BYHProtocolHandler.run_show` on a worker thread.
5. The handler runs the precheck, re-`msync`s the dongle clock, picks `show_start_time = now_ms + 25 s`, and sends `showstart RX146 <epoch_ms> 0 <showId> 6` (repeat 6) for every preloaded receiver.
6. The dongle queues a CLOCK_SYNC + SHOW_START packet for each receiver, transmitting on its scheduled poll slot.
7. Each receiver records `showStartTime`, sets `startReady=true`, returns the new state in its next ACK payload.
8. The dongle sends that up as an `rxupd` JSON line. The daemon publishes the new state to the WS server, which pushes it to the browser. The Console shows the countdown.
9. At T-0, every receiver fires its first cue **autonomously** from its preloaded schedule. The host doesn't have to send anything.
10. Telemetry (battery, continuity, success %) keeps flowing back at ~1 Hz via the per-second `status` aggregate.

That's the entire control loop.

## Field hub (Omni, no laptop required)

The same firing loop can run with the phone as the host. An [Omni](BYH-Omni) that boots with the host module fitted and the hub switch closed becomes a Wi-Fi access point (`192.17.76.1`) and serves the dongle line protocol on a WebSocket. The [mobile hub app](Mobile-Hub-App) joins that AP, and from then on it sends the commands the daemon would have sent (`msync`, `sync`, `startload`, `showloadn`, `showstart`, `fire`, `433fire`). Native cues still preload onto the receivers and fire from the receivers' clocks. 433 MHz cues are still timed by whoever is holding the WebSocket — here, the phone.

The laptop stack can use that same socket. Settings → Base → Connection → Wireless points `tcp_serial_bridge` at `ws://192.17.76.1/ws` instead of a serial device; the daemon is unchanged above the bridge. Receiver OTA stays on the USB link. Switches, the hub switch, and the bindable buttons are in [Omni host dongle](Omni-Host-Dongle).

## File system layout

Paths are shown for Docker. Each base dir can be moved with an env var, and the desktop app points all three at per-user dirs.

| Path | Env | Meaning |
|------|-----|---------|
| `/app/byh_app/` | — | Next.js app (built; `npm run start`) |
| `/app/pythings/` | — | Daemon, WS server, audio player, crawl, profile generator |
| `/data/` | `BYH_DATA_DIR` | Persistent volume (`host/data`): SQLite DB, `state`, `byh_show_state`, `last_scan.json`, `catalog.json`, logs, Pi AP / update request + status files |
| `/data/uploads/{audio,images}` | `BYH_DATA_DIR` | Source preview production Compose and Electron use persistent media under the data directory. Without this variable the blob store falls back to `public/uploads` in the web app. See [container storage](Production-vs-Development-Mode#switching-modes). |
| `/data/host_preferences.json` | `BYH_DATA_DIR` | Source preview daemon preferences, stored separately from runtime state. |
| `/config/` | `BYH_CONFIG_DIR` | `systemcfg.json`, `systemcfg.user.json` |
| `/tmp/d_cmd/` | `BYH_RUN_DIR` | Command drop box |
| `/tmp/ota_staging/` | `BYH_RUN_DIR` | Staged receiver / dongle firmware |
| `/tmp/fw_cursor`, `/tmp/fw_firing` | `BYH_RUN_DIR` | Show playback markers |
| `/tmp/byh_state.sock` | `BYH_RUN_DIR` | Unix datagram socket, daemon → WS server |

## Ports

| Port | Bound by | Purpose |
|------|----------|---------|
| **1776** | Next.js (`byh-app`) | Web UI + REST API |
| **8090** | WS server | WebSocket state stream |
| **8091 UDP** | WS server, local only | Windows daemon snapshots by default, configurable with `BYH_STATE_UDP_PORT` |
| **9000** | tcp_serial_bridge (host-native) | Line protocol to the dongle |
| **9001** | bridge flash server (host-native) | USB flashing and serial monitoring |
| **80** | Pi compose only | Same UI as 1776, so `http://backyardhero/` works on the AP |

The compose files expose 1776 and 8090 (and 80 on the Pi). 9000 and 9001 are host-only. The container reaches them as `host.docker.internal`, and the Pi binds them to the docker bridge gateway so AP clients can't.

## Where to go next

- Read [Glossary and terms](Glossary-and-Terms) for the vocabulary used everywhere.
- Read [Show lifecycle](Show-Lifecycle) for a temporal walkthrough of "what happens when you load and fire a show".
- [Garden rehearsal](Example-Show-End-to-End) shows how one saved plan appears in three views.
