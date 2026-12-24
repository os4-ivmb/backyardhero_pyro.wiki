# Install Backyard Hero

The desktop installer includes the web app, Python services and runtime. No Docker, terminal, Python installation or cloud account is required. Use the computer where you want to keep your library.

## Which build do I need?

These links follow the [current desktop release](https://backyard-hero.com/firmware.html#desktop). If you are testing a particular build, use the version your coordinator assigned.

<!-- desktop-installers:start -->

| Computer | Download | Released (UTC) |
| --- | --- | --- |
| Mac with Apple silicon (M-series) | [Backyard Hero 0.43.6 for Mac (.dmg)](https://backyard-hero.com/download/desktop/Backyard%20Hero-0.43.6-arm64.dmg) | 2026-12-24 02:06 |
| Windows 10 or 11, x64 | [Backyard Hero Setup 0.44.0 (.exe)](https://backyard-hero.com/download/desktop/Backyard%20Hero%20Setup%200.44.0.exe) | 2026-12-24 03:59 |

<details>
<summary>Verify your download (SHA-512)</summary>

Run the command for your computer, followed by a space and the file path in quotes. Compare the result with the checksum from the [signed release manifest](https://backyard-hero.com/download/desktop/manifest.json). Uppercase and lowercase letters are equivalent.

**Mac (.dmg)** — Run `shasum -a 512` in Terminal.

```
bbc8c98d85a751d8b1875fae9b75bff71891d6fcbedfe3f163dc57b32da5064795b0322c2f466d56199c6d990f529f9d8559a1616a4891b95f12f9a8f3117337
```

**Windows (.exe)** — Run `Get-FileHash -Algorithm SHA512` in PowerShell.

```
aaa6132faf12475431ba7e090c9a6eecd8675719a624850f3afd1b48fcc5e4d36bf2f0c2fd321d56f4b16bd1cdd00d9174c8f66edf640743db8159980f3530a9
```

</details>

<!-- desktop-installers:end -->

For other platforms, see the [Intel Mac guide](Getting-Started-macOS), [Linux guide](Getting-Started-Linux) or [Raspberry Pi installer](Pi-Install-Script).

On a Mac, **Apple menu → About This Mac** shows the chip or processor. In Windows, **Settings → System → About** shows the system type.

## Installing

### macOS

1. Open the downloaded **.dmg** file in Downloads.
2. Drag **Backyard Hero** into **Applications**.
3. Open **Applications → Backyard Hero**. Wait for the Console window.

#### Unidentified developer warning

If macOS can’t verify the developer, first confirm you have an unmodified copy from the project link above. If macOS reports damage or malware, stop and contact the project team.

After the first launch attempt, go to [**System Settings → Privacy & Security → Open Anyway**](https://support.apple.com/en-us/102445) and click **Open**. Alternatively, run this command once in **Terminal** to clear the quarantine flag for Backyard Hero only, then reopen it from **Applications**.

```bash
xattr -dr com.apple.quarantine "/Applications/Backyard Hero.app"
```

### Windows

1. Open the **Backyard Hero Setup** executable in Downloads.
2. Follow the installer prompts for your Windows account.
3. Open **Backyard Hero** from Start if it did not open automatically.

If your computer blocks the file, reports damage or shows an unfamiliar publisher, record the message and confirm the file and source with the project team before continuing. See [Windows installer codes](Windows-Installer-Exit-Codes) if an installer exits with a number.

**Next** — [save a practice show](Getting-Started#2-make-a-practice-show). You can leave equipment disconnected. The installed app opens its own local page at `http://127.0.0.1:1776/`. Close any competing Docker host before launching it.

## Updates

Look at the bottom of **Settings** for the host version. Use **Check for updates**. The desktop updater also checks about 15 seconds after launch and every six hours. A self-updating build downloads in the background and offers **Restart & install** or installation at quit. A Mac build without self-update offers **Download** instead. Save work and [back up your library](Library-and-Cloud) before changing versions.

**Source preview** — the desktop app tries to back up an existing library before starting a different, newer version. If you see **Database backup failed**, startup has stopped. Check free space and record the full message. A downgrade warning means a newer app has already used this library. Keep a copy before changing versions.

## Where your data lives

| Platform | Per-user folder |
| --- | --- |
| macOS | `~/Library/Application Support/Backyard Hero/` |
| Windows | `%APPDATA%\Backyard Hero\` |

Open the folder with Finder's **Go → Go to Folder** or paste the Windows path into File Explorer. Inside it you will find the following.

| Path | Contents |
| --- | --- |
| `data/backyardhero.db` | Library and receiver records |
| `data/uploads/audio`, `data/uploads/images` | Local media |
| `data/log` | Service logs for troubleshooting |
| `config/systemcfg.json`, `config/systemcfg.user.json` | Installed defaults and local overrides |
| `run` | Temporary service files |

Use **Settings → Data** to take a snapshot. Copying only a running database file can miss recent writes. See [Backup and transfer](Library-and-Cloud) for media and restore instructions.

## What starts with the app

The Electron supervisor runs the Next.js app (1776), live status server (8090), daemon, host audio player and serial bridge (9000 and 9001). Desktop web and status listeners use loopback. For a shared phone browser use a network-accessible host such as the Pi. See [System architecture](System-Architecture#ways-to-run-the-host) and [startup troubleshooting](Testing-and-Reporting).
