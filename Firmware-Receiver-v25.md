# Receiver firmware v25

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Latest **hosted** receiver binary (`download/firmware/receiver/latest.json`). Superseded in source by [v30](Firmware-Receiver-v30). |
| **Pairs with dongle** | Mask-on dongle. Hosted pair is [dongle v29](Firmware-Dongle-v29). |
| **Predecessor** | [v24](Firmware-Receiver-v24) |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `os4_receiver_v25.bin` | App partition. Routine updates and OTA. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.bin) |
| `os4_receiver_v25.bootloader.bin` | Chip bootloader. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.bootloader.bin) |
| `os4_receiver_v25.partitions.bin` | Partition table. First-time flash only. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.partitions.bin) |
| `os4_receiver_v25.boot_app0.bin` | OTA next-app pointer. | [Download](https://backyard-hero.com/download/firmware/receiver/os4_receiver_v25.boot_app0.bin) |

## Release notes

The in-tree version history does not record a functional change for v25 (the comment is "25 why not"). This is the build the website and the in-app "Flash Latest" action currently serve. It includes the [v24](Firmware-Receiver-v24) RF address mask and OTA durability work, so it only talks to a mask-on dongle.

UI **Flash Latest** downloads this file, not the unpublished v26–v30 source.
