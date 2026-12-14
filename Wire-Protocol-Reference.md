# Wire protocol reference

The serial protocol between the daemon (host) and the dongle (`os4_dongle`, or an Omni acting as the host dongle). Over USB it passes through the [serial bridge](Subsystem-TCP-Serial-Bridge) unchanged. Over an Omni hub, each line is one WebSocket message on `ws://<hub>/ws`. All lines are `\n`-terminated. Lines beginning with `{` are JSON; other lines are space-separated text commands. The OTA hot-path text commands (`flash_data`, `flash_recover`, `flash_ping`) are recognized before the general parser.

## Host → dongle

### Text commands

| Command | Form | Meaning |
|---------|------|---------|
| `msync` | `msync 0 <epoch_ms>` | Set the dongle's wall clock for cue scheduling. Sent on init and on `bounce()`. |
| `sync` | `sync <ident> 0 1` | Register a receiver in the dongle's poll list (forces TDMA poll start). |
| `forget` | `forget <ident>` | Drop a receiver from the poll list. Scrubs queued commands too. |
| `scan` | `scan <passes> <ch_start> <ch_end>` | Run an RF spectrum scan (250 ms – 1 s). |
| `433fire` | `433fire >>BITS:N<<` | Bit-bang `BITS` on the 433 MHz line, `N` repetitions. |
| `fire` | `fire <ident> <position>` | Manual fire one cue on one BYH receiver. `position` is 0-based. |
| `startload` | `startload <ident> <count> <showId>` | Begin loading a show on one receiver. |
| `showloadn` | `showloadn <ident> <count> <t1_ms> <pos1> ... <repeat>` | Load up to 6 cues per line. Times in ms; positions 0-based. |
| `showload` | `showload <ident> <t1> <p1> <t2> <p2> 2` | Legacy 2-cue load. |
| `showstart` | `showstart <ident> <epoch_ms> 0 <showId> <repeat>` | Tell receiver when to start firing. The daemon sends repeat 6. |
| `play` | `play <ident> <at_ms> <repeat>` | Resume / begin firing. `at_ms` 0 = on arrival; with timed-pause caps, the synchronized instant to resume at. |
| `pause` | `pause <ident> <at_ms> <repeat>` | Freeze receiver schedule (timestamped with timed-pause caps, else 0). |
| `stop` | `stop <ident> 0 <repeat>` | Stop firing immediately. Priority; scrubs that receiver's queued commands. |
| `beatflash` | `beatflash <ident> <showId> <first_ms> <interval_ms> <count> <repeat>` | Beat sync flashes: once the show is running, the receiver flashes its first 8 cue LEDs white `count` times, `first_ms` after show start and then every `interval_ms`. Sent once per start, after `showstart`. Needs the `0x10` cap; receivers without it drop the frame. |
| `bcast` | `bcast <op> <showId> <at_ms>` | One no-ACK broadcast control frame (op 1 stop, 2 pause, 3 play, 4 showstart). Needs the `0x04` cap and `use_broadcast_control`. Always followed by the unicast commands. |
| `reboot` | `reboot` | Acks `C+ reboot`, then `esp_restart()`. |
| `reset` | `reset <ident> 0` | Clear loaded show state on one receiver. |
| `rxcfg` | `rxcfg <ident> [<key> <value>]...` | Request CONFIG_RESPONSE, optionally writing first. Keys: `fd <50..5000>` fire duration; `txp <dBm>` / `rxg <0..31>` radio power (Omni v44, cap `0x20`); `pcap <dBm>` SX1280 power cap (v45, cap `0x40`); `sgen <gen> sch <0..125> sprof <0..3>` stage a channel / profile for `rfswitch`, `sgen 255` drops it (v45, cap `0x80`). Unknown keys are rejected. |
| `rfswitch` | `rfswitch <gen> <ch> <prof> <delay_ms>` or `rfswitch cancel` | Omni v45 SX1280 (cap `0x80`): broadcast RF_SWITCH every ~120 ms with the time left; receivers that staged `<gen>` move at the deadline together with the base, which then saves the new link config and emits `rf_switch`. `delay_ms` 600..10000. A receiver that doesn't hear the base on the new settings within 8 s goes back to the old ones. |

### Acknowledged commands (`caps & 0x01`)

