# Receiver firmware v29

| | |
|---|---|
| **Released** | 2026-08-10 |
| **Status** | Superseded by [v30](Firmware-Receiver-v30). Not separately published. |
| **Pairs with dongle** | Mask-on dongle (v20–v22, v26, v28+). |
| **Predecessor** | [v28](Firmware-Receiver-v28) |

## Release notes

Removes the once-per-second battery diagnostic that [v26](Firmware-Receiver-v26) printed to USB serial. Battery percentage is still computed and reported in the ACK payload.
