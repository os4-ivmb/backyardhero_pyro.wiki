# Dongle firmware v6

| | |
|---|---|
| **Released** | 2026-05 |
| **Status** | Superseded by [v7](Firmware-Dongle-v7) |
| **Pairs with receiver** | v9+ |
| **Predecessor** | [v5](Firmware-Dongle-v5) |
| **Notable** | RF spectrum scan. |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_dongle_v6.bin` | App partition. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v6.bin) |
| `os4_dongle_v6.bootloader.bin` | Chip bootloader. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v6.bootloader.bin) |
| `os4_dongle_v6.partitions.bin` | Partition table. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v6.partitions.bin) |
| `os4_dongle_v6.boot_app0.bin` | OTA "next-app" pointer. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v6.boot_app0.bin) |

## Release notes

**RF spectrum scan.**

* `scan [passes [chStart chEnd]]` serial command runs an RPD-based congestion sweep and emits a single `{"type":"scan_result", ...}` line that the host parses and persists.
* Per-second status JSON now includes `ch` (current `rfChannel`) so the UI can show the active frequency without a separate query.

## Upgrade notes

* No wire-protocol break.
* The host's `scan_radio` daemon command (and the **Settings → RF** UI) requires this dongle FW to function.

## How to flash

* **[Flashing a dongle](Flashing-a-Dongle#step-2--flash-with-flash_donglepy)**.
