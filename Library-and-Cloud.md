# Back up or move your library

Open **Settings → Data** on the local host. Save any open edits first. Decide whether you want the entire library, a copy for the cloud editor or a single show for another app.

| Choice | Result |
| --- | --- |
| **Download database** | A SQLite file with shows, racks, inventory, profiles and receiver records. Uploaded audio and images stay behind. |
| **Download with media (.tar)** · source preview | One archive with the database, referenced local media and a missing-file report. |
| **Settings → Cloud** | A one-way push to a cloud account. No automatic return trip. |
| **Console → Export to app** | One staged show for the [Android hub app](Mobile-Hub-App), without audio. |
| **Loadout → Export PDF** | A printable plan. It cannot be imported as a show. |

![Settings Data card with both download options and a separate Choose database control](images/app/data.png)

## Make a backup

1. Select **Download database** for a library snapshot. If this build has **Download with media (.tar)**, choose it to include local files.
2. Find the dated download in your browser's downloads or the location you chose. Keep a second copy somewhere separate from the host.
3. For a .tar file, extract it into an empty folder. Look for **backyardhero.db** and **missing-media.json**. An empty list (`[]`) means no missing local references were reported. Check listed files on the original host before retiring it. External image links still need their original source.
4. Without the archive option, copy the original **uploads** folder separately. See [desktop locations](Host-Installer-Downloads#where-your-data-lives) and [container storage](Production-vs-Development-Mode). If someone manages the host for you, ask them for the media folder.

Keep backups private. Shows can include locations and authorization codes. The source preview removes cloud session and sync tracking tables from downloads. Treat older exports as potentially containing account data.

## Restore on another local host

**Import replaces the destination library.** It changes every show, rack, receiver, inventory item and firing profile on that host. It does not combine libraries. Keep your own downloaded copy. The [automatic backup cleanup](Subsystem-Database#backups) in the source preview can leave fewer than five usable snapshots.

1. Check that you are on the destination host. Finish edits, close other sessions and download a backup of that host first. Keep its media too.
2. If transferring media, copy the extracted `uploads/audio` and `uploads/images` into the corresponding folders under the destination's data directory. Preserve filenames. Resolve any name conflicts before replacing files.
3. In **Settings → Data**, select **Choose database**. Pick the **.db** file, extracting it first if necessary. The import limit is 200 MiB. Check the selected name in the confirmation.
4. If the name or destination is wrong, select **Cancel**. Otherwise choose **Import and reload** in the source preview. Older builds may ask for a restart. Follow the message on that build.
5. After reopening, check a familiar show, a stock quantity, an image and a track. Check your cloud account before the next push. Host preferences and browser drafts travel separately.

If import fails, keep both backups and the error text. See [database validation and automatic backups](Subsystem-Database#backups).

## Push to Cloud Builder

![Cloud sync sign-in card with empty email and password fields and Connect](images/app/cloud.png)

1. On a wide local screen open **Settings → Cloud**. Enter the cloud account details and choose **Connect**.
2. Check the account and choose **Push to cloud** only when you intend to send this library. The host sends inventory, profiles, receivers, shows, available show audio and racks. It does not upload a complete local image folder.
3. Read the completion report. Check warnings for missing audio and errors for individual records. In [Cloud Builder](https://cloud.backyard-hero.com/builder), use **Shows → Open** to check the result.
4. **Disconnect** removes the local connection. Copies already pushed remain in the cloud.

### Share the whole inventory

**Settings → Cloud → Upload entire inventory** shares complete items with the contributor hub, where anyone with a cloud account can copy them. This is separate from **Push to cloud**, which only fills your own cloud editor. Fuses are never uploaded.

- A firework needs its timing, a saved 3D preview and a YouTube video. Each section also needs a duration, and each shell in a pack needs a 3D preview.
- A DMX light needs named channels and at least one channel group in every mode.
- The dialog lists what is ready and what each incomplete item still needs before anything is sent.
- Photos are optional and stay on the device along with stock and cost.
- Repeating the upload skips unchanged items. An item you changed is added as a new entry, because entries cannot be edited.

While the host retains its sync mappings, repeat pushes can skip unchanged entries and update mapped rows. A restore can clear those mappings. Review existing cloud records before pushing again. Changes made online do not flow back through this screen.

[App guide](App-Guide) · [Settings](UI-Settings-Page) · [Sync implementation](Subsystem-Web-App#cloud-sync)