A dongle that sets bit 0 of `caps` accepts an optional `#<seq> ` prefix on any line:

```
#17 showloadn RX146 6 1 0 500 1 1000 2 1500 3 2000 4 2500 5 2
```

and answers each prefixed line with exactly one:

```
K <seq> <result> <queue_depth>
```

| `result` | Meaning |
|----------|---------|
| 1 | Delivered (radio auto-ACK) or handled immediately |
| 0 | Not delivered after all repeats |
| 2 | Dropped (queue full, evicted, or scrubbed by a later `stop`) |
| 3 | Rejected by the parser |

The daemon's `CommandWindow` keeps up to 16 sequenced lines in flight (2 s timeout each). `stop`, `pause` and manual `fire` skip the window. Without the cap, the daemon sends bare lines with 30 ms spacing.

### JSON config (`parseLedJSON`)

The daemon sends a single JSON object containing any subset of these fields:

```json
{
  "led_brightness": 50,
  "daemon_act": 1,
  "web_act_state": 1,
  "tx_active": 2,
  "show_load_state": 1,
  "show_run_state": 5,
  "error_state": 0,
  "arm_state": 1,
  "receiver_timeout_ms": 30000,
  "response_timeout_ms": 100,
  "clock_sync_interval_ms": 2000,
  "debug_mode": 0,
  "rf_channel": 76,
  "rf_system_id": 0
}
```

Fields:

| Key | Type | Range / values | Effect |
|-----|------|-----------------|--------|
| `led_brightness` | int | 1–100 | NeoPixel master brightness. |
| `daemon_act` | int | 0/1 | LED 0 state (daemon activity). |
| `web_act_state` | int | 0–7 | LED 1 state (browser activity). |
| `tx_active` | int | 0–3 | LED 2 state (TX activity). |
| `show_load_state` | int | 0–3 | LED 3 state. |
| `show_run_state` | int | 0–8 | LED 4 state — RUN_STATE enum. |
| `error_state` | int | 0–4 | LED 5 state — ERR_STATE enum. |
| `arm_state` | int | 0/1 | LED 6 state — pulses red when armed. |
| `receiver_timeout_ms` | int | 60000–21600000 | "No contact = offline" threshold. |
| `response_timeout_ms` | int | 5–500 | Per-command response timeout. |
| `clock_sync_interval_ms` | int | 50–30000 | Polling cadence; clamped before use. |
| `debug_mode` | int | 0/1 | Verbose logging on the dongle. |
| `rf_channel` | int | 0–125 | Hot-swap nRF24 channel. |
| `rf_system_id` | int | 0–255 | Address salt; reflashing receivers required. |

### OTA hot-path

| Command | Form | Meaning |
|---------|------|---------|
| `flash_begin` | `flash_begin <ident> <total_size> <total_chunks> <crc32_hex> <rate>` | Allocate Update partition. `rate` 0/1/2 = 250k/1M/2M. |
| `flash_data` | `flash_data <idx> <hex>` | Send one 29-byte chunk (hex-encoded). |
| `flash_recover` | `flash_recover <idx> <level>` | Escalate recovery: 0 REPLAY, 1 SOFT, 2 FULL. |
| `flash_ping` | `flash_ping` | Liveness check; expects `OP` reply. |
| `flash_end` | `flash_end` | Finalize and reboot the receiver. |
| `flash_abort` | `flash_abort` | Abort the in-flight transfer. |

## Dongle → host

### Aggregate `status` (every ~1 s)

```json
{
  "timestamp": 1715680000123,
  "q": 12,
  "qmax": 128,
  "fw": 30,
  "ch": 76,
  "csim": 2000,
  "l": 4,
  "receivers": [
    {
      "i": "RX146", "n": 146, "b": 88, "s": 42,
      "l": 1, "r": 1, "t": 1715680000050,
      "x": 4, "sp": 99.5,
      "c": [18446744073709551615, 0],
      "fw": 30, "bv": 9, "nb": 1, "nbd": false, "ca": 8, "fd": 1000
    }
  ]
}
```

`n` is the receiver id. On dongle/receiver v30 it can be 1–65535; the extra high byte rides on the ACK and the old low-byte field is unchanged. `bv` is the receiver board version from NVS (`board_ver`), default 9.

#### Top-level keys

