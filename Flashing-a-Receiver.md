# Flashing a receiver

There are two ways to flash a receiver over a USB cable:

- [From the Backyard Hero app](#flash-from-the-app). This is the simpler route for most people. It works for Omnis and dedicated receivers.
- [From the command line](#flash-from-the-command-line). Use the scripts if you build firmware yourself or prefer the terminal. The scripts on this page are for dedicated receivers. For an Omni, see [Flashing an Omni](Flashing-an-Omni).

If your receiver is already powered on and online in the UI, you can update it without a cable. See [OTA flashing](OTA-Flashing).

## Flash from the app

You need Backyard Hero 0.42.0 or later and a USB-C data cable. Connect the receiver to the computer running Backyard Hero. If you open the app from a phone or another computer, the cable still goes to the computer running it. The receiver does not need to be in your receiver list.

1. Disarm the system and unload any show.
2. Open **Settings → Flash** and find **Receiver over USB**.
3. Under **Host USB port**, select the receiver. If you connected it after opening the page, click **Refresh**. If it is not listed, see [The port is missing](#the-port-is-missing).
4. Under **Hardware**, choose **Omni** or **Dedicated receiver**.
5. Choose **Update** or **Full install**. See [Update or Full install](#update-or-full-install).
6. Click **Flash latest**, or choose local files and click **Flash file** or **Flash files**. See [Flash latest or local files](#flash-latest-or-local-files).
7. Check the port, board type and version or file name in the confirmation window. Then click **Update firmware**, or **Install and set identity** for a full install.
8. Leave the receiver connected until the status says **Verified**.

### Update or Full install

**Update** is for a receiver that already works. It replaces the firmware and keeps the receiver's identity and settings.

**Full install** is for a bare board or for recovery. It also writes the bootloader and partition table, and it replaces any identity already on the board. Enter these before you flash:

- **Node number**: 1 to 65535, and different from every other receiver you own.
- **Ident**: up to 8 ASCII characters with no spaces. If you leave it blank, the app uses `RX` and the node number, such as `RX146`.
- **Board revision**: 1 to 255, printed on the circuit board.

### Flash latest or local files

**Flash latest** downloads the newest published firmware for the board type you chose, so the computer running Backyard Hero needs internet access. The button appears only when a compatible signed release is available. Click **Check for updates** to look again. If the board reports a newer version than the published one, the app refuses the flash.

To use local files, download them from [Firmware downloads](Firmware-Downloads#current-releases) or build them yourself:

- For **Update**, choose only the application file: `os4_receiver_v<N>.bin` for a dedicated receiver or `byh_omni_v<N>.bin` for an Omni.
- For **Full install**, select all four files from the same build together: the application file and the matching `.bootloader.bin`, `.partitions.bin` and `.boot_app0.bin` files.

The app checks the contents of each file. It refuses damaged files, files for the other board type and older builds without the current version label. A full install on an Omni with board revision 12 needs firmware v52 or later.

### What blocks a flash

The panel will not start a flash in these cases:

- The system is armed, or a show is loaded.
- Another firmware update is running, either over the air or on the base.
- The app shows **Waiting for the host daemon**.
- The port is marked **Base**, which means the app is using it for the base, or **Monitor open**, which means a serial monitor in Backyard Hero is using it.

A port marked **Bootloader** can be selected. If the confirmation window warns that the port was assigned to the base, continue only if it is the receiver you connected.

### The check after flashing

After the board restarts, the app asks it for its board type, firmware version and identity. **Verified** means the answers match what was installed. The status also shows the ident, node number and board revision.

If the status says **Failed**, read the message under it. **Flash log** has more detail.

- **Flash written, but…** means the files were sent but the app could not confirm the result. Check the USB connection before you try again.
- **This board has no identity** means the firmware is installed but the board has no node number. Run **Full install** to set one.
- **Write failed** means the app could not write to the board. Follow the button steps below, then try again.

A new receiver still has to be added on the [Receivers](UI-Receivers-Page) screen. If it does not come online, see [Receiver flashed fine but never appears online in the UI](#receiver-flashed-fine-but-never-appears-online-in-the-ui).

### The port is missing

1. Close any serial monitor that is using the port.
2. On the receiver, hold **BOOT**, tap **RESET**, then release **BOOT**.
3. Click **Refresh** and select the port again. It may have a different name.

If it is still missing, try another USB-C cable. Charging-only cables look the same but do not carry data. If the panel says **Cannot list USB ports**, the problem is on the computer running Backyard Hero, not the receiver. Restart Backyard Hero, or the [serial bridge](Subsystem-TCP-Serial-Bridge) if you run it separately, and try again.

## Flash from the command line

The rest of this page covers the scripts in `devices/utils/`, which need a copy of the source code.

## Background — why this is harder than `arduino-cli upload`

Each receiver needs to know its **`NODE_ID`** (1–65535 since firmware v30; 1–254 on older firmware) and its **`RECEIVER_IDENT`** (e.g. `RX146`). These two values, plus the RF address mask, determine the receiver's nRF24 listening address — that's how the dongle finds it without a pairing handshake. Since v27 the hardware **board version** is stored in NVS too (`board_ver`), so one binary covers more than one PCB revision.

In firmware versions before v14, every receiver needed its own custom build with its `NODE_ID` baked in as a `#define`. From v14 forward, identity lives in the chip's NVS (non-volatile storage) instead. One firmware binary serves the entire fleet, and each receiver gets provisioned (assigned its `NODE_ID` / ident) over USB serial after flashing. **Routine firmware updates preserve NVS, so a receiver keeps its identity through every future update.**

## What you need

- A working **USB-C cable** (data, not charging-only).
- The receiver, with at least one cue module attached so you can see boot indication.
- A Mac, Linux box, or Windows machine with `arduino-cli` installed (for building) and Python 3 (for flashing).
- Once: install `arduino-cli` and the ESP32 core. See [Getting Started](Getting-Started) for your OS.

## TL;DR

```bash
# Build (one-time, or whenever you bump firmware):
devices/utils/build_receiver.sh

# Flash a brand-new chip and provision it as RX146:
devices/utils/flash_receiver.py --full --node 146

# Routinely update an already-provisioned receiver (preserves its identity):
devices/utils/flash_receiver.py

# Re-number a receiver in the field (no flash, just update its identity):
devices/utils/set_node_id.py --node 200 --ident RX200

# Set the hardware board version without reflashing:
devices/utils/flash_receiver.py --set-board --board-version 10
```

That's the whole script interface. The rest of this page explains what's actually happening.

## Step 1 — Build the firmware

```bash
devices/utils/build_receiver.sh
```

This script:
- Reads `FW_VERSION` from `devices/os4_receiver/firmware_version.h`.
- Runs `arduino-cli compile --fqbn esp32:esp32:lolin_s2_mini`.
- Copies four `.bin` files into `devices/os4_receiver/bin/`:
  - `os4_receiver_v<N>.bin` — the app partition image, flashed at `0x10000`.
  - `os4_receiver_v<N>.bootloader.bin` — chip bootloader, flashed at `0x1000` during `--full`.
  - `os4_receiver_v<N>.partitions.bin` — partition table, flashed at `0x8000` during `--full`.
  - `os4_receiver_v<N>.boot_app0.bin` — OTA "next-app" pointer, flashed at `0xe000` on every flash.
- Updates `bin/latest.*` symlinks pointing at the newest version.

Check [source build requirements](Firmware-Downloads#source-build-requirements) for the exact CLI, core and library versions. The wrapper uses the shared profile in `devices/utils/firmware.py`.

## Step 2 — Flash with `flash_receiver.py`

`flash_receiver.py` is a Python wrapper around `esptool` that picks the right binaries, sends the right commands, and provisions the receiver afterwards. **It self-bootstraps a Python venv** at `devices/utils/.venv` on first run — no manual `pip install` needed.

It has three modes:

### `flash_receiver.py` (default)

App-only flash to a chip that's already been flashed before. Writes the app partition at `0x10000` and re-stamps `boot_app0.bin` at `0xe000`. **Preserves NVS** — the receiver's `NODE_ID` and ident come back unchanged.

Use this for routine firmware bumps.

### `flash_receiver.py --full`

Full flash: bootloader + partition table + boot_app0 + app, in one esptool invocation. Use this:
- For a brand-new chip that has never been flashed.
- For recovery after a corrupt partition table.
- Whenever the partition layout itself changes.

After the flash completes, the script prompts for a `NODE_ID` (1–65535) and a board version, then sends `SETID <node_id> RX<node_id> [board_version]` over serial. The default ident is `RX<node_id>`; pass `--ident MYNAME` to override. `--board-version N` skips the board prompt. `--set-board` writes only the board version and does not flash.

### `flash_receiver.py --set-id`

App-only flash, then interactive `SETID`. Use this to renumber a receiver without wiping anything else in NVS. Equivalent to `flash_receiver.py` followed by `set_node_id.py --node N --ident IDENT`.

### Skip the prompts

```bash
devices/utils/flash_receiver.py --full --port /dev/tty.usbmodem01 --node 146
# Use the default ident "RX146", or pass --ident MYNAME to override.
```

## Step 3 — Manual ROM bootloader entry (rare)

The lolin_s2_mini's ESP32-S2 runs the user firmware over USB-CDC, so its ability to respond to esptool's auto-reset signals depends on what the user app is doing the moment esptool tries to talk. `flash_receiver.py` handles this transparently with a three-attempt cascade:

1. **`--before default_reset`** — the normal auto-reset path.
2. **`--before no_reset`** (silent retry) — automatic, no operator interaction. On the lolin_s2_mini the chip is often already in a download-ready state after a "failed" `default_reset`, so this catches the common case without a prompt.
3. **`--before no_reset` after manual BOOT+RESET** — only reached if steps 1 and 2 both fail. The script prompts you to:

   1. Press and **HOLD** the `BOOT` button on the receiver.
   2. While still holding `BOOT`, press and release `RESET`.
   3. Release `BOOT`.
   4. Press Enter at the prompt.

You'll usually only see step 1 succeed, or step 2 succeed silently. The manual prompt is uncommon in practice — on a healthy receiver, every flash should complete with no operator input.

If the manual retry also fails:

- **Unplug and replug** the receiver to recycle the USB endpoint.
- Make sure nothing else is holding the serial port — Arduino IDE Serial Monitor, `screen`, another terminal session.
- Try a different USB-C cable (charging-only cables look identical and break flashing).

## How NVS is preserved

The default ESP32-S2 partition table puts NVS at `0x9000`–`0xdfff`, in the gap between the partition table (`0x8000`–`0x8fff`) and `boot_app0` (`0xe000`–`0xffff`). The flasher never writes to that gap, so NVS is left intact even on `--full`.

This is why a receiver flashed with `flash_receiver.py --full --node 146` keeps `NODE_ID = 146` through every subsequent `flash_receiver.py` (no flag) and through every OTA flash.

## Renumber an already-provisioned receiver

You don't need to reflash to change a receiver's `NODE_ID`. The dedicated helper:

```bash
devices/utils/set_node_id.py                    # prompts for everything
devices/utils/set_node_id.py --node 146         # ident defaults to RX146
devices/utils/set_node_id.py --get              # just read the current ID
devices/utils/set_node_id.py --wipe             # back to UNPROVISIONED
```

Under the hood this opens the receiver's USB serial port at 115200 8N1 and sends one of these commands (which the firmware accepts at any time):

```
GETID
SETID <node_id> <ident>
WIPEID
```

`SETID` and `WIPEID` reboot the chip after writing.

## What "UNPROVISIONED" means

A brand-new ESP32-S2 with zero NVS boots into UNPROVISIONED mode — radio disabled, slow magenta breathe on the three status LEDs. `SETID` fixes it. `WIPEID` returns it to that state.

You'll see this:
- After a full flash on a chip that's never been provisioned.
- After deliberately wiping with `WIPEID`.
- If NVS is somehow corrupted (rare).

## Troubleshooting

### "Could not configure port: (6, 'Device not configured')" hangs at "Connecting..."

USB-CDC quirks. See [Step 3 above](#step-3--manual-rom-bootloader-entry-rare).

### "esptool not found" or "pyserial not installed"

`flash_receiver.py` self-bootstraps a venv at `devices/utils/.venv` (POSIX `bin/`, Windows `Scripts\`). If something's wrong with it, delete it and re-run:

```bash
# macOS / Linux:
rm -rf devices/utils/.venv
devices/utils/flash_receiver.py        # re-run; will rebuild the venv
```

```powershell
# Windows (PowerShell):
Remove-Item -Recurse -Force devices\utils\.venv
python devices\utils\flash_receiver.py
```

If the venv still won't build (locked-down Python), install the deps onto your PATH instead — the script will detect an importable `pyserial` and skip the venv: `python -m pip install "pyserial>=3.5" "esptool>=4.9"`.

### Receiver shows up as `RX???` in the boot banner

It's UNPROVISIONED. Run:

```bash
devices/utils/set_node_id.py --node <pick a number 1-65535>
```

### Receiver flashed fine but never appears online in the UI

Either:
- The receiver's `NODE_ID` doesn't match what you typed in the **Receivers** page in the UI. They have to match.
- The dongle and receiver are on different RF channels. The dongle's current channel is shown in the **Settings → Debug → RF Scan** panel; the receiver firmware ships with channel 85 hard-coded but can be reflashed if you need to change it.
- Out of RF range (very unlikely with these radios — 1000+ yard line-of-sight is normal).

## Bin directory layout

After a successful build:

```
devices/os4_receiver/bin/
├── os4_receiver_v<N>.bin
├── os4_receiver_v<N>.bootloader.bin
├── os4_receiver_v<N>.partitions.bin
├── os4_receiver_v<N>.boot_app0.bin
├── latest.bin               -> os4_receiver_v<N>.bin
├── latest.bootloader.bin    -> os4_receiver_v<N>.bootloader.bin
├── latest.partitions.bin    -> os4_receiver_v<N>.partitions.bin
└── latest.boot_app0.bin     -> os4_receiver_v<N>.boot_app0.bin
```

`flash_receiver.py` always picks the highest-versioned matching bin. To force a specific binary, use `--bin`. Older versions are kept on disk so you can roll back.

## See also

- [OTA flashing](OTA-Flashing) — same `os4_receiver_v<N>.bin` over the air, no USB cable required.
- [Receiver firmware](Receiver-Firmware) — what the firmware actually does.
- [Flashing a Dongle](Flashing-a-Dongle) — same idea for the dongle.
