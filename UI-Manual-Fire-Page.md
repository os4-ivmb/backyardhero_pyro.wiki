# UI: Manual fire page

For firing individual cues without loading a show. Useful for:
- Setup testing — confirm each cue fires before committing to a real show.
- Demonstrations — fire a single shell on demand.
- Recovery — finish a show after the schedule has stopped.

> 📷 *Screenshot placeholder: the Manual Fire page with a grid of cue buttons per receiver, prominent safety reminders.*

## How it gates

The firing surface stays hidden until the system can actually fire. `ManualFirePanel` shows one gate card, in this order:

1. The WebSocket and daemon are up. Stale telemetry hides the grid.
2. No show is loaded. Unload on the Console first.
3. A firing protocol is active.
4. The **manual-fire key** on the box is turned.
5. The **ARM switch** is on.

The daemon's `handle_manual_fire` also requires the **start switch** to be in START, on top of arm and manual-fire. A click that gets past the UI still fails in the daemon if the start switch is off.

There is no tap-and-hold. A cue fires on click.

## Layout

Two tabs, split by transport:

- **Native** — every enabled receiver is on one firing field, cues and all. Drag a receiver to where that rack sits (left / center / right). Positions persist in the browser. Cues do not fire while "Move receivers" is on. Continuity colors the cue buttons.
- **Bilusocn** — one-way 433 MHz. Type a dipswitch zone from 1 to 128 (the TX encoder is not safe above that) and a fixed cue grid appears. There is no polled receiver row for these zones.

A click posts:

```json
{ "type": "manual_fire", "data": { "zone": "<ident or zone>", "target": 1, "kind": "native" } }
```

`kind` is `native` or `bilusocn`. The component lives at `src/components/manualFire/ManualFirePanel.jsx` (and `mobile/panels/MobileManualFiring.jsx` on a phone).

## What it doesn't do

- **No timing.** Manual fire is "right now". For sequenced firing, build a show.
- **No preload.** The daemon sends each `fire <ident> <target-1>` immediately when you click. Latency is the typical RF round-trip (~3–22 ms).
- **No bulk fire.** One cue per click. (Multiple cues can be in flight simultaneously if you click fast — the daemon doesn't serialize them.)

## Implementation

- `host/byh_app/backyardhero/src/components/manual/ManualFiring.jsx` — the page.
- `host/byh_app/backyardhero/src/components/manual/ManualFirePanel.jsx` — the per-receiver fire grid.
- `host/pythings/pc_daemon/pc_daemon.py:handle_manual_fire` — the gating + dispatch.
- `host/pythings/pc_daemon/protocol_handler/BYHProtocolHandler.py:handle_manual_fire` — the actual `fire` / `433fire` command.
