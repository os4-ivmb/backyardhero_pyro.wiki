# Production vs Development mode

Backyard Hero's Docker setup runs the host stack two ways: production and development. Both serve the same web UI on `http://localhost:1776` (or `http://backyardhero/` on a Pi). The difference is where the container's contents come from.

Two other ways to run it are covered at the end:

- The **desktop app** (macOS / Windows installer, no Docker). This is the easiest production setup on a laptop. See [Host installer downloads](Host-Installer-Downloads).
- The **dev container** (`.devcontainer/`), which runs the dev stack with a mock dongle and needs no hardware.

## TL;DR

| Property | **Production** (`start.sh` / `start.bat`) | **Development** (`start-dev.sh`) |
|----------|--------------------------------------------|-----------------------------------|
| Image | Uses a published image. Pi updates can pin a release digest. | Builds from `host/Dockerfile` against the local source tree |
| First-run time | ~2 minutes (pull) | ~10–15 minutes (npm ci + `next build` + python deps) |
| Disk footprint | ~600 MB image, no source needed | Source tree + image + `node_modules` (~3 GB) |
| Hot reload | No — code lives inside the image | Yes — `byh_app/`, `pythings/` mounted as volumes |
| Recommended for | Operators, field deployments, Pi installs | Active development, contributors, anyone tweaking firmware integration |
| Compose file | `host/run/<platform>/docker-compose.yml` | `host/run/<platform>/docker-compose-dev.yml` |

## File layout

Production launchers live under `host/run/<platform>/`. Only `osx` and `pi` ship `start-dev.sh` and a development Compose file. Windows users can use the repository dev container for source changes.

```text
host/run/
├── pi/         # Raspberry Pi (controller; AP, NAT, systemd, install.sh)
├── osx/        # macOS development (Docker Desktop)
├── windows/    # Windows production launcher (Docker Desktop)
└── README.md   # platform-picker
```

Development builds use `host/` as the build context. In the source preview, production launchers also call the shared `host/run/preserve_data.py`. Keep the launcher, helper and config from the same checkout.

