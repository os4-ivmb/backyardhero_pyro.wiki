# Dongle firmware v28

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Normal (mask-on) build. Superseded by [v29](Firmware-Dongle-v29). |
| **Pairs with receiver** | v24+ only. |
| **Predecessor** | [v27](Firmware-Dongle-v27) (rescue) |

## Downloads

| File | Download |
|------|----------|
| `os4_dongle_v28.bin` | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v28.bin) |

The other three artifacts (`bootloader`, `partitions`, `boot_app0`) are in the same directory.

## Release notes

Follow-up to the [v27](Firmware-Dongle-v27) rescue, identical to [v26](Firmware-Dongle-v26): restores `RF_ADDR_ENTROPY_MASK` (`0xA3C5E1B400`). Flash this after the rescue dongle has OTA'd stranded v23 receivers forward.
