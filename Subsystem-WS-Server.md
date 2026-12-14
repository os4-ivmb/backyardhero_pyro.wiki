# Subsystem: WebSocket server

`host/pythings/websock_server/ws_server.py` is a thin fan-out server. It sends daemon state to every connected browser at up to 30 Hz.

## What it serves

The state stream is at `ws://<host>:8090`. The server defaults to all interfaces. The desktop supervisor sets `BYH_WS_BIND=127.0.0.1`. Clients consume one-way updates. HTTP `GET /healthz` on the same port is a separate liveness probe. In the source preview the body includes `websocket`, `daemon_active` and `source_timestamp`. HTTP 200 alone indicates that the server answered.

The local UI opens the socket even on a test host without a connected device. The cloud builder (built with `BYH_PROFILE=cloud`, so `HARDWARE` is false in `src/util/clientEnv.js`) never connects. See [Production vs Development mode](Production-vs-Development-Mode).

Three message types:

| Message | When | Contents |
|---------|------|----------|
| **Receiver config** `{ "_rcfg": {...}, "rev": "<16 hex>" }` | On connect, and whenever any receiver's static config changes | Per receiver: label, type, cue lists, metadata. Everything except `status` and `drift` |
| **Full payload** | On connect, on any meaningful change, and at least every 3 s | `fw_state` (with receivers cut down to live `status`/`drift` plus `receivers_rev`), `fw_cursor`, `fw_firing`, `fw_system`, `fw_error`, `fw_d_error`, `fw_last_update` |
| **Heartbeat** `{ "_hb": true, ... }` | On a wake-up with no meaningful change | `fw_last_update`, `daemon_active`, `daemon_lup`, `fw_system` |

Receiver config is split out so the per-tick payload stays small. The browser store (`useStateAppStore.joinReceivers`) joins the two, so components still read `receivers[ident].cues`, `.label`, and `.status` as before.

## Where the data comes from

1. **Unix datagram socket `$BYH_RUN_DIR/byh_state.sock`** (default `/tmp/byh_state.sock`). This is the fast path. The daemon `sendto`s one JSON snapshot each time state changes. The server binds the socket at startup (mode `0666`, 1 MB receive buffer), parses each datagram, and wakes the senders through an `asyncio.Condition`.
2. **`watchfiles.awatch` on the data dir** (`$BYH_DATA_DIR/state`, default `/data/state`). This is the fallback for when the socket isn't bound or the daemon is older. It fires on the daemon's atomic `os.replace`. If `watchfiles` isn't installed, it polls every 500 ms.
3. **Auxiliary files** — the source preview watches `$BYH_RUN_DIR` non-recursively for `fw_cursor` and `fw_firing`. The default is `/tmp`. The desktop supervisor supplies a per-user directory.

On Windows, or without Unix sockets, state datagrams use loopback UDP port 8091 (`BYH_STATE_UDP_PORT`). A leading byte `0x01` identifies compressed data. The socket, state file and auxiliary watcher run under independent restart supervision. This internal transport is separate from the browser's WebSocket.

Auxiliary inputs are gathered at most once per 200 ms and shared by every client (`AUX_CACHE_TTL_S`). These are the cursor/firing files, the last lines of `$BYH_DATA_DIR/log/daemon.err`, CPU temperature, and psutil CPU/memory.

## Broadcast model

Each client gets its own task:

1. Send `_rcfg` (if any) and a full payload immediately.
2. Wait on the state condition, with a 3 s timeout (`HEARTBEAT_FORCE_SECONDS`).
3. Rate-limit to `MIN_SEND_INTERVAL_S` (1/30 s).
4. Hash the payload without volatile fields (`daemon_lup`, `daemon_active`, `fw_system`). If the hash is unchanged and the last full send was under 3 s ago, send a heartbeat. Otherwise send the full payload.
5. Send `_rcfg` again whenever `rev` has changed since this client last got it.

Each state version is encoded once and the same bytes go to every client. Per-message deflate is on by default. Set `WS_COMPRESSION=none` to turn it off.

The 30 Hz limit is a ceiling. Scheduling, file fallback, transport and the auxiliary cache affect end-to-end latency. The 3-second force window in the source preview is shorter than the client mode badge’s 4.5-second liveness threshold.

## Payload shape

```json
{
  "fw_state": {
    "device_running": true,
    "show_loaded": true,
    "loaded_show_id": 42,
    "show_running": false,
    "receivers": { "RX146": { "status": {}, "drift": {} } },
    "receivers_rev": "3f9c0a1b2c4d5e6f",
    "settings": { "led_brightness": 10, "rf": { "current_channel": 76 } },
    "ota": { "phase": "idle" },
    "daemon_lup": 1715680123400,
    "daemon_active": true
  },
  "fw_cursor": -1,
  "fw_firing": {},
  "fw_system": {
    "temp": 128,
    "usage": { "cpu_percent": 12.4, "memory_percent": 38.0,
               "total_memory_mb": 8064, "used_memory_mb": 2900, "available_memory_mb": 5000 }
  },
  "fw_error": [],
  "fw_d_error": ["[2026-05-14 00:33:12Z] Some error message"],
  "fw_last_update": 1715680123456
}
```

- `fw_cursor`: show time in seconds. `-1` when the file is empty or unreadable, `-2` on an unexpected error.
- `fw_system.temp`: read from `/sys/class/thermal/thermal_zone0/temp`, in **°F**. `0` when the file doesn't exist (macOS, Windows, most containers).
- `daemon_active`: false when `daemon_lup` is more than 10 s old (`DAEMON_INAC_SECONDS`).

For the full `fw_state` contents see [PC daemon → State publishing](Subsystem-PC-Daemon).

## Client side

`components/shell/StatusBar.jsx` (desktop layout) and `components/mobile/MobileStatusBar.jsx` (mobile layout) each open `ws://<page host>:8090`. Both pass every frame to `useStateAppStore.handleSocketMessage`:

- `_rcfg` → stored as `receiverConfig` and joined into the cached state.
- `_hb` → `patchStateData` with liveness and system stats only.
- Anything else → `setStateData(payload)`, joined with the cached receiver config.

On close, the status bar reconnects with exponential backoff.

## Failure modes

- **WS server crashes:** supervisord (or the desktop supervisor) restarts it, and clients reconnect. The status bar can show **Reconnect** while disconnected.
- **Daemon stops publishing:** heartbeats keep coming, so the server is visibly alive. `daemon_active` flips to false after 10 s and the UI shows the daemon as stale.
- **State socket can't bind:** the server logs it and falls back to the file watcher. Latency rises to the file-watch debounce.

The server also writes `$BYH_DATA_DIR/webactstate` (0 off, 1 running, 2 disconnected, 3 crashed). This is a legacy status hint that some LED code reads.
