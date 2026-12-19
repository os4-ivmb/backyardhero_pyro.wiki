# Omni host dongle

This page describes the v10 nRF24 module. For the host’s radio-aware update checks, see [Firmware downloads](Firmware-Downloads). For a phone browser connected to a web host, see [Mobile web](UI-Mobile-Web).

The v10 receiver PCB — the [BYH Omni](BYH-Omni) — runs one firmware, `devices/byh_omni/byh_omni.ino`. What is plugged into the output header decides the role:

| Plugged into the output header | Role | Who drives it |
|--------------------------------|------|----------------|
| Cue modules (board-count ADC below 7000) | Receiver | A dongle, over 2.4 GHz. Same job as [`os4_receiver`](Receiver-Firmware). |
| Host module, hub switch **open** at power-up | USB dongle | The laptop host app, over USB serial. Same line protocol as [`os4_dongle`](Dongle-Firmware). |
| Host module, hub switch **closed** at power-up | Hub dongle | A phone or a laptop on the module's Wi-Fi. Same line protocol, carried on a WebSocket. |
| Nothing (empty header; the ADC sits high) | USB dongle | Same as the hub-switch-open case. There is no host module, so the switches are absent. |

The host module is the small board that turns an Omni into a dongle. It brings the operator switches, four momentary buttons, the 433 MHz keying output, and seven status pixels. One Omni plus that module replaces the clip-on USB dongle. Leave the module off and the same Omni is an ordinary receiver.

```
                         ┌─ USB serial ──────────────► laptop host app
  Omni  +  host module ──┤
                         └─ Wi-Fi AP + WebSocket ───► phone app
                                                   └─► laptop host app
                                                       (laptop joined to the AP)
```

The phone path is the [mobile hub app](Mobile-Hub-App). The laptop path is [Connecting the dongle](Connecting-the-Dongle), with the link set to Wireless.

## How the role is chosen

`setup()` averages eight samples of the board-count ADC (`BOARD_CT`, GPIO 2, 13-bit). The serial log prints `Board-count ADC:` and `Role:` on every boot so the threshold can be checked with a USB cable.

| ADC | Role |
|-----|------|
| ≥ 7000 (`DONGLE_SENSE_ADC_MIN`) | Dongle. The host module's 200 kΩ resistor to ground lands here. An empty header does too. Cue-board counts for 1–8 modules read below 5000, so they stay receivers. |
| below 7000 | Receiver. `setBoardCount()` turns the same reading into a cue-board count, the way a receiver does. |

When the reading says "dongle", the firmware clocks in the host module's input shift register and looks at **input 4** (shift-register index 3, `HOST_IN_HUB_INDEX`):

| Input 4 at power-up | Role printed in the log |
|---------------------|-------------------------|
| Closed (high on the module; the inputs have pulldowns) | `hub dongle` |
| Open | `dongle` |

That sample happens once, during `setup()`. Moving the hub switch after boot does nothing until the next power cycle. To change between USB dongle, hub dongle, and receiver: set the switch (or unplug the host module and plug in cue modules), then power-cycle.

The third beat of the status-LED startup is the quick check from across the yard. A receiver breathes its node id. A dongle, either kind, breathes **yellow** on all three on-board LEDs. The first two beats are the same in every role: firmware version as three colored digits, then a battery indication (red / yellow / green, one to three LEDs lit).

## The host module

The module sits on the Omni's output header and reuses the cue-module shift registers. Wiring constants are at the top of `byh_omni.ino`.

| Signal | Where | Index |
|--------|--------|-------|
| Arm, start, manual, hub, and the four buttons | 74HC165 on the continuity shift-in chain (`SHIFT_IN_*`) | Inputs are bit indexes. Index 0 is input A. Pulldowns, so a closed switch reads **high** on the module. |
| 433 MHz keying (`RFSIG`) | 74HC595 on the cue shift-out chain (`SHIFT_OUT_*`) | Output QA, index 0 (`HOST_OUT_RF433_INDEX`) |
| Seven status pixels | Cue LED data pin (`LED_PIN`, GPIO 11) | `HOST_STATUS_PIXEL_COUNT` is 7 |

The Omni's own three status LEDs (`STATUS_LED_PIN`, GPIO 17) are the link indicator in both dongle roles. They are not the show-state LEDs a receiver uses.

Identity (`SETID`, `GETID`, `SETBOARD`, `WIPEID`) is accepted on the **USB serial port**. Those lines are not offered to the WebSocket. A forgotten Wi-Fi password is recovered the same way: boot as a USB dongle (hub switch open), send `wifi_reset` at 115200, then power-cycle with the hub switch closed. See [Flashing an Omni](Flashing-an-Omni) for `SETID`.

## Switches and buttons

Eight inputs. The first four are the operator controls. The last four are momentary buttons the show software can bind.

