# Production vs Development mode

Backyard Hero's Docker setup runs the host stack two ways: production and development. Both serve the same web UI on `http://localhost:1776` (or `http://backyardhero/` on a Pi). The difference is where the container's contents come from.

Two other ways to run it are covered at the end:

- The **desktop app** (macOS / Windows installer, no Docker). This is the easiest production setup on a laptop. See [Host installer downloads](Host-Installer-Downloads).
- The **dev container** (`.devcontainer/`), which runs the dev stack with a mock dongle and needs no hardware.

## TL;DR

| Property | **Production** (`start.sh` / `start.bat`) | **Development** (`start-dev.sh`) |
|----------|--------------------------------------------|-----------------------------------|
| Image | Pulls `os4ivmb/backyardhero:latest` from Docker Hub | Builds from `host/Dockerfile` against the local source tree |
| First-run time | ~2 minutes (pull) | ~10–15 minutes (npm ci + `next build` + python deps) |
| Disk footprint | ~600 MB image, no source needed | Source tree + image + `node_modules` (~3 GB) |
| Hot reload | No — code lives inside the image | Yes — `byh_app/`, `pythings/` mounted as volumes |
| Recommended for | Operators, field deployments, Pi installs | Active development, contributors, anyone tweaking firmware integration |
| Compose file | `host/run/<platform>/docker-compose.yml` | `host/run/<platform>/docker-compose-dev.yml` |

## File layout

Both modes' launchers and compose files live under `host/run/<platform>/`:

```text
host/run/
├── pi/         # Raspberry Pi (controller; AP, NAT, systemd, install.sh)
├── osx/        # macOS development (Docker Desktop)
├── windows/    # Windows development (Docker Desktop)
└── README.md   # platform-picker
```

Each folder is self-contained: its compose files reference `Dockerfile` from the repo root (`build.context: ../..`), but the launcher scripts, compose files, and any platform-specific extras don't share branches with the others. No platform conditionals anywhere — if you can read `pi/start.sh` you understand exactly what happens on a Pi, without grep-ping across switches.

