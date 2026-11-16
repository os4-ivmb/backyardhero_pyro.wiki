# Subsystem: WebSocket server

`host/pythings/websock_server/ws_server.py` is a thin fan-out server. It sends daemon state to every connected browser at up to 30 Hz.

## What it serves

One endpoint at `ws://<host>:8090` (all interfaces), with no path routing. The push is one-way. Clients don't send messages.

The UI only opens the socket when it runs against real hardware. The cloud builder (built with `BYH_PROFILE=cloud`, so `HARDWARE` is false in `src/util/clientEnv.js`) never connects. See [Production vs Development mode](Production-vs-Development-Mode).

Three message types:

| Message | When | Contents |
|---------|------|----------|
| **Receiver config** `{ "_rcfg": {...}, "rev": "<16 hex>" }` | On connect, and whenever any receiver's static config changes | Per receiver: label, type, cue lists, metadata. Everything except `status` and `drift` |
| **Full payload** | On connect, on any meaningful change, and at least every 5 s | `fw_state` (with receivers cut down to live `status`/`drift` plus `receivers_rev`), `fw_cursor`, `fw_firing`, `fw_system`, `fw_error`, `fw_d_error`, `fw_last_update` |
| **Heartbeat** `{ "_hb": true, ... }` | On a wake-up with no meaningful change | `fw_last_update`, `daemon_active`, `daemon_lup`, `fw_system` |

Receiver config is split out so the per-tick payload stays small. The browser store (`useStateAppStore.joinReceivers`) joins the two, so components still read `receivers[ident].cues`, `.label`, and `.status` as before.

## Where the data comes from

1. **Unix datagram socket `$BYH_RUN_DIR/byh_state.sock`** (default `/tmp/byh_state.sock`). This is the fast path. The daemon `sendto`s one JSON snapshot each time state changes. The server binds the socket at startup (mode `0666`, 1 MB receive buffer), parses each datagram, and wakes the senders through an `asyncio.Condition`.
2. **`watchfiles.awatch` on the data dir** (`$BYH_DATA_DIR/state`, default `/data/state`). This is the fallback for when the socket isn't bound or the daemon is older. It fires on the daemon's atomic `os.replace`. If `watchfiles` isn't installed, it polls every 500 ms.
3. **`watchfiles.awatch` on `/tmp`** (non-recursive, filtered to `fw_cursor` and `fw_firing`). This picks up the playback cursor and the currently-firing markers. It doesn't recurse, so command files churning in `/tmp/d_cmd/` don't wake it.

> **Note:** the aux watcher watches the literal `/tmp`, but the files are read from `$BYH_RUN_DIR`. They match in Docker/Pi. In the desktop app (`BYH_RUN_DIR` = the per-user run dir), cursor/firing changes don't trigger an immediate push. They go out with the next state change or within the 5 s window.

Auxiliary inputs are gathered at most once per 200 ms and shared by every client (`AUX_CACHE_TTL_S`). These are the cursor/firing files, the last lines of `$BYH_DATA_DIR/log/daemon.err`, CPU temperature, and psutil CPU/memory.

## Broadcast model

Each client gets its own task:

1. Send `_rcfg` (if any) and a full payload immediately.
2. Wait on the state condition, with a 5 s timeout (`HEARTBEAT_FORCE_SECONDS`).
3. Rate-limit to `MIN_SEND_INTERVAL_S` (1/30 s).
4. Hash the payload without volatile fields (`daemon_lup`, `daemon_active`, `fw_system`). If the hash is unchanged and the last full send was under 5 s ago, send a heartbeat. Otherwise send the full payload.
5. Send `_rcfg` again whenever `rev` has changed since this client last got it.

Each state version is encoded once and the same bytes go to every client. Per-message deflate is on by default. Set `WS_COMPRESSION=none` to turn it off.

Worst-case latency from daemon change to browser is about the daemon debounce (~10 ms), plus the socket hop (<1 ms), plus the rate cap (~33 ms).

## Payload shape

```json
{
  "fw_state": {
    "device_running": true,
    "show_loaded": true,
    "loaded_show_id": 42,
    "show_running": false,
    "receivers": { "RX146": { "status": { ... }, "drift": { ... } } },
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

- **WS server crashes:** supervisord (or the desktop supervisor) restarts it, and clients reconnect. The status bar's link indicator goes amber.
- **Daemon stops publishing:** heartbeats keep coming, so the server is visibly alive. `daemon_active` flips to false after 10 s and the UI shows the daemon as stale.
- **State socket can't bind:** the server logs it and falls back to the file watcher. Latency rises to the file-watch debounce.

The server also writes `$BYH_DATA_DIR/webactstate` (0 off, 1 running, 2 disconnected, 3 crashed). This is a legacy status hint that some LED code reads.
