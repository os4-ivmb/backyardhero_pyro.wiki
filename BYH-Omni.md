# BYH Omni

`devices/byh_omni/` is a second receiver-class board. Firmware is `byh_omni.ino`, **`FW_VERSION` 1**. It speaks the same masked nRF24 protocol as a current dongle (entropy mask `0xA3C5E1B400`), so it pairs with a **mask-on** dongle (v20–v22, v26, v28, v29, or source v30). Rescue dongles v25 and v27 will not see it.

Hardware walkthrough and charging notes live in the repo at `devices/byh_omni/GETTING_STARTED.md`. This page is the firmware and host-tooling summary.

## What it is

One binary, provisioned over USB like a v14+ receiver, but with its own NVS namespace and a board-count ADC that also selects an operating mode.

| | Omni v1 | `os4_receiver` v30 |
|--|---------|---------------------|
| Sketch | `devices/byh_omni/byh_omni.ino` | `devices/os4_receiver/os4_receiver.ino` |
| Artifacts | `byh_omni_v<N>.*` | `os4_receiver_v<N>.*` |
| NVS namespace | `byh_omni` | `byh_rx` |
| Identity keys | `node_id` (uint8), `ident` | `node_id` (legacy uint8), `node_id16`, `ident`, `board_ver` |
| `NODE_ID` range | 1–254 | 1–65535 |
| Default ident | `O<node_id>` (`O???` when unprovisioned) | `RX<node_id>` |
| Board version | compile-time `BOARD_VERISON` 1 | NVS `board_ver`, default 9 |
| Modes | Host, cue receiver, DMX receiver | Cue receiver |

`SETID` is `SETID <1-254> <ident>`. There is no `GETBOARD` / `SETBOARD` and no `node_id16` key. `WIPEID` returns the module to the unprovisioned magenta breath, same idea as a receiver.

## Modes

`setBoardCount()` reads the board-count ADC and picks a mode before it picks a board count:

| ADC | Mode |
|-----|------|
| ≤ 500 | `OMNI_MODE_HOST` |
| ≥ 4000 | `OMNI_MODE_DMX_RECEIVER` |
| otherwise | `OMNI_MODE_CUE_RECEIVER` |

Cue-receiver behavior (schedule preload, ACK status, OTA, fire duration in NVS key `fire_dur`, default 1000 ms, clamp 50–5000) follows the receiver firmware. Fire-duration and OTA message types are the same opcodes (`RECEIVER_CONFIG_QUERY` 18, OTA 13–17).

## Build and flash

```bash
devices/utils/build_omni.sh
devices/utils/flash_omni.py --full          # first flash; prompts, then SETID
devices/utils/flash_omni.py                 # routine app update; keeps NVS
```

`flash_omni.py` stores identity in the `byh_omni` namespace. Routine updates preserve that partition. `--full` and `--set-id` provision with `SETID` and default the ident to `O<node_id>`.

See [Flashing an Omni](Flashing-an-Omni).

## Status LEDs

Three status LEDs by the output port. Boot encodes `FW_VERSION` and `NODE_ID` as 3-digit colors, the same scheme as receiver [v16](Firmware-Receiver-v16). While running, the third LED follows show state: orange while loading, cyan when loaded, magenta in the pre-start window, white while the show is running, off when idle.
