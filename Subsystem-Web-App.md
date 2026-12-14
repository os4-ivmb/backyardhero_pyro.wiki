# Subsystem: Web app (Next.js)

The UI and its server-side API routes live in `host/byh_app/backyardhero/`. It is a Next.js 16 / React 19 app using the Pages Router. SSR is effectively unused: the page renders a shell and the heavy tabs are client-only `dynamic()` imports.

## Process model

| Install | How it runs | Port |
|---------|-------------|------|
| Docker (macOS / Windows / Pi) | supervisord program `byh-app`: `npm run start` in prod, `npm run dev` in dev | 1776 |
| Desktop app | `app` service: the Next **standalone** build (`BYH_BUILD_STANDALONE=1`) run on Electron's bundled Node | 1776 |

Next.js serves the operator UI and API. Local library data lives in SQLite (`$BYH_DATA_DIR/backyardhero.db`). The [WS server](Subsystem-WS-Server) publishes live state separately. See the [app guide](App-Guide) for screenshots.

## Deploy profiles

The same source builds two ways, controlled by `BYH_PROFILE` (`src/util/profile.js`):

| | `local` (default) | `cloud` |
|-|-------------------|---------|
| Used by | Pi, laptop Docker, desktop app | Hosted Cloud Builder at `cloud.backyard-hero.com/builder` |
| Data | SQLite (`src/data/sqlite`) | Supabase Postgres + RLS (`src/data/supabase`) |
| Audio | Local filesystem | Supabase Storage |
| Hardware (daemon, WS, flashing) | Yes | Hidden; hardware routes return **501** |
| Auth | Single implicit operator | Supabase session |

Library CRUD routes call `getRepo(req)` (`src/data/index.js`), which returns `repo.shows`, `repo.inventory`, `repo.racks`, `repo.receivers` and `repo.firingProfiles` for the active adapter. `ensureHardware(res)` and `ensureLocalDb(res)` in `src/util/apiGuards.js` guard hardware-only and SQLite-only routes.

On the client, `src/util/clientEnv.js` exposes `PROFILE`, `HARDWARE` and `BASE_PATH` (`/builder` in cloud), and `apiUrl()` prefixes raw `fetch`/`axios` calls with the base path. The rest of this wiki describes the **local** profile.

## Routing: single-page operator console

There is one Next.js page, `/` (`src/pages/index.js`). Every "page" is a tab inside `components/MainNav.jsx`, and the URL does not encode the tab.

| Key | Component | Page | Notes |
|-----|-----------|------|-------|
| `main` | `ConsolePanel` | [Console](UI-Console-Page) | Hardware only |
| `shows` | `ShowPicker` | — | Cloud only |
| `receivers` | `ReceiverDisplay` | [Receivers](UI-Receivers-Page) | Hardware only. Red badge when `useShowReceiverVerification()` finds problems with the staged show |
| `editor` | `ShowBuilder` | [Editor](UI-Editor-Page) | |
| `loadout` | `ShowLoadout` | [Loadout](UI-Loadout-Page) | Hidden until a show is staged |
| `inventory` | `InventoryManager` | [Inventory](UI-Inventory-Page) | |
| `manual` | `ManualFiring` | [Manual fire](UI-Manual-Fire-Page) | Hardware only |
| `setting` | `SettingsPanel` | [Settings](UI-Settings-Page) | Hardware only |

Local restore and the desktop readiness check use SQLite helpers directly. On a local host, the header also has **Report a problem**, which opens `SupportTicketModal` and posts to `/api/support/bug_report`.

### Mobile layout

Below 768 px (`useIsMobile`), `MobileMainNav` mounts a separate component tree. The first four visible tabs stay in `MobileBottomNav`. Loadout replaces Inventory in the fourth position when a show is staged. See [Phone layout](UI-Mobile-Web) for screenshots and limits.

## State stores

Two Zustand stores.

### `useAppStore.js`

App data and CRUD against `/api/*`:

