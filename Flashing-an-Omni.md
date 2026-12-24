# Flashing an Omni

Command-line USB flashing for the [BYH Omni](BYH-Omni) (`devices/byh_omni/`). Most people can use the app instead: open **Settings → Flash → Receiver over USB** and choose **Omni**. See [Flash from the app](Flashing-a-Receiver#flash-from-the-app).

See [Firmware downloads](Firmware-Downloads) for published builds and radio compatibility. The same binary is a receiver, a USB dongle, or a hub dongle; the output header chooses, and flashing does not. See [Omni host dongle](Omni-Host-Dongle) for the host module. Field boards that are already running `os4_receiver` use [Flashing a receiver](Flashing-a-Receiver) or [OTA flashing](OTA-Flashing) instead. Omni artifacts are a different binary (`byh_omni_v<N>.bin`); do not OTA an `os4_receiver` image onto an Omni or the reverse.

Receiver OTA depends on a compatible board, image and radio. The host requires a USB link to the base for this feature. See [OTA flashing](OTA-Flashing) for the requirements on older boards.

## TL;DR

```bash
devices/utils/build_omni.sh
devices/utils/flash_omni.py --full --node 12          # ident defaults to RX12
devices/utils/flash_omni.py                           # later updates; NVS kept
```

`NODE_ID` is **1–65535**. The NVS namespace is `byh_omni` (keys `node_id`, `node_id16`, `ident`, `board_ver`, plus `fire_dur` and the hub Wi-Fi keys). Default board version is 10.

## Requirements

See [source build requirements](Firmware-Downloads#source-build-requirements). The tools include `arduino-cli`, board `esp32:esp32:lolin_s2_mini`, and `flash_omni.py`, which bootstraps `devices/utils/.venv` with `pyserial` and `esptool` the same way `flash_receiver.py` does.

If the board does not enumerate, hold BOOT, tap RESET, release BOOT, then retry. That is the ROM bootloader, same as the receiver.

## Modes

| Flag | What it writes | NVS | When |
|------|----------------|-----|------|
| (default) | app at `0x10000`, plus `boot_app0` so the chip boots the image just written | kept | routine update |
| `--full` | bootloader + partitions + boot_app0 + app | kept, then `SETID` | virgin chip or recovery |
| `--set-id` | app, then `SETID` | kept | renumber |
| `--set-board` | nothing | `SETBOARD` only | correct the hardware board version |

`--node`, `--ident`, and `--board-version` skip the prompts. Ident defaults to `RX<node_id>`.

## Serial

115200 8N1, one command per line. These are accepted on the USB port in every role. The hub WebSocket does not offer them.

```
GETID
SETID <1-65535> <ident> [board_version 1-255]
SETBOARD <1-255>
WIPEID
```

`SETID`, `SETBOARD`, and `WIPEID` reboot the chip. An unprovisioned Omni (`NODE_ID` 0, ident `RX???`) does not start the radio when it is in the receiver role; the status LEDs breathe magenta until it is provisioned. A dongle-role boot still brings the radio up, because the dongle is the master and does not need a node id to talk USB or Wi-Fi. Give it an ident anyway so `/api/info` and the boot log name the unit.

Hub Wi-Fi settings are separate commands (`wifi_get`, `wifi_set`, `wifi_reset`) and survive a routine flash because they live in the same NVS namespace. `WIPEID` clears them along with the identity. See [Omni host dongle](Omni-Host-Dongle#changing-the-ssid-and-password).

## After flashing

**As a receiver on legacy nRF24.** Add it in the UI as a receiver whose ident matches what you provisioned (`RX12`, or whatever you passed to `--ident`). The dongle must be running a **mask-on** firmware (hosted [v29](Firmware-Dongle-v29), or [v30](Firmware-Dongle-v30)). A rescue dongle (v25 / v27) uses the old address scheme and will not connect. Cue modules on the output header select this role; the board-count ADC has to read below 7000.

**As a dongle.** Plug in the host module instead of cue modules and power-cycle. Hub switch open: USB, and the laptop connects as it would to a clip-on dongle. Hub switch closed: the Wi-Fi hub, and either the [mobile app](Mobile-Hub-App) or the laptop's wireless link connects. The boot log prints `Role:` so you can confirm which one you got.
