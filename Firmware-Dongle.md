# Dongle firmware releases

Release notes through v30. For source versions, published images and radio compatibility, see [Firmware downloads](Firmware-Downloads).

| Version | Date | Highlights | Pairs with receiver |
|---------|------|------------|---------------------|
| **[v30](Firmware-Dongle-v30)** | 2026-08 | 16-bit receiver IDs in the poll table and RF address. ACK high byte is optional. Command payloads unchanged. Mask on. | v30 (talks to any v24+) |
| **[v29](Firmware-Dongle-v29)** *(hosted latest)* | 2026-06 | Re-query receiver config after ~4 missed polls (8 s floor), not only on registration. Mask on. | v24+ |
| [v28](Firmware-Dongle-v28) | 2026-06 | Restores the address mask after the v27 rescue. Same bits as v26. | v24+ |
| [v27](Firmware-Dongle-v27) | 2026-06 | Rescue. Mask off, so stranded v23 units can be OTA'd. Cannot talk to v24+. | ≤ v23 |
| [v26](Firmware-Dongle-v26) | 2026-06 | Restores the address mask after the v25 rescue. | v24+ |
| [v25](Firmware-Dongle-v25) | 2026-06 | Rescue. Mask off. No v23/v24 dongle was cut. | ≤ v23 |
| [v21](Firmware-Dongle-v21) | 2026-06 | `startload` no longer treats show id 1–10 as a repeat count. Not an RF change. Mask on. | v24+ |
| [v20](Firmware-Dongle-v20) | 2026-06 | Breaking RF address entropy mask (`0xA3C5E1B400`). Not published as its own bin. | v24+ |
| v19 | 2026-05 | Marked in source as the V2 board build. `BOARD_VERSION` is 2. | v22+ |
| v18 | 2026-05 | Command priority. No further note in the sketch. | v22+ |
| v17 | 2026-05 | `flash_begin` clears a half-open OTA session before starting a new one. | v15+ |
| [v16](Firmware-Dongle-v16) | 2026-05 | Receiver-side configuration query/set (`rxcfg`). Per-receiver `fw` / `bv` / `nb` / `nbd` / `ca` / `fd` in status JSON. Pre-mask. | v22+ |
| [v15](Firmware-Dongle-v15) | 2026-05 | Non-blocking OTA serial writes + faster WDT recovery. | v15+ |
| [v14](Firmware-Dongle-v14) | 2026-05 | OTA dongle lockup recovery + `flash_recover` escalation + `flash_ping` liveness command. | v15+ |
| [v10](Firmware-Dongle-v10) | 2026-05 | OTA flash mode. New `flash_begin` / `flash_data` / `flash_end` / `flash_abort` serial commands. | v15+ |
| [v9](Firmware-Dongle-v9) | 2026-05 | Clamp `clockSyncIntervalMs` and friends; scrub queued commands on `forget`. | v9+ |
| [v7](Firmware-Dongle-v7) | 2026-05 | Push-on-arrival receiver telemetry (`rxupd` JSON line per ACK). | v9+ |
| [v6](Firmware-Dongle-v6) | 2026-05 | RF spectrum scan command + active `ch` in per-second status. | v9+ |
| [v5](Firmware-Dongle-v5) | 2026-04 | Host-driven receiver registration: `forget IDENT` serial command. | v9+ |
| [v4](Firmware-Dongle-v4) | 2026-04 | ACK-payload protocol overhaul. TDMA-style polling, `MAX_RECEIVERS=32`, packed `SHOW_LOADN`. | v9+ |
| [v3](Firmware-Dongle-v3) | 2025-01 | Migrated from RF24Mesh to pure RF24 with deterministic addressing. | v7+ |
| [v2](Firmware-Dongle-v2) | 2025-01 | Added `FW_VERSION` tracking system with version-history comments. | v6+ |
| v1 | — | Initial: basic mesh networking and command queuing. Not separately documented. | — |

## What's in each download

Each dongle release ships four files (mirroring the receiver build layout):

```
os4_dongle_v<N>.bin              app partition           (flash @ 0x10000)
os4_dongle_v<N>.bootloader.bin   chip bootloader         (flash @ 0x1000)
os4_dongle_v<N>.partitions.bin   partition table         (flash @ 0x8000)
os4_dongle_v<N>.boot_app0.bin    OTA next-app pointer    (flash @ 0xe000)
```

The dongle has no over-the-air update path — it's wired-only, but updates are quick (it's right there on USB). Routine updates only need the `.bin`; first-time flashes need all four.

## How to upgrade

See [Flashing a dongle](Flashing-a-Dongle) and [Firmware downloads](Firmware-Downloads) for compatible products and radio families.

## How to add a new release page

1. Check the version header and [build profile](Firmware-Downloads#source-build-requirements). The source preview uses `.github/workflows/release-firmware.yml` for tagged releases. A manually built candidate may be unpublished.
2. Check that the product feed and linked files correspond to the published version. Keep unpublished changes labeled as source only.
3. Add an entry to this index and create a page modeled on [v30](Firmware-Dongle-v30). Record the change, date, radio family and compatibility. Update the dated table in [Firmware downloads](Firmware-Downloads).
