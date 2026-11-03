# Receiver firmware v28

| | |
|---|---|
| **Released** | 2026-08-10 |
| **Status** | Superseded by [v30](Firmware-Receiver-v30). Not separately published. |
| **Pairs with dongle** | Mask-on dongle (v20–v22, v26, v28+). |
| **Predecessor** | [v27](Firmware-Receiver-v27) |

## Release notes

Battery percentage uses the board-v10 divider calibration when the NVS board version is ≥ 10. Older boards keep the legacy table. The board version comes from NVS (`board_ver`), not from a compile-time constant — see [v27](Firmware-Receiver-v27).
