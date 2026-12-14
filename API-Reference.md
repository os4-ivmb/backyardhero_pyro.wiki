# REST API reference

Routes under `host/byh_app/backyardhero/src/pages/api/`. The paths below are local. Prefix them with `/builder` on Cloud Builder. Replace bracketed segments with real IDs or filenames. Most responses are JSON. Downloads, media, 304 and some errors have different response bodies.

The browser hits these directly. On a local install there's no auth: Backyard Hero assumes a trusted local network. **Do not expose port 1776 to the public internet.**

Data routes go through the repository layer (`getRepo(req)`), so the same routes serve the hosted Cloud Builder (`BYH_PROFILE=cloud`), where a Supabase session is required and rows are scoped per user. Hardware routes (`cmd_daemon`, flashing, RF scan, receiver reload/retry/rxcfg, AP, update, audio devices) call `ensureHardware()` and return **501** in the cloud profile. `/api/system/data` returns 501 there too (`ensureLocalDb()`).

**Source preview** — this page follows the checked-out host. Show summaries, the single-show GET, draft-related creation timestamps and media archives can differ from the [0.40.8 desktop installer](Host-Installer-Downloads).

## Shows

### `GET /api/shows`

List full records, including archived shows. Cloud listings omit `authorization_code`. A matching `If-None-Match` can return 304. The local picker requests `GET /api/shows?summary=1`. SQLite returns identifying fields, timestamps, `hasAudio`, `stats`, `manual`, `imported` and `summary: true` without the large payloads. Adapters without summaries return full records.

```
[
  { "id": 1, "name": "Demo Show", "duration": 30, "version": "...", ... },
  ...
]
```

### `POST /api/shows`

Create a show. The body limit is **32 MB** for both POST and PATCH. A successful POST returns 201 with the ID and, where provided by the repository, `created_at`. This is a minimal local test record.

```json
{
  "name": "Practice night",
  "duration": 0,
  "version": "2.0",
  "runtime_version": "0",
  "display_payload": "[]",
  "runtime_payload": "{}",
  "authorization_code": "test-only",
  "protocol": "BKYD_TS_HYBRID",
  "audioFile": null,
  "receiver_locations": null,
  "receiver_labels": null,
  "show_receivers": null,
  "show_config": null
}
```