See [`host/run/README.md`](https://github.com/os4-ivmb/backyardhero_pyro/blob/main/host/run/README.md) in the repo for the rationale.

## Production mode

This is what you want unless you're modifying the codebase.

### What it actually does

1. Starts the **TCP-to-serial bridge** as a host-native Python process (talks to `/dev/byh_dongle`, `/dev/tty.usbmodem*`, or `COMn`).
2. Pulls the published image on macOS and Windows. In the source preview, Pi startup reads the pinned digest first and pulls the selected image only if it is absent locally.
3. `docker compose ... up` — starts the container.

The image embeds:
- The pre-built Next.js app (`next build` already done at image build time).
- The Python daemon, websocket server, and dependencies.
- supervisord wiring everything together.

### Pinning a specific version

The unpinned default is `:latest`. On macOS, an example selection for a single launch is

```bash
BYH_IMAGE=os4ivmb/backyardhero:v0.40.8 ./host/run/osx/start.sh
```

Available tags are listed at <https://hub.docker.com/repository/docker/os4ivmb/backyardhero/general>.

### Updating

On an installed Pi use the [Pi updater](Updating-the-Pi) for a coordinated release. In the source preview, `host/run/pi/.release-image` overrides `BYH_IMAGE` at startup.

On macOS / Windows, just stop the running launcher and re-run it. The script always does a `docker compose pull` before bringing the stack up, so you'll automatically get the newest `:latest` (or your pinned tag).

Back up before changing versions. Check [Pi recovery](Updating-the-Pi#rolling-back) if a restart failed.

## Development mode

For when you're editing the UI, the daemon, or hooking in changed firmware behavior.

### What it actually does

The dev compose file (`host/run/<platform>/docker-compose-dev.yml`) is identical to production except:

- `build.context: ../..` instead of `image: ...` — the image is built locally from `host/Dockerfile`.
- `../../pythings:/app/pythings` and `../../byh_app/backyardhero:/app/byh_app/` are bind-mounted into the container, so your local changes are visible immediately.
- `supervisord.dev.conf` is used instead of `supervisord.conf`. The dev variant runs `npm run dev` (Next.js dev server with HMR) instead of `npm run start` (production build).
- `NODE_ENV=development`.

The Pi development Compose file publishes ports 80, 1776 and 8090 and sets the Docker host gateway. macOS development publishes 1776 and 8090.

### When you change Python daemon code

The daemon (`pythings/pc_daemon/pc_daemon.py`) does **not** auto-reload. Restart the daemon process inside the container:

```bash
docker exec firework-system supervisorctl restart firework-daemon
```

(The Next.js app under `npm run dev` does auto-reload — saved JSX changes show up in the browser within a second.)

### When you change firmware

Firmware (`devices/os4_*/...`) does not affect the Docker image at all. Build & flash separately:

```bash
devices/utils/build_receiver.sh           # receivers
devices/utils/flash_receiver.py           # routine app-only update

devices/utils/build_dongle.sh             # dongle (requires the pinned toolchain)
devices/utils/flash_dongle.py             # routine app-only update
```

For the dongle UI flash flow, see [Flashing a Dongle](Flashing-a-Dongle).

### Publishing a release (maintainers)

In the source preview the `host-<version>` workflow in `.github/workflows/build-host-image.yml` calls `build-desktop.yml` for installers and builds a multi-architecture Docker candidate. The publish job depends on both. It passes the image digest to the desktop release publisher. Check the release manifest and installers together.

The platform scripts build Docker images independently. Running one alone does not publish a coordinated host release.

```bash
host/run/osx/build_and_push_docker.sh                 # multi-arch build + push :latest and :v<host_version>
host/run/osx/build_and_push_docker.sh --tag rc1       # add an extra :rc1 tag
host/run/osx/build_and_push_docker.sh --no-push       # build locally only (single arch)

host/run/windows/build_and_push_docker.bat            # equivalent on Windows
```

The script reads `host_version` from `host/config/systemcfg.json` and auto-tags `:v<version>`. You must `docker login` to the Docker Hub account that owns `os4ivmb/backyardhero` first.

## Iterating from a dev box onto a Pi

Use a separate development checkout on the Pi. Preserve local config and media. Check the branch and working tree before syncing changes. A production container runs the code inside the selected image. Restarting it will not pick up edits to the checkout’s web app or Python daemon.

For a development stack use `host/run/pi/start-dev.sh` with the production service stopped. The web app reloads source changes. Restart the development daemon after Python edits. Host-side launcher and bridge changes need a fresh launch. See [Updating the Pi](Updating-the-Pi) for published releases.

## Switching modes

Both modes share the container name `firework-system` and mount `host/data` and `host/config`. [Back up the library](Library-and-Cloud) and preserve any legacy uploads **before** stopping or removing the old container. Switch launchers only after the previous stack has stopped.

| Environment | Uploaded audio and images |
| --- | --- |
| Source preview production Compose on macOS, Windows and Pi | `BYH_DATA_DIR=/data` places media under `host/data/uploads/{audio,images}` on the host. |
| Development Compose without that variable | The mounted app uses `host/byh_app/backyardhero/public/uploads/`. |
| Older production container without that variable | `/app/byh_app/public/uploads/` is inside the container. Copy it out before removal. |

The new production launchers call `host/run/preserve_data.py`. It looks for an existing `firework-system` container without the new data setting, copies legacy audio and images and compares existing files. A filename conflict with different content stops preservation. Keep both copies and resolve the difference before retrying. It cannot recover files from a removed container.

## Desktop app

The [desktop installer](Host-Installer-Downloads) runs Next.js, the WebSocket server, daemon, host audio player and bridge under Electron with embedded Python. It uses per-user data, config and runtime folders. See [deployment architecture](System-Architecture#ways-to-run-the-host).

## Dev container

`.devcontainer/` opens the repo in VS Code (or `devcontainer up`) on the same image and dev setup as `host/run/osx/docker-compose-dev.yml`, using `supervisord.devcontainer.conf`:

- No real bridge runs. `pythings/mock_bridge/mock_bridge.py` fakes a healthy dongle on `127.0.0.1:9000`. It acks `config_serial`, sends a 1 Hz status, and drops every command, so nothing fires. Preset switch states with `MOCK_ARMED` / `MOCK_START` / `MOCK_MANFIRE`, or use Settings → Base → Switch input overrides.
- Next.js hot-reloads. Restart Python services with `supervisorctl restart firework-daemon` (or `websock`) from the container terminal.
- To use real hardware, stop `mock-bridge`, set `BYH_BRIDGE_HOST` back to `host.docker.internal`, and run the real bridge on the host.

Ports 1776 and 8090 are forwarded automatically. See `.devcontainer/README.md`.
