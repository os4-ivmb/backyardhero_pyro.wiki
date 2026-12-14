# Getting Started — Linux

> **Testing the app only?** Start with [the practice show](Getting-Started). The source and hardware instructions below are for a full host setup. For a simulated base, see the [dev container](Production-vs-Development-Mode#dev-container).

Tested on Ubuntu 22.04 / 24.04, Debian 12, and Raspberry Pi OS Bookworm. Other distros work but you'll need to translate the package names.

> **Running on a Raspberry Pi?** Use **[`host/run/pi/install.sh`](Pi-Install-Script)** instead of this manual guide. The script installs Docker, the Backyard Hero stack, the WiFi AP, NAT, mDNS, the dongle udev rule, and the systemd auto-start unit — all in one command.
>
> Use this page when you want a manual install on a generic Linux box (x86_64 server, NAS, dev laptop, etc.) where the install script isn't the right shape — e.g. you don't want it touching your network config.

If you already have Docker + Python 3 installed, jump to [Step 3](#step-3--get-the-source-or-the-launcher).

---

## Step 1 — Install prerequisites

### Docker Engine + Compose plugin

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/$(. /etc/os-release; echo $ID)/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# (For Ubuntu/Debian. For Raspberry Pi OS, use https://docs.docker.com/engine/install/debian/.)
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/$(. /etc/os-release; echo $ID) \
$(. /etc/os-release; echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add yourself to the docker group so you don't need sudo every time:
sudo usermod -aG docker $USER
newgrp docker

docker run --rm hello-world
```

### Python 3, git, and serial group access

```bash
sudo apt install -y python3 python3-venv python3-pip git
sudo usermod -aG dialout $USER     # required to talk to /dev/ttyACM* without sudo
newgrp dialout
```

Log out and back in once if `groups` doesn't show `dialout` and `docker`.

### Optional firmware toolchain

The web host and desktop tests need no Arduino installation. For a firmware development build, see [source build requirements](Firmware-Downloads#source-build-requirements) before installing a CLI or board libraries.

## Step 2 — Decide between production and development

See [Production vs Development mode](Production-vs-Development-Mode). Production = pull the prebuilt image. Development = build from source.

---

## Step 3 — Get the source (or the launcher)

```bash
git clone https://github.com/os4-ivmb/backyardhero_pyro.git ~/byh
cd ~/byh/host
```

Keep the checkout intact. Production launchers also need the host-side bridge and shared setup scripts.

---

## Step 4 — Plug in the dongle and find its serial port

```bash
ls /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
# Typical output: /dev/ttyACM0
dmesg | tail -20    # confirms the USB enumeration line
```

On Raspberry Pi 4/5 the dongle usually shows up as `/dev/ttyACM0`. On x86 Linux, same.

Set the port **after** the stack is up (Step 6), in **Settings → Base → Connection**: link **USB**, serial port `/dev/ttyACM0`. **Apply** writes it to `host/config/systemcfg.user.json` and switches the bridge immediately. You don't need to edit the git-tracked `systemcfg.json`. To set it before first start, create `host/config/systemcfg.user.json`:

```json
{
  "system": {
    "dongle_port": "/dev/ttyACM0"
  }
}
```

The bridge reads this file at startup. If the port is wrong or changes, it also looks for the dongle by USB vendor ID.

**Tip:** if you have multiple USB-CDC devices and the order shifts on reboot, give the dongle a stable name with a udev rule. Example `/etc/udev/rules.d/99-byh-dongle.rules`:

```
SUBSYSTEM=="tty", ATTRS{idVendor}=="303a", ATTRS{idProduct}=="80??", \
  SYMLINK+="ttyBYHDongle"
```

(Replace the IDs with what `lsusb` shows for your dongle.) Then reload with `sudo udevadm control --reload && sudo udevadm trigger`, and set `dongle_port` to `/dev/ttyBYHDongle`.

---

## Step 5 — Flash and provision your receivers

```bash
devices/utils/build_receiver.sh                       # one-time
devices/utils/flash_receiver.py --full --node 146     # provision RX146
```

See [Flashing a Receiver](Flashing-a-Receiver) for details on `--full`, `--set-id`, OTA, etc.

---

## Step 6 — Start everything

Pick the launcher for your install path. On a Pi using the [install script](Pi-Install-Script), this is automatic via the `byh-host` systemd unit and you can skip this step entirely. On a generic Linux box:

### Production

```bash
cd ~/byh
# Pi:     host/run/pi/start.sh
# Other:  the launchers live under host/run/<platform>/. Linux servers
#         that aren't a Pi can use the pi/ folder's start.sh (it doesn't
#         touch wlan0 if hostapd isn't installed) or build their own:
./host/run/pi/start.sh
```

### Development

```bash
cd ~/byh
./host/run/pi/start-dev.sh
```

Both scripts:
1. Start the host-native TCP-to-serial bridge (Python venv at `host/tcp_serial_bridge/.venv`).
2. Pull (prod) or build (dev) the docker image.
3. `docker compose up` the stack.

To stop cleanly: `Ctrl-C`.

### Linux host connection

The Compose stack expects a separate native [bridge](Subsystem-TCP-Serial-Bridge). A serial device mount alone does not replace the daemon's TCP endpoint.

## Step 7 — Open the UI and add your receivers

Open `http://localhost:1776` on the host. Confirm that **Console** opens. For the app test, go straight to Step 8. For registry setup use [Receivers → Edit → Add Receiver](UI-Receivers-Page#edit-mode). **Fetch cfg** requires a connected device. Check the saved label and reported count.

## Step 8 — Verify the host

Use a test library and [save and reopen a practice show](Getting-Started#2-make-a-practice-show). Verify [status](UI-Status-Bar-and-Modes) separately from saved data. Record any unexpected message in the [tester checklist](Testing-and-Reporting).

---

## Headless / Raspberry Pi notes

- **Use the install script.** On a Pi, [`host/run/pi/install.sh`](Pi-Install-Script) handles auto-start (`byh-host.service`), the WiFi AP, NAT, mDNS, and the dongle udev rule. It's the right answer to almost every headless-Pi question.
- **Pi 4 / 5** are both fast enough. A Pi 3B+ will technically run it but feels sluggish in the UI; not recommended.
- **Browser on a different machine:** Pi at `192.168.1.50`? Open `http://192.168.1.50:1776` from your laptop or tablet (or `http://backyardhero/` if you're on the Pi's AP). The UI is responsive enough for phone use.

---

## Common problems on Linux

- **`/dev/ttyACM0: Permission denied`** — you're not in the `dialout` group. Re-check `groups` after logging out/in.
- **Container cannot reach the bridge** — the Pi Compose file already maps `host.docker.internal` to the Docker host gateway. Verify that the launcher started the native bridge and selected the matching gateway.
- **Bridge says "auto-reconnect attempt N failed"** — try `sudo dmesg | tail` to see if the dongle keeps re-enumerating (bad cable / power issue), or whether it's just not appearing at all (try a different USB port).
- **OTA flashes hang on Pi** — the SD card is too slow. Either upgrade to a USB-attached SSD or run OTA at the lower `--rate 1` (1 Mbps) instead of 2 Mbps; see [OTA flashing](OTA-Flashing).