The module reads closed as high. Before anything is sent to a host, the firmware inverts the levels so they match the clip-on dongle, whose switches are `INPUT_PULLUP` and active-low. Every consumer — the Python daemon, the laptop UI, and the phone — treats **0 as closed / engaged**.

| Input | Shift-register index | `gpio_status` field | Closed means |
|-------|----------------------|---------------------|--------------|
| 1 | 0 | `armed` = 0, and `inputs[0]` = 0 | **Armed.** Fire commands are allowed. Opening it during a live show stops the show. |
| 2 | 1 | `start_stop` = 0, and `inputs[1]` = 0 | **Start.** The show may run. Opening it while a show is running pauses; opening it during the pre-start window aborts. |
| 3 | 2 | `man_fire` = 0, and `inputs[2]` = 0 | **Manual fire.** With Arm and Start closed, the host allows individual cues during a timeline show. |
| 4 | 3 | `inputs[3]` = 0 | **Hub / Wi-Fi AP mode.** Sampled only at power-up. Closed → hub dongle. Open → USB dongle. |
| 5–8 | 4–7 | `inputs[4]`…`inputs[7]` = 0 | **Bindable buttons.** Momentary. A new level is accepted after it has held for 50 ms (`AUX_DEBOUNCE_MS`), so contact bounce is one edge. |

`gpio_status` is emitted when arm, start, or manual changes, when a debounced button edge is pending, and at least every 10 seconds as a heartbeat. Button edges flush immediately, so a short tap is not lost waiting for the 200 ms switch gate. The `inputs` array is eight active-low integers, input 1 in `inputs[0]`. Firmware that predates these buttons omits the array; the phone and the daemon treat a missing array as "no buttons".

A fresh read, for bring-up, is the text command `host_inputs`. The reply is one JSON line:

```json
{"type":"host_inputs","raw":7,"bits":"11100000","arm":1,"start":1,"manual":1}
```

`bits[i]` and `arm` / `start` / `manual` here are the **raw** module levels (1 = closed), which is the opposite of `gpio_status`.

### What the three switches gate

The dongle reports the switch levels. The host daemon applies the rules below, including when a phone displays the host web app. The standalone [Android Hub](Mobile-Hub-App) still requires Manual Fire off to start a timeline and stops a live timeline if you turn it on.

| Action | Arm | Start | Manual |
|--------|-----|-------|--------|
| Load a timeline show | either | **open** (the start switch has to be off) | either |
| Start a timeline show | closed | close to enable Launch or start directly if delegation is off | either |
| Pause a running timeline | stays closed | **open** | either |
| Abort the pre-start / countdown window | opening arm aborts | opening start aborts | either |
| Manual fire of one cue | closed | closed | closed |
| Fire the next sequence step | closed | closed | closed |
| Bind a button to step-fire | **open** | either | either |

A sequence is not loaded onto receivers. Each step is a burst of `fire` / `433fire` lines from the phone or the laptop, so it uses the manual-fire interlock. The start switch still has to be closed while the step is going out; opening any of the three switches mid-step cancels the cues that have not been sent yet.

### Binding inputs 5–8

The binding lives in the controller, not in the Omni.

**On the phone,** open a loaded manual sequence and tap **Bind hardware button**. The arm switch has to be open. The next press on inputs 5–8 within 15 seconds is stored on the phone. After that, a press of that input fires the current step, with the same gates as the on-screen step button. Arming during the listen cancels it. **Clear** forgets the binding. A second press of the same input inside 400 ms is ignored.

**On the laptop,** the same control sits on the Console health strip, and only for a manual-sequence show. The binding is stored in that browser (`localStorage` key `byh.stepHardwareInput`). The daemon reports each accepted press as `fw_state.gpio.stepPress` (`input` plus a `seq` counter) and applies the same 400 ms lockout (`STEP_INPUT_LOCKOUT_S`). The phone and the laptop do not share a binding; each remembers its own.

## USB dongle

Hub switch open at power-up. The Omni waits until the host opens the USB CDC port (115200 8N1, 2 KB RX buffer, 50 ms TX timeout) and then speaks the dongle line protocol: text commands and JSON lines, one command per line. The laptop reaches it through the TCP-serial bridge exactly as it reaches a clip-on dongle. Set **USB** under Settings → Base. See [Connecting the dongle](Connecting-the-Dongle).

On-board LEDs, all three together:

| Pattern | Meaning |
|---------|---------|
| Pulsing blue | USB port is not open. |
| Solid green | The host has the port open. |

`reboot` (and `restart`) prints `C+ reboot`, flushes, and `esp_restart()`s. The bridge reconnects. Settings → Base → Reboot sends that.

## Hub dongle

Hub switch closed at power-up. The firmware starts a Wi-Fi access point and serves the same line protocol on a WebSocket. USB serial still prints the boot log, and it still accepts identity commands, but the show traffic goes over Wi-Fi.

