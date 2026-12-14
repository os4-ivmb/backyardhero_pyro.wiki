# Getting Started — macOS

> **Testing the app only?** Start with [the practice show](Getting-Started). The source and hardware instructions below are for a full host setup. For a simulated base, see the [dev container](Production-vs-Development-Mode#dev-container).

This page walks you from "freshly-imaged Mac" to "Backyard Hero web UI open at `http://localhost:1776`". Tested on macOS 13 Ventura and newer, on both Intel and Apple Silicon Macs.

> **On an Apple Silicon Mac and just want to run and use the system?** You probably don't need this page. Grab the **one-click installer** instead — no Docker, no Python, no Homebrew. See [Host installer downloads](Host-Installer-Downloads). This from-source build guide is for when you **intend to develop** Backyard Hero, or for **Intel Macs** (which have no desktop installer build).

If you already have Docker Desktop and Python 3 installed, jump to [Step 3](#step-3--get-the-source).

---

## Step 1 — Install prerequisites

Open **Terminal** and run the following one-liners. None of them require admin (sudo) password if you already have Homebrew set up.

### Homebrew (skip if you already have it)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Docker Desktop

The easiest way is the GUI installer at <https://www.docker.com/products/docker-desktop>. Or via Homebrew:

```bash
brew install --cask docker
open -a Docker          # launch Docker Desktop and let it finish starting
```

Wait for the Docker whale icon in the menu bar to stop animating. Test:

```bash
docker run --rm hello-world
```

### Python 3 + git

Both ship with macOS' Command Line Tools. Force the install if you've never compiled anything before:

```bash
xcode-select --install
```

### Optional firmware toolchain

The web host and desktop tests need no Arduino installation. For a firmware development build, see [source build requirements](Firmware-Downloads#source-build-requirements) before installing a CLI or board libraries.

## Step 2 — Decide between production and development

Read [Production vs Development mode](Production-vs-Development-Mode) if you haven't yet.

| You want to… | Use this mode |
|--------------|----------------|
| Just run shows. Don't care about modifying the codebase. | **Production** — pulls `os4ivmb/backyardhero` from Docker Hub. |
| Hack on the UI / daemon / firmware. | **Development** — clones the full repo, builds locally, hot-reloads. |

The rest of this page covers both. Skip the steps marked *(dev only)* if you're going production.

---

## Step 3 — Get the source

The launchers and compose files live under `host/run/osx/`. There's no slim "production-only" download — just clone the whole repo:

```bash
git clone https://github.com/os4-ivmb/backyardhero_pyro ~/byh
cd ~/byh
```

Keep the checkout intact. Production launchers also need the host-side bridge and shared setup scripts.

---

## Step 4 — Plug in the dongle and find its serial port

Plug the dongle into a USB-C port. macOS will enumerate it as a USB-CDC serial device. List ports:

```bash
ls /dev/tty.usbmodem*
# Typical output: /dev/tty.usbmodem01
```

If you see nothing, the dongle's firmware might be missing — flash it (see [Flashing a Dongle](Flashing-a-Dongle)).

Set the port **after** the stack is up (Step 6), in **Settings → Base → Connection**: link **USB**, serial port `/dev/tty.usbmodem01`. **Apply** writes it to `host/config/systemcfg.user.json` and switches the bridge immediately. You don't need to edit the git-tracked `systemcfg.json`. To set it before first start, create `host/config/systemcfg.user.json`:

```json
{
  "system": {
    "dongle_port": "/dev/tty.usbmodem01"
  }
}
```

The bridge reads this file at startup. If the port is wrong or changes, it also looks for the dongle by USB vendor ID.

If your port is different (e.g. `/dev/tty.usbmodem1101`), use that string verbatim. See [Connecting the dongle](Connecting-the-Dongle) if the port number changes between unplug/replug.

---

## Step 5 — Flash and provision your receivers

Skip this step if your receivers were pre-flashed for you.

```bash
# From the repo root:
devices/utils/build_receiver.sh                       # one-time, requires arduino-cli
devices/utils/flash_receiver.py --full --node 146     # provision a brand-new receiver as RX146
```

Repeat for each receiver, picking a unique `NODE_ID` (1–65535 on firmware v30; 1–254 on older firmware) for each one. The full reference is on [Flashing a Receiver](Flashing-a-Receiver). You'll add each receiver to the web UI in Step 7.

---

## Step 6 — Start everything

### Production

```bash
cd ~/byh
./host/run/osx/start.sh
```

You'll see:
- The script create a Python venv on first run and install `pyserial`.
- The TCP-to-serial bridge start (logs to the terminal).
- Docker pull `os4ivmb/backyardhero:latest` (a few hundred MB on first run).
- The container start, the daemon connect, and the web app come up.

### Development

```bash
cd ~/byh
./host/run/osx/start-dev.sh    # uses docker-compose-dev.yml; mounts ./byh_app and ./pythings
```

To stop everything cleanly: `Ctrl-C` in the terminal — the script will tear down both the bridge and the docker stack.

---

## Step 7 — Open the UI and add your receivers

Open `http://localhost:1776` on the host. Confirm that **Console** opens. For the app test, go straight to Step 8. For registry setup use [Receivers → Edit → Add Receiver](UI-Receivers-Page#edit-mode). **Fetch cfg** requires a connected device. Check the saved label and reported count.

## Step 8 — Verify the host

Use a test library and [save and reopen a practice show](Getting-Started#2-make-a-practice-show). Verify [status](UI-Status-Bar-and-Modes) separately from saved data. Record any unexpected message in the [tester checklist](Testing-and-Reporting).

---

## Common problems on macOS

- **"docker compose: command not found"**: the launchers use the `docker compose` plugin that ships with current Docker Desktop. They don't fall back to the old standalone `docker-compose`, so update Docker Desktop.
- **Permission denied on /dev/tty.usbmodem01** — macOS doesn't usually require special permissions for USB-CDC. If you see this, close any other terminal/Arduino IDE that might be holding the port.
- **Bridge keeps logging "auto-reconnect attempt N failed"** — the dongle isn't enumerating. Try a different USB-C cable (some "charging only" cables don't carry data) and a different port.
- **macOS blocks the launcher** — verify its source and record the warning before continuing.
