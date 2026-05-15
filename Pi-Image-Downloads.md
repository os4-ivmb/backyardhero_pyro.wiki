# Raspberry Pi image downloads

Pre-baked Raspberry Pi SD-card images for Backyard Hero. Flash one of these to an SD card with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (or `dd`/balenaEtcher) and you have a self-contained, plug-and-play Backyard Hero appliance — no Docker setup, no Python venv, no `arduino-cli`, no shell scripts to memorize. Boot the Pi, plug in the dongle, point a browser at `http://backyardhero/`.

> **Prefer to install on your own Pi OS?** The [Pi install script](Pi-Install-Script) is the from-source alternative. It does everything the prebuilt image does — Docker, the systemd unit, the WiFi AP, NAT, the dongle udev rule — but starts from your own Raspberry Pi OS / Ubuntu install. Use it when you've already got a Pi running and just want to layer Backyard Hero on top, or when the prebuilt image hasn't yet been published for the host_version you want.

All images are hosted at:

```
https://backyard-hero.com/pi_images/
```

## Latest release

### **[v0.08](Pi-Image-v0.08)** — current

| File | Target hardware | Size (xz) | Download |
|------|-----------------|-----------|----------|
| `backyardhero-pi-v0.08-arm64.img.xz` | Pi 3B/3B+, 4, 5, Zero 2 W, CM4 (any 64-bit ARM Pi) | ~1.2 GB | [Download](https://backyard-hero.com/pi_images/backyardhero-pi-v0.08-arm64.img.xz) |
| `backyardhero-pi-v0.08-arm64.img.xz.sha256` | Checksum | — | [Download](https://backyard-hero.com/pi_images/backyardhero-pi-v0.08-arm64.img.xz.sha256) |

See **[Raspberry Pi image releases](Pi-Image)** for the full version index and per-version release notes.

## What's in the image

| Layer | Contents |
|-------|----------|
| **Base OS** | Raspberry Pi OS Lite (64-bit), latest Bookworm, headless. SSH enabled by default. |
| **System packages** | `docker.io`, `docker-compose-v2`, `python3`, `python3-pip`, `python3-venv`, `git`, `arduino-cli` (preconfigured with the ESP32 core for in-place dongle/receiver flashing). |
| **Backyard Hero** | The repo cloned to `/opt/backyardhero/`, pinned to the matching git tag. `start_prod.sh` wired up as a `systemd` unit (`backyardhero.service`) that auto-launches on boot. |
| **Docker images** | `os4ivmb/backyardhero:latest` pre-pulled, so first boot doesn't need internet. |
| **Networking** | Avahi/mDNS on (`backyardhero.local`). UFW open on `1776` and `8090` to the LAN. |
| **Default credentials** | `pi` / `backyardhero` (change on first login). |
| **First-boot wizard** | `cloud-init` style: prompts for hostname, Wi-Fi SSID/password, and timezone. Skip with Enter to keep defaults. |

## Quickstart

### Option A — flash the prebuilt image

1. **Flash** the `.img.xz` to an SD card (8 GB+, Class 10 / A1 recommended) with Raspberry Pi Imager.
2. **(Optional)** Use the Imager's gear icon to set Wi-Fi creds and a custom hostname before writing.
3. **Boot** the Pi. First boot takes ~60 s while the filesystem auto-resizes to the SD card.
4. **Plug in the dongle** to any USB port.
5. Connect a phone or laptop to the Pi's WiFi AP — default SSID `BackyardHero-<5char>`, default password `backyardhero`.
6. Open `http://backyardhero/` (or the IP shown on a connected HDMI display).

That's it — production-mode Backyard Hero, no terminal required.

### Option B — install from source on your own Pi OS

If you've already got a Pi running and don't want to reflash, run the installer instead:

```bash
sudo apt update && sudo apt install -y git
git clone https://github.com/os4-ivmb/backyardhero_pyro.git ~/backyardhero
sudo ~/backyardhero/host/run/pi/install.sh
sudo reboot
```

Then jump to step 4 above. Full walkthrough on the [Pi install script](Pi-Install-Script) page.

## Updating an installed image

The recommended path is the one-button updater (handles source + image + system state + service restart in the right order):

```bash
ssh pi@backyardhero.local
sudo /opt/backyardhero/host/run/pi/update.sh
```

Or do it from the UI: **Settings → Network → System update**. Full walkthrough on [Updating the Pi](Updating-the-Pi).

For host-stack / OS-level updates (kernel patches, new system packages), reflash to the latest image. Your `/data` directory (shows, inventory, receivers DB, audio uploads) lives at `/opt/backyardhero/host/data/`. **Before reflashing:** copy `/opt/backyardhero/host/data/` and `/opt/backyardhero/host/config/systemcfg.json` off the Pi, then drop them back in after first boot.

See **[Raspberry Pi image releases](Pi-Image)** → individual versions for per-release upgrade guidance.

## Hardware recommendations

| Component | Recommended | Notes |
|-----------|-------------|-------|
| Pi model | **Pi 4 (2 GB+)** or **Pi 5** | Pi Zero 2 W and Pi 3B+ also work fine — Backyard Hero's daemon is comfortably under 200 MB resident. |
| SD card | 16 GB+ A1 or A2, name-brand | The image fits on 8 GB, but headroom helps for `/data` and OTA staging. |
| Power supply | Official 27W (Pi 5) or 15W (Pi 4) USB-C | Brownouts during firing are bad. |
| Enclosure | Anything with USB-A access | The dongle needs to reach an external antenna. |
| Display | Optional | Headless via `backyardhero.local` is the supported flow; HDMI works for in-field debugging. |

## Verifying the download

```bash
sha256sum -c backyardhero-pi-v0.08-arm64.img.xz.sha256
```

The `.sha256` file holds the expected hash; running the above must print `OK`.

## See also

* **[Pi install script](Pi-Install-Script)** — install Backyard Hero on your own Pi OS / Ubuntu Pi instead of using the prebuilt image. Does AP, NAT, friendly URLs, dongle udev, systemd unit, all of it.
* **[WiFi Access Point](WiFi-Access-Point)** — how `backyardhero.local`, the SSID, and the AP/NAT topology work on a Pi.
* **[Updating the Pi](Updating-the-Pi)** — `update.sh` walkthrough.
* **[Getting Started — Linux](Getting-Started-Linux)** — for running Backyard Hero on a vanilla Pi OS install (manual setup) instead of the prebuilt image or the installer.
* **[Production vs Development Mode](Production-vs-Development-Mode)** — what the Pi image runs and why.
* **[Connecting the dongle](Connecting-the-Dongle)** — once the Pi is booted, this is the next step.
