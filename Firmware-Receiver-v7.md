# Receiver firmware v7

| | |
|---|---|
| **Released** | 2025-01 |
| **Status** | Historical — superseded by v8, then [v9](Firmware-Receiver-v9) |
| **Pairs with dongle** | v3+ |
| **Predecessor** | [v6](Firmware-Receiver-v6) |
| **Notable** | Migrated off RF24Mesh — direct point-to-point addressing. |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_receiver_v7.bin` | App partition. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v7.bin) |
| `os4_receiver_v7.bootloader.bin` | Chip bootloader. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v7.bootloader.bin) |
| `os4_receiver_v7.partitions.bin` | Partition table. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v7.partitions.bin) |
| `os4_receiver_v7.boot_app0.bin` | OTA "next-app" pointer. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v7.boot_app0.bin) |

## Release notes

**Migrated from `RF24Mesh` to pure `RF24`** with deterministic addressing. Removed the mesh routing overhead — the direct nRF24L01+PA+LNA range (1000+ yards) made mesh unnecessary, and the routing layer's failure modes were complicating debugging.

## Upgrade notes

* **Hard wire-protocol break** with v6 and earlier. Pair with dongle FW v3+.
* Run a coordinated fleet upgrade.

## How to flash

* Wired only. **[Flashing a receiver](Flashing-a-Receiver#step-2--flash-with-flash_receiverpy)**.
