# Receiver firmware v24

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Superseded by [v30](Firmware-Receiver-v30) in source and by [v25](Firmware-Receiver-v25) as the hosted binary. |
| **Pairs with dongle** | Dongle **v20+** with the RF address entropy mask **on**. Rescue dongles v25 and v27 have the mask off and cannot reach this receiver. |
| **Predecessor** | [v23](Firmware-Receiver-v23) |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_receiver_v24.bin` | App partition. Routine updates and OTA. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v24.bin) |
| `os4_receiver_v24.bootloader.bin` | Chip bootloader. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v24.bootloader.bin) |
| `os4_receiver_v24.partitions.bin` | Partition table. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v24.partitions.bin) |
| `os4_receiver_v24.boot_app0.bin` | OTA next-app pointer. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v24.boot_app0.bin) |

## Release notes

Breaking RF change. Ship with a matching mask-on dongle. See [June 2026: receiver won't connect](06-2026-‐-Receiver-wont-connect-to-dongle!) if a newer dongle can no longer see older receivers.

- **H8.** `receiverReadAddress()` XORs `RF_ADDR_ENTROPY_MASK` (`0xA3C5E1B400`) into the address so the near-all-zero nRF24 address bytes are scattered. The dongle applies the same mask. A v24+ receiver does not hear a pre-v20 dongle, and a mask-on dongle does not hear a v23-or-older receiver.
- **H1.** End-to-end CRC32 is checked. Each OTA chunk is folded into a running CRC32; `OTA_END` compares it to the host-supplied CRC **before** `Update.end(true)`. Mismatch tears the transfer down with `OTA_ERR_CRC` (8) instead of committing a bad image.
- **H2.2.** After radio init and NVS identity look healthy, `setup()` calls `esp_ota_mark_app_valid_cancel_rollback()`. On a rollback-enabled bootloader, an image that panics before that point reverts to the previous app. No-op when the core was built without rollback.
- **H3.** Chunk ordering is tolerant. `chunkIdx <= otaLastChunk` is re-acked without rewriting. A gap (`chunkIdx > otaLastChunk + 1`) is declined but does not abort the transfer, so the host can resume from the ACK-reported `lastChunk + 1`.
