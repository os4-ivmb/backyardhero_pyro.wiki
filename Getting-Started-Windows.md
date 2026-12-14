# Getting Started — Windows

> **Testing the app only?** Start with [the practice show](Getting-Started). The source and hardware instructions below are for a full host setup. For a simulated base, see the [dev container](Production-vs-Development-Mode#dev-container).

Tested on Windows 10 and 11 (x64). Everything below uses **PowerShell** unless noted otherwise.

> For the [Windows installer](Host-Installer-Downloads), skip this guide. The steps below run a prebuilt container. Use the [dev container](Production-vs-Development-Mode#dev-container) to edit the application source.

If you already have Docker Desktop and Python installed, jump to [Step 3](#step-3--get-the-source).

---

## Step 1 — Install prerequisites

### Docker Desktop

Download from <https://www.docker.com/products/docker-desktop> and install. After install, **launch Docker Desktop and wait for the whale icon in the system tray to stop animating**. Then verify:

```powershell
docker run --rm hello-world
```

Docker Desktop on Windows uses **WSL2** under the hood. The default install enables it; if you've never used WSL, the installer will prompt for a reboot.

### Python 3

Download from <https://www.python.org/downloads/windows/>. **Important:** during install, tick **"Add Python to PATH"**. Verify:

```powershell
python --version
```

### Git for Windows

Download from <https://git-scm.com/download/win> and install with defaults.

### Optional firmware toolchain

The web host and desktop tests need no Arduino installation. For a firmware development build, see [source build requirements](Firmware-Downloads#source-build-requirements) before installing a CLI or board libraries.

### USB-to-serial driver

Most ESP32-S2 dongles enumerate as USB-CDC and don't need a separate driver on Windows 10 / 11. If your dongle uses a CP210x or CH340 USB-to-serial chip instead (older revs), grab the matching driver:
- CP210x: <https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers>
- CH340: <https://www.wch.cn/downloads/CH341SER_EXE.html>

---

## Step 2 — Decide between production and development

See [Production vs Development mode](Production-vs-Development-Mode). Production = pull the prebuilt image. Development = build from source.

---

## Step 3 — Get the source

The launchers and compose files live under `host\run\windows\`. There's no slim "production-only" download — just clone the whole repo:

```powershell
cd $HOME
git clone https://github.com/os4-ivmb/backyardhero_pyro byh
cd byh
```

---

## Step 4 — Plug in the dongle and find its COM port

Plug the dongle into a USB port. Open **Device Manager** → **Ports (COM & LPT)** and look for an entry like `USB Serial Device (COM5)` or `Silicon Labs CP210x USB to UART Bridge (COM7)`. Note the **COMn** number.

Set the port **after** the stack is up (Step 6), in **Settings → Base → Connection**: link **USB**, serial port `COM5`. **Apply** writes it to `host\config\systemcfg.user.json` and switches the bridge immediately. You don't need to edit the git-tracked `systemcfg.json`. To set it before first start, create `host\config\systemcfg.user.json`:

```json
{
  "system": {
    "dongle_port": "COM5"
  }
}
```

The bridge reads this file at startup. If the port is wrong or changes, it also looks for the dongle by USB vendor ID.

**Note:** on Windows, `dongle_port` is a `COMn` string. Only the host-native bridge opens it; the container never sees the port.

> If `COMn` numbers shift between unplug/replug, see the troubleshooting section below.

---

## Step 5 — Flash and provision your receivers

Skip if your receivers were pre-flashed.

```powershell
# From the repo root:
devices\utils\build_receiver.sh                                     # bash; works under Git Bash or WSL
python devices\utils\flash_receiver.py --full --node 146           # provision RX146
```

`flash_receiver.py` and `set_node_id.py` are pure Python and run natively on Windows. They self-bootstrap a venv at `devices\utils\.venv` (creating `Scripts\python.exe` / `Scripts\pip.exe`) on first run, so you don't normally need to install anything by hand.

> **If the auto-bootstrap can't build the venv** (e.g. corporate Python with restricted `venv`/`pip`), install the two dependencies into the Python on your PATH and re-run:
> ```powershell
> python -m pip install "pyserial>=3.5" "esptool>=4.9"
> ```
> The script detects an importable `pyserial` and skips the venv entirely. `esptool>=4.9` matters — older esptool hangs at "Connecting..." on the ESP32-S2's USB-CDC.

`build_receiver.sh` is a bash script — easiest to run under **Git Bash** (installed with Git for Windows) or **WSL**.

The flasher auto-detects the Arduino-bundled esptool under `%LOCALAPPDATA%\Arduino15` (the same one the Arduino IDE / arduino-cli uses); if that's not present it falls back to the venv's `esptool` or one on your PATH.

Detailed flow on [Flashing a Receiver](Flashing-a-Receiver).

---

## Step 6 — Start everything

### Production

```powershell
cd $HOME\byh
.\host\run\windows\start.bat
```

What you'll see:
- A second window pops up titled **BYH-Bridge** running the TCP-to-serial bridge.
- The main window pulls the Docker image (~few hundred MB on first run) and runs `docker compose up`.
- Logs from the daemon, websocket server, and Next.js app stream into the main window.

To stop everything: close the main window (or `Ctrl-C` it), then close the BYH-Bridge window.

### Development

The Windows launcher pulls the prebuilt image with `docker compose pull` and starts it with `up`. It does not compile local changes. Use the [development container](Production-vs-Development-Mode#dev-container) to test changes to the source.

---

## Step 7 — Open the UI and add your receivers

Open `http://localhost:1776` on the host. Confirm that **Console** opens. For the app test, go straight to Step 8. For registry setup use [Receivers → Edit → Add Receiver](UI-Receivers-Page#edit-mode). **Fetch cfg** requires a connected device. Check the saved label and reported count.

## Step 8 — Verify the host

Use a test library and [save and reopen a practice show](Getting-Started#2-make-a-practice-show). Verify [status](UI-Status-Bar-and-Modes) separately from saved data. Record any unexpected message in the [tester checklist](Testing-and-Reporting).

---

## Common problems on Windows

- **"Docker daemon not running"** — Docker Desktop must be open. The whale icon in the system tray should be steady (not animating).
- **`docker compose` is unrecognized** — Docker Desktop ships the `docker compose` plugin. Make sure your install is up to date; older `docker-compose.exe` standalone installs are deprecated.
- **The bridge window crashes immediately** — usually a wrong COM port. Double-check Device Manager and update the port in Settings → Base (or `dongle_port` in `host\config\systemcfg.user.json`).
- **COM port number changes after replug** — Windows assigns COM numbers per USB serial number. If you have several similar dongles, the order can vary. Either always plug into the same physical USB port, or use a USB hub with stable port numbering.
- **Installer or script blocked** — record the warning and verify the file with the project team before continuing.
- **Port conflicts** — check for a second desktop or Docker instance before restarting the launcher.
- **Browser refuses to connect to localhost:1776** — confirm the docker container is actually up: `docker ps` should show `firework-system`. If not, scroll the main window for the failure (usually a bad serial port string in `systemcfg.user.json`).

---

## Native Windows note

For an installation without Docker, use the [Windows desktop installer](Host-Installer-Downloads#windows).