### The network

| | Stock value |
|--|-------------|
| SSID | `BYH-Hub-` plus the last two bytes of the ESP32 MAC, hex, so two hubs next to each other differ. Example: `BYH-Hub-A1B2`. |
| Password | `backyardhero`. Change it before a show. |
| Address | `192.17.76.1/24`. The AP is `.1`. Joined devices are leased from `.2` upward. |
| HTTP | Port 80. `GET /api/info` and `GET /` return the hub description. `OPTIONS` is answered for browsers. |
| WebSocket | `ws://192.17.76.1/ws` (an Upgrade on port 80). |
| Stations | Up to 4 associated devices. |
| WebSocket clients | 2. A third connection closes the oldest (close code 1001). One controller should own a live show; a second client is for a spare phone or a laptop watching the same link. |

`GET /api/info` looks like this (no password, no secrets):

```json
{
  "device": "byh_omni",
  "role": "hub_dongle",
  "fw": 34,
  "ident": "RX12",
  "ssid": "BYH-Hub-A1B2",
  "ap_channel": 11,
  "ip": "192.17.76.1",
  "ws_path": "/ws",
  "ws_port": 80,
  "clients": 1,
  "max_clients": 2
}
```

`role` must be `hub_dongle`. The phone and the laptop bridge both refuse to upgrade the socket when that field is anything else, so a laptop on the wrong network fails immediately instead of hanging.

Each WebSocket text (or binary) message is split on CR/LF and each line is handed to the dongle parser as if it had arrived on USB. Each line the dongle emits is one text frame to every connected client, with no trailing newline. A stalled client fills its own 16 KB transmit buffer and then drops lines; it does not stall the radio. The hub pings every 5 seconds and closes a socket that has been idle for 20 seconds. The first frame after the upgrade is a `hello` JSON line with the same fields as `/api/info` plus `"type":"hello"`.

On-board LEDs:

| Pattern | Meaning |
|---------|---------|
| Pulsing yellow | AP is up, no device has joined the Wi-Fi. |
| Flashing green | A device has joined the Wi-Fi and has not opened the WebSocket. |
| Solid green | At least one WebSocket client is connected. |

### Wi-Fi channel versus the nRF24 channel

The AP may use Wi-Fi channels 1–11. At boot it picks the channel whose center (2407 + 5×channel MHz) is farthest from the nRF24 channel (2400 + nRF channel MHz). The nRF channel it uses for that pick is the last one a host selected, stored in NVS (`hub_rfch`), or the firmware default if none has been stored.

Changing the nRF channel while the AP is already up does not move the AP. If the new channel sits within 12 MHz of the AP, the hub emits:

```json
{"type":"hub_warn","msg":"nRF channel overlaps the WiFi AP; reboot the hub to move the AP","rf_channel":85,"ap_channel":1}
```

Power-cycle to let it pick again. The phone shows that line as a notice; the laptop logs it with the rest of the dongle traffic.

### Changing the SSID and password

These commands work over the WebSocket and over USB. The stored password is never returned.

```
wifi_get
wifi_set {"ssid":"My Hub","pass":"secret123"}
wifi_reset
```

`wifi_set` accepts either key or both. SSID is 1–32 bytes, no control characters. Password is 8–63 printable ASCII. `wifi_get` and a successful `wifi_set` reply with one `wifi_cfg` line:

| Field | Meaning |
|-------|---------|
| `ssid` | The name that will be used on the next hub boot. |
| `ssid_default` | `true` when that name is still the `BYH-Hub-XXXX` default. |
| `pass_set` | Always `true` (a password is always in force; the default counts). |
| `pass_default` | `true` while the password is still `backyardhero`. |
| `hub_active` | `true` when this boot is a hub. |
| `active_ssid`, `ap_channel`, `clients` | What is on the air right now, present when `hub_active` is true. |
| `reboot_required` | `true` after a `wifi_set` or `wifi_reset` until the next boot. |
| `ok` / `err` | `wifi_set` failures (`ssid must be 1-32 bytes`, `password must be 8-63 characters`, …). |

`wifi_reset` deletes the stored SSID and password. The next hub boot goes back to `BYH-Hub-XXXX` / `backyardhero`.

The phone edits these from the hub settings sheet. The laptop can send the same lines; the settings page does not yet have a form for them.

### Laptop on the hub

1. Power the Omni with the host module fitted and the hub switch closed. Wait for the pulsing yellow LEDs.
2. Join the laptop to `BYH-Hub-XXXX` (password `backyardhero`, unless you changed it). The AP has no route to the internet. That is the whole point: the show network is the Omni.
3. In the host app, Settings → Base, set the link to **Wireless** and the hub address to `192.17.76.1`. Save. The bridge probes `GET http://192.17.76.1/api/info` and then opens `ws://192.17.76.1/ws`.

