# Getting Started

## First, pick your path

Before anything else, decide **why** you're here. The routes barely overlap:

| Your goal | Route | What you do |
|-----------|-------|-------------|
| **I just want to use it** — run shows and fire cues, and I won't be touching the code. | **Installer** | Download the one-click desktop installer. No Docker, no Python, no WSL, no repo clone. See [Host installer downloads](Host-Installer-Downloads). |
| **I have an Omni with the host module and a phone.** | **Hub** | Close the hub switch, power the Omni, and run the show from the [mobile hub app](Mobile-Hub-App). The laptop installer is optional; use it when you want the full editor, and export the show to the phone. |
| **I want to get into the code** — modify the UI, daemon, or firmware (or I'm on an unsupported setup like an Intel Mac). | **Build from source** | Follow the from-source OS guide below: install Docker + Python, clone the repo, and run the launchers. |

> **Just using it?** Stop here and go to **[Host installer downloads](Host-Installer-Downloads)** (macOS Apple Silicon + Windows). Everything below this point is the from-source/developer route — you don't need it.

> **Getting into the code?** Keep reading. The rest of this page picks the right from-source guide for your OS and install mode.

> **Going Pi?** A Raspberry Pi is its own thing — start from a fresh Raspberry Pi OS (64-bit) install and run the **[Pi install script](Pi-Install-Script)**. One command sets up the WiFi AP, NAT, mDNS, dongle udev rule, systemd auto-start, and pre-pulls the Docker image. After it finishes, plug in the dongle and open `http://backyardhero/`.

## 1. Pick your operating system

| If you're on… | Go here |
|---------------|---------|
| **macOS** (Apple Silicon) — easiest | [Host installer downloads](Host-Installer-Downloads) (one-click `.dmg`), or [Getting Started — macOS](Getting-Started-macOS) from source. |
| **Windows 10/11** — easiest | [Host installer downloads](Host-Installer-Downloads) (one-click `.exe`), or [Getting Started — Windows](Getting-Started-Windows) from source. |
| **Raspberry Pi (any 64-bit Pi)** | [Pi install script](Pi-Install-Script). |
| **Intel Mac** | [Getting Started — macOS](Getting-Started-macOS) (no desktop installer for Intel — use Docker). |
| **Linux** (Ubuntu, Debian, …) | [Getting Started — Linux](Getting-Started-Linux) |

## 2. Pick your install mode

Backyard Hero supports two ways to run the host stack:

| Mode | What you get | When to use it |
|------|---------------|----------------|
| **Production** (recommended for first-time users) | Pulls the prebuilt Docker image `os4ivmb/backyardhero` from Docker Hub. No need to clone the full repo or install Node.js / Python build deps. Fastest path to "I can fire a cue". | You just want to run shows. |
| **Development** | Builds the Docker image from the local source tree, mounts source directories so changes hot-reload. | You're modifying the UI, daemon, or firmware. |

See [Production vs Development mode](Production-vs-Development-Mode) for the full breakdown. Contributors without hardware can also use the **dev container** (`.devcontainer/`), which runs the dev stack against a mock dongle.

## 3. The big picture (so you know what's happening)

Each OS guide walks through the same five things:

1. **Install prerequisites** — Docker, Python 3 for the serial bridge, plus arduino-cli + esptool if you'll be flashing firmware yourself. (On a Pi, the [install script](Pi-Install-Script) does all of this for you.)
2. **Get the launcher files** — clone the repo. Production-only users could in principle skip `byh_app/`, `pythings/`, and `devices/` (the container brings its own copy), but on most installs you want the whole tree.
3. **Flash one or more receivers** — see [Flashing a Receiver](Flashing-a-Receiver). Each receiver gets a `NODE_ID` like `RX146` written to its NVS once.
4. **Flash a dongle** (only if you don't already have one) — see [Flashing a Dongle](Flashing-a-Dongle).
5. **Plug the dongle in and start the system** — `host/run/<platform>/start.sh` (or `.bat`). Open `http://localhost:1776` (or `http://backyardhero/` on a Pi), add the receivers in the UI, and you're live.

No cloud account, license server or external service is needed. Everything runs on your machine. Cloud Sync (pushing shows and inventory to the hosted Cloud Builder) and the in-app **Report a problem** button are optional extras that need internet.

## 4. Hardware checklist

Before you can fire a cue, you'll need:

- [x] One **dongle** — either the clip-on USB dongle, or an [Omni with the host module](Omni-Host-Dongle) (USB, or the Wi-Fi hub for the [phone app](Mobile-Hub-App)).
- [x] One or more **receivers** (custom 2.4 GHz, USB-C charged, with one or more 8-cue modules attached). An Omni with cue modules on the header is a receiver.
- [x] A **host computer** with at least one free USB port, unless the Omni hub and the phone are the whole system. A laptop, a Mac mini, or a Raspberry Pi 4/5 all work for the full app.
- [x] **Docker Desktop** (macOS / Windows) or Docker Engine (Linux).
- [x] **Python 3.9+** for the host-native serial bridge.

You do not need an internet connection at show time. You do need one the first time you run the system, to pull the Docker image and the firmware bin files.

## 5. After you're up

Once the UI loads, head to:

- [Connecting the dongle](Connecting-the-Dongle) to confirm your serial port is set correctly.
- [Show lifecycle](Show-Lifecycle) for a conceptual overview of what happens when you load and fire a show.
- [End-to-end show example](Example-Show-End-to-End) for a concrete two-receiver, four-cue walkthrough.
- [UI walkthrough](UI-Console-Page) for a tour of every page.
