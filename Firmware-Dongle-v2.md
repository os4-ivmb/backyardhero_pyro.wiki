# Dongle firmware v2

| | |
|---|---|
| **Released** | 2025-01 |
| **Status** | Historical — first version with formal release tracking. |
| **Pairs with receiver** | v6+ |
| **Predecessor** | v1 (no formal notes) |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_dongle_v2.bin` | App partition. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v2.bin) |
| `os4_dongle_v2.bootloader.bin` | Chip bootloader. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v2.bootloader.bin) |
| `os4_dongle_v2.partitions.bin` | Partition table. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v2.partitions.bin) |
| `os4_dongle_v2.boot_app0.bin` | OTA "next-app" pointer. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v2.boot_app0.bin) |

## Release notes

**Added `FW_VERSION` tracking system with version-history comments.** First release where dongle versions are first-class — `FW_VERSION` is reported up to the host in the per-second status JSON so the daemon and UI can verify what's actually running.

No functional changes from v1 beyond the version-stamping infrastructure.

## Upgrade notes

* No wire-protocol changes.
* Listed primarily for completeness — recommend going straight to a recent version unless you have a reason to stay back.

## How to flash

* **[Flashing a dongle](Flashing-a-Dongle#step-2--flash-with-flash_donglepy)**.
