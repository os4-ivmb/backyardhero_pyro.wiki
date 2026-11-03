# Dongle firmware v21

| | |
|---|---|
| **Released** | 2026-06 |
| **Status** | Superseded. Mask **on** (inherits [v20](Firmware-Dongle-v20)). |
| **Pairs with receiver** | v24+ only. |
| **Predecessor** | [v20](Firmware-Dongle-v20) |

## Downloads

| File | Download |
|------|----------|
| `os4_dongle_v21.bin` | [Download](https://backyard-hero.com/download/firmware/dongle/os4_dongle_v21.bin) |

## Release notes

Fixes a `startload` parse bug. Not an RF change.

`startload IDENT <numTargets> <showId>` was parsed with the trailing-token repeat-count heuristic used by `showload` / `sync` / `fire`, but `startload` has no repeat suffix. A `showId` of 1–10 was mistaken for a repeat count, the show id was dropped, and the command was rejected (`CV startload`). The receiver kept `currentShowId == 0` while cues still loaded (cyan LED, show id 0). v21 parses exactly two parameters.