- **Shows** — the source preview uses `fetchShows` with `?summary=1`. The SQLite picker reads full data through `fetchShowDetail` only when needed. Adapters that return full rows skip this step. The browser persists `stagedShowId` in localStorage. Hydration resolves the selected ID, inventory references and sections. The picker invalidates late results after a selection change or unmount.
- **Saving** — the editor fingerprints the active show and debounces edits for 800 ms. The source preview queues a follow-up for edits during an in-flight save. `src/util/localDraft.mjs` stores eligible local drafts in sessionStorage keyed by numeric ID and creation timestamp, excluding the authorization code. A successful save removes only the matching draft.
- **Receiver scope** — `useReceiverScopeSync` posts `set_receiver_scope` after hydration or selection changes on local hosts. Opening a fresh browser with no selection leaves another client's scope alone. Unstaging a previous selection sends a null scope.
- **Inventory**: `fetchInventory`, `createInventoryItem`, `updateInventoryItem`, `deleteInventoryItem`.
- **System config**: `fetchSystemConfig`, `saveSystemConfig`, `setSystemConfig`.
- **Receivers** (the SQL `Receivers` table): `fetchReceivers`, `createReceiver`, `updateReceiver`, `deleteReceiver`, `reloadReceiversOnDaemon`, `retryReceiver`, `fetchReceiverConfig`.
- **Firmware**: `fetchLatestFirmware` (from `/api/system/firmware_latest`), which drives the "update available" hints.

### `useStateAppStore.js`

Live daemon state: one `stateData` object built from WS frames. `handleSocketMessage(payload)` routes each frame:

- `_rcfg` → saves the receiver config and joins it into the cached state.
- `_hb` → `patchStateData` with `fw_last_update`, `daemon_active`, `daemon_lup` and `fw_system`.
- anything else → `setStateData(payload)`, joined with the receiver config.

It also tracks client receive time and an estimated server clock offset (`serverElapsedMs`) for countdowns. `useAppMode`, `StatusBar`, `ReceiverDisplay`, `ShowControl` and the rest read from here.

## WebSocket loop

`components/shell/StatusBar.jsx` (or `MobileStatusBar.jsx` on mobile) opens:

