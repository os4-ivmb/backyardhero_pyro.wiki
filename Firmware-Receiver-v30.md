# Receiver firmware v30 (current in source)

| | |
|---|---|
| **Released** | 2026-08-16 |
| **Status** | Current in the repo (`#define FW_VERSION 30`). Not in the hosted download set yet — build it with `devices/utils/build_receiver.sh`. The site's `latest.json` still points at [v25](Firmware-Receiver-v25). |
| **Pairs with dongle** | [v30](Firmware-Dongle-v30) for 16-bit IDs. RF addressing still uses the entropy mask, so the dongle must be a normal (mask-on) build: v20–v22, v26, v28, v29, or v30. Rescue dongles [v25](Firmware-Dongle-v25) and [v27](Firmware-Dongle-v27) cannot talk to this receiver. |
| **Predecessor** | [v29](Firmware-Receiver-v29) |

## Release notes

Backward-compatible 16-bit receiver IDs (`NODE_ID` 1–65535).

- Existing wire fields stay where they are and carry the **low byte**.
- Status and OTA ACK payloads append a `nodeIDHigh` byte. The status struct is exactly 32 bytes.
- Config responses put the high byte in `reserved[0]`.
- Downlink command payloads are unchanged.
- NVS adds `node_id16` (uint16). The legacy `node_id` uchar key is still read as a fallback, and IDs ≤ 255 are mirrored into it so a rollback to older firmware keeps the same identity.

`SETID` accepts `SETID <1-65535> <ident> [board_version 1-255]`.

## How to flash

Build from source, then use [Flashing a receiver](Flashing-a-Receiver). Hosted OTA "Flash Latest" still serves [v25](Firmware-Receiver-v25) until a v30 binary is published.