See [`host/run/README.md`](https://github.com/os4-ivmb/backyardhero_pyro/blob/main/host/run/README.md) in the repo for the rationale.

## Production mode

This is what you want unless you're modifying the codebase.

### What it actually does

1. Starts the **TCP-to-serial bridge** as a host-native Python process (talks to `/dev/byh_dongle`, `/dev/tty.usbmodem*`, or `COMn`).
2. `docker compose -f host/run/<platform>/docker-compose.yml pull` — fetches the prebuilt image from Docker Hub. Tolerant of pull failure when offline (Pi installs that run AP-only can boot without internet using the cached image).
3. `docker compose ... up` — starts the container.

The image embeds:
- The pre-built Next.js app (`next build` already done at image build time).
- The Python daemon, websocket server, and dependencies.
- supervisord wiring everything together.

### Pinning a specific version

The default tag is `:latest`. To pin a specific release (tags are `v<host_version>`):

```bash
BYH_IMAGE=os4ivmb/backyardhero:v0.30.27 ./host/run/<platform>/start.sh
```

Available tags are listed at <https://hub.docker.com/repository/docker/os4ivmb/backyardhero/general>.

### Updating

On a Pi, the right command is [`sudo host/run/pi/update.sh`](Updating-the-Pi). It does `git pull` + `docker compose pull` + idempotent `install.sh` + `systemctl restart byh-host`, in one go.

On macOS / Windows, just stop the running launcher and re-run it. The script always does a `docker compose pull` before bringing the stack up, so you'll automatically get the newest `:latest` (or your pinned tag).

To roll back: pin a previous version with `BYH_IMAGE=...`.

## Development mode

For when you're editing the UI, the daemon, or hooking in changed firmware behavior.

### What it actually does

The dev compose file (`host/run/<platform>/docker-compose-dev.yml`) is identical to production except:

- `build: .` instead of `image: ...` — the image is built locally from `host/Dockerfile`.
- `../../pythings:/app/pythings` and `../../byh_app/backyardhero:/app/byh_app/` are bind-mounted into the container, so your local changes are visible immediately.
- `supervisord.dev.conf` is used instead of `supervisord.conf`. The dev variant runs `npm run dev` (Next.js dev server with HMR) instead of `npm run start` (production build).
- `NODE_ENV=development`.

On Pi specifically, the dev compose still binds port 80 (for the friendly URL) and still wires `host.docker.internal:host-gateway` so the in-container daemon can reach the host-side bridge. On macOS / Windows, dev compose binds only `1776` (no port 80) to avoid colliding with whatever else the dev has running.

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

devices/utils/build_dongle.sh             # dongle (auto-installs arduino-cli + core)
devices/utils/flash_dongle.py             # routine app-only update
```

For the dongle UI flash flow, see [Flashing a Dongle](Flashing-a-Dongle).

### Publishing a release (maintainers)

Releases are built by CI. Pushing a `host-<version>` tag runs `.github/workflows/build-host-image.yml`, which builds the multi-arch image and pushes `os4ivmb/backyardhero:latest` and `:v<version>`. The matching `desktop-v<version>` tag runs `build-desktop.yml` for the installers. The maintainer release script sets `host_version`, commits, and pushes both tags.

To build and push from your own machine instead, use the platform script:

```bash
host/run/osx/build_and_push_docker.sh                 # multi-arch build + push :latest and :v<host_version>
host/run/osx/build_and_push_docker.sh --tag rc1       # add an extra :rc1 tag
host/run/osx/build_and_push_docker.sh --no-push       # build locally only (single arch)

host/run/windows/build_and_push_docker.bat            # equivalent on Windows
```

The script reads `host_version` from `host/config/systemcfg.json` and auto-tags `:v<version>`. You must `docker login` to the Docker Hub account that owns `os4ivmb/backyardhero` first.

## Iterating from a dev box onto a Pi

If you're SSH'd into a Pi and want to push local edits from your laptop instead of editing on the Pi directly, the recommended flow is:

```bash
# On your laptop, rsync your git-tracked-and-modified files:
cd /path/to/backyardhero_pyro
git ls-files -mo --exclude-standard \
  | rsync -avz --files-from=- ./ pi-host:/opt/backyardhero/

# On the Pi (one-time after install): make sure /opt/backyardhero is owned
# by your SSH user, otherwise rsync hits permission errors.
sudo chown -R "$USER:$USER" /opt/backyardhero
```

Then on the Pi, restart whatever you changed:

```bash
# Frontend (HMR picks JSX up automatically; restart just for safety):
sudo systemctl restart byh-host                     # prod
# OR (dev mode, foreground; Ctrl-C and rerun):
cd /opt/backyardhero/host/run/pi && ./start-dev.sh

# Python daemon:
docker exec firework-system supervisorctl restart firework-daemon

# Bridge (if you changed tcp_serial_bridge or flash_server):
sudo systemctl restart byh-host
```

See [Updating the Pi](Updating-the-Pi) for the upstream-pull equivalent.

## Switching modes

Just stop the running launcher and start the other one. The two compose files use the same container name (`firework-system`), so docker will refuse to bring up one stack while the other is running. `docker compose down` (or `Ctrl-C` the running launcher) first.

The on-disk state (`host/data/backyardhero.db`, `host/config/systemcfg*.json`, `host/data/state`) is shared between modes, so receivers, shows and inventory carry over.

Uploaded audio and images are **not** in `host/data`. In production they live inside the container (`/app/byh_app/public/uploads`) and are lost when the container is recreated, for example after pulling a new image. In development the source tree is bind-mounted, so they land in `host/byh_app/backyardhero/public/uploads/` on the host.

## Desktop app

The desktop installer runs the same four services (Next.js, WS server, daemon, bridge) natively under Electron, with an embedded Python. There's no Docker and no host audio player. Data and config live in the per-user app-data dir, and updates install themselves in the background. See [Host installer downloads](Host-Installer-Downloads) and [System architecture → Ways to run the host](System-Architecture#ways-to-run-the-host).

## Dev container

`.devcontainer/` opens the repo in VS Code (or `devcontainer up`) on the same image and dev setup as `host/run/osx/docker-compose-dev.yml`, using `supervisord.devcontainer.conf`:

- No real bridge runs. `pythings/mock_bridge/mock_bridge.py` fakes a healthy dongle on `127.0.0.1:9000`. It acks `config_serial`, sends a 1 Hz status, and drops every command, so nothing fires. Preset switch states with `MOCK_ARMED` / `MOCK_START` / `MOCK_MANFIRE`, or use Settings → Base → Switch input overrides.
- Next.js hot-reloads. Restart Python services with `supervisorctl restart firework-daemon` (or `websock`) from the container terminal.
- To use real hardware, stop `mock-bridge`, set `BYH_BRIDGE_HOST` back to `host.docker.internal`, and run the real bridge on the host.

Ports 1776 and 8090 are forwarded automatically. See `.devcontainer/README.md`.
