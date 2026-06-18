# Firmware downloads

Prebuilt binaries for the Backyard Hero receiver and dongle. All binaries are hosted at:

```
https://backyard-hero.com/download/firmware/
```

> **OTA-flashing receivers in the field?** You only need the `os4_receiver_v<N>.bin` (app partition). See [OTA Flashing](OTA-Flashing) — the daemon will pick up any `.bin` you stage. The bootloader / partitions / boot_app0 files are only needed for the first wired flash on a fresh board (or for full recovery).

## Latest releases

### Receiver — **[v25](Firmware-Receiver-v25)**

| File | Purpose | Download |
|------|---------|----------|
| `os4_receiver_v25.bin` | App partition (~340 KB). Used for routine updates and OTA. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.bin) |
| `os4_receiver_v25.bootloader.bin` | Chip bootloader. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.bootloader.bin) |
| `os4_receiver_v25.partitions.bin` | Partition table. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.partitions.bin) |
| `os4_receiver_v25.boot_app0.bin` | OTA "next-app" pointer. Flashed every time. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.boot_app0.bin) |

See **[Receiver firmware releases](Firmware-Receiver)** for the full version index and per-version release notes.

### Dongle — **[v21](Firmware-Dongle-v21)**

| File | Purpose | Download |
|------|---------|----------|
| `os4_dongle_v21.bin` | App partition. Used for routine updates. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v21.bin) |
| `os4_dongle_v21.bootloader.bin` | Chip bootloader. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v21.bootloader.bin) |
| `os4_dongle_v21.partitions.bin` | Partition table. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v21.partitions.bin) |
| `os4_dongle_v21.boot_app0.bin` | OTA "next-app" pointer. Flashed every time. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v21.boot_app0.bin) |

See **[Dongle firmware releases](Firmware-Dongle)** for the full version index and per-version release notes.

## Pairing matrix

Receiver and dongle firmware evolve together. **Always run a compatible pair** — protocol overhauls at receiver v9 / dongle v4, OTA at receiver v15 / dongle v10, and config-query at receiver v22 / dongle v16 are all wire-protocol-breaking.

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

The current pair (**receiver v25 + dongle v21**) is the recommended baseline for any new install.

## Flashing instructions

| Scenario | Receiver | Dongle |
|----------|----------|--------|
| First-time flash (fresh board) | [Flashing a receiver](Flashing-a-Receiver#first-flash) | [Flashing a dongle](Flashing-a-Dongle#first-flash) |
| Routine wired update | [Flashing a receiver → routine flash](Flashing-a-Receiver#routine-flash) | [Flashing a dongle → routine flash](Flashing-a-Dongle#routine-flash) |
| Update without removing receivers from the field | [OTA Flashing](OTA-Flashing) | n/a (dongle is wired-only) |

## File naming

Receiver binaries are produced by `devices/utils/build_receiver.sh`. Each `FW_VERSION` produces four artifacts:

```
os4_receiver_v<N>.bin              - app partition          (flash @ 0x10000)
os4_receiver_v<N>.bootloader.bin   - chip bootloader        (flash @ 0x1000)
os4_receiver_v<N>.partitions.bin   - partition table        (flash @ 0x8000)
os4_receiver_v<N>.boot_app0.bin    - OTA next-app pointer   (flash @ 0xe000)
```

Dongle binaries follow the same convention (`os4_dongle_v<N>.*`). The default ESP32-S2 partition layout sandwiches NVS at `0x9000–0xdfff`, so flashing only those four regions preserves the chip's NVS — and therefore the receiver's `NODE_ID` / `RECEIVER_IDENT`. See [Flashing a Receiver](Flashing-a-Receiver#nvs-preservation) for details.
