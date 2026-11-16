# Dongle firmware v3

| | |
|---|---|
| **Released** | 2025-01 |
| **Status** | Historical — superseded by [v4](Firmware-Dongle-v4) |
| **Pairs with receiver** | v7+ |
| **Predecessor** | [v2](Firmware-Dongle-v2) |
| **Notable** | Migrated off RF24Mesh — direct point-to-point addressing. |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_dongle_v3.bin` | App partition. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v3.bin) |
| `os4_dongle_v3.bootloader.bin` | Chip bootloader. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v3.bootloader.bin) |
| `os4_dongle_v3.partitions.bin` | Partition table. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v3.partitions.bin) |
| `os4_dongle_v3.boot_app0.bin` | OTA "next-app" pointer. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v3.boot_app0.bin) |

## Release notes

**Migrated from `RF24Mesh` to pure `RF24`** with deterministic addressing. Removed the mesh routing overhead — the direct nRF24L01+PA+LNA range made mesh unnecessary, and the routing layer's failure modes were complicating debugging.

## Upgrade notes

* **Hard wire-protocol break** with v2 and earlier (the mesh routing header is gone).
* Pair with receiver FW v7+.

## How to flash

* **[Flashing a dongle](Flashing-a-Dongle#step-2--flash-with-flash_donglepy)**.