Duration must convert to a finite non-negative number. The route serializes the **audioFile** object into **audio_file**. Pass the other JSON columns in their stored form. See [Show configuration](Database-Schema#show_show_config).

### `GET /api/shows/[id]`

The SQLite adapter supports full detail by ID, with `Cache-Control: private, no-store` and 404 for a missing show. This route is gated on summary support. Adapters without it return 405 for GET.

### `PATCH /api/shows/[id]`

Send the full save payload. Name, duration, version, runtime_version, display_payload, runtime_payload, authorization_code and protocol are validated. Missing audio is stored as null. A missing row returns 404.

### `DELETE /api/shows/[id]`

Delete a show. Cascades to `racks` (FK).

### `POST /api/shows/[id]/archive`

Archive a show (sets `archived_at`). Body `{ "updateInventory": true }` also deducts the show's non-shell inventory use from `available_ct`. Returns `{ archived_at, inventoryUpdates: [{ id, before, after, ... }] }`. SQLite performs the change in an immediate transaction. A repeat request on an archived row returns its timestamp and an empty update list. A missing row returns 404.

### `DELETE /api/shows/[id]/archive`

Un-archive. Inventory is not changed.

### `POST /api/shows/upload-audio`

Multipart field `audio`, maximum 50 MiB. The response includes `url`, `key`, `filename`, `originalName`, `size` and `mimetype`. Track duration is determined separately. The caller saves the track metadata with the show.

With `BYH_DATA_DIR` set, local audio and images live under its `uploads/` directory. Without the variable, the local blob store uses `public/uploads/` below the server working directory. Cloud audio uses Supabase Storage. See [Media](#media).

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
  "shot_timestamps": [[100, 250], [500, 700, "#ff0000"]]
}
```

### `PATCH /api/inventory/[id]/firing-profile`

Update the `shot_timestamps` JSON for one item.

### `POST /api/inventory/[id]/reprocess-profile`

Spawn `process_firing_profiles.py` for one inventory item. Body can include detection knobs (`threshold_ratio`, etc.).

### `POST /api/inventory/[id]/estimate-lift-delay`

Runs the local video analysis tool and returns a proposed value. Optional `startSec`, `expected` and `sensitivity` refine the analysis. Saving an accepted result is a separate inventory PATCH.

### `POST /api/inventory/reprocess-all-profiles`

Spawn `process_firing_profiles.py` in `--reprocess-all` mode.

### `POST /api/inventory/parse-shell-descriptions`

Accepts a JSON object with `descriptions` containing newline-separated text. The server uses the configured OpenAI key or a provided `apiKey`. The response has a `shells` array with `number`, `description`, `colors` and `effects` per entry. The UI also has a local parser.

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

Broadcast a CONFIG_QUERY to all connected receivers. Optional fields include `fire_duration_ms` (50–5000) and supported radio settings (`tx_power_dbm`, `rx_gain`).

```json
{ "fire_duration_ms": 250 }
```

### `POST /api/receivers/[id]/rxcfg`

Same but for one receiver.

## System

### `GET /api/system/config`

Returns the merged config: git-tracked `systemcfg.json` with `systemcfg.user.json` laid on top, plus the live `Receivers` SQL table, plus `host` and `caps`. Receiver entries include board, firmware, radio and cue information when known. This example abbreviates the protocol and type maps.

```json
{
  "host_version": "0.40.8",
  "system": { "dongle_port": "...", "dongle_baud": 115200, "dongle_protocol": "BKYD_TS_HYBRID" },
  "protocols": {},
  "types": {},
  "caps": { "profile": "local", "hardware": true, "db": "sqlite" },
  "receivers": { "RX146": { "label": "...", "type": "...", "cues": {"RX146": [1, 2, 3, 4, 5, 6, 7, 8]} } }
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

The source preview takes `ident`, an app image in `image_b64` and optional `rate` (0, 1 or 2). The API derives the filename from the validated product and version. See [Firmware](#firmware) for the checks and response.

### `DELETE /api/system/ota_flash`

Queues `ota_flash_abort`. The 202 response acknowledges the request.

## Catalog

### `GET /api/catalog`

Return cached `/data/catalog.json` (or fallback paths). Used to populate the Add-from-library modal.

### `GET /api/catalog/refresh`

Returns the catalog crawl progress. With no progress file the route returns the following initial state. During a crawl, check for `running`, `completed` or `error`.

```json
{ "status": "idle", "current": 0, "total": 0, "message": "No crawl in progress", "timestamp": 1797206400 }
```

### `POST /api/catalog/refresh`

Starts the catalog crawler in the background (202). A crawl already running returns 409.

## Diagnostics

| Route | Result |
| --- | --- |
| `GET /api/system/rf_trace?offset=<bytes>` | Reads the trace from a byte offset, or tails the last 64 KiB without one. Returns `offset`, `size`, `text` and `reset`. Keep the returned offset for the next poll. Reads are capped at 256 KiB and end on line boundaries. |
| `DELETE /api/system/rf_trace` | Clears the current trace log. Preserve any evidence first. |
| `GET /api/system/serial_monitor` | Bridge monitor proxy. Query `op=ports`, `op=list` or `op=tail` with `port` and optional `since` sequence. |
| `POST /api/system/serial_monitor` | Monitor operation (`start`, `send` or `stop`) forwarded to the native bridge. |

## Firmware

**Source preview.** The job routes share `src/util/firmwareJob.js`. A successful submission returns **202**. A queued job can still fail. Compare the job ID and eventual state before calling an update successful.

| Route | What it does |
| --- | --- |
| `GET /api/system/firmware_latest` | Lists the three product feeds. Filter by `device=receiver`, `dongle` or `omni`, optionally with `radio=nrf24` or `sx1280`. The cache lasts six hours. `refresh=1` requests fresh data. Look for `stale` and `available`. |
| `POST /api/system/flash_latest` | Takes `device` (dongle or receiver), the reviewed `version` and `sha256`, and for a receiver its `ident` and optional `rate`. Rechecks the product feed. A changed release, stale result or newer running version blocks the request. |
| `POST /api/system/dongle_flash` | Local base app upload in `image_b64`. An unreported base type prompts for explicit dedicated-board confirmation. |
| `PATCH /api/system/dongle_flash` | Queues a continuation. Accepts an optional `port`. |
| `DELETE /api/system/dongle_flash` | Queues cancellation of the base job. |
| `GET /api/system/receiver_usb_flash` | Development route. Lists USB ports via the host bridge. Returns 502 when the bridge is unavailable or lacks the matching route. |
| `POST /api/system/receiver_usb_flash` | Development route for a separate wired receiver job. Validates the port token, product, source, mode and image set. A successful queue response includes `job_id` and `version`. |
| `DELETE /api/system/receiver_usb_flash` | Takes `job_id` for the wired receiver job. |

The wired receiver routes require matching bridge and daemon support. The [Flash tab](UI-Settings-Page#flash) reads `fw_state.receiver_usb` for this job. The [receiver OTA route](#post-apisystemota_flash) uses a different driver.

**Image checks.** The app handlers for OTA and base uploads accept up to 8 MB of request data. The decoded app is limited to 1,310,720 bytes. The host checks the descriptor, product, radio and checksum. Published jobs also check the release record and artifact digest. `BYH_FIRMWARE_BASE_URL` defaults to `https://backyard-hero.com/download/firmware`. See [Firmware downloads](Firmware-Downloads).

Each job gets a directory under `$BYH_RUN_DIR/ota_staging`. A malformed request can return 400, a rejected selection or image 409, and a preparation failure 500. The live state fields `ota` and `dongle_ota` carry receiver OTA and base progress. [Version confirmation](Subsystem-PC-Daemon#version-confirmation) requires a fresh report.

### Host and device

| Route | What it does |
|-------|--------------|
| `GET /api/system/data` | Downloads a SQLite backup. `?media=1` streams a tar with the snapshot, referenced local uploads and `missing-media.json`. Both remove the sync tables in the source preview. |
| `POST /api/system/data` | Multipart `database`, up to 200 MiB. Validates, backs up and restores the [five library tables](Subsystem-Database#backups). Returns `backupPath` and `restart: false` on success. A concurrent import in the same process returns 409. |
| `GET /api/system/audio_players` | Reports `ffplay`, `ffmpeg`, `isDesktop` and, on the hosted profile, `cloud: true`. |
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
| `GET /api/whoami` | Local vs cloud identity. When Electron supplies `BYH_INSTANCE_TOKEN`, the local response echoes it as `instance` after SQLite opens and prepares its queries. |

### Media

| Route | What it does |
|-------|--------------|
| `POST /api/inventory/upload-image` | Multipart image upload, field `image` or `file`, up to 10 MiB. |
| `GET /api/inventory/image/[filename]` | Serve an item image. `/uploads/images/:filename` is rewritten here. |
| `GET /api/shows/audio/[filename]` | Serve show audio with Range support. `/uploads/audio/:filename` is rewritten here. |
| `GET /api/inventory/firing-profiles` | All firing profiles. |

## Other

### `GET /api/hello`

Default Next.js sample route. Useful as an "is the API up" smoke test.

`src/pages/api/system/system_setting.js` exists but is empty and does not define a route handler.
