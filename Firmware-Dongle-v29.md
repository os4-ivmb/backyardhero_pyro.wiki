# Dongle firmware v29

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Latest **hosted** dongle binary. Superseded in source by [v30](Firmware-Dongle-v30). |
| **Pairs with receiver** | Mask-on: receiver [v24](Firmware-Receiver-v24)+ / hosted [v25](Firmware-Receiver-v25). Does not talk to v23 and older. |
| **Predecessor** | [v28](Firmware-Dongle-v28) |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_dongle_v29.bin` | App partition. Routine updates. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v29.bin) |
| `os4_dongle_v29.bootloader.bin` | Chip bootloader. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v29.bootloader.bin) |
| `os4_dongle_v29.partitions.bin` | Partition table. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v29.partitions.bin) |
| `os4_dongle_v29.boot_app0.bin` | OTA next-app pointer. | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v29.boot_app0.bin) |

## Release notes

Auto config re-query on reconnect.

v16 only re-queried a receiver when it was registered or re-discovered after the inactivity prune (default 1 hour). A receiver that dropped and came back inside that window kept its table entry, so a board or fire-duration change made while it was off never reached the host.

v29 re-arms `configQueryPending` when a status frame arrives after the receiver has been silent longer than about four poll cycles (8 s floor) — the same point at which the host already treats it as offline. The next poll slot sends `RECEIVER_CONFIG_QUERY`.
