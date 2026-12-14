# Receiver firmware releases

Release notes through v30. For source versions, published images and radio compatibility, see [Firmware downloads](Firmware-Downloads).

| Version | Date | Highlights | Pairs with dongle |
|---------|------|------------|-------------------|
| **[v30](Firmware-Receiver-v30)** | 2026-08 | 16-bit `NODE_ID` (1–65535). Low byte stays in the old field; high byte is appended. NVS `node_id16`, legacy `node_id` mirrored for IDs ≤ 255. | v30 (mask-on) |
| [v29](Firmware-Receiver-v29) | 2026-08 | Removes the v26 once-per-second battery serial print. | mask-on v20+ |
| [v28](Firmware-Receiver-v28) | 2026-08 | Board-v10 battery divider when NVS board version ≥ 10. | mask-on v20+ |
| [v27](Firmware-Receiver-v27) | 2026-08 | Board version in NVS. `GETBOARD` / `SETBOARD`. Optional board version on `SETID`. | mask-on v20+ |
| [v26](Firmware-Receiver-v26) | 2026-08 | Battery ADC printed to serial once a second. | mask-on v20+ |
| **[v25](Firmware-Receiver-v25)** *(hosted latest)* | 2026-06 | Published binary the UI's Flash Latest serves. Sketch history records no separate change ("25 why not"). | mask-on; hosted pair is dongle v29 |
| [v24](Firmware-Receiver-v24) | 2026-06 | Breaking RF address mask. OTA CRC32, rollback confirm, tolerant chunk resume. | v20+ mask-on. Not rescue v25/v27. |
| [v23](Firmware-Receiver-v23) | 2026-05 | Maintenance on top of v22. No wire change. **Pre-mask** — needs a rescue dongle (v25 or v27) to OTA forward. | v16+ unmasked |
| [v22](Firmware-Receiver-v22) | 2026-05 | Receiver-side configuration query/set protocol. Persisted `fire_duration_ms` in NVS. | v16+ |
| [v16](Firmware-Receiver-v16) | 2026-05 | Boot-time status-LED sequence encodes `FW_VERSION` and `NODE_ID` as 3-digit decimal. | v10+ |
| [v15](Firmware-Receiver-v15) | 2026-05 | OTA flash mode. New `OTA_BEGIN/DATA/END/ABORT` message types. NVS-preserving in-place updates. | v10+ |
| [v14](Firmware-Receiver-v14) | 2026-05 | `NODE_ID` + `RECEIVER_IDENT` moved out of firmware into NVS. One binary serves the whole fleet. | v8+ |
| [v13](Firmware-Receiver-v13) | 2026-05 | Relax disconnect tolerance (8 s floor, 6× adaptive, 90 s ceiling). | v8+ |
| [v12](Firmware-Receiver-v12) | 2026-05 | Don't abort the show on radio dropout + clock-domain fix for disconnect detection. | v8+ |
| [v11](Firmware-Receiver-v11) | 2026-05 | Adaptive disconnect detection + ACK-payload freshness flush. | v8+ |
| [v10](Firmware-Receiver-v10) | 2026-05 | Fix RF address aliasing (`BASE+N` instead of `BASE\|N`). | v8+ |
| [v9](Firmware-Receiver-v9) | 2026-04 | ACK-payload protocol overhaul. Dynamic payloads, packed `SHOW_LOADN`, configurable RF channel. | v4+ |
| v8 | — | Previous baseline (not separately documented). | v3+ |
| [v7](Firmware-Receiver-v7) | 2025-01 | Migrated from RF24Mesh to pure RF24 with deterministic addressing. | v3+ |
| [v6](Firmware-Receiver-v6) | 2025-01 | Added `FW_VERSION` tracking system with version-history comments. | v2+ |
| v1 – v5 | — | Historical. Not separately documented. | — |

## What's in each download

Per [Firmware downloads](Firmware-Downloads), each receiver release ships four files (built by `devices/utils/build_receiver.sh` from `os4_receiver.ino`):

```
os4_receiver_v<N>.bin              app partition           (flash @ 0x10000)
os4_receiver_v<N>.bootloader.bin   chip bootloader         (flash @ 0x1000)
os4_receiver_v<N>.partitions.bin   partition table         (flash @ 0x8000)
os4_receiver_v<N>.boot_app0.bin    OTA next-app pointer    (flash @ 0xe000)
```

Routine updates (wired or OTA) only need `os4_receiver_v<N>.bin`. Full / first-time flashes need all four.

## How to upgrade

Already-deployed receivers can be upgraded **over the air** from the UI — see [OTA flashing](OTA-Flashing). Wired flashes use `devices/utils/flash_receiver.py` — see [Flashing a receiver](Flashing-a-Receiver). Either path preserves `NODE_ID` / `RECEIVER_IDENT` in NVS as long as you don't run `esptool erase_flash`.

## How to add a new release page

1. Check the version header and [build profile](Firmware-Downloads#source-build-requirements). The source preview uses `.github/workflows/release-firmware.yml` for tagged releases. A manually built candidate may be unpublished.
2. Check that the product feed and linked files correspond to the published version. Keep unpublished changes labeled as source only.
3. Add an entry to this index and create a page modeled on [v30](Firmware-Receiver-v30). Record the change, date, radio family and compatibility. Update the dated table in [Firmware downloads](Firmware-Downloads).