```javascript
new WebSocket(`ws://${window.location.host.split(':')[0]}:8090`);
```

It reconnects with exponential backoff, and is skipped entirely when `HARDWARE` is false. The status bar also turns `fire_check_failures`, `proto_handler_errors`, `fw_error` and `fw_d_error` into toasts. See [WS server](Subsystem-WS-Server).

## API routes

All under `src/pages/api/`. Full list in [API reference](API-Reference). Highlights:

- **`/api/system/cmd_daemon`**: the channel to the daemon. Allowlisted, schema-checked commands are written atomically to `$BYH_RUN_DIR/d_cmd/<ms>-<uuid>.json` with a `cmd_id`. See [Daemon command reference](Daemon-Command-Reference).
- **`/api/system/config`**: `GET` merges `systemcfg.json` + `systemcfg.user.json` and adds the live `Receivers` table, `host` and `caps`. `POST` writes only the operator subset to `systemcfg.user.json`.
- [Firmware routes](API-Reference#firmware) validate and stage jobs. The source preview adds release verification, post-transfer confirmation and a separate wired receiver route.
- **`/api/system/host_update`** (desktop) / **`/api/system/update`** (Pi): host update status and triggers.
- **`/api/sync/*`**: [Cloud Sync](#cloud-sync).
- **`/api/inventory/[id]/reprocess-profile`**: runs `process_firing_profiles.py` for one item.
- **`/api/catalog/refresh`**: runs `crawl_catalog.py`.
- **`/api/inventory/parse-shell-descriptions`**: sends pasted shell descriptions to OpenAI (`OPENAI_API_KEY`) and gets structured shell rows back.

## Cloud Sync

`src/util/cloudSync/` pushes local data **to** the Cloud Builder account (device → cloud, last-write-wins, idempotent). The order is inventory → firing profiles → receivers → shows (inventory refs remapped, audio uploaded to Storage) → racks. Cloud IDs and content hashes are kept in a local `sync_state` table, so unchanged rows are skipped. An import can clear mappings. Check audio transfer warnings separately. See [Library and cloud](Library-and-Cloud). Settings → **Cloud** drives it through `/api/sync/login`, `status`, `push` and `logout`.

## Show import

`src/util/showImport/` turns third-party shows into Backyard Hero shows. There is one converter per format, registered in `registry.js`:

| Converter | Input |
|-----------|-------|
| `CobraCsvConverter` | COBRA script CSV |
| `Finale3DBrpCsvConverter` | Finale 3D BRP CSV export |
| `Finale3DFinConverter` | Finale 3D `.fin` |

`itemMatch.js` and `catalog.js` match imported items to inventory or the catalog. The UI is `components/console/import/ImportShowModal.jsx`, a stepper: select source → resolve receivers → match items → finalize. See [Console → Importing a show](UI-Console-Page).

## Component layout

```
src/components/
├── MainNav.jsx                    tab router (desktop) / MobileMainNav switch
├── shell/                         AppShell, TopBar, StatusBar, ModeBadge, GpioOverrideBar
├── mobile/                        MobileShell, MobileTopBar, MobileBottomNav, MobileStatusBar, MobileMainNav
│   └── panels/                    Mobile{Console,ReceiverDisplay,ShowLoadout,InventoryManager,
│                                  ManualFiring,SettingsPanel,ShowBuilderPlaceholder}
├── common/                        Timeline (editor + console), AsyncPrompt, Toast, VideoPreviewPopup
├── console/                       ConsolePanel, ShowControl, ShowDetails, ShowHealthStrip, ShowPicker,
│   │                              ManualSequenceConsole, HardwareStepButton
│   └── import/                    ImportShowModal + Step1..3, ResolveItemsModal, CueListModal,
│                                  CatalogSearch, InventorySearch, StepsHeader
├── builder/                       ShowBuilder (editor), ShowStateHeader, ControlsTab, InventoryTab,
│                                  HistoryPanel, SequenceEditor, RacksTab, RackGrid, RackResizeModal,
│                                  RackShellsSelector, CellShellSelector, FuseModal,
│                                  FusedLineBuilderModal, FusedItemLineBuilderModal, ShowTargetGrid,
│                                  ShowReceiverModal, SpatialLayoutMap, SatelliteMap, AddressSearch,
│                                  ItemPreview
├── receivers/                     ReceiverDisplay (fleet grid), ShowLoadout (packing list / PDF)
├── homepanel/                     ShowHealth
├── inventory/                     InventoryManager, InventoryList, ImportCatalogModal,
│                                  ShellPackEditor, ShotProfileModal
├── manualFire/                    ManualFiring, ManualFirePanel
├── settings/                      SettingsPanel + one component per section (see Settings page)
└── support/                       SupportTicketModal
src/design/                        design-system primitives (Button, Card, Modal, Toggle, Slider,
                                   SegmentedControl, Table, ...), useAppMode, useIsMobile
```

## Other utilities of note

- `src/util/sqldb.js`: the SQLite schema. Creates tables and runs idempotent `ALTER TABLE ADD COLUMN` migrations on start. See [Database](Subsystem-Database).
- `src/util/paths.js`: every runtime path, from `BYH_DATA_DIR` / `BYH_CONFIG_DIR` / `BYH_RUN_DIR`.
- `src/util/showConfig.js`: the per-show `show_config` (timeline vs manual-sequence, fire key, steps).
- `src/util/showReceivers.js` and `useShowReceiverVerification.js`: the per-show receiver list and its checks (missing or disabled receiver, not enough cues).
- `src/util/stepHardwareButton.js`: binds Omni header step buttons (`gpio.stepPress`) to sequence-console steps.
- `src/util/diagnostics.js`: builds the support-ticket diagnostic bundle, with the launch code redacted.
- `src/utils/bpmAnalyzer.js`, `rhythmMatch.js`: beat detection for snapping cues to music in the editor.
- `src/hooks/useDraft.js`, `src/utils/usePersistentState.js`: local drafts and per-browser UI preferences. No cross-tab sync.

## Styling

- Tailwind for layout (`tailwind.config.js`), plus a dark design system in `src/styles/globals.css` with CSS variables (`--bg-elev`, `--fg`, `--accent`, `--ok`, `--warn`, `--danger`, `--armed-channel`, `--live-channel`).
- Fonts are bundled (`src/fonts/`: Inter and JetBrains Mono, OFL). No Google Fonts request, so the UI works offline on a Pi AP.
- `html.mode-armed`, `html.mode-live` and `html.mode-disconnected` shift the accent tokens and drive the barber-pole "armed rail".

## Build

The Dockerfile runs `npm ci && npm run build`, so the image ships a pre-built app. Dev compose files bind-mount the source and run `npm run dev` for HMR (`supervisord.dev.conf`). The desktop build (`host/desktop/scripts/build-resources.mjs`) builds the standalone output with webpack and rebuilds `better-sqlite3` for Electron's ABI.
