# Backyard Hero

Backyard Hero lets you plan a fireworks show, manage inventory and review a show on a computer or phone. The **host** is the computer that stores your library and runs the app.

**First time testing?** Follow [Getting started](Getting-Started) to save and reopen a practice show. You can do the whole test without connecting equipment, signing in or typing commands.

## Find your way

| I want to… | Start here |
| --- | --- |
| Install on a Mac or Windows PC | [Desktop downloads and installation](Host-Installer-Downloads) |
| See what is new for New Year's Eve, with screenshots | [NYE 2026 Release (v0.44)](NYE-2026-Release) |
| See what changed in each version | [Release notes](Release-Notes) |
| Learn the screens | [App guide with screenshots](App-Guide) · [Phone layout](UI-Mobile-Web) |
| Practice with a populated timeline | [Garden rehearsal walkthrough](Example-Show-End-to-End) |
| Find a saved show or import a script | [Console](UI-Console-Page) |
| Design a timeline, add music or work in steps | [Editor](UI-Editor-Page) |
| Set up a DMX light and add a color change to a show | [DMX setup walkthrough](UI-DMX-Setup) |
| Track stock or check a packing list | [Inventory](UI-Inventory-Page) · [Loadout](UI-Loadout-Page) |
| Create a 3D preview for an inventory item | [3D effect JSON](3D-Effect-JSON) |
| Describe a complete library product | [OpenPyroSchema draft](OpenPyroSchema) · [Product types](OpenPyroSchema-Types) |
| Understand a status message | [Status bar and modes](UI-Status-Bar-and-Modes) · [Receivers](UI-Receivers-Page) · [Manual](UI-Manual-Fire-Page) |
| Move my library or use the cloud editor | [Backup and transfer](Library-and-Cloud) · [Settings](UI-Settings-Page) |
| Explain a problem to the team | [Tester checklist and reporting](Testing-and-Reporting) |

## Install from source

Use the [deployment comparison](Production-vs-Development-Mode) to choose a prebuilt container, a development build or the dev container. Follow the guide for [macOS](Getting-Started-macOS), [Windows](Getting-Started-Windows) or [Linux](Getting-Started-Linux).

For Raspberry Pi, use [Install](Pi-Install-Script) → [WiFi access point](WiFi-Access-Point) → [Updates](Updating-the-Pi). See also [Windows installer exit codes](Windows-Installer-Exit-Codes).

## Subsystems

Start with [System architecture](System-Architecture) and the [Glossary](Glossary-and-Terms). Follow a [show through the system](Show-Lifecycle) or [compare the same practice plan across three screens](Example-Show-End-to-End).

| Area | Guides |
| --- | --- |
| User interface and requests | [Web app](Subsystem-Web-App) · [REST API](API-Reference) |
| Stored data and settings | [SQLite](Subsystem-Database) · [Database schema](Database-Schema) · [Configuration](Subsystem-Config) |
| Live state and commands | [PC daemon](Subsystem-PC-Daemon) · [Daemon commands](Daemon-Command-Reference) · [WebSocket server](Subsystem-WS-Server) |
| Host connection | [TCP and serial bridge](Subsystem-TCP-Serial-Bridge) · [Wire protocol](Wire-Protocol-Reference) · [RF protocol](RF-Protocol-Details) |

For maintainers, see [Host documentation checks](Host-Documentation-Checks) for the reviewed build, coverage and release checklist.

## Hardware deep dives

[Hardware and firmware index](Hardware-and-Firmware) covers the USB base, Omni, receiver boards, build guides, firmware history and the separate Android hub app. For the May–June 2026 shipment issue, see the [connection advisory](06-2026-%E2%80%90-Receiver-wont-connect-to-dongle!).
