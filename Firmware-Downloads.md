# Firmware downloads

Use [current firmware and desktop downloads](https://backyard-hero.com/firmware.html) for the live release table. The site reads each product’s feed separately. The version tables below are dated snapshots.

## What "latest" means

Checked on **14 December 2026**. Source versions include the local changes in the development checkout. The published column comes from each product’s `latest.json`.

| Product | Published feed | Source | Version location under `devices/` |
| --- | --- | --- | --- |
| Dedicated receiver | [v25](https://backyard-hero.com/download/firmware/receiver/latest.json) | v38 | `os4_receiver/firmware_version.h` |
| Dedicated dongle | [v29](https://backyard-hero.com/download/firmware/dongle/latest.json) | v38 | `os4_dongle/firmware_version.h` |
| [Omni](BYH-Omni), either role | [v36](https://backyard-hero.com/download/firmware/omni/latest.json) | v49 | `byh_omni/omni_version.h` |

**Check the product and radio before comparing versions.** The host distinguishes an Omni from a dedicated receiver or dongle. It checks availability for the selected nRF24 or SX1280 radio and reads the image’s application descriptor. Older images without a radio declaration are treated as nRF24. A missing radio hint in a feed does not establish compatibility. The older aggregate manifest can disagree with the individual feeds.

Use [Settings → Flash](UI-Settings-Page#flash) in the source preview or **Debug** in older versions to review available updates. The [firmware API](API-Reference) can return cached data when offline. The build identifiers above do not guarantee that a particular update will appear for your board.

The **source preview** pins sizes and hashes for the three legacy releases above. New feed entries need a valid signature against a configured verification key. Stale entries are for display only. If the release changes after review, the host asks for confirmation again. See the [job API](API-Reference#firmware) for update and confirmation behavior.

### Hosted receiver — **[v25](Firmware-Receiver-v25)**

| File | Purpose | Download |
|------|---------|----------|
| `os4_receiver_v25.bin` | App partition (~340 KB). Used for routine updates and OTA. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.bin) |
| `os4_receiver_v25.bootloader.bin` | Chip bootloader. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.bootloader.bin) |
| `os4_receiver_v25.partitions.bin` | Partition table. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.partitions.bin) |
| `os4_receiver_v25.boot_app0.bin` | OTA "next-app" pointer. Flashed every time. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.boot_app0.bin) |

### Hosted dongle — **[v29](Firmware-Dongle-v29)**

| File | Purpose | Download |
|------|---------|----------|
| `os4_dongle_v29.bin` | App partition. Used for routine updates. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v29.bin) |
| `os4_dongle_v29.bootloader.bin` | Chip bootloader. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v29.bootloader.bin) |
| `os4_dongle_v29.partitions.bin` | Partition table. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v29.partitions.bin) |
| `os4_dongle_v29.boot_app0.bin` | OTA "next-app" pointer. Flashed every time. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v29.boot_app0.bin) |

See **[Receiver firmware releases](Firmware-Receiver)** and **[Dongle firmware releases](Firmware-Dongle)** for the full index. Omni is documented on **[BYH Omni](BYH-Omni)**.

## Pairing matrix

This historical matrix covers the nRF24 releases through v30. See the product feeds above for current listings. It does not cover SX1280.

Receiver and dongle firmware evolve together. **Always run a compatible pair.** The ACK-payload cut (receiver v9 / dongle v4), OTA (receiver v15 / dongle v10), config-query (receiver v22 / dongle v16), and the RF address mask (receiver v24 / dongle v20) are wire-breaking.

| Capability | Min receiver FW | Min dongle FW |
|------------|-----------------|---------------|
| Mesh (legacy, removed) | ≤ v6 | ≤ v2 |
| Pure RF24 + deterministic addressing | v7 | v3 |
| ACK-payload protocol, dynamic payloads, packed `SHOW_LOADN` | v9 | v4 |
| `forget IDENT` host-driven registration | any v9+ | v5 |
| RF spectrum scan | any v9+ | v6 |
| Push-on-arrival `rxupd` telemetry | any v9+ | v7 |
| Adaptive disconnect detection | v11 | any v8+ |
| OTA flash | v15 | v10 |
| `flash_recover` escalation (radio recovery) | v15 | v14 |
| Receiver-side config query/set (`rxcfg`) | v22 | v16 |
| RF address entropy mask (breaking) | v24 | v20, and **not** the rescue builds |
| OTA CRC32, rollback confirm, chunk resume | v24 | v20 |
| Config re-query after a short dropout | any v22+ | v29 |
| 16-bit `NODE_ID` (1–65535) | v30 | v30 |

**Mask on** (normal): dongle v20–v22, v26, v28, v29, v30. These talk to receiver v24+ and to an [Omni](BYH-Omni) in receiver role. They do not talk to receiver v23 and older.

**Mask off** (rescue only): dongle [v25](Firmware-Dongle-v25) and [v27](Firmware-Dongle-v27). These talk to pre-v24 receivers so you can OTA them forward. They do not talk to v24+ or to an Omni. Procedure: [June 2026: receiver won't connect](06-2026-‐-Receiver-wont-connect-to-dongle!).

See [receiver release notes](Firmware-Receiver) and [dongle release notes](Firmware-Dongle) for the changes in each documented release.

## Flashing instructions

| Scenario | Receiver | Dongle |
|----------|----------|--------|
| First-time flash (fresh board) | [Flashing a receiver](Flashing-a-Receiver#flash_receiverpy---full) | [Flashing a dongle](Flashing-a-Dongle#step-2--flash-with-flash_donglepy) |
| Routine wired update | [Flashing a receiver → routine flash](Flashing-a-Receiver#step-2--flash-with-flash_receiverpy) | [Flashing a dongle → routine flash](Flashing-a-Dongle#step-2--flash-with-flash_donglepy) |
| Update without removing receivers from the field | [OTA Flashing](OTA-Flashing) | n/a (dongle is wired-only) |

## Source build requirements

Desktop installation and the first test do not require a firmware build. For developers, `devices/utils/firmware.py` owns the three product profiles. The `build_receiver.sh`, `build_dongle.sh` and `build_omni.sh` wrappers delegate to it. Use the wrapper’s `--metadata` option to inspect the expected tag, version, board and libraries without compiling.

The reviewed profile requires Arduino CLI 1.4.1 and ESP32 core 3.1.1. By default the wrappers check existing dependencies offline. The optional `--install` flag installs the pinned core and libraries with an existing CLI. The Omni profile includes both radio families. The builder validates the descriptor, image size and checksum before writing the versioned files and updating the `latest` links.

## File naming

Receiver binaries are produced by `devices/utils/build_receiver.sh`. Each `FW_VERSION` produces four artifacts:

```
os4_receiver_v<N>.bin              - app partition          (flash @ 0x10000)
os4_receiver_v<N>.bootloader.bin   - chip bootloader        (flash @ 0x1000)
os4_receiver_v<N>.partitions.bin   - partition table        (flash @ 0x8000)
os4_receiver_v<N>.boot_app0.bin    - OTA next-app pointer   (flash @ 0xe000)
```

Dongle binaries follow the same convention (`os4_dongle_v<N>.*`). The default ESP32-S2 partition layout sandwiches NVS at `0x9000–0xdfff`, so flashing only those four regions preserves the chip's NVS — and therefore the receiver's `NODE_ID` / `RECEIVER_IDENT`. See [Flashing a Receiver](Flashing-a-Receiver#how-nvs-is-preserved) for details.
