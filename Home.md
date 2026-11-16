# Backyard Hero Documentation

**PEOPLE WITH HARDWARE SHIPPED MAY/JUNE 2026 - if having issues with dongle not connecting to receivers, see [this troubleshooting guide](https://github.com/os4-ivmb/backyardhero_pyro/wiki/06-2026-%E2%80%90-Receiver-wont-connect-to-dongle!)**

Welcome to the **Backyard Hero** wiki — comprehensive documentation for the open-source DIY firework control system.

Backyard Hero is a complete, ground-up firework firing platform: a local web app, a Python firing daemon, custom 2.4 GHz receiver/dongle hardware, and an optional 433 MHz bridge for legacy Bilusocn one-way receivers. The whole system is designed to run on a laptop, a Raspberry Pi, or any small box that can host Docker.

> **TL;DR for new operators**
> 1. Read [Getting Started](Getting-Started) (pick the page for your OS). On macOS/Windows the fastest path is a [one-click desktop installer](Host-Installer-Downloads); on a Pi, use the [install script](Pi-Install-Script).
> 2. Plug a dongle in and flash a receiver. Start the desktop app, or run `host/run/<platform>/start.sh` (`start.bat` on Windows) for Docker.
> 3. Open `http://localhost:1776` (the desktop app opens it for you; `http://backyardhero/` on a Pi) and walk through the [End-to-End Show Example](Example-Show-End-to-End).

---

## Table of contents

### Getting started

- [Getting Started — overview](Getting-Started)
- [Desktop installers (macOS / Windows)](Host-Installer-Downloads) — one-click, no Docker/Python
- [Getting Started — macOS](Getting-Started-macOS)
- [Getting Started — Linux](Getting-Started-Linux)
- [Getting Started — Windows](Getting-Started-Windows)
- [Production vs. Development mode](Production-vs-Development-Mode)
- [Connecting the dongle](Connecting-the-Dongle)
- [Omni host dongle](Omni-Host-Dongle) — the v10 board as a USB dongle or a Wi-Fi hub
- [Mobile hub app](Mobile-Hub-App) — fire a show from a phone joined to that hub
- [Flashing a receiver](Flashing-a-Receiver)
- [Flashing a dongle](Flashing-a-Dongle)
- [OTA flashing receivers in the field](OTA-Flashing)

### Raspberry Pi

- [Pi install script](Pi-Install-Script) — bare-OS-to-appliance one-shot installer
- [WiFi access point](WiFi-Access-Point) — how the AP, NAT, and friendly URLs work
- [Updating the Pi](Updating-the-Pi) — `update.sh` walkthrough

### System overview

- [System architecture](System-Architecture)
- [Glossary and terms](Glossary-and-Terms)
- [Show lifecycle](Show-Lifecycle)
- [End-to-end show example](Example-Show-End-to-End)

### Subsystems

- [Web application (Next.js)](Subsystem-Web-App)
- [PC daemon (Python)](Subsystem-PC-Daemon)
- [WebSocket server](Subsystem-WS-Server)
- [TCP-to-serial bridge](Subsystem-TCP-Serial-Bridge)
- [Database (SQLite)](Subsystem-Database)
- [Configuration files](Subsystem-Config)

### Hardware deep-dives

> Hardware BOMs, schematics, fabrication files, and related board resources are available in the [Contributor Portal](https://cloud.backyard-hero.com).

- [Receiver firmware](Receiver-Firmware)
- [Dongle firmware](Dongle-Firmware)
- [BYH Omni](BYH-Omni)
- [Omni host dongle](Omni-Host-Dongle)
- [Mobile hub app](Mobile-Hub-App)
- [RF protocol details](RF-Protocol-Details)

### UI walkthrough

- [Status bar and modes](UI-Status-Bar-and-Modes)
- [Console page](UI-Console-Page)
- [Editor page (Show Builder)](UI-Editor-Page)
- [Receivers page](UI-Receivers-Page)
- [Loadout page](UI-Loadout-Page)
- [Inventory page](UI-Inventory-Page)
- [Manual fire page](UI-Manual-Fire-Page)
- [Settings page](UI-Settings-Page)

### Reference

- [Daemon command reference](Daemon-Command-Reference)
- [Wire protocol reference](Wire-Protocol-Reference)
- [REST API reference](API-Reference)

### Downloads

**Installers**

- [Host installer downloads](Host-Installer-Downloads) — one-click macOS/Windows desktop installers

**Firmware**

- [Latest releases](Firmware-Downloads) — top-level page with the current receiver and dongle binaries
- [Receiver firmware releases](Firmware-Receiver) — index of every receiver FW with release notes
- [Dongle firmware releases](Firmware-Dongle) — index of every dongle FW with release notes

---

## Repository layout

| Path | Purpose |
|------|---------|
| `host/` | Everything that runs on the host computer: web app, Python services, Docker config, desktop app, helper scripts. |
| `host/desktop/` | Electron desktop app (macOS / Windows installers). Supervises the same services natively, with no Docker. |
| `host/byh_app/backyardhero/` | The Next.js web application (`byh-app`, port 1776). |
| `host/pythings/pc_daemon/` | The Python firing daemon (`firework-daemon`). |
| `host/pythings/websock_server/` | The WebSocket server (`websock`, port 8090) that pushes daemon state to browsers. |
| `host/pythings/audio_player/` | Plays show audio out of the host's own speakers (Docker / Pi). |
| `host/pythings/mock_bridge/` | Fake dongle for the dev container. |
| `host/pythings/inv_crawl/` | Catalog crawler for the inventory library. |
| `host/pythings/fp_gen/` | YouTube audio analyzer that generates firing profiles. |
| `host/tcp_serial_bridge/` | Native Python TCP↔serial bridge (port 9000), the Omni hub WebSocket client, and the host-side flash server (port 9001) for UI-driven dongle updates. Runs outside Docker so it can hold the USB serial port. |
| `host/config/` | Git-tracked `systemcfg.json` plus operator overrides in `systemcfg.user.json`. |
| `.devcontainer/` | VS Code dev container: full dev stack with a mock dongle, no hardware needed. |
| `.github/workflows/` | CI: host Docker image, desktop installers, firmware releases. |
| `host/data/` | Runtime data (SQLite DB, state files, catalog cache, AP request/status files). |
| `host/run/pi/` | Raspberry Pi launchers + `install.sh` + `update.sh` + `update_dongle.sh` + AP / NAT systemd integration. |
| `host/run/osx/` | macOS launchers + compose files + Docker Hub push script. |
| `host/run/windows/` | Windows launchers (`start.bat`) + compose files. |
| `devices/` | Firmware sources, CAD enclosures, helper flashing scripts. |
| `devices/os4_receiver/` | Receiver firmware (`os4_receiver.ino`, source `FW_VERSION` 30) and `bin/` artifacts. |
| `devices/os4_dongle/` | Dongle firmware (`os4_dongle.ino`, source `FW_VERSION` 30) and `bin/` artifacts. |
| `devices/byh_omni/` | Omni firmware (`byh_omni.ino`). One binary: receiver, USB dongle, or Wi-Fi hub, depending on the host module. See [BYH Omni](BYH-Omni) and [Omni host dongle](Omni-Host-Dongle). |
| `mobile/android/` | Android hub app. Joins an Omni hub and fires a show without the laptop stack. See [Mobile hub app](Mobile-Hub-App). |
| `devices/os4_cuemodule/` | 8-cue module hardware design. |
| `devices/utils/` | `build_receiver.sh`, `flash_receiver.py`, `set_node_id.py`, `build_dongle.sh`, `flash_dongle.py`, `build_omni.sh`, `flash_omni.py`. |

## What this system does, in 60 seconds

1. You design a firework show in the **web UI** — drag inventory items onto a timeline, optionally synced to an audio track, and assign each cue to a *zone:target* (a receiver and a cue number on it).
2. You **stage** the show, turn the box's **ARM** key on, and **load** it onto the receivers (auth code required).
3. The **daemon** preloads the entire show schedule onto every nRF24 receiver over the air. Each receiver stores its own copy of "what to fire when".
4. You turn the box's **start switch** on and click **Launch**. The daemon picks a synchronized start time about 25 seconds in the future, broadcasts it to every receiver, and at T-0 the **receivers run the show autonomously** — even if the host loses RF for a few seconds, every cue still fires on time. (Legacy 433 MHz Bilusocn cues are timed by the host and bit-banged on the dongle's 433 MHz frontend.)
5. Throughout the show, telemetry (battery, continuity, latency, success percentage) streams back from each receiver in ACK payloads. Turning the start switch off pauses the show. **Abort** in the UI, or turning the ARM key off, sends a stop to every receiver right away.

Shows can also be **manual sequences**: steps you fire by hand, one press at a time, from the Console or a button on the box. See [Show lifecycle → Sequence shows](Show-Lifecycle#sequence-shows).

The same Omni board can skip the laptop. Fit the host module, close the hub switch, and the [mobile hub app](Mobile-Hub-App) joins the Omni's Wi-Fi and runs the show. The laptop app can use that same hub over Wi-Fi instead of USB. See [Omni host dongle](Omni-Host-Dongle).

If that sounds interesting, start with [Getting Started](Getting-Started).
