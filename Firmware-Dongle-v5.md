# Dongle firmware v5

| | |
|---|---|
| **Released** | 2026-04 |
| **Status** | Superseded by [v6](Firmware-Dongle-v6) |
| **Pairs with receiver** | v9+ |
| **Predecessor** | [v4](Firmware-Dongle-v4) |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_dongle_v5.bin` | App partition. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v5.bin) |
| `os4_dongle_v5.bootloader.bin` | Chip bootloader. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v5.bootloader.bin) |
| `os4_dongle_v5.partitions.bin` | Partition table. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v5.partitions.bin) |
| `os4_dongle_v5.boot_app0.bin` | OTA "next-app" pointer. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v5.boot_app0.bin) |

## Release notes

**Host-driven receiver registration.**

* `forget IDENT` serial command for host-controlled removal of a receiver from the poll table (host now owns the receiver list via SQLite `Receivers` table; daemon issues `sync` / `forget` to reconcile).

## Upgrade notes

* No wire-protocol break.
* Required by the modern host workflow where receivers are managed in SQL and the daemon reconciles the dongle's poll list on every `reload_receivers`.

## How to flash

* **[Flashing a dongle](Flashing-a-Dongle#step-2--flash-with-flash_donglepy)**.
