# Raspberry Pi image releases

All historical Raspberry Pi SD-card image releases. The latest is at the top.

| Version | Date | Highlights | Bundled host stack |
|---------|------|------------|--------------------|
| **[v0.08](Pi-Image-v0.08)** *(current)* | 2026-05 | First plug-and-play image release — `os4ivmb/backyardhero:latest` baked in, autostart via `systemd`, Avahi mDNS at `backyardhero.local`. | host v0.08, receiver FW v23, dongle FW v16 |

Future releases will be added here as they're cut.

## What's in each download

Each Pi image release ships:

```
backyardhero-pi-v<host_version>-arm64.img.xz       compressed SD card image
backyardhero-pi-v<host_version>-arm64.img.xz.sha256  SHA-256 checksum
```

Decompressed, the image is ~6 GB. Compressed (`xz -9`) it's ~1.2 GB. Flash it directly with Raspberry Pi Imager — no need to decompress first.

## Versioning

Pi image versions track the **host_version** in `host/config/systemcfg.json`. A `v0.08` image bakes in the host stack at host_version 0.08, plus the matching receiver / dongle firmware artifacts in `/opt/backyardhero/devices/.../bin/` so you can wire-flash hardware directly off the Pi.

## How to flash + boot

See [Pi image downloads → Quickstart](Pi-Image-Downloads#quickstart).

## How to add a new release page

1. Build the image. (A `tools/build_pi_image.sh` is planned. For now, the manual flow is: take the latest Raspberry Pi OS Lite arm64 image, run the host's `start_prod.sh` once to pre-pull the Docker image, install the systemd unit, customize `/etc/hostname` and `/etc/avahi/`, then `dd` the SD card off and `xz -9 -T0` it.)
2. Generate a sha256 of the `.img.xz`: `sha256sum backyardhero-pi-v<N>-arm64.img.xz > backyardhero-pi-v<N>-arm64.img.xz.sha256`.
3. Upload both files to `https://backyard-hero.com/pi_images/`.
4. Add a row at the top of the table above and create a `Pi-Image-v<N>.md` page modeled after [v0.08](Pi-Image-v0.08) with the new release notes.
5. Update the **Latest release** section of [Pi image downloads](Pi-Image-Downloads).

## See also

* [Pi image downloads](Pi-Image-Downloads) — top-level page with the current release and quickstart.
* [Getting Started — Linux](Getting-Started-Linux) — alternative manual-setup path for users with their own Pi OS install.
