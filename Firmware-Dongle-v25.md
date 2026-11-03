# Dongle firmware v25 (rescue)

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Rescue build. Mask **off**. |
| **Pairs with receiver** | Pre-v24 only. Cannot talk to v24+. |
| **Predecessor** | v22 (no v23 or v24 dongle was cut; the number jumps to line up with the receiver line) |

## Downloads

| File | Download |
|------|----------|
| `os4_dongle_v25.bin` | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v25.bin) |

## Release notes

Temporary rescue: disables the H8 RF address entropy mask so the dongle can reach pre-v24 receivers — specifically v23 units stranded by the v20/v24 addressing break — and OTA them forward. A v25 dongle cannot talk to v24+ receivers. The follow-up that restores the mask is [v26](Firmware-Dongle-v26). A second identical rescue is [v27](Firmware-Dongle-v27).
