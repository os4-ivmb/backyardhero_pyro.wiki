# Dongle firmware v27 (rescue)

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Rescue build. Mask **off**. Do not leave this on a fleet that has already moved to receiver v24+. |
| **Pairs with receiver** | Pre-v24 only (the stranded [v23](Firmware-Receiver-v23) units). Cannot talk to v24+ or to [Omni](BYH-Omni). |
| **Predecessor** | [v26](Firmware-Dongle-v26) |

## Downloads

| File | Download |
|------|----------|
| `os4_dongle_v27.bin` | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v27.bin) |

## Release notes

Identical to [v25](Firmware-Dongle-v25): `RF_ADDR_ENTROPY_MASK` is `0`, so `receiverAddress()` uses the pre-v20 scheme. Use it to operate and OTA receivers that were stranded by the v20/v24 addressing break, then flash a mask-on dongle ([v28](Firmware-Dongle-v28), [v29](Firmware-Dongle-v29), or source [v30](Firmware-Dongle-v30)).

The field procedure is [June 2026: receiver won't connect](06-2026-‐-Receiver-wont-connect-to-dongle!).
