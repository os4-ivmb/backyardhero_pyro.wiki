# Receiver firmware v10

| | |
|---|---|
| **Released** | 2026-05 |
| **Status** | Superseded by [v11](Firmware-Receiver-v11) |
| **Pairs with dongle** | v8+ |
| **Predecessor** | v9 |
| **Notable** | RF address aliasing fix — coordinated bump with dongle FW v8. |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_receiver_v10.bin` | App partition. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v10.bin) |
| `os4_receiver_v10.bootloader.bin` | Chip bootloader. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v10.bootloader.bin) |
| `os4_receiver_v10.partitions.bin` | Partition table. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v10.partitions.bin) |
| `os4_receiver_v10.boot_app0.bin` | OTA "next-app" pointer. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v10.boot_app0.bin) |

## Release notes

**Fix RF address aliasing.** `RECEIVER_BASE` is now arithmetically *added* to `NODE_ID` instead of OR'd. Pre-v10 receivers with even `NODE_ID`s already used `BASE+N` by accident (because `OR` with `0x01 == +1` when LSB=0), so they don't move; receivers with odd `NODE_ID`s shift up by one address slot. **Pair only with dongle FW v8+.**

## Upgrade notes

* **Coordinated upgrade**: bump the dongle to FW v8+ at the same time, or odd-`NODE_ID` receivers will be deaf.
* Operationally most fleets only have a handful of odd-`NODE_ID` units; identifying them is straightforward (see also [v16](Firmware-Receiver-v16) for at-a-glance `NODE_ID` boot LEDs).

## How to flash

* Wired only. **[Flashing a receiver](Flashing-a-Receiver#step-2--flash-with-flash_receiverpy)**.
