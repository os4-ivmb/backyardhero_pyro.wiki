# Receiver firmware v6

| | |
|---|---|
| **Released** | 2025-01 |
| **Status** | Historical — first version with formal release tracking. |
| **Pairs with dongle** | v2+ |
| **Predecessor** | v5 (no formal notes) |
| **Notable** | First release after the version-tracking system was introduced. |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_receiver_v6.bin` | App partition. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v6.bin) |
| `os4_receiver_v6.bootloader.bin` | Chip bootloader. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v6.bootloader.bin) |
| `os4_receiver_v6.partitions.bin` | Partition table. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v6.partitions.bin) |
| `os4_receiver_v6.boot_app0.bin` | OTA "next-app" pointer. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v6.boot_app0.bin) |

## Release notes

**Added `FW_VERSION` tracking system with version-history comments.** This is the first release where firmware versions are first-class — the boot LED and ACK-payload status both report `FW_VERSION` so the host can verify what's actually running on each unit.

No functional changes from v5 beyond the version-stamping infrastructure.

## Upgrade notes

* No wire-protocol changes from v5.
* Listed here primarily for completeness — recommend going straight to a recent version unless you have a reason to stay back.

## How to flash

* Wired only. **[Flashing a receiver](Flashing-a-Receiver#step-2--flash-with-flash_receiverpy)**.
