# BYH Omni

The Omni can act as a receiver, a USB base or a Wi-Fi hub. The version is declared in `devices/byh_omni/omni_version.h`. See [Firmware downloads](Firmware-Downloads) for the published feed. The following hardware notes describe the v10 nRF24 board. Newer host code also recognizes SX1280. Match the radio family as well as the product.

| Plugged into the output header | Role |
|--------------------------------|------|
| Cue modules (board-count ADC below 7000) | Receiver. Speaks the masked nRF24 protocol, so it pairs with a mask-on dongle (v20–v22, v26, v28, v29, or v30). Rescue dongles v25 and v27 will not see it. |
| [Host module](Omni-Host-Dongle), hub switch open | USB dongle. Same line protocol as [`os4_dongle`](Dongle-Firmware), over USB serial. |
| Host module, hub switch closed | Hub dongle. Same protocol over a Wi-Fi AP and a WebSocket, for the [mobile hub app](Mobile-Hub-App) or for the laptop app on that Wi-Fi. |
| Nothing | USB dongle. An empty header reads high on the board-count ADC, which is the dongle threshold. |

Hardware walkthrough, charging, and the startup LED sequence for a receiver-role module live in the repo at `devices/byh_omni/GETTING_STARTED.md`. The host-module switches, the hub, and the phone app are [Omni host dongle](Omni-Host-Dongle) and [Mobile hub app](Mobile-Hub-App). This page is the firmware and host-tooling summary.

## What it is

One binary, provisioned over USB like a current receiver. Identity, fire duration, board version, and hub Wi-Fi settings share the NVS namespace `byh_omni`, so `WIPEID` clears every role at once.

| | Omni | `os4_receiver` v30 |
|--|------|---------------------|
| Sketch | `devices/byh_omni/byh_omni.ino` | `devices/os4_receiver/os4_receiver.ino` |
| Artifacts | `byh_omni_v<N>.*` | `os4_receiver_v<N>.*` |
| NVS namespace | `byh_omni` | `byh_rx` |
| Identity keys | `node_id` (legacy uint8), `node_id16`, `ident`, `board_ver` | `node_id` (legacy uint8), `node_id16`, `ident`, `board_ver` |
| `NODE_ID` range | 1–65535 | 1–65535 |
| Default ident | `RX<node_id>` (`RX???` when unprovisioned) | `RX<node_id>` |
| Board version | NVS `board_ver`, default 10 (the v10 PCB this sketch is built for) | NVS `board_ver`, default 9 |
| Roles | Receiver, USB dongle, hub dongle | Cue receiver |

`SETID` is `SETID <1-65535> <ident> [board_version]`. `SETBOARD <1-255>` changes the board version on its own. `WIPEID` returns the module to the unprovisioned magenta breath. Those commands are serviced on USB serial in every role. The hub WebSocket does not accept them.

The dongle and hub behavior — shift-register switches, the Wi-Fi AP, the WebSocket, and `wifi_set` — lives in `omni_dongle.cpp` and `omni_hub.cpp`, linked into this same sketch. See [Omni host dongle](Omni-Host-Dongle).

## Choosing a role

`setup()` averages the board-count ADC (13-bit) and prints `Board-count ADC:` and `Role:`.

| ADC | Result |
|-----|--------|
| ≥ 7000 | Dongle. The host module's 200 kΩ to ground reads here. So does an empty header. |
| below 7000 | Receiver. The same reading selects a cue-board count of 1–8 (thresholds match a receiver; 1 board is below 1100, 8 boards are below 5000). |

In the dongle branch the firmware reads the host module's inputs once. Input 4 closed selects `hub dongle`; open selects `dongle`. Moving that switch later has no effect until the next power cycle.

Cue-receiver behavior (schedule preload, ACK status, OTA, fire duration in NVS key `fire_dur`, default 1000 ms, clamp 50–5000) follows the receiver firmware. Fire-duration and OTA message types are the same opcodes (`RECEIVER_CONFIG_QUERY` 18, OTA 13–17).

## Build and flash

```bash
devices/utils/build_omni.sh
devices/utils/flash_omni.py --full          # first flash; prompts, then SETID
devices/utils/flash_omni.py                 # routine app update; keeps NVS
```

`flash_omni.py` stores identity in the `byh_omni` namespace. Routine updates preserve that partition. `--full` and `--set-id` provision with `SETID` and default the ident to `RX<node_id>`. `--set-board` sends `SETBOARD` without flashing.

See [Flashing an Omni](Flashing-an-Omni). Do not OTA an `os4_receiver` image onto an Omni, or the reverse. The artifacts are different binaries even though the receiver-role protocol matches.

## Status LEDs

Three status LEDs by the output port.

**Every role, at boot.** Firmware version as three colored digits, then a battery indication (red / yellow / green, one to three LEDs), then a third breath: the node id on a receiver, **yellow on all three LEDs** for either dongle role.

**Receiver, while running.** The third LED follows show state: orange while loading, cyan when loaded, magenta in the pre-start window, white while the show is running, off when idle. The first LED flashes when a radio command arrives. The second carries the sync / battery blink. An unprovisioned module (`NODE_ID` 0, ident `RX???`) breathes magenta and waits for `SETID` over USB; the radio stays off.

**Dongle roles, while running.** All three LEDs are the host-link indicator. USB: pulsing blue until the port is open, then solid green. Hub: pulsing yellow with no Wi-Fi clients, flashing green once a device has associated, solid green once a WebSocket is open. Show state moves to the seven pixels on the host module. See [Omni host dongle](Omni-Host-Dongle#usb-dongle).