| Key | Meaning |
|-----|---------|
| `timestamp` | Dongle's millis() at frame build time. |
| `q` | Command queue depth. |
| `qmax` | Command queue capacity (256 on `os4_dongle`, 192 on an Omni host dongle). |
| `fw` | Dongle firmware version. |
| `bt` | Board type: 0 = dedicated `os4_dongle`, 1 = Omni. Missing on older firmware (the host assumes 0). Picks the **Flash latest** image. |
| `bv` | Board version. |
| `caps` | Capability bits: `0x01` command acks, `0x02` timed pause/resume, `0x04` broadcast control, `0x08` SX1280 OTA (Omni SX1280), `0x10` beat sync flashes (`beatflash`), `0x20` radio power (Omni v44), `0x40` power cap (Omni v45), `0x80` staged RF switch (Omni v45 SX1280). |
| `ch` | Active RF channel. |
| `csim` | Post-clamp clock-sync interval ms. |
| `l` | Aggregate average latency (ms) over recent samples. |
| `pwr` / `pcap` / `rxg` | Omni v44+: TX power applied (dBm at the chip), the most it allows, RX gain byte. |
| `sxp` | Omni SX1280: link profile in force (0..3, see `rxcfg`). |
| `xus` / `xmx` / `lgx` | Omni v45: smoothed first-try exchange time, slowest exchange and longest main-loop gap since the last tick, all in us. |
| `kfp` | Omni v45: RF2 network key fingerprint (4 hex digits), or `none` when no key is stored. Never the key itself. |
| `receivers[]` | Per-receiver telemetry, abbreviated keys (see below). |

#### Per-receiver keys (also in `rxupd`)

| Abbrev | Field | Meaning |
|--------|-------|---------|
| `i` | `ident` | Receiver ident, e.g. `RX146`. |
| `n` | `node` | NODE_ID. |
| `b` | `battery` | Scaled 5..253. |
| `s` | `showId` | Currently-loaded show id (lower 14 bits). |
| `l` | `loadComplete` | bool. |
| `r` | `startReady` | bool. |
| `t` | `lmt` | Last contact time (dongle ms; host adjusts to wall ms). |
| `x` | `lat` | Latency sample (ms). **Absent when contact failed**. |
| `sp` | `successPercent` | Rolling success percentage. |
| `c` | `continuity` | `[u64, u64]` — continuity bitmask, cues 0..63 / 64..127. |
| `fw` | `fwVersion` | Receiver FW version (FW v22+). |
| `bv` | `boardVersion` | Receiver PCB version. |
| `nb` | `numBoards` | Detected cue board count. |
| `nbd` | `noBoardsDetected` | True if board ladder reads ~0. |
| `ca` | `cuesAvailable` | Physically-usable cues. |
| `fd` | `fireDurationMs` | Active fire duration. |
| `rsd` / `rsu` | `rssiDown` / `rssiUp` | Omni v45 SX1280: smoothed RSSI (dBm at the chip) of the receiver as the base hears it, and of the base as the receiver hears it. |
| `snd` / `snu` | `snrDown` / `snrUp` | The same for SNR (dB), LoRa profile only. |

### Per-receiver fast-path push (`rxupd`)

Same shape as one element of `receivers[]`, with `"type": "rxupd"`. Emitted whenever the dongle gets new state from one receiver, without waiting for the next aggregate frame.

```json
{ "type": "rxupd", "i": "RX146", "n": 146, "b": 88, ... }
```

### Per-receiver config response (`rxcfg`)

After `rxcfg <ident>` or `rxcfg <ident> fd <ms>`:

```json
{
  "type": "rxcfg",
  "i": "RX146", "n": 146,
  "fw": 23, "bv": 9, "nb": 1, "nbd": false,
  "ca": 8, "fd": 1000,
  "t": 1715680000050
}
```

Persisted to `Receivers.fw_version`, `board_version`, `cues_available`, `config_data` by the daemon's `_persist_rxcfg_to_db`.

Omni v45 SX1280 receivers that send the config extension (receiver cap `0x80`) add `pcap` (power cap, dBm at the chip), `sxp` (link profile: 0 FLRC 1.3 Mb/s, 1 FLRC 650 kb/s, 2 FLRC 325 kb/s, 3 LoRa SF7), `rg` (RF config generation in force) and, while one is staged, `rpg` (staged generation).

