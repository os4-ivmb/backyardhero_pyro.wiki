# Dongle firmware v26

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Normal (mask-on) build. Superseded by [v29](Firmware-Dongle-v29). |
| **Pairs with receiver** | v24+ only. |
| **Predecessor** | [v25](Firmware-Dongle-v25) (rescue) |

## Downloads

| File | Download |
|------|----------|
| `os4_dongle_v26.bin` | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v26.bin) |

## Release notes

Follow-up to the [v25](Firmware-Dongle-v25) rescue. Restores `RF_ADDR_ENTROPY_MASK` (`0xA3C5E1B400`). Flash after stranded v23 units have been OTA'd forward. Does not talk to pre-v24 receivers.
