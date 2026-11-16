# REST API reference

Every Next.js API route under `host/byh_app/backyardhero/src/pages/api/`. All routes return JSON unless noted; non-2xx responses include an `error` field.

The browser hits these directly. On a local install there's no auth: Backyard Hero assumes a trusted local network. **Do not expose port 1776 to the public internet.**

Data routes go through the repository layer (`getRepo(req)`), so the same routes serve the hosted Cloud Builder (`BYH_PROFILE=cloud`), where a Supabase session is required and rows are scoped per user. Hardware routes (`cmd_daemon`, flashing, RF scan, receiver reload/retry/rxcfg, AP, update, audio devices) call `ensureHardware()` and return **501** in the cloud profile. `/api/system/data` returns 501 there too (`ensureLocalDb()`).

## Shows

### `GET /api/shows`

List every show.

```
[
  { "id": 1, "name": "Demo Show", "duration": 30, "version": "...", ... },
  ...
]
```

### `POST /api/shows`

Create a show.

Body:
```json
{
  "name": "...",
  "duration": 30,
  "version": "...",
  "runtime_version": "...",
  "display_payload": "[]",
  "runtime_payload": "[]",
  "authorization_code": "1234",
  "protocol": "BKYD_TS_HYBRID",
  "audio_file": "{}",
  "receiver_locations": "{}",
  "receiver_labels": "{}",
  "show_receivers": "[]",
  "show_config": null
}
```

