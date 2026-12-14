# Updating the Pi

Use this guide for an installed Raspberry Pi host. An update can restart the whole host and interrupt every browser connected to it. Set aside downtime and save work first. For the Mac or Windows app see [Desktop updates](Host-Installer-Downloads#updates).

## Before updating

1. Verify you are on the intended Pi. Record the host version at the bottom of Settings. Check that nobody else is using the system.
2. [Back up the library and media](Library-and-Cloud). Keep a separate copy of `host/config/systemcfg.user.json`. Older containers can hold the only copy of uploaded media. See [storage by mode](Production-vs-Development-Mode#switching-modes) before stopping an older container.
3. Check the Pi's internet connection. A phone connected to the Pi hotspot can reach the app even if the Pi cannot reach the update servers.

## Updating from the UI

1. Go to **Settings → Network → System update → Open updater**. Network is Pi-specific. The update is blocked with a loaded show or an armed system.
2. Check connectivity and review **Update steps**. The standard selection updates host source, the Docker image and system configuration. An administrator can skip individual steps. An image update can still fail even if GitHub and Docker Hub both respond.
3. Choose **Restart host service** for a normal restart, **Reboot the Pi** for a full reboot or **Don't restart** to defer activation. With deferred activation the running version stays unchanged for now.
4. Select **Start update** only when ready. Watch for the status and log. Brief disconnection during restart is expected. After a reboot rejoin the WiFi network and reopen the app.
5. [Verify the running host](#verifying-the-update-worked). Capture the last step, error and request ID before retrying a failed job.

## Command line

For a standard installation, the interactive command is

```bash
sudo /opt/backyardhero/host/run/pi/update.sh
```

Review the proposed changes before confirming. The UI calls the same script through the host's update service. Use `--help` on the installed version to check its flags.

## Selective flags

| Option | Effect |
| --- | --- |
| `--no-source` | Keep the checkout. Image selection and validation can still run. |
| `--no-image` | Skip the release image download. A source update follows the Git branch. |
| `--no-install` | Skip reapplying system configuration. New system units or rules may then be missing. |
| `--no-restart` | Defer the restart. |
| `--reboot` | Reboot the Pi. Mutually exclusive with `--no-restart`. |
| `--branch NAME` | Follow a selected branch. If updating the image too, the resulting commit must match the release. |
| `-y`, `--yes` | Skip the interactive prompt. |

## What each step actually does

**Source preview** — check the installed scripts. Older versions follow the Git branch and pull a tagged image. The reviewed `host/run/pi/update.sh` uses a signed release for image updates.

1. **Select a release.** `devices/utils/release.py host` checks the signed [desktop manifest](https://backyard-hero.com/download/desktop/manifest.json) and returns the version, Git commit and immutable Docker image digest. A trusted release key and signed record are required. A tag name alone cannot authorize this update.
2. **Match the source.** With default options the updater fetches `host-<version>`, checks its commit and fast-forwards the checkout. It temporarily preserves local system configuration. Local modifications or diverged history can prevent that fast-forward.
3. **Preserve data.** `host/run/preserve_data.py --backup` copies legacy uploads and retains three checked SQLite backups under `host/data/update-backups`. These database snapshots exclude media. A preservation failure stops the update before the pull.
4. **Pull and install.** The script pulls the selected digest and checks the image's `BYH_HOST_VERSION`. It reapplies `install.sh -y --no-docker-pull` and records the selected digest in `host/run/pi/.release-image`. The launcher reads this pin before falling back to `BYH_IMAGE` or `:latest`. It can start a cached selected image offline.
5. **Restart and check health.** On a service restart the script checks the actual container image ID and health up to 90 times, two seconds apart. A deferred restart or full reboot needs a separate check after startup.

### How UI requests reach the Pi

`POST /api/system/update` writes `/data/byh_update_request.json` and returns 202 with a request ID. The host's `byh-update.path` activates `byh-update.service`. The helper records steps and recent output in `/data/byh_update_status.json`. The browser polls the GET route and reconnects after the service restarts. Both files survive container replacement.

## Verifying the update worked

Check the host version in Settings, open an existing show and confirm its media and inventory. Compare the status bar with the state before the update. An administrator can use the following read-only checks on the Pi.

```bash
sudo systemctl status byh-host
sudo journalctl -u byh-host -n 60 --no-pager
sudo docker inspect --format '{{.Config.Image}} {{.State.Health.Status}}' firework-system
```

## Rolling back

If the service restart or health check fails after an image change, the source preview attempts to restore the previous image selection and restart the service. The command still reports failure. Check the actual running image and logs. This recovery does not revert Git changes, system configuration or library data.

Keep the backup, the previous pin if present (`.release-image.previous`) and the failed job log. A shell variable passed to `systemctl restart` does not override a service's saved image pin. Have the host administrator match the source revision, image and database format before reverting versions.

## Common problems

| What happened | What to check |
| --- | --- |
| Release verification failed | Check the installed release key, signed manifest and connectivity. A development checkout can lack a configured key. |
| Checkout differs from the release | Check the selected branch, local edits and the release tag's commit. Preserve edits before reconciling the checkout. |
| Preservation failed | Check disk space and conflicting uploaded files. Keep both versions until you have compared them. |
| Image pull failed | Check the network and registry. Starting a cached image and completing an update are different operations. |
| UI still looks the same | Check for deferred activation or automatic recovery. Verify the running version before refreshing the browser. |

## Updating dongle firmware on the Pi

Host updates and base firmware updates are separate jobs. The source preview of `update_dongle.sh` uses the signed dedicated-base release by default. Its development path uses a local toolchain. See [Flashing a dongle](Flashing-a-Dongle) and [Firmware downloads](Firmware-Downloads) for scope and compatibility.

[Pi installation](Pi-Install-Script) · [WiFi access point](WiFi-Access-Point) · [Deployment modes](Production-vs-Development-Mode)
