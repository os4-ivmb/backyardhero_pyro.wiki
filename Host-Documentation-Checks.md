# Host documentation checks

[Home](Home) · [App guide](App-Guide) · [Tester checklist](Testing-and-Reporting)

## Review of 14 December 2026

The reference is the `host/` working tree based on `b2b753c`, including changes made locally after that commit. The configuration and [desktop release](Host-Installer-Downloads) both say **0.40.8**. That number alone cannot identify all the features shown here. **Source preview** marks newer work, including local draft recovery, the wide Flash tab, archive downloads with media and signed Pi updates.

| Reviewed area | Evidence and scope |
| --- | --- |
| [Getting started](Getting-Started) | Created an empty show in a fresh local library, changed its name, saved it, unstaged it, refreshed, searched and reopened it. Checked that Loadout followed the selection. |
| [Inventory](UI-Inventory-Page) and [Editor](UI-Editor-Page) | Added Golden garden at $18 × 3, then added one copy to a timeline at 00:01. Verified the $54 inventory value, $18 plan cost and 00:13 duration. The larger [worked example](Example-Show-End-to-End) uses prepared records. |
| [App screens](App-Guide) | Captured 29 PNGs from the local Next.js app with sample records and no live telemetry. Desktop-width views and a 390-pixel browser viewport cover both layouts. |
| [Web app](Subsystem-Web-App) | Production build using webpack completed. All 53 tests in the web app’s Node test suite passed. |
| [Data transfer](Library-and-Cloud) | Downloaded SQLite and tar exports. Checked the database and archive manifest. Tested a restore using disposable records and confirmed that the same server could read the restored show. See the [retention issue](Subsystem-Database#backups). |
| [API](API-Reference) and [commands](Daemon-Command-Reference) | Matched 51 API route files and 40 generic command validators to the references. Checked the daemon’s additional internal commands separately. This checks coverage, not live execution of every endpoint. |
| [Installers](Host-Installer-Downloads) and [firmware](Firmware-Downloads) | Compared source versions with the desktop manifest and three product feeds. The source preview expects a trusted public key for newly signed releases. The checkout reviewed had an empty key, so it could not verify those releases. The three legacy firmware records have separately pinned digests. |

The walkthrough uses the local browser UI. Packaged desktop installs, a physical phone, Pi service changes, live devices, firmware transfers, external account pushes and support submissions were outside the hands-on checks. Their instructions follow the source or published release records. Older hardware pages and release notes describe their named revisions.

## Before the next release

1. Compare `host/config/systemcfg.json`, `host/desktop/package.json` and the [desktop manifest](https://backyard-hero.com/download/desktop/manifest.json). Test the packaged app and revisit each source-preview label before moving it into general instructions.
2. Run `npm test` from `host/byh_app/backyardhero`. Build with `npm run build -- --webpack` in a test checkout. Use separate data, configuration and runtime directories for a disposable library. Isolate the browser from any existing live status server.
3. Repeat [the first test](Getting-Started) with an empty library, then [Garden rehearsal](Example-Show-End-to-End) with sample data. Compare wide and narrow navigation before and after staging. Refresh affected screenshots in `images/app/` without including real names, locations, codes, paths or logs.
4. Compare `src/pages/api/`, `src/pages/api/system/cmd_daemon.js`, `src/util/sqldb.js` and `host/pythings/pc_daemon/pc_daemon.py` against the API, command and schema references. Check defaults, error responses and persistence as well as names.
5. Test backup and restore with different source and destination records. Count complete SQLite snapshots separately from temporary files. Check uploaded media and missing references in the archive.
6. Compare the three firmware feeds with the [source profiles](Firmware-Downloads#source-build-requirements). Review the installer and updater scripts alongside changes to the release workflows.
7. Follow the main paths from [Home](Home) and the sidebar. Check each relative link, heading fragment and image file, including case. Preview the changed pages on the wiki after publishing.
