# Flashing a dongle

Unlike receivers, the repo does not currently ship a dedicated `build_dongle.sh` / `flash_dongle.py`. The dongle firmware (`devices/os4_dongle/os4_dongle.ino`) is built and flashed with **`arduino-cli`** directly, or with the **Arduino IDE**.

There is only one dongle in a typical install, and it doesn't need a `NODE_ID` — there's nothing analogous to the receiver provisioning step. Once you flash it, you're done.

## What you need

- A working **USB-C cable** (data, not charging-only).
- The dongle hardware.
- `arduino-cli` installed and the ESP32 core present (see [Getting Started](Getting-Started) for your OS).
- Required Arduino libraries: `RF24`, `Adafruit_NeoPixel`, `ArduinoJson`. Install via the Library Manager once.

## Step 1 — Build

```bash
cd devices/os4_dongle

arduino-cli compile \
  --fqbn esp32:esp32:lolin_s2_mini \
  --build-path .build \
  --warnings none \
  .
```

> The dongle uses the same `lolin_s2_mini` FQBN as the receiver. If your dongle PCB is built around a different ESP32 module, adjust the FQBN to match.

The compiled artifacts land in `devices/os4_dongle/.build/`:
- `os4_dongle.ino.bin` — app partition
- `os4_dongle.ino.bootloader.bin` — chip bootloader
- `os4_dongle.ino.partitions.bin` — partition table

## Step 2 — Identify the dongle's serial port

Plug the dongle in and find its port (same procedure as for receivers):

| OS | Command | Typical answer |
|----|---------|----------------|
| macOS | `ls /dev/tty.usbmodem*` | `/dev/tty.usbmodem01` |
| Linux | `ls /dev/ttyACM*` | `/dev/ttyACM0` |
| Windows | Device Manager → Ports | `COM5` |

## Step 3 — Flash

### Routine update (app only)

```bash
arduino-cli upload \
  --fqbn esp32:esp32:lolin_s2_mini \
  --port /dev/tty.usbmodem01 \
  --input-dir .build \
  .
```

This is equivalent to "Upload" in the Arduino IDE.

### First-time flash (full image)

For a brand-new ESP32-S2 chip, do the same `arduino-cli upload` — the IDE flashes bootloader + partitions + boot_app0 + app on first upload to a virgin chip automatically.

If for some reason auto-reset doesn't engage and the upload hangs at "Connecting...", manually enter the ROM bootloader on the dongle the same way as for receivers:

1. Press and **HOLD** the `BOOT` button on the dongle.
2. While still holding `BOOT`, press and release `RESET`.
3. Release `BOOT`.
4. Re-run the `arduino-cli upload` command.

### Flashing from the Arduino IDE

If you prefer the GUI:
1. Open `devices/os4_dongle/os4_dongle.ino` in the Arduino IDE.
2. **Tools → Board** → "LOLIN S2 Mini" (under the ESP32 boards group).
3. **Tools → Port** → pick the dongle's port.
4. Hit the upload arrow (→).

## Step 4 — Confirm it's working

After upload, open a serial monitor at 115200 baud. The first lines should be:

```
Initializing Radio...
M+ (RF24 Master Hub Online v4: ACK-payloads)
```

After that, the dongle starts emitting a JSON `status` line approximately once per second. If you see those lines, the flash succeeded.

You can also start the host stack (`start_prod.sh` / `start_prod.bat`) and look at the **Status bar** in the web UI — the **Dongle** indicator should turn green within ~10 seconds of plug-in.

## Tooling we'd like to add

A `devices/utils/build_dongle.sh` and `flash_dongle.py` (analogous to the receiver tools) would be nice to have. The dongle is simpler — no `NODE_ID` provisioning step — so one script could do build + flash. Until then, `arduino-cli` directly works fine.

## Troubleshooting

- **"esptool: Failed to connect to ESP32-S2: No serial data received"** — auto-reset failed. Use the manual BOOT/RESET sequence above.
- **`Adafruit_NeoPixel.h: No such file or directory`** — install the missing library: `arduino-cli lib install "Adafruit NeoPixel"`. Repeat for `RF24` and `ArduinoJson`.
- **Compile fails with weird C++ errors** — almost always an outdated ESP32 core. Run `arduino-cli core update-index && arduino-cli core install esp32:esp32`.
- **Dongle boots into "Initializing Radio..." loop** — the nRF24 module is bad, badly seated, or wired incorrectly. The dongle won't proceed until the radio responds.
