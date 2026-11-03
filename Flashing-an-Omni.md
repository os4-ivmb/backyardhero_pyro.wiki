# Flashing an Omni

USB flashing for the [BYH Omni](BYH-Omni) module (`devices/byh_omni/`, firmware v1). Field receivers that are already `os4_receiver` boards use [Flashing a receiver](Flashing-a-Receiver) or [OTA flashing](OTA-Flashing) instead. Omni artifacts are a different binary (`byh_omni_v<N>.bin`); do not OTA an `os4_receiver` image onto an Omni or the reverse.

## TL;DR

```bash
devices/utils/build_omni.sh
devices/utils/flash_omni.py --full --node 12          # ident defaults to O12
devices/utils/flash_omni.py                           # later updates; NVS kept
```

`NODE_ID` is **1–254**. The NVS namespace is `byh_omni` (keys `node_id` and `ident`). There is no 16-bit id and no board-version key.

## Requirements

Same host tools as the receiver: `arduino-cli`, board `esp32:esp32:lolin_s2_mini`, and `flash_omni.py`, which bootstraps `devices/utils/.venv` with `pyserial` and `esptool` the same way `flash_receiver.py` does.

If the board does not enumerate, hold BOOT, tap RESET, release BOOT, then retry. That is the ROM bootloader, same as the receiver.

## Modes

| Flag | What it writes | NVS | When |
|------|----------------|-----|------|
| (default) | app at `0x10000` | kept | routine update |
| `--full` | bootloader + partitions + boot_app0 + app | kept, then `SETID` | virgin chip or recovery |
| `--set-id` | app, then `SETID` | kept | renumber |

`--node` and `--ident` skip the prompts. Ident defaults to `O<node_id>`.

## Serial

115200 8N1, one command per line:

```
GETID
SETID <1-254> <ident>
WIPEID
```

`SETID` and `WIPEID` reboot the chip. An unprovisioned Omni (`NODE_ID == 0`, ident `O???`) does not start the radio; the status LEDs breathe magenta until it is provisioned.

## After flashing

Add the module in the UI as a receiver whose ident matches what you provisioned (`O12`, or whatever you passed to `--ident`). The dongle must be running a **mask-on** firmware (hosted [v29](Firmware-Dongle-v29), or source [v30](Firmware-Dongle-v30)). A rescue dongle (v25 / v27) uses the old address scheme and will not connect.
