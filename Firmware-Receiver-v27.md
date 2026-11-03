# Receiver firmware v27

| | |
|---|---|
| **Released** | 2026-08-10 |
| **Status** | Superseded by [v30](Firmware-Receiver-v30). Not separately published. |
| **Pairs with dongle** | Mask-on dongle (v20–v22, v26, v28+). |
| **Predecessor** | [v26](Firmware-Receiver-v26) |

## Release notes

The hardware board version is stored in NVS (`byh_rx` / `board_ver`) instead of being baked into the firmware. Default when the key is empty is 9.

USB serial, any time, 115200 8N1:

```
GETBOARD                 -> BOARD_VERSION=<n>
SETBOARD <1-255>         -> writes board version and resets
SETID <n> <ident> [bv]   -> identity, plus optional board version, then resets
GETID                    -> identity and board version
```

`devices/utils/flash_receiver.py --set-board` and `--board-version` drive the same commands. Routine firmware updates still preserve NVS.
