# Dongle firmware v20

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Superseded. This is the breaking RF-address release. No hosted `os4_dongle_v20.bin` is in the download tree; [v21](Firmware-Dongle-v21) is the first published mask-on build after it. |
| **Pairs with receiver** | [v24](Firmware-Receiver-v24)+ only. |
| **Predecessor** | v19 (V2 board; no separate protocol note) |

## Release notes

Breaking RF change. `receiverAddress()` XORs `RF_ADDR_ENTROPY_MASK` (`0xA3C5E1B400`) into the computed address. The low mask byte is `0x00`, so each node id still maps to a unique address. The receiver applies the same mask.

A v20 dongle only talks to a v24+ receiver. It pairs with the receiver's OTA durability work (CRC32, rollback confirm, chunk resume) in the same release. Later rescue builds [v25](Firmware-Dongle-v25) and [v27](Firmware-Dongle-v27) turn the mask off on purpose; [v26](Firmware-Dongle-v26), [v28](Firmware-Dongle-v28), and everything after turn it back on.
