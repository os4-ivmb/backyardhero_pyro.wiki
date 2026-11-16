# Receiver firmware v23

| | |
|---|---|
| **Released** | 2026-05 |
| **Status** | Superseded. Pre-mask addressing. A mask-on dongle (v20+) cannot hear this build; use rescue dongle [v27](Firmware-Dongle-v27) to OTA it to [v25](Firmware-Receiver-v25) or newer. See [the June 2026 note](06-2026-‐-Receiver-wont-connect-to-dongle!). |
| **Pairs with dongle** | v16 through v19, or rescue v25 / v27. Not v20+ with the mask on. |
| **Predecessor** | [v22](Firmware-Receiver-v22) |
| **Previous on this page** | — |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_receiver_v23.bin` | App partition (~340 KB). Used for routine updates and OTA. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v23.bin) |
| `os4_receiver_v23.bootloader.bin` | Chip bootloader. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v23.bootloader.bin) |
| `os4_receiver_v23.partitions.bin` | Partition table. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v23.partitions.bin) |
| `os4_receiver_v23.boot_app0.bin` | OTA "next-app" pointer. Flashed every time. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v23.boot_app0.bin) |

## Release notes

Maintenance and bug-fix release on top of [v22](Firmware-Receiver-v22)'s receiver-side configuration query/set protocol. No wire-protocol changes from v22 — the v22→v23 jump is fully drop-in.

## How to flash

* Already in the field? — **[OTA flashing](OTA-Flashing)** (only needs `os4_receiver_v23.bin`).
* On the bench? — **[Flashing a receiver](Flashing-a-Receiver#step-2--flash-with-flash_receiverpy)**.

## Compatibility

| Dongle FW | Compatible? | Notes |
|-----------|-------------|-------|
| v16–v19, rescue v25 / v27 | Yes | Unmasked addressing. Use a rescue dongle only long enough to OTA this unit forward. |
| v20+ mask-on (v21, v26, v28, v29, v30) | No | Address mask does not match. |
| v10–v15 | Partially | OTA works (since rx v15 / dg v10), but `rxcfg` returns no `RECEIVER_CONFIG_RESPONSE`; the host falls back to defaults. |
| ≤ v9 | No | Dongle won't drive the OTA hot-path; updates must be wired. |
