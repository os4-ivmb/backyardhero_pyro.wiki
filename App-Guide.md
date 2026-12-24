# App guide

[First test](Getting-Started) · [Report a problem](Testing-and-Reporting) · [Technical overview](Subsystem-Web-App)

The top row changes the workspace. The badge beside the logo and the strip along the bottom stay visible as you move around. Start with the **show name** and **Not loaded** in the middle of this picture.

![Garden rehearsal staged on Console with its duration, four status counts and colored timeline](images/app/console.png)

**Selected, saved and loaded mean different things.** Save writes a library entry. Stage selects that entry for Console, Editor and Loadout. Unstage returns to the list. Load is a separate hardware action. You can review and edit a saved show without loading it.

## What would you like to do?

| Task | Where to go | Check your result |
| --- | --- | --- |
| Start a blank show | [Editor](UI-Editor-Page) with nothing staged | The setup form offers Timeline and Stepped. |
| Reopen a show or bring in a script | [Console](UI-Console-Page) | Stage shows the title you picked. Import Show opens a four-step wizard. |
| Add reusable items and costs | [Inventory](UI-Inventory-Page) | Check the category, quantity and total value. |
| Set up a DMX light | [DMX walkthrough](UI-DMX-Setup) | Follow a 19-channel moving head from Inventory to a two-second blue look in Editor. |
| Review timing, assignments and warnings | [Editor](UI-Editor-Page) → Target Grid and Show Details | Compare the timeline with the assigned slots. |
| Review the devices in a plan | [Receivers](UI-Receivers-Page) | Check which show is staged before interpreting the counts. |
| Print a packing list or labels | [Loadout](UI-Loadout-Page) | The name above the cards matches the plan. |
| Read the connection indicators | [Status bar and modes](UI-Status-Bar-and-Modes) | Check Link, Daemon and Base separately. |
| Understand the separate live controls | [Manual](UI-Manual-Fire-Page) | This page is outside the software-only test. |
| Find versions, audio or diagnostics | [Settings](UI-Settings-Page) | Look at the footer for host and base versions. |
| Back up, restore or push to the editor online | [Library and cloud](Library-and-Cloud) | Check the downloaded file or push report. |

## Follow the example

**Practice night** in [Getting started](Getting-Started) begins empty. [Garden rehearsal](Example-Show-End-to-End) in this tour is a separate sample with eight items across two receiver records. It lasts 39 seconds. See how the same data appears in [Editor](UI-Editor-Page), [Console](UI-Console-Page) and [Loadout](UI-Loadout-Page). Neither example is bundled with a new installation.

## Which app am I looking at?

- **Local desktop or wide browser** — the screens above. The installed desktop host listens on its own computer. A Pi or network-accessible Docker host can also serve a browser on another device.
- **Narrow browser** — [phone layout](UI-Mobile-Web) with bottom navigation. Use a wider screen to edit shows.
- **Desktop Cloud Builder** — **Shows → Open** replaces Console → Stage. Editor, Inventory and a staged show's Loadout are available. Hardware and local host settings belong to the local app.
- **Android app for an Omni hub** — [separate app](Mobile-Hub-App) with its own import format and controls.

## About these screenshots

Captured from the local web app on 14 December 2026 using sample records without live telemetry. **Disconnected** is expected in these pictures. The source checkout carries the same version number as desktop 0.40.8 and includes newer work. **Source preview** on these pages identifies changes that may be missing from the downloadable build, including the Flash tab, media archives and draft recovery.

The [DMX walkthrough](UI-DMX-Setup) uses UI illustrations based on the desktop forms and a saved 19-channel profile checked on 22 December 2026.
