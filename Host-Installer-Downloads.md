# Host installer downloads

One-click desktop installers for the Backyard Hero host on **macOS** and **Windows**. Double-click to install, launch, and the UI opens at `http://localhost:1776` — **no Docker, no system Python, no WSL, no manual COM-port setup**. The installer ships a self-contained Electron bundle (the Next.js UI, the websocket/daemon/serial-bridge Python services, and an embedded CPython) so there are no prerequisites to install first.

> **Just want to run shows on a laptop or mini PC?** This is the easiest path — grab the installer for your OS below. The from-source flows ([macOS](Getting-Started-macOS) / [Windows](Getting-Started-Windows)) are only needed if you're developing Backyard Hero or running an unsupported architecture (e.g. an Intel Mac — see [below](#which-build-do-i-need)).

All installers are hosted at:

```
https://backyard-hero.com/download/desktop/
```

## Latest release

### **v0.30.2** — current

| Platform | File | Download |
|----------|------|----------|
| **macOS** (Apple Silicon, M1+) | `Backyard Hero-0.30.2-arm64.dmg` | [Download](https://backyard-hero.com/download/desktop/Backyard%20Hero-0.30.2-arm64.dmg) |
| **Windows 10/11** (x64) | `Backyard Hero Setup 0.30.2.exe` | [Download](https://backyard-hero.com/download/desktop/Backyard%20Hero%20Setup%200.30.2.exe) |

The machine-readable index for the latest release (used by the website and the in-app update check) lives at [`download/desktop/manifest.json`](https://backyard-hero.com/download/desktop/manifest.json).

## Which build do I need?

| You're on… | Get | Notes |
|------------|-----|-------|
| **Apple Silicon Mac** (M1/M2/M3/M4) | the `.dmg` above | The supported macOS build. |
| **Intel Mac** | *no installer* | Not currently built (the embedded audio stack has no Intel wheels). Use the [macOS from-source guide](Getting-Started-macOS) with Docker instead. |
| **Windows 10/11 (x64)** | the `.exe` above | Per-user NSIS installer — no admin rights required. |
| **Raspberry Pi** | *not here* | Use a [Pi image](Pi-Image-Downloads) or the [Pi install script](Pi-Install-Script). |
| **Linux (desktop)** | *not here* | Follow the [Linux from-source guide](Getting-Started-Linux). |

## Installing

### macOS

1. Download the `.dmg`, open it, and drag **Backyard Hero** to **Applications**.
2. First launch: right-click the app → **Open** (or approve it under **System Settings → Privacy & Security**) the first time, since builds may not yet be notarized.
3. The app starts the host services and opens the UI. Plug in the dongle and head to [Connecting the dongle](Connecting-the-Dongle).

### Windows

1. Download and run `Backyard Hero Setup <version>.exe`. It's a per-user install — **no admin prompt**.
2. SmartScreen may warn on unsigned builds: click **More info → Run anyway**.
3. Windows Defender Firewall may prompt to allow the bundled services on the local network — **Allow** on private networks.
4. Launch from the Start menu / desktop shortcut. Plug in the dongle and head to [Connecting the dongle](Connecting-the-Dongle).

## Where your data lives

The desktop app keeps mutable state (shows, inventory, the receivers DB, audio uploads, config) in the per-user app-data directory, **not** inside the app bundle — so reinstalling or updating never wipes your data:

| | macOS | Windows |
|---|-------|---------|
| Data | `~/Library/Application Support/Backyard Hero/data` | `%APPDATA%\Backyard Hero\data` |
| Config | `…/Backyard Hero/config/systemcfg.json` | `…\Backyard Hero\config\systemcfg.json` |

## Verifying the download

The `.dmg`/`.exe` link is published alongside electron-builder's `latest-mac.yml` / `latest.yml` feed files and `.blockmap`s in the same folder. To confirm you grabbed the current release, check the version in [`manifest.json`](https://backyard-hero.com/download/desktop/manifest.json) matches the file you downloaded.

## See also

* **[Getting Started](Getting-Started)** — the overview that points you at the right install path.
* **[Getting Started — macOS](Getting-Started-macOS)** / **[Windows](Getting-Started-Windows)** — the from-source / Docker flows (development, or Intel Macs).
* **[Connecting the dongle](Connecting-the-Dongle)** — the next step once the app is running.
* **[Production vs Development Mode](Production-vs-Development-Mode)** — what the bundled app runs and why.
