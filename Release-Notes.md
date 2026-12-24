# Release notes

What changed in each version of the Backyard Hero host and desktop app, newest first. The version you are running is shown at the bottom of the window. Get the current build from [Desktop downloads](Host-Installer-Downloads).

For a guided tour of everything added in December 2026, with screenshots, see [NYE 2026 Release (v0.44)](NYE-2026-Release).

These notes start at 0.42.6 and were written from the code differences between release tags. Dates are the day the version was tagged, in Pacific time. Some versions were tagged but never reached the download page, and their changes arrived with the next published version.

Changes to the [Android hub app](Mobile-Hub-App) are listed under the host version whose source includes them. The phone app is built separately, so installing a host update does not update it.

| Version | Date | Main change | Installers |
| --- | --- | --- | --- |
| [0.44.0](#0440) | 23 Dec 2026 | Sync test, stock updates from an invoice | Mac, Windows |
| [0.43.6](#0436) | 23 Dec 2026 | 3D previews on by default | Mac, Windows |
| [0.43.5](#0435) | 23 Dec 2026 | Simpler Claude Desktop setup | Not published |
| [0.43.4](#0434) | 23 Dec 2026 | Share a whole inventory, agent setup on Windows | Mac, Windows |
| [0.43.3](#0433) | 23 Dec 2026 | DMX lights in the 3D preview, soundtrack timing, agent keys | Mac, Windows |
| [0.43.2](#0432) | 23 Dec 2026 | Agent review button and show design guide | Mac, Windows |
| [0.43.1](#0431) | 23 Dec 2026 | Fix for a false install error on Windows | Mac, Windows |
| [0.43.0](#0430) | 23 Dec 2026 | Release process only | Mac, Windows |
| [0.42.18](#04218) | 23 Dec 2026 | Connect an AI agent | Windows only |
| [0.42.17](#04217) | 23 Dec 2026 | Audience position, Target Grid editing, Omni v59 | Windows only |
| [0.42.16](#04216) | 22 Dec 2026 | DMX lighting, control actions, virtual switches | Mac, Windows |
| [0.42.15](#04215) | 22 Dec 2026 | Stop, abort and wireless update fixes | Mac, Windows |
| [0.42.14](#04214) | 19 Dec 2026 | Loadout helper sessions | Mac, Windows |
| [0.42.13](#04213) | 19 Dec 2026 | Rebuilt Loadout checklist | Mac, Windows |
| [0.42.12](#04212) | 19 Dec 2026 | Pyro Library, more effects, manual fire during a show | Mac, Windows |
| [0.42.11](#04211) | 18 Dec 2026 | Same as 0.42.10 | Mac, Windows |
| [0.42.10](#04210) | 18 Dec 2026 | Comets with end breaks, color fades | Not published |
| [0.42.9](#0429) | 18 Dec 2026 | Android app overhaul, audio waveform in the effect editor | Mac, Windows |
| [0.42.8](#0428) | 18 Dec 2026 | First published build with the 0.42.7 changes | Mac, Windows |
| [0.42.7](#0427) | 18 Dec 2026 | Shot timing from a 3D effect | Not published |
| [0.42.6](#0426) | 18 Dec 2026 | Effect timeline editor | Windows only |

## Before you update

- On Windows, 0.42.16 through 0.43.0 can report that they "did not finish installing" on first start even though the install is complete. Install 0.43.1 or later instead.
- If you connected an agent on Windows with 0.43.3, open **Settings → AI agents → Manage → Set up again** after updating. The helper in that version closed as soon as an agent started it.
- [Control actions](#04216) need new firmware on the base and on every cue receiver they use. That means v40 or later for a dedicated dongle and receiver, and v59 or later for an Omni. See [Firmware downloads](Firmware-Downloads).

## 0.44.0

23 December 2026 · [All changes since 0.43.6](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.43.6...host-0.44.0)

- **Run sync test** on the Console lets you set a show's audio offset before you load it. It plays a click track while the receivers flash on the beat, and you adjust the offset until the two line up. The offset is saved with the show. See [Sync test](UI-Console-Page#sync-test).
- A sync test runs for 10 to 60 seconds, does not load your show and cannot fire a cue. Loading or starting a show and manual fire are blocked until it ends.
- A receiver needs at least one output with nothing connected to take part. It also needs firmware v34 or later, or v38 or later for an Omni, and the same goes for the base. DMX receivers do not take part.
- You can stop a sync test from the phone layout, but it has to be started from the full Console.
- You can give your agent an invoice or order confirmation and have it add the order to your stock. It can also correct a count or a unit cost. The items must already be in your inventory.
- Your agent works out how many items each case holds, and Backyard Hero adds them up and averages the unit cost with the stock you already have. You review the whole order in one table, where lines with a warning start unselected.
- A firework no longer needs a photo before **Upload entire inventory** will share it.

## 0.43.6

23 December 2026 · [All changes since 0.43.5](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.43.5...host-0.43.6)

- 3D previews are now on by default. Updating turns them on once in each browser, even if they were off before. Turn them off again under **Settings → Show config** and the choice sticks.
- Manual fire now says on screen that a cue fires when you let go of the button, and that sliding off it first cancels. The behavior itself has not changed.
- An agent that cannot download a YouTube demo is told to play it in a browser before asking you for footage.

## 0.43.5

23 December 2026 · Not published, included in 0.43.6 · [All changes since 0.43.4](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.43.4...host-0.43.5)

- Connecting Claude Desktop no longer involves installing an extension. Backyard Hero adds itself to Claude Desktop's settings file, leaves the other entries alone and tells you to restart Claude Desktop.
- If the settings file is damaged or cannot be changed, Backyard Hero leaves it as it was and explains why.
- New agent connections start with permission to propose inventory and DMX changes as well as shows. You can untick these before connecting, and nothing is saved until you review it.

## 0.43.4

23 December 2026 · [All changes since 0.43.3](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.43.3...host-0.43.4)

- **Settings → Cloud → Upload entire inventory** shares your complete fireworks and DMX lights with the public libraries in one go. It first lists what is ready and what each unfinished item still needs. See [Share the whole inventory](Library-and-Cloud#share-the-whole-inventory).
- Fixed the agent helper on Windows, which closed as soon as an agent started it.
- The Codex desktop app on Windows can be connected without the command line.
- **Set up again** repeats the setup for a connection that has never been used, keeping its key and permissions.
- The desktop app includes far fewer unused Python files, which cuts the work the Windows installer has to do.

## 0.43.3

23 December 2026 · [All changes since 0.43.2](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.43.2...host-0.43.3)

- DMX lights now appear in the 3D preview with their color, brightness, beam and movement. You can set where each light stands, which way it points and how much haze is in the air.
- Songs in a multi-track show now start from the show clock and the next song is loaded ahead of time, so a late song no longer pushes back the rest of the soundtrack. A song that starts late skips ahead to where it should be.
- Adjusting the audio offset by 50 ms during playback now shifts the music by that amount. Before, +50 ms did nothing and −50 ms moved it twice as far.
- When an item's timing in Inventory differs from a saved show, the editor keeps the saved timing and flags the cues. **Review changes** compares the two, and **Reload items** updates them as one step you can undo.
- An inventory refresh in the background no longer resets a cue you are editing.
- The editor takes up less space when the lower tabs are collapsed, and the waveform stays visible beside the playback buttons.
- Each agent connection now has its own key and permissions, and can be paused or revoked. Keys are required by default, so agents connected with an earlier version need to be connected again.
- Agents can read saved and archived shows to learn your style. Authorization codes, audio files, addresses and map coordinates are left out.

## 0.43.2

23 December 2026 · [All changes since 0.43.1](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.43.1...host-0.43.2)

- A robot icon beside the cloud icon counts the agent proposals waiting for you. Each one opens in its own window, so your current work stays open.
- Lists update by themselves as proposals arrive or are saved. While a show is loaded, library changes wait until you unload it.
- Agents can propose cakes, fountains, single shots and other pieces with a 3D effect and matching shot timing.
- Agents get a show design guide that covers pacing, symmetry and receiver layout, and are told to confirm the receivers with you before submitting a show.
- Shell pack proposals can include colors, effect tags, a demo video and notes on how the timing was estimated.

## 0.43.1

23 December 2026 · [All changes since 0.43.0](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.43.0...host-0.43.1)

- Fixed the false "did not finish installing" message that stopped complete Windows installs from opening. It affected 0.42.16 through 0.43.0.
- The release build now runs the same check on the packaged app, so a build with this problem fails before it is published.
- The Mac installer is now built on a different type of build machine, because the previous one was often unavailable.

## 0.43.0

23 December 2026 · [All changes since 0.42.18](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.18...host-0.43.0)

- No changes to the app itself. The Mac build now retries when no build machine is free, which is what left 0.42.17 without a Mac installer.
- This is the first Mac installer with the changes from 0.42.17 and 0.42.18.

## 0.42.18

23 December 2026 · Windows only · [All changes since 0.42.17](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.17...host-0.42.18)

- You can connect an AI agent such as Claude or Codex under **Settings → AI agents**. Access is off until you turn it on and only works from the same computer.
- Agents can search your inventory, propose shell packs, DMX device types and 3D effects, and draft a complete show from what you have in stock. They cannot arm or fire anything.
- You review every proposal before it is saved. Show drafts appear on the Console and inventory changes appear on the Inventory page.
- Show drafts are checked for stock, cue ranges and cues used twice.

## 0.42.17

23 December 2026 · Windows only · [All changes since 0.42.16](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.16...host-0.42.17)

- **Show Layout → Place audience** marks where people will watch from. Receivers turn to face that spot in 3D, and **Audience view** shows the display from there at eye level.
- **Show distances** now includes the audience, and the closest receiver is named under the map.
- Dragging a receiver on the map is no longer interrupted when the editor refreshes.
- Clicking a cue in the Target Grid selects it in the timeline too. Double-click to edit it, or right-click to find, edit or remove it.
- Removing a receiver from a show also removes its items after showing you the count, or lets you move them to another receiver first. One undo restores both.
- [Omni firmware v59](Firmware-Downloads) was released with this version. It adds control actions and DMX receivers, support for board v12, a backup radio channel, and a stop that also switches off cues that are already on. These were developed as v52 to v58, which were never released separately.

## 0.42.16

22 December 2026 · [All changes since 0.42.15](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.15...host-0.42.16)

- You can now run DMX lights from a show. Describe a light once under **Inventory → DMX**, assign it to a DMX receiver, then add looks to the timeline or run them from **Manual**. Follow [Set up DMX lights](UI-DMX-Setup).
- The shared DMX Library lets you import a light instead of typing in its channels, and share your own.
- A control action holds a cue on, or switches it on and off, to drive a relay or similar load. A strip above the status bar shows when any are on, with one button to turn them all off.
- An Omni used as a base without physical switches gets virtual **Show start**, **Arm** and **Manual fire** switches at the bottom of the window. You can lock them with a password.
- On first start, the desktop app checks that all of its files were installed. This check had a fault on Windows that was fixed in [0.43.1](#0431).
- The desktop app now ignores Python settings left by other programs, which could stop its services from starting.
- The update prompt warns you not to shut down while an update installs.
- Receiver v40 and dongle v40 were released with this version and add control actions.

## 0.42.15

22 December 2026 · [All changes since 0.42.14](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.14...host-0.42.15)

- An aborted show must now be unloaded and loaded again before it can start, because receivers may have fired part of it or missed the stop.
- If the base reconnects while a show is counting down, that countdown is now stopped as well.
- Stop and pause are also broadcast to all receivers at once on SX1280 radios, before the message to each receiver.
- The battery check before a show now compares real percentages. It was reading the raw value from the receiver, so a low battery could pass. It also skips 433 MHz receivers, which never report a battery.
- A manual fire command that does not get through is now reported. It is never sent again automatically, because the cue may already have fired.
- Fixed wireless receiver updates through an SX1280 Omni base on a Mac, which stalled at the first block.
- The app shows when a base has no physical switches.
- Signal colors now match the signal quality labels.
- The app refuses to install Omni firmware older than v52 on a v12 board, because it would drive the wrong pins.

## 0.42.14

19 December 2026 · [All changes since 0.42.13](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.13...host-0.42.14)

- **Loadout → Create helper session** lets other people help check off a loadout from their phones. They join with a link or QR code and a password, and everyone sees who checked what. Helpers cannot reach playback or hardware controls.
- Helper sessions can also be started from the Android app.
- The cloud sign-in renews itself. If it expires, **Sign in again** appears in the top bar. A network problem no longer signs you out.
- Docker development setups refresh their packages by themselves when they change.

## 0.42.13

19 December 2026 · [All changes since 0.42.12](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.12...host-0.42.13)

- [Loadout](UI-Loadout-Page) is now a checklist in three stages covering inventory, racks and receivers. Progress is saved on each device.
- Rack diagrams show each fuse run and where it connects. Tap a position for details or double-tap to check it off.
- **Print** and **Export PDF** produce a blank checklist of all three stages on Letter or A4.
- The same checklist is on the phone layout and in the Android app. Export or download a show again to include its rack details on the phone.

## 0.42.12

19 December 2026 · [All changes since 0.42.11](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.11...host-0.42.12)

- **Manual fire now works while a show is loaded.** Turning the manual fire key on or off no longer stops or blocks the show. Arm, Show Start and Manual Fire must all be on. A loaded show keeps its schedule, including any cue you fire by hand.
- **Inventory → Import from Pyro Library** searches a shared catalog by name, type or manufacturer, and keeps a copy for searching offline. You can share your own items and rate the ones you import.
- Inventory has a new **Single Shot** tab for single shots, single shot artillery, comets and mines.
- The 3D preview now has 69 break styles, 5 rising effects and 13 ground effects. **Effect legend** shows an example of each one.
- **3D launch** tilts or raises a single cue in the preview, and racks can have a sweep across their columns and rows. Firing times do not change.
- **Decay** sets how long a break lingers.
- Shot timing saved from a 3D effect now starts at launch instead of at the break. Save the timing again for items you made with an earlier version.
- The cloud icon in the top bar shows which account is connected.

## 0.42.11

18 December 2026 · [All changes since 0.42.10](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.10...host-0.42.11)

- Only the version number changed. This is the published build of [0.42.10](#04210).

## 0.42.10

18 December 2026 · Not published, released as 0.42.11 · [All changes since 0.42.9](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.9...host-0.42.10)

- A comet can finish with a break at its tip, with its own effect, size and colors.
- Comets have an adjustable lift duration and a **Scrambler comet** option that makes them wander.
- **Fade to** blends an effect, a lift mine or a colored tail into a second color.

## 0.42.9

18 December 2026 · [All changes since 0.42.8](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.8...host-0.42.9)

- The Android app was reworked. You can import, search and review shows before connecting a hub.
- The Android receiver screen filters devices that need attention, such as those with a low battery, a weak link or no contact.
- The Android app has a searchable log in its hub settings, and Wi-Fi scanning is now optional.
- On Android, the selected receiver on the manual fire screen no longer changes when a new one appears.
- The effect editor can show the audio waveform of the linked YouTube video, or of a file you choose, so you can line up breaks with the sound.
- You can delete one effect, a section's effects or the whole timeline, and undo it.

## 0.42.8

18 December 2026 · [All changes since 0.42.7](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.7...host-0.42.8)

- No changes to the app itself. This version fixed a release check and is the first published build with the changes from [0.42.7](#0427).
- This is also the first Mac installer with the changes from [0.42.6](#0426).

## 0.42.7

18 December 2026 · Not published, included in 0.42.8 · [All changes since 0.42.6](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.6...host-0.42.7)

- **Save as shot timing profile** turns a custom 3D timeline into the item's shot timing, including colors. No video is needed.
- Added a salute effect, a short bright flash with a colored halo.
- The Inventory list loads all shot profiles in one request instead of one for each item.
- Pressing Escape on a confirmation no longer discards the form behind it.
- The wiki's [Firmware downloads](Firmware-Downloads) page now updates itself after each firmware release.

## 0.42.6

18 December 2026 · Windows only · [All changes since 0.42.5](https://github.com/os4-ivmb/backyardhero_pyro/compare/host-0.42.5...host-0.42.6)

- 3D effects are now built on a timeline. Add aerial and ground effects, layer them, and set the angle, fan and timing of each one.
- Sections of a cake are cut from the same timeline, so each piece only has to be built once. You can copy and paste a section.
- **Show video** plays the linked YouTube video beside the 3D preview, with an adjustable offset to line them up.
- **Set audience angle** saves the direction a show is viewed from, and **Fit to window** frames all the receivers.
- A cube in the inventory list marks items with a saved 3D effect.
- Saving the audio offset from the Console now updates only that setting and keeps everything else in the saved show.

[Home](Home) · [Desktop downloads](Host-Installer-Downloads) · [Firmware downloads](Firmware-Downloads)