```
[ Daemon (in Docker) ]
   │  TCP to host.docker.internal:9000
   ▼
[ tcp_serial_bridge ]
   │  WebSocket, one protocol line per frame
   ▼
[ Omni hub  192.17.76.1/ws ]
```

`system.dongle_link` is `usb` or `wireless`. `system.dongle_hub_host` is the address, default `192.17.76.1`. Both live in `systemcfg.user.json`. The USB port and baud stay filled in, so switching back to USB does not forget the serial device.

The daemon, the editor, inventory, audio, and the rest of the laptop app behave as they do with a clip-on dongle. Two limits are specific to this link:

* **Receiver OTA is refused** while `dongle_link` is `wireless`. Flash receivers over USB, or with the Omni in receiver role talking to a clip-on dongle. The refusal string is `OTA refused: receiver OTA is not supported over a wireless hub connection.`
* The bridge is a single WebSocket client. Combined with the phone it counts toward the hub's two-client cap.

The status bar names the link. A wireless link that has not completed the handshake stays on "looking for the hub".

### Phone on the hub

The [mobile hub app](Mobile-Hub-App) joins the same AP, probes `192.17.76.1`, and then *is* the firing host: it registers receivers, loads shows, and watches the switches. No laptop, no Docker, no daemon.

## What a dongle-role Omni can do

`omni_dongle.cpp` is the `os4_dongle` firmware brought up on this hardware. The command set is the same one in the [wire protocol reference](Wire-Protocol-Reference): `sync`, `forget`, `msync`, `startload`, `showloadn`, `showstart`, `play`, `pause`, `stop`, `reset`, `fire`, `433fire`, `rxcfg`, `scan`, `reboot`, and the OTA `flash_*` lines when a host sends them over USB. Once a second it emits the aggregate status JSON (`q`, `qmax`, `fw`, `ch`, `receivers[]`). Receiver contacts emit `rxupd`. Config replies emit `rxcfg`.

Differences from the clip-on dongle are the ones this page is about:

* Switches and the 433 MHz key come from the host module's shift registers, not from GPIO 9 / 8 / 7 / 4 on a dongle PCB.
* The seven status pixels are on the cue LED data pin and follow the same JSON the daemon already sends (`daemon_act`, `web_act_state`, `tx_active`, `show_load_state`, `show_run_state`, `error_state`, `arm_state`), one pixel per key in that order. Color values are 0 off, 1 green, 2 yellow, 3 red, 4 blue, 5 purple, 6 white, 7 cyan. `arm_state` 1 forces the last pixel to a pulsing red; 0 is solid blue. Show-run value 1 pulses, and values 2 and 7 blink. A show-run value of 8 (countdown) is outside that color table, so that pixel stays dark during the countdown; the on-board LEDs are the link indicator and do not show countdown either.
* The three on-board LEDs report the host link, as in the tables above, instead of mirroring those seven pixels.
* Hub mode adds the Wi-Fi transport and the `wifi_*` commands.
* `gpio_status` adds the eight-wide `inputs` array so buttons 5–8 can step a sequence.
* 433 MHz edges are sent with interrupts off for each bit, so Wi-Fi or USB cannot stretch the pulse widths a Bilusocn receiver decodes.

On this revision the radio parameters match a mask-on nRF24 dongle, nRF24 at 250 kbps, the entropy mask `0xA3C5E1B400`, channel and system id hot-swappable from the host JSON. A receiver-role Omni pairs with that same mask. See [RF protocol details](RF-Protocol-Details).

## Boot log

With USB serial open at 115200, a hub boot looks like this (numbers will differ):

```
Board Version: 10
FW Version: 34
Board-count ADC: 7420
Host inputs: 0b1000
Role: hub dongle
Ident: RX12
NODE_ID: 12
Fire duration: 1000 ms
HUB: AP "BYH-Hub-A1B2" on WiFi ch 11 (nRF ch 85) at 192.17.76.1
HUB: using the default WiFi password -- change it with wifi_set
```

`Host inputs` is the raw register (bit 0 = input 1). `0b1000` is input 4 closed and the others open: hub mode, disarmed, stopped, manual off. A USB-dongle boot prints `Role: dongle` and does not print the `HUB:` lines. A receiver boot prints `Role: receiver` and then the usual receiver banner.

## Related

* [BYH Omni](BYH-Omni) — the board, the single firmware, receiver behavior.
* [Mobile hub app](Mobile-Hub-App) — the Android controller for a hub.
* [Flashing an Omni](Flashing-an-Omni) — USB flash and `SETID`.
* [Connecting the dongle](Connecting-the-Dongle) — the laptop side of a USB dongle, and the wireless link.
* [Dongle firmware](Dongle-Firmware) — the clip-on dongle this role is ported from.
