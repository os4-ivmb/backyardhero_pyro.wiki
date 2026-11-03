# Receiver firmware v26

| | |
|---|---|
| **Released** | 2026-08-10 |
| **Status** | Superseded by [v30](Firmware-Receiver-v30). The serial diagnostic was removed again in [v29](Firmware-Receiver-v29). |
| **Pairs with dongle** | Mask-on dongle (v20–v22, v26, v28+). |
| **Predecessor** | [v24](Firmware-Receiver-v24) |

## Release notes

Polls the battery ADC once per second and prints the raw 13-bit reading plus the calculated percentage to USB serial. There is no v25 receiver in the sketch history (the comment is "25 why not"); the hosted [v25](Firmware-Receiver-v25) binary is a published build without a separate behavior note in source.
