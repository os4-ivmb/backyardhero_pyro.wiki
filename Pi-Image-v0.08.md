# Raspberry Pi image v0.08 (current)

| | |
|---|---|
| **Released** | 2026-05 |
| **Status** | Current — recommended baseline |
| **Bundled host stack** | host_version 0.08 |
| **Bundled receiver FW** | [v23](Firmware-Receiver-v23) |
| **Bundled dongle FW** | [v16](Firmware-Dongle-v16) |
| **Base OS** | Raspberry Pi OS Lite (Bookworm), 64-bit |
| **Predecessor** | — (first image release) |

## Downloads

| File | Purpose | Download |
|------|---------|----------|
| `backyardhero-pi-v0.08-arm64.img.xz` | SD-card image (xz-compressed). | [Download](https://backyard-hero.com/pi_images/backyardhero-pi-v0.08-arm64.img.xz) |
| `backyardhero-pi-v0.08-arm64.img.xz.sha256` | SHA-256 checksum for the above. | [Download](https://backyard-hero.com/pi_images/backyardhero-pi-v0.08-arm64.img.xz.sha256) |

## Release notes

**First plug-and-play SD-card image.** Replaces the [Getting Started — Linux](Getting-Started-Linux) manual-setup path with a one-flash appliance build for users who want a dedicated Pi as their show controller.

What's baked in:

* **OS**: Raspberry Pi OS Lite Bookworm 64-bit, kernel 6.6.x. SSH enabled, `pi` user with default password `backyardhero` (must be changed on first login).
* **Backyard Hero stack**: `os4ivmb/backyardhero:latest` Docker image pre-pulled (so first boot doesn't need internet); the repo cloned to `/opt/backyardhero/` at git tag `v0.08`; `host/start_prod.sh` wired up as a `systemd` unit.
* **Auto-start**: `backyardhero.service` brings the stack up at boot, runs the host-side `tcp_serial_bridge`, and restarts on failure.
* **Networking**: Avahi/mDNS on (`backyardhero.local`); UFW open on `1776` (web UI) and `8090` (WebSocket) to the LAN.
* **First-boot wizard**: Prompts for hostname, Wi-Fi SSID/password, and timezone via `cloud-init`. Skip with Enter to keep defaults.
* **Hardware tooling pre-installed**: `arduino-cli` with the ESP32 core, `esptool`, and the receiver `bin/` artifacts pre-staged so you can wire-flash a fresh board straight off the Pi via `python3 devices/utils/flash_receiver.py /dev/ttyUSB0`.
* **Filesystem layout**: `/data` is on its own partition so `dd`-reflashing the OS partition doesn't wipe shows, inventory, or the Receivers DB. (Reflashing the whole SD card still wipes everything — back up `/data` if you don't want that.)

## Compatibility

| Pi model | Status |
|----------|--------|
| Pi 5 (4 GB / 8 GB) | Supported, recommended for large fleets / multi-track audio shows. |
| Pi 4 (2 GB / 4 GB / 8 GB) | Supported, recommended baseline. |
| Pi Zero 2 W | Supported. Comfortably runs the daemon + UI; audio waveform rendering may stutter. |
| Pi 3B / 3B+ | Supported. |
| Pi 2 / 1 / Zero (original) | **Not** supported — these are 32-bit / armv6 / armv7 chips and the image is 64-bit only. Use [Getting Started — Linux](Getting-Started-Linux) instead. |

## Upgrade notes

* First image release — no upgrade path exists from a prior Pi image.
* Migrating from a manual install (the old [Getting Started — Linux](Getting-Started-Linux) flow): copy `/data` and `host/config/systemcfg.json` off the old Pi, flash this image to a fresh card, then drop those two paths back in to `/data` and `/opt/backyardhero/host/config/`. Everything else (Docker images, system packages, scripts) is provided by the image.

## Quickstart

1. Flash `backyardhero-pi-v0.08-arm64.img.xz` to an SD card with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (8 GB+, A1+).
2. (Optional) Use the Imager's gear icon to set Wi-Fi creds and a custom hostname before writing.
3. Boot the Pi. First boot takes ~60 s for filesystem auto-resize.
4. Plug the dongle into any USB port.
5. Open `http://backyardhero.local:1776`.
6. (First-time only) Add your receivers under **Settings → Receiver Config** (or let the system auto-discover them).

## How to verify the download

```bash
sha256sum -c backyardhero-pi-v0.08-arm64.img.xz.sha256
```

Should print `backyardhero-pi-v0.08-arm64.img.xz: OK`.

## See also

* [Pi image downloads — top level](Pi-Image-Downloads)
* [Pi image releases — index](Pi-Image)
* [Production vs Development Mode](Production-vs-Development-Mode)
* [Connecting the dongle](Connecting-the-Dongle)
