# Firmware downloads

Prebuilt binaries for the Backyard Hero receiver and dongle. All binaries are hosted at:

```
https://backyard-hero.com/download/firmware/
```

> **OTA-flashing receivers in the field?** You only need the `os4_receiver_v<N>.bin` (app partition). See [OTA Flashing](OTA-Flashing) — the daemon will pick up any `.bin` you stage. The bootloader / partitions / boot_app0 files are only needed for the first wired flash on a fresh board (or for full recovery).

## What "latest" means

Two numbers are easy to mix up:

| | Receiver | Dongle | Omni |
|--|----------|--------|------|
| **In the repo** (`#define FW_VERSION`) | **[v30](Firmware-Receiver-v30)** | **[v30](Firmware-Dongle-v30)** | **[v34](BYH-Omni)** |
| **Hosted here / in-app Flash Latest** (`latest.json`) | **[v25](Firmware-Receiver-v25)** | **[v29](Firmware-Dongle-v29)** | not published |

v26–v30 exist in source and are not in the download tree yet. Build them with `devices/utils/build_receiver.sh` and `devices/utils/build_dongle.sh`. Omni source is **v34** (`devices/utils/build_omni.sh`); it is not in the download tree either. The UI's Flash Latest button follows `latest.json`, so it still installs receiver v25 and dongle v29.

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

The hosted pair to install today is **receiver v25 + dongle v29**. The pair in source, once you build it, is **receiver v30 + dongle v30**.

## Flashing instructions

| Scenario | Receiver | Dongle |
|----------|----------|--------|
| First-time flash (fresh board) | [Flashing a receiver](Flashing-a-Receiver#flash_receiverpy---full) | [Flashing a dongle](Flashing-a-Dongle#step-2--flash-with-flash_donglepy) |
| Routine wired update | [Flashing a receiver → routine flash](Flashing-a-Receiver#step-2--flash-with-flash_receiverpy) | [Flashing a dongle → routine flash](Flashing-a-Dongle#step-2--flash-with-flash_donglepy) |
| Update without removing receivers from the field | [OTA Flashing](OTA-Flashing) | n/a (dongle is wired-only) |

## File naming

Receiver binaries are produced by `devices/utils/build_receiver.sh`. Each `FW_VERSION` produces four artifacts:

```
os4_receiver_v<N>.bin              - app partition          (flash @ 0x10000)
os4_receiver_v<N>.bootloader.bin   - chip bootloader        (flash @ 0x1000)
os4_receiver_v<N>.partitions.bin   - partition table        (flash @ 0x8000)
os4_receiver_v<N>.boot_app0.bin    - OTA next-app pointer   (flash @ 0xe000)
```

Dongle binaries follow the same convention (`os4_dongle_v<N>.*`). The default ESP32-S2 partition layout sandwiches NVS at `0x9000–0xdfff`, so flashing only those four regions preserves the chip's NVS — and therefore the receiver's `NODE_ID` / `RECEIVER_IDENT`. See [Flashing a Receiver](Flashing-a-Receiver#how-nvs-is-preserved) for details.
