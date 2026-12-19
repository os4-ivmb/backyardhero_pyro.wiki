# OpenPyroSchema (OPS)

[Bulk import](#bulk-import) · [Example](#worked-example) · [Field reference](#field-reference) · [Product types](OpenPyroSchema-Types) · [Timing](#timing-and-video) · [Search tags](#search-tags) · [Validation](#validation)

**Version 1 draft** · One `<slug>.ops.json` file describes one catalog product. The same file can carry its manufacturer, packaging, media, [3D preview](3D-Effect-JSON), shot profile and individual sections or shells. A pack or assortment sold as one unit gets one record.

The Contributor Hub supports full OPS records through **Pyro Library → Bulk import**. The host's **Import effect** still expects the value of `3d` by itself in a `.byh.json` file. Stock, prices paid, private notes, accounts, show cues, receiver assignments and firing commands stay outside OPS.

| File in this wiki | Purpose |
| --- | --- |
| [Item schema](ops/v1/item.schema.json) | Self-contained JSON Schema Draft 2020-12 for `*.ops.json` |
| [Manufacturer schema](ops/v1/manufacturer.schema.json) | Separate directory of reusable manufacturer records |
| [Blue Hour](ops/v1/examples/northstar-blue-hour-bh03.ops.json) · [Twin Lights](ops/v1/examples/northstar-twin-lights.ops.json) | A cake with two sections and a pack with two independent shell previews |
| [Northstar](ops/v1/examples/manufacturers/northstar.json) | Manufacturer shared by both examples |
| [Batch example](ops/v1/batch-example.json) | Both products in one array with the tags left for the importer to generate |

## Bulk import

1. Open **Contributor Hub → Pyro Library → Bulk import**. Choose a UTF-8 JSON file containing an array of product objects. A single `.ops.json` object and an object with an `items` array also work. The hub accepts up to 500 records and 16 MiB per file, with a 640 KiB limit per product.
2. Review the results. The server checks each row and shows a sample of the effects and palette. **Ready** rows can be published. Invalid rows show the field or rule to fix. Preview leaves the library unchanged.
3. Choose **Publish** to share the ready records with the library under your account. Each slug is unique across OPS contributors. The first valid row for a new slug wins. An identical retry is skipped. Changed data under an existing slug produces a conflict, even with a higher revision. Import never replaces a published record.
4. Search by product name, manufacturer, SKU, slug, effect or hex color. Open the product and choose **Download OPS** to save the complete record with its calculated tags. Use the fictional examples for preview only.

The cloud keeps the full record, including optional public media and shot data. Adding an item to inventory uses the existing BYH fields. Extra specifications and shot profiles stay in the library. Types the host cannot represent appear as `GENERIC` in inventory. The compact public index keeps the existing five columns.

## Complete and partial records

Every record needs `ops_version`, `slug`, `name` and `type`. A complete record also needs `manufacturer_sku`. Complete [artillery](OpenPyroSchema-Types#artillery-specifications) and [cake](OpenPyroSchema-Types#cake-specifications) records require the specifications for their family under `type_data`.

If the label or source catalog lacks these details, set `partial` to `true` and supply the fields you know. This relaxes the required SKU and product specifications. All supplied values still have to validate. Remove the flag once the record is complete. Use `UNKNOWN` for an unidentified family. For a known family outside the registry, use `OTHER` and include `type_data.source-label` even on a partial record.

```json
{
  "ops_version": 1,
  "partial": true,
  "slug": "northstar-blue-hour-bh03",
  "name": "Blue Hour",
  "type": "CAKE_200G"
}
```

## Worked example

The fictional **Blue Hour** cake comes 12 to a case. Each cake is one piece with three shots. Two blue shots share one animation block and the gold finale uses another. The profile stores three separate windows, which overlap as the sparks fade. The media URLs below are placeholders.

```json
{
  "ops_version": 1,
  "slug": "northstar-blue-hour-bh03",
  "revision": 1,
  "name": "Blue Hour",
  "manufacturer_id": "northstar",
  "manufacturer_name": "Northstar Fireworks",
  "manufacturer_sku": "BH03",
  "date_introduced": "2025",
  "description": "Two blue peonies followed by a gold peony with glitter.",
  "type": "CAKE_200G",
  "type_data": {
    "shot-count": 3,
    "min-shot-diam-inches": 1.25,
    "max-shot-diam-inches": 1.75,
    "pattern": "straight",
    "sections": [
      { "id": "blue", "name": "Blue pair", "duration_ms": 2300, "simulationRange": { "startId": "opening" } },
      { "id": "gold", "name": "Gold finish", "duration_ms": 3700, "simulationRange": { "startId": "finale" } }
    ]
  },
  "dimensions": {
    "type": "box",
    "dim_data": { "length": 150, "width": 90, "height": 130 },
    "weight_kg": 0.8
  },
  "packaging": { "case_pcs": 12, "pack_pcs": 1 },
  "fuse_type": "both",
  "duration_ms": 6000,
  "3d": {
    "version": 2,
    "timeline": [
      { "id": "opening", "at": 0, "style": "peony", "colors": ["#4294ff"], "multiFire": { "count": 2, "firePeriod": 1 } },
      { "id": "finale", "at": 2.3, "style": "peony", "colors": ["#ffcc44"], "finish": "glitter" }
    ]
  },
  "shot_timing": [
    [0, 3700, "#4294ff"],
    [1000, 4700, "#4294ff"],
    [2300, 6000, "#ffcc44"]
  ],
  "shot_timing_source": "3d",
  "effects": ["glitter", "peony"],
  "colors": ["#4294ff", "#ffcc44"],
  "tag_source": "3d",
  "images": ["https://example.org/northstar/bh03.jpg"],
  "yt_video_link": "https://www.youtube.com/watch?v=example0001",
  "video_start_ms": 5000,
  "video_3d_zero_ms": 5250,
  "source_urls": ["https://example.org/northstar/bh03"]
}
```

## Identity and manufacturers

Use a stable lowercase slug for each product in a library. A suggested starting point is `<manufacturer-id>-<item-name>`. Transliterate to ASCII, replace runs of punctuation or whitespace with one hyphen and trim edge hyphens. Use a brand or `unknown` prefix when the maker is missing. Use the SKU, edition or another stable suffix to resolve collisions. For example, `northstar-blue-hour-bh03` and `northstar-blue-hour-bh09` can share a display name.

- The stored `slug` is the ID. Keep it across corrections, name changes and new previews. Give a materially different product or pack its own slug. Never silently merge records with conflicting identities. A library must check uniqueness across files.
- `revision` counts edits of the same record, starting at 1. `ops_version` selects the file format. The nested `3d.version` selects the BYH visual format independently.
- A manufacturer directory contains `manufacturers/<id>.json`. The ID uses the same slug syntax and has its own namespace. Match `manufacturer_id` to the exact `id` of one manufacturer. Keep `manufacturer_name` on the product for offline readers. A standalone reader can display this snapshot even when the directory is missing.
- With only a name, omit the ID until the maker is identified. With only a consumer brand, use `brand`. When a directory name changes, refresh the displayed snapshot on the next edit and keep both IDs stable.

A manufacturer requires `ops_version`, `id` and `name`. It can also carry previous names and an HTTPS website.

```json
{
  "ops_version": 1,
  "id": "northstar",
  "name": "Northstar Fireworks",
  "aliases": ["Northstar Pyro"],
  "website": "https://example.org/northstar"
}
```

## Field reference

Use a UTF-8 JSON object with unique keys. Names and codes are case-sensitive. Omit unknown optional values. Use numeric zero only for a known zero, such as a video starting at the first frame. The two explicit null values are a shot's unknown color and a section's `afterId` before the first block.

| Field | Value | Meaning |
| --- | --- | --- |
| `ops_version` | integer `1` | Required format version. A reader that cannot interpret it should report the version and leave the file intact. |
| `slug` | string | Required product ID matching `^[a-z0-9]+(-[a-z0-9]+)*$`. Save as `<slug>.ops.json`. |
| `name`, `aliases` | nonblank string, array of strings | Required display name and optional alternate names for search. |
| `manufacturer_id`, `manufacturer_name` | slug, string | Reference and display snapshot. Supplying the ID requires the name. |
| `manufacturer_sku` | nonblank string | Manufacturer's product code, required on complete records. Preserve case, punctuation and leading zeros, as in `"001-TL"`. Different makers can use the same code. |
| `brand` | string | Brand printed on the label. It can differ from the manufacturer. |
| `partial` | boolean | Defaults to `false`. Use `true` for [incomplete records](#complete-and-partial-records). |
| `byh_library_id` | string | Optional opaque ID of the original BYH Pyro Library record. Preserve it separately from the slug. |
| `date_introduced` | string | `YYYY-MM-DD` or just `YYYY` if only the year is known. |
| `description` | string | Public product description. |
| `revision` | positive integer | Revision of this product record. |
| `type`, `type_data` | code, object | Required product family and its [permitted attributes](OpenPyroSchema-Types). Product-specific keys use hyphens, for example `"shot-count"`. |
| `dimensions` | object | Shape, measurements and weight of one sellable unit. See below. |
| `packaging` | object | `case_pcs` and/or `pack_pcs`, both positive integers. |
| `fuse_type` | string | One of `"e-match port"`, `"visco"` or `"both"` as labeled. Omit when unknown or inapplicable. |
| `duration_ms` | positive integer | Nominal duration of the item's performance in milliseconds. Omit for a pack without one shared duration. |
| `fuse_delay_ms`, `lift_delay_ms` | nonnegative integers | Optional catalog delays in milliseconds. Keep separate from duration, video alignment and animation parameters. |
| `3d` | object | A complete BYH v1 or v2 visual, embedded directly. |
| `shot_timing`, `shot_timing_source` | array of triples, string | Whole-item shot profile and optional origin. See [Timing and video](#timing-and-video). |
| `effects`, `colors`, `tag_source` | two arrays, string | Searchable effect terms and RGB palette with optional origin. See [Search tags](#search-tags). |
| `images` | array of HTTPS URLs | Product artwork or photos, cover first. Only include links intended for sharing. |
| `yt_video_link` | string | HTTPS YouTube watch or `youtu.be` link with an 11-character video ID. Strip playlist and time parameters. |
| `video_start_ms`, `video_3d_zero_ms` | nonnegative integers | Absolute positions in the linked video for profile zero and preview zero. |
| `source_urls` | array of HTTPS URLs | Public references for product details, such as a manufacturer listing. |

## Dimensions and counts

Use **millimeters** for `dim_data` and **kilograms** for `weight_kg`. The weight covers the complete sellable unit including its packaging. A cake's marketed gram class and its shipping weight describe different things.

| `dimensions.type` | Required `dim_data` | Example |
| --- | --- | --- |
| `box` | `length`, `width`, `height` | `{"type":"box","dim_data":{"length":150,"width":90,"height":130},"weight_kg":0.8}` |
| `cylinder` | `radius`, axial `length` | `{"type":"cylinder","dim_data":{"radius":25,"length":180}}` |

Every measurement must be positive. Supply the shape and all its measurements together. Weight can stand alone as `{"weight_kg":0.8}`. Measure the retail box for a boxed pack of cylinders.

| Question | Field | Example |
| --- | --- | --- |
| How many sellable units are in a shipping case? | `packaging.case_pcs` | 6 retail kits |
| How many individual pieces are in one sellable unit? | `packaging.pack_pcs` | 2 shells per kit, giving 12 shells per case |
| How many shells does the maker include in a pack? | `type_data.shell-per-pack` | 2 numbered shells, excluding accessories |
| How many cakes make up one compound? | `type_data.component-count` | 4 cakes in one connected product |
| How many shots does the product advertise? | `type_data.shot-count` | 48 shots across those cakes |

Count a single cake as one packaged piece regardless of its shot count. A preview may group shots or add visual layers. Keep the manufacturer's count independent of the number of blocks and profile rows.

## Timing and video

`shot_timing` uses the builder's [shot timestamp format](Database-Schema#firingprofile_shot_timestamps). Store a JSON array directly. Each row is `[start_ms, end_ms, color]`. Both times are nonnegative integer milliseconds relative to the item's zero. The color is `"#RRGGBB"` or `null`. Convert old two-element rows by appending `null`.

Sort by start time and preserve the order of ties. End must be at or after start. Simultaneous starts and overlapping windows are valid. A fade can continue past `duration_ms`. Leave the nominal duration unchanged. An absent profile means no recorded windows.

- `shot_timing_source` can be `video`, `3d`, `manufacturer` or `manual`. Supplying it requires a profile. For `3d`, include the whole-item visual and use the builder's `renderShotProfile` convention, from launch through the last fade. A subsequent manual edit changes the source to `manual`.
- `video_start_ms` is the point in the linked recording corresponding to profile time zero. It defaults to 0. `video_3d_zero_ms` is the position of visual time zero and defaults to `video_start_ms`. Both require a link. An explicit visual zero also requires `3d`.
- In Blue Hour the profile's 2,300 ms shot starts at **7,300 ms** in the video. The corresponding 2.3 s block appears at **7,550 ms** with the separate preview alignment. Changing the preview offset leaves the profile untouched.

## Embedded previews

Copy the JSON object from [3D effect JSON](3D-Effect-JSON) directly into `3d`. Preserve BYH field names, units and version. A visual has its own time base.

| BYH version | How timing works |
| --- | --- |
| [1](3D-Effect-JSON#version-1) | The root effect starts at zero. Each additional `stages[].at` is a **percentage** of duration. `previewSeconds` is a fallback. |
| [2](3D-Effect-JSON#version-2) | Each `timeline[].at` is **seconds** from visual zero. A block can produce several launches through `multiFire`. |

The builder uses v2 block times directly. Do not replay the profile on top of those launches. A v1 cake preview can use the saved profile for spacing. Keep both the profile and visual when exchanging the product.

A numbered shell may have its own `3d`. Sections can refer to a shared timeline or carry standalone previews. See [Parts of an item](OpenPyroSchema-Types#parts-of-an-item). A `.sections.byh.json` wrapper belongs in the section conversion step. It is invalid as an individual visual.

## Search tags

`type` identifies what a buyer gets. `effects` describes what they see or hear. A `CAKE_200G` and a `ROMAN_CANDLE` can both have `"peony"` in `effects`.

The hub computes both arrays whenever a visual is available, including when the file omits them. It replaces stale tags and sets `"tag_source": "3d"`. For hand-reviewed labels, including sound effects or colors missing from the animation, set `"tag_source": "manual"` to preserve both arrays. An explicit source requires both arrays. With no preview the importer keeps supplied tags and leaves missing fields absent.

1. Validate and normalize each BYH object using the [BYH defaults](3D-Effect-JSON). Visit the item, each inline section preview and each numbered shell preview. References to shared ranges add no new visuals. A `3d` source requires at least one preview.
2. For v1 visit the root and every stage. For v2 visit every timeline block. A repeated block contributes the same terms once. Visit `endBreak` recursively and treat `liftMine` as a child with style `mine`.
3. Collect `style`, `fountainType`, `finish` and `tailEffect`, skipping missing values and `none`. For a visible `tail` add `<value>_tail`, such as `gold_tail`. Normalize effect terms to lowercase ASCII with underscores between words. For example, `nishiki willow` becomes `nishiki_willow`.
4. Collect explicit hex values in `colors[]`, `fadeTo`, `tailColor` and `tailFadeTo`. Lowercase each hex string. Keep named trails such as gold in the effect list without inventing a hex value. Leave timeline label colors and photo colors out of the palette.
5. Remove duplicates and sort both arrays in ascending ASCII order. A manual effect term follows the same lowercase syntax. Validate colors case-insensitively as six hex digits prefixed by `#`.

For [Twin Lights](ops/v1/examples/northstar-twin-lights.ops.json), aggregating both shells gives `["peony","ring"]` and `["#4294ff","#ff3040","#ffffff"]`. The white comes from the blue peony's fade.

## Mapping existing BYH data

The compact Pyro Library index contains only summaries. For a conversion to OPS, use the full product record and, where available, the saved inventory profile. Existing BYH inventory sharing continues to publish only its standard fields.

| BYH source | OPS destination or conversion |
| --- | --- |
| Library `fw_name` or inventory `name` | `name`. Mint the slug once and keep a lookup. |
| Library `id` or `metadata.pyroLibraryId` | `byh_library_id`. A local inventory row ID is private to its database. |
| `metadata.manufacturer` or legacy `brand` | Map a known maker to `manufacturer_name` and look up its directory ID. Preserve an unverified label as `brand`. |
| `type` | Preserve [existing codes](OpenPyroSchema-Types#backyard-hero-compatibility). |
| `duration`, `lift_delay`, `fuse_delay` | Convert known seconds to milliseconds, rounding to the nearest millisecond. Omit legacy zero durations meaning unknown. Retain explicit zero delays. |
| `simulation3d` or `metadata.simulation3d` | `3d`. A missing custom render can stay absent. |
| `segments` or `metadata.segments` | `type_data.sections` in array order. Translate duration and `simulation3d` at each level. Preserve IDs and `simulationRange`. |
| `shells` or `metadata.pack_shell_data.shells` | `type_data.shells`. Preserve numbers, translate per-shell visuals and normalize effect names. |
| `inventoryFiringProfile.shot_timestamps` | Decode the stored JSON once into `shot_timing`. Preserve `null` colors and the recording's time origin. |
| `yt_url` or `youtube_link`, `youtube_link_start_sec` | `yt_video_link` and `video_start_ms`. Convert seconds to milliseconds. |
| `videoZeroMs` or `metadata.simulationVideo.offset` | Copy absolute `videoZeroMs` or add the signed offset in seconds × 1,000 to `video_start_ms` for the matching video. |
| Public `image` URL | First entry in `images`. Leave local uploads and paths out. |

## Validation

1. Validate the parsed file against [item.schema.json](ops/v1/item.schema.json) or [manufacturer.schema.json](ops/v1/manufacturer.schema.json) with a JSON Schema Draft 2020-12 validator. Enable `date` and `uri` format checks. The schemas resolve locally without fetching links. Unknown OPS fields are errors in v1.
2. Check the filename, slug uniqueness and manufacturer references within a collection. Check assortment links, shell numbering and count, section IDs and range order. Confirm the smallest cake shot diameter is at most the largest. A standalone reader should flag missing external records as unresolved and retain the original IDs.
3. Validate every `3d` with the [BYH effect validator](3D-Effect-JSON#checking-generated-files) for style-specific options, stage order, block IDs and launch limits. Check the profile's time ordering and regenerate derived tags before publishing. Report the field path for each error.

For example, `{"type":"box","dim_data":{"radius":25,"length":180}}` fails the dimensions schema. A window `[900,700,null]` passes the tuple shape but fails the time check. Two files with the same slug pass individually but conflict in one library.
