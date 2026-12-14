# Settings

[App guide](App-Guide) · [Backups and cloud](Library-and-Cloud) · [Configuration reference](Subsystem-Config)

Select **Settings** at the top. It opens on **Base**. Each card has its own controls. Look for **Apply** or **Save** on that card and wait for confirmation before moving to another section. For a first software test, leave hardware settings unchanged.

![Settings Base tab showing Indicator LEDs, Bilusocn repeats and the Connection card](images/app/settings.png)

| To find… | Open |
| --- | --- |
| Connection type, serial device or hub address | [Base](#base) |
| Fleet settings and radio power | [Receivers](#receivers) |
| Receiver and base firmware | [Flash](#flash) in the source preview, Debug in earlier builds |
| Pi hotspot or Pi updates | [Network](#network) |
| Local backups or restore | [Data](Library-and-Cloud) |
| One-way account upload | [Cloud](Library-and-Cloud#push-to-cloud-builder) |
| Logs, diagnostics and timing | [Debug](#debug) |
| Speaker output and default map location | [Show config](#show-config) |
| Desktop app update | [Version footer](#version-footer) |

## Base

- **Indicator LEDs** adjusts brightness. **Bilusocn repeats** applies to the legacy 433 MHz transport. The host default is eight. The card displays the resulting spacing estimate.
- **Connection** shows **USB** or **Wireless**, the protocol and either **Serial device** and **Baud** or the hub address. Check the displayed connection before changing it. **Apply** asks the host to reopen the link. See [Connecting the dongle](Connecting-the-Dongle).
- **Power**, **Diagnostics** and **Switch input overrides** affect the connected base or host. Leave these alone for a walkthrough. A switch override changes the state reported to the host and is flagged in the status area.

## Receivers

![Settings Receivers showing Receiver runtime config and Radio power while the test host is disconnected](images/app/settings-receivers.png)

**Receiver runtime config** applies to the fleet. **Radio power** shows controls for the base and receivers that depend on the reported radio and firmware. These are different from editing a single label or reviewing status on the top-level [Receivers](UI-Receivers-Page) screen.

## Flash

**Source preview** — the wide local app now has a dedicated **Flash** tab between Receivers and Data or Network. In older builds and the [phone layout](UI-Mobile-Web), look in **Debug** for the OTA and base panels. The wired receiver panel requires the newer wide layout and matching host services.

![Flash tab showing Receiver over USB and OTA firmware flash on a test host without a serial bridge](images/app/flash.png)

| Panel | What it shows |
| --- | --- |
| **Receiver over USB** | A board connected to the host computer. **Update** preserves its identity. **Full install** also sets identity. The board can be absent from the host registry. |
| **OTA firmware flash** | A receiver reached through the host's base. Look for the target ID, status and reported version. |
| **Base firmware update** | The attached base and its own update status. Scroll below the receiver cards. |

The example says **Cannot list USB ports** and **Waiting for the host daemon** because those services are deliberately absent. For software testing, leave the flash actions alone. A completed transfer can still be unconfirmed. Keep the status and expected and reported versions for the test team. See [firmware feeds](Firmware-Downloads) and [version confirmation](Subsystem-PC-Daemon#version-confirmation).

## Network

Appears only when the host reports a Raspberry Pi. **WiFi access point** manages the hotspot. A network change can disconnect the browser, so keep the new network name available. Under **System update**, **Open updater** shows connectivity, the steps and restart options. **Start update** schedules the selected work through Pi services. See [WiFi access point](WiFi-Access-Point) and [Updating the Pi](Updating-the-Pi).

## Data and Cloud

**Data** downloads or replaces a local library. **Cloud** connects an account and pushes a copy to the hosted editor. Check [what each option includes](Library-and-Cloud) before importing or pushing. Cloud is on the wide layout.

## Debug

![Debug tab with spectrum scan, daemon timing and the RF trace viewer](images/app/debug.png)

- **RF spectrum scan** opens the scanner. The chart depends on the radio family. **Daemon timing** shows receiver timeout, command response timeout and clock synchronization interval in milliseconds.
- **RF trace** has **Stream**, **Base** and **Receiver** tabs. Stream combines enabled sources in host arrival order. Use the text filter to isolate a receiver ID, **TR lines only** to narrow the output and **Follow** to track new lines. **Copy** or **Download** preserves the visible evidence. Review it for private details before sharing.
- If you came here for release information, see [Flash](#flash) and the [version footer](#version-footer).

## Show config

![Show config with the host audio switch, output device, trim and protocol settings](images/app/show-config.png)

- **Show audio output** chooses whether live playback comes from the host. With host output enabled, select the output device, use **Test** to check the selected speakers and **Save**. **Audio start trim (ms)** applies to that device. The [Console offset](UI-Console-Page#audio-offset-controls) travels with a show. A successful test tone alone does not verify a whole show's soundtrack.
- **Pre-fire safety** displays protocol settings. The tracked host defaults are 30% minimum battery, continuity required and a five-second end grace period. The displayed saved values can differ from the defaults. Leave these unchanged during UI testing.
- **Default show location** sets the starting view for the Editor map. Search for a place or enter coordinates and zoom. Check the preview and save. A saved layout belongs to its own show.

## Version footer

Scroll to the bottom of any section. Record **Host** for the app version and **Base** for the connected device. A dash means no value is available. **Check for updates** refreshes version information. [Desktop updates](Host-Installer-Downloads#updates) and [Pi updates](Updating-the-Pi) use different paths.

## Implementation

`src/components/settings/SettingsPanel.jsx` controls the desktop sections. `MobileSettingsPanel.jsx` has a shorter list. The underlying services are described in [Configuration](Subsystem-Config), [REST API](API-Reference) and [Daemon commands](Daemon-Command-Reference).