`show_config` is `null` for a timeline show, or the manual-sequence config. See [Database schema → `Show.show_config`](Database-Schema#show_show_config).

### `PATCH /api/shows/[id]`

Update fields on a show. Body limit 2 MB (because `display_payload` can be large for elaborate shows).

### `DELETE /api/shows/[id]`

Delete a show. Cascades to `racks` (FK).

### `POST /api/shows/[id]/archive`

Archive a show (sets `archived_at`). Body `{ "updateInventory": true }` also deducts the show's non-shell inventory use from `available_ct`. Returns `{ archived_at, inventoryUpdates: [{ id, before, after, ... }] }`. 409 if already archived.

### `DELETE /api/shows/[id]/archive`

Un-archive. Inventory is not changed.

### `POST /api/shows/upload-audio`

Multipart upload of an audio file. Stored under `public/uploads/audio/<filename>` in Docker, or `$BYH_DATA_DIR/uploads/audio/` in the desktop app (Supabase Storage in the cloud). Returns:

```json
{ "url": "/uploads/audio/<filename>", "durationSec": 156.7 }
```

The caller (Show Builder) saves the URL to `Show.audio_file.tracks[].url`.

## Inventory

### `GET /api/inventory`

List every inventory row.

### `POST /api/inventory`

Create an inventory item.

### `PATCH /api/inventory/[id]`

Update an inventory item.

### `DELETE /api/inventory/[id]`

Delete an inventory item. Cascades to `inventoryFiringProfile` (FK).

### `GET /api/inventory/[id]/firing-profile`

Fetch the firing profile for one item:

```json
{
  "id": 12,
  "inventory_id": 3,
  "youtube_link": "https://...",
  "youtube_link_start_sec": 5,
  "shot_timestamps": [[100, 250], [500, 700, "#ff0000"], ...]
}
```

### `PATCH /api/inventory/[id]/firing-profile`

Update the `shot_timestamps` JSON for one item.

### `POST /api/inventory/[id]/reprocess-profile`

Spawn `process_firing_profiles.py` for one inventory item. Body can include detection knobs (`threshold_ratio`, etc.).

### `POST /api/inventory/reprocess-all-profiles`

Spawn `process_firing_profiles.py` in `--reprocess-all` mode.

### `POST /api/inventory/parse-shell-descriptions`

Take a paste of human shell descriptions and return structured shells. Calls OpenAI via `OPENAI_API_KEY`.

Body:
```json
{ "text": "12 x 3\" red peony\n6 x 4\" gold willow with crackle..." }
```

Response:
```json
{ "shells": [ { "name": "...", "size": 3, "color": "red", "effect": "peony", "count": 12 }, ... ] }
```

## Racks

### `GET /api/racks?show_id=<id>`

List racks for a show.

### `POST /api/racks`

Create a rack. Body includes `show_id`, `name`, `x_rows`, `x_spacing`, `y_rows`, `y_spacing`, `cells` (JSON), `fuses` (JSON).

### `GET /api/racks/[id]`

Fetch one rack. Parses `cells` and `fuses` JSON into objects.

### `PATCH /api/racks/[id]`

Update a rack.

### `DELETE /api/racks/[id]`

Delete a rack.

## Receivers

### `GET /api/receivers`

List every row in the `Receivers` SQL table. Hydrates JSON columns (`cues_data`, `metadata`, `config_data`) into objects.

### `POST /api/receivers`

Create a receiver row.

```json
{
  "id": "RX146",
  "label": "Main Receiver",
  "type": "BKYD_TS_24_1",
  "cues_data": { "RX146": [1,2,3,4,5,6,7,8] },
  "enabled": 1,
  "metadata": {}
}
```

### `GET /api/receivers/[id]`

Fetch one receiver.

### `PATCH /api/receivers/[id]`

Update one receiver. Bumps `configuration_version`. Only fields present in the body are written. **`config_data` is replaced as a whole** — to change one key, GET the row, merge, and PATCH the full object. Keys the daemon and UI use today include `fire_duration_ms` and `force_cues_available`.

### `DELETE /api/receivers/[id]`

Delete one receiver. The daemon will `forget` it on next reload.

### `POST /api/receivers/reload`

Drop `{ "type": "reload_receivers" }` for the daemon. The daemon re-reads the table and reconciles the dongle's poll list.

### `POST /api/receivers/[id]/retry`

Drop `{ "type": "retry_receiver", "ident": "<id>" }` for the daemon.

### `POST /api/receivers/rxcfg`

Broadcast a CONFIG_QUERY to all connected receivers. Optional body field `fire_duration_ms` (50–5000).

```json
{ "fire_duration_ms": 250 }
```

### `POST /api/receivers/[id]/rxcfg`

Same but for one receiver.

## System

### `GET /api/system/config`

Returns the merged config: git-tracked `systemcfg.json` with `systemcfg.user.json` laid on top, plus the live `Receivers` SQL table, plus `host` and `caps`.

```json
{
  "host_version": "0.30.18",
  "system": { "dongle_port": "...", "dongle_baud": 115200, "dongle_protocol": "BKYD_TS_HYBRID" },
  "protocols": { ... },
  "types": { ... },
  "caps": { "profile": "local", "hardware": true, "db": "sqlite" },
  "receivers": { "RX146": { "label": "...", "type": "...", "cues": {...}, ... } }
}
```

`host_version` is a string. `caps.profile` is `local` on a firing host and a cloud profile on the hosted editor.

### `POST /api/system/config`

Writes the operator-owned subset to **`systemcfg.user.json`**. The base `systemcfg.json` is not modified. The subset is `system`, `default_location`, and each protocol's `config` block. Receivers are not stored here; the SQL table is the source of truth.

### `POST /api/system/cmd_daemon`

Drop a JSON file in `$BYH_RUN_DIR/d_cmd/` (default `/tmp/d_cmd`) for the daemon. The body must be an allowlisted command; unknown types return 400 and `db_query` returns 403. See [Daemon command reference](Daemon-Command-Reference) for the full list. A 200 means the file was written. Pass `cmd_id` if you want to match `state.last_command_ack`.

```bash
curl -X POST http://localhost:1776/api/system/cmd_daemon \
  -H 'Content-Type: application/json' \
  -d '{"type":"reload_receivers"}'
```

### `GET /api/system/system_state`

Read `$BYH_RUN_DIR/fw_cursor` and `fw_firing` (legacy polling fallback for clients that don't have the WS open).

### `GET /api/system/rf_scan`

Return the contents of `$BYH_DATA_DIR/last_scan.json` (the most recent RF scan result).

### `POST /api/system/rf_scan`

Trigger a new scan via `{ "type": "scan_radio", "passes": ..., "ch_start": ..., "ch_end": ... }` daemon command.

### `POST /api/system/ota_flash`

Stage a base64-encoded firmware blob to `$BYH_RUN_DIR/ota_staging/<filename>` and queue `{ "type": "ota_flash_start", "ident": ..., "image_path": ..., "rate": ... }`.

Body:
```json
{
  "ident": "RX146",
  "filename": "os4_receiver_v25.bin",
  "image_b64": "...",
  "rate": 2
}
```

### `DELETE /api/system/ota_flash`

Queue `{ "type": "ota_flash_abort" }`.

## Catalog

### `GET /api/catalog`

Return cached `/data/catalog.json` (or fallback paths). Used to populate the Add-from-library modal.

### `GET /api/catalog/refresh`

Return the current catalog crawl progress:

```json
{ "status": "running" | "completed" | "error", "current": 42, "total": 200, "message": "...", "timestamp": ... }
```

### `POST /api/catalog/refresh`

Spawn `crawl_catalog.py` in the background (no-op if already running).

### Firmware

| Route | What it does |
|-------|--------------|
| `POST /api/system/dongle_flash` | Stage an uploaded dongle app `.bin` (4 MB cap, must start with `0xE9`) and queue `dongle_flash_start` (`mode: app`, offset `0x10000`). |
| `PATCH /api/system/dongle_flash` | Body `{ port? }`. Queue `dongle_flash_continue` after a manual BOOT+RESET, optionally on a chosen port. |
| `DELETE /api/system/dongle_flash` | Queue `dongle_flash_abort`. |
| `GET /api/system/firmware_latest` | Latest published version per firmware product (`os4_receiver`, `os4_dongle`, `byh_omni`) from the static site's `latest.json` files. Cached for 6 h; `?refresh=1` bypasses the cache. Offline-safe: returns the last good value flagged `stale`, or `available: false`. Base URL from `BYH_FIRMWARE_BASE_URL` (default `https://backyard-hero.com/download/firmware`). |
| `POST /api/system/flash_latest` | Body `{ device: "dongle" }` or `{ device: "receiver", ident, rate? }`, plus optional `force`. Picks the product from the hardware's reported board type, downloads the image, checks it, stages it, and queues the same command as a manual upload. 409 if the board type is unknown, or if the running version is newer than the latest of that product (a likely board mismatch) without `force`. |

Progress for both appears in the WS state as `ota` / `dongle_ota`.

### Host and device

| Route | What it does |
|-------|--------------|
| `GET/POST /api/system/data` | `GET` downloads the SQLite file. `POST` (multipart field `database`, 200 MB max) checks the tables, backs up the current file as `backyardhero.db.backup-<ts>`, and swaps the upload in. |
| `GET /api/system/audio_devices` | List host audio outputs, including Bluetooth sinks on Linux (`bluealsa-aplay`). |
| `POST /api/system/audio_test` | Play a test tone on a chosen output. |
| `GET/POST /api/system/host_update` | Desktop app only. `GET` reads the Electron updater's status file (`$BYH_DATA_DIR/host_update.json`). `POST { action: "check" \| "install" }` writes `$BYH_RUN_DIR/host_update_cmd.json` for the updater. |
| `GET/POST /api/system/update` | Pi only. `POST` writes `/data/byh_update_request.json` (systemd `byh-update.path` runs the update) and returns 202 with a `request_id`. `GET` reads `/data/byh_update_status.json`. See [Updating the Pi](Updating-the-Pi). |
| `GET/POST /api/system/ap` | Pi only. Read or change the Wi-Fi AP through `/data/byh_ap_request.json` → `byh-ap-apply.py` → `/data/byh_ap_status.json`. See [WiFi access point](WiFi-Access-Point). |

### Cloud Sync and support

| Route | What it does |
|-------|--------------|
| `POST /api/sync/login` | Sign in to the cloud account and store the session in `cloud_sync_account`. |
| `GET /api/sync/status` | Signed-in account and last push summary. |
| `POST /api/sync/push` | Push inventory → firing profiles → receivers → shows (with audio) → racks to the cloud editor. |
| `POST /api/sync/logout` | Forget the stored session. |
| `POST /api/support/bug_report` | Sign the support ticket (with the diagnostics bundle) using `BYH_BUGREPORT_SECRET` and forward it to the cloud gateway (`BYH_BUGREPORT_URL`, default `https://cloud.backyard-hero.com`). Returns the ticket id (e.g. `BHAR-42`). |
| `GET /api/whoami` | Local vs cloud identity. |

### Media

| Route | What it does |
|-------|--------------|
| `POST /api/inventory/upload-image` | Multipart item image upload. Same storage rules as audio. |
| `GET /api/inventory/image/[filename]` | Serve an item image. `/uploads/images/:filename` is rewritten here. |
| `GET /api/shows/audio/[filename]` | Serve show audio with Range support. `/uploads/audio/:filename` is rewritten here. |
| `GET /api/inventory/firing-profiles` | All firing profiles. |

## Other

### `GET /api/hello`

Default Next.js sample route. Useful as an "is the API up" smoke test.

`src/pages/api/system/system_setting.js` exists but is empty and does not define a route handler.