### Staged RF switch (`rf_switch`)

Omni v45, after `rfswitch`:

```json
{"type": "rf_switch", "phase": "started", "gen": 5, "ch": 40, "sxp": 1}
```

`phase` is `started`, `done` (the base has moved and saved the setting) or `cancelled`. The daemon reads every staged receiver's config back 2 s and 9.5 s after `done`; `rg` equal to the generation means that receiver kept the new settings.

### Scan result (`scan_result`)

After `scan <passes> <ch_start> <ch_end>`:

```json
{
  "type": "scan_result",
  "fw": 30,
  "passes": 10,
  "ch_start": 0,
  "ch_end": 125,
  "current_ch": 85,
  "started_ms": 1715680000123,
  "duration_ms": 487,
  "results": [
    { "ch": 0, "hits": 0 },
    { "ch": 1, "hits": 1 },
    ...
  ]
}
```

The host writes the full payload to `/data/last_scan.json` and a summary (recommended channel, peak, etc.) into `/data/state` for the UI.

### GPIO state (`gpio_status`)

When any switch changes (or every 10 s as a heartbeat):

```json
{
  "gpio": "gpio_status",
  "start_stop": 1,
  "armed": 0,
  "man_fire": 1
}
```

Values are raw `digitalRead` results: `INPUT_PULLUP` → HIGH (1) when open, LOW (0) when closed.

An Omni host dongle (FW 34+) also sends `"inputs": [i1, …, i8]` with the same active-low convention, one per host-module input. The daemon turns presses on inputs 5–8 into `gpio.stepPress` (0.4 s lockout per input) for sequence step buttons.

### Bridge / config replies

When the daemon sends `{"type":"config_serial",...}` to the bridge (not the dongle), it gets back:

```json
{ "tcpstatus": true, "serial_config": { "port": "/dev/tty.usbmodem01", "baud": 115200, "link": "usb", "host": "192.17.76.1" } }
```

The bridge also sends `serial_event` (it reopened the transport) and `bridge_event` / `tx_dropped` (it dropped lines while the link was down). See [Serial bridge → Events](Subsystem-TCP-Serial-Bridge#events-bridge--daemon).

Or on failure:

```json
{ "type": "config_response", "error": "Could not configure port: ..." }
```

These are bridge-level messages, not dongle messages, but they look the same on the wire because the bridge transparently relays everything.

### OTA events

The dongle uses a mix of compact text and JSON for OTA progress. Compact lines minimize byte count for the high-frequency hot path:

| Line | Meaning |
|------|---------|
| `OA <idx> <state> <bytes_received> <attempts>` | Chunk ACK. |
| `ON <idx> <rf_ok> <got_ack> <state> <err> <last> <bytes_received> <fatal>` | Chunk NACK. |
| `OS ...` | OTA heartbeat / throughput / phase update. |
| `OP` | Pong reply to `flash_ping`. |

Lifecycle JSON via `emitOtaEvent`:

```json
{ "type": "ota", "phase": "begin_ok" }
{ "type": "ota", "phase": "end_sent" }
{ "type": "ota", "phase": "done" }
{ "type": "ota", "phase": "timeout", "msg": "..." }
{ "type": "ota", "phase": "aborted" }
```

The host's `OtaFlashDriver.feed_event` handles both compact and JSON forms.

### Validation / debug strings

The dongle emits human-readable strings like:

- `"M+ (RF24 Master Hub Online v4: ACK-payloads)"` on boot.
- `"C+ msync 1715680000123 ok"` on successful command.
- `"C+ forget RX146"` on receiver removal.
- `"CV 433"` on a malformed `433fire`.
- `"C? rxcfg RX999 not in poll list"`.
- `"ERR: Command queue full."`.
- `"WARN: ..."` for soft errors.
- `"INFO: ..."` for general logging.

Most of these are diagnostic — the daemon ignores them but they're useful when watching the serial line directly during development.

## See also

- [Daemon command reference](Daemon-Command-Reference) — the JSON commands the daemon accepts from the API.
- [Receiver firmware](Receiver-Firmware#wire-frames) — the over-the-air message catalog (struct-packed binary).
- [Dongle firmware](Dongle-Firmware) — implementation details.
