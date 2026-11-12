# Dongle firmware v30 (current in source)

| | |
|---|---|
| **Released** | 2026-08-16 |
| **Status** | Current in the repo (`#define FW_VERSION 30`). Not in the hosted download set yet — build it with `devices/utils/build_dongle.sh`. The site's `latest.json` still points at [v29](Firmware-Dongle-v29). |
| **Pairs with receiver** | [v30](Firmware-Receiver-v30) for 16-bit IDs. Mask is **on**, so this dongle talks to receiver v24+ (including an [Omni](BYH-Omni) in receiver role) and does **not** talk to v23 and older. |
| **Predecessor** | [v29](Firmware-Dongle-v29) |

## Release notes

Backward-compatible 16-bit receiver IDs.

- Legacy ACK payloads stay valid. Status and OTA add an optional trailing high byte; config responses use `reserved[0]`.
- Command payloads are unchanged.
- The RF destination address and the dongle's poll-table bookkeeping widen to `uint16_t`. Idents of the form `RX<n>` parse `n` up to 65535.
- `BOARD_VERSION` in this sketch is 2 (V2 dongle board).

## How to flash

Build from source, then use [Flashing a dongle](Flashing-a-Dongle). In-app "Flash Latest" still serves [v29](Firmware-Dongle-v29).
