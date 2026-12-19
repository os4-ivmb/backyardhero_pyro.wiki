# OpenPyroSchema product types

[OPS v1 draft](OpenPyroSchema) · [Artillery](#artillery-specifications) · [Cakes](#cake-specifications) · [Aerials](#individual-aerial-products-and-packs) · [Ground and display](#sprays-light-smoke-and-display-pieces) · [Novelties](#sound-sparklers-and-novelties) · [Sets and supplies](#sets-supplies-and-fallback-values) · [Parts](#parts-of-an-item)

Choose **one** `type` for the product as sold. Put its specific attributes in `type_data`. For a cake of 25 comet shots, use the cake's type and `"shot-count": 25`, with `"comet"` in the [effect tags](OpenPyroSchema#search-tags). Reserve `COMET` for a standalone comet. The 48 codes below describe catalog products. They imply no regulatory classification or equipment compatibility.

## Reading the tables

The [item schema](ops/v1/item.schema.json) accepts only the fields shown for the selected row. Complete records require a top-level `manufacturer_sku` and the applicable minimum fields below. See [partial records](OpenPyroSchema#complete-and-partial-records) for incomplete source data. Other attributes are optional except `type_data.source-label` for `OTHER`.

- **count** means a positive integer, **positive** means a number greater than zero, **boolean** means `true` or `false`, **hex** means `"#RRGGBB"` and **text** means a nonblank string.
- `shot-count` is the total printed for one product. `pattern` describes its advertised arrangement. `caliber-mm` is the manufacturer's nominal caliber in millimeters. Omit it for an unknown or mixed caliber. `class-g` is a marketing class in grams.
- `-m` and `-mm` indicate meters and millimeters. `burn-rate-sec-per-ft` preserves the existing BYH catalog unit, seconds per foot. Supply product specifications only from a known source. A simulated height or diameter is an artistic setting.
- `sections`, `shells` and `contents` are ordered arrays described under [Parts of an item](#parts-of-an-item).

## Artillery specifications

For `AERIAL_SHELL` and `SINGLE_SHOT_ARTILLERY`, include all five fields in `type_data`. Measurements describe one shell. The outer package has its own [dimensions](OpenPyroSchema#dimensions-and-counts).

| Required key | JSON value | Meaning |
| --- | --- | --- |
| `shell-diameter-inches` | positive integer | Nominal diameter of one shell in whole inches |
| `shell-per-pack` | positive integer | Number of shells supplied in one retail pack, or 1 for an individual shell |
| `shell-height-inches` | positive integer | Physical height of the shell in whole inches |
| `shell-type` | `"canister"` or `"ball"` | Shell shape |
| `shell-breaks` | positive integer | Number of breaks per shell, independent of pack count |

For example, the [Twin Lights pack](ops/v1/examples/northstar-twin-lights.ops.json) has `manufacturer_sku` of `"001-TL"` and the following specifications.

```json
{
  "shell-diameter-inches": 2,
  "shell-per-pack": 2,
  "shell-height-inches": 5,
  "shell-type": "canister",
  "shell-breaks": 1
}
```

Use whole-inch fields only when the manufacturer supplies a whole-inch size. For a fractional dimension such as 1.75 inches, preserve it as `"caliber-mm": 44.45` for diameter or use `shell-height-mm` for height. Omit the affected integer field and mark the item `"partial": true`. Do not round to the nearest inch. If shells differ within a pack, keep the shared values, mark the item partial and describe the differences in the [numbered entries](#numbered-shells).

## Cake specifications

For `CAKE`, `CAKE_200G`, `CAKE_350G`, `CAKE_500G`, `CAKE_FOUNTAIN`, `COMPOUND_CAKE` and `CAKE_SLICE`, include these three fields in `type_data`.

| Required key | JSON value | Meaning |
| --- | --- | --- |
| `shot-count` | positive integer | Advertised total for the entire cake or compound |
| `min-shot-diam-inches` | positive number | Smallest advertised shot diameter, in inches |
| `max-shot-diam-inches` | positive number | Largest advertised shot diameter, in inches |

Decimal diameters are valid. The minimum must be less than or equal to the maximum. Use the same value twice for a single size. For a compound, take the range across all component cakes. The [Blue Hour example](ops/v1/examples/northstar-blue-hour-bh03.ops.json) uses two sizes.

```json
{
  "shot-count": 3,
  "min-shot-diam-inches": 1.25,
  "max-shot-diam-inches": 1.75
}
```

## Cakes and repeated effects

| `type` | Choose this for | Allowed `type_data` fields |
| --- | --- | --- |
| `CAKE_200G` · `CAKE_350G` · `CAKE_500G` | Cake sold under the named weight class. The class alone gives no measured weight. | `shot-count` (count), `min-shot-diam-inches` (positive), `max-shot-diam-inches` (positive), `pattern` (`straight`, `fan`, `z`, `w`, `v`, `mixed`), `sections` |
| `CAKE` | Battery or multishot cake of another or unspecified class. | `shot-count` (count), `min-shot-diam-inches` (positive), `max-shot-diam-inches` (positive), `pattern` (`straight`, `fan`, `z`, `w`, `v`, `mixed`), `sections`, `class-g` (positive) |
| `COMPOUND_CAKE` | Several cakes sold as a single sequence. | `component-count` (count), `shot-count` (count), `min-shot-diam-inches` (positive), `max-shot-diam-inches` (positive), `pattern` (`straight`, `fan`, `z`, `w`, `v`, `mixed`), `sections` |
| `CAKE_SLICE` | A separately sold row or slice. | `shot-count` (count), `min-shot-diam-inches` (positive), `max-shot-diam-inches` (positive), `pattern` (`straight`, `fan`, `z`, `w`, `v`, `mixed`), `sections` |
| `CAKE_FOUNTAIN` | Fountain cake or an existing BYH record using this broad label. | `shot-count` (count), `min-shot-diam-inches` (positive), `max-shot-diam-inches` (positive), `pattern` (`straight`, `fan`, `z`, `w`, `v`, `mixed`), `sections`, `spray-count` (count) |
| `COMBINATION` | Mixed device families in a single sequence, such as a fountain and a battery. | `shot-count` (count), `min-shot-diam-inches` (positive), `max-shot-diam-inches` (positive), `pattern` (`straight`, `fan`, `z`, `w`, `v`, `mixed`), `sections`, `component-count` (count) |
| `ROMAN_CANDLE` | Successive effects from a candle or a bundle of candles. | `shot-count` (count), `candle-count` (count), `caliber-mm` (positive) |
| `MISSILE_BATTERY` | A grouped missile product, including a Saturn missile battery. | `shot-count` (count), `pattern` (`straight`, `fan`, `z`, `w`, `v`, `mixed`) |

## Individual aerial products and packs

| `type` | Choose this for | Allowed `type_data` fields |
| --- | --- | --- |
| `AERIAL_SHELL` | One shell or a numbered pack, including reloadable kits. | `shell-diameter-inches` (integer), `shell-per-pack` (count), `shell-height-inches` (integer), `shell-type` (`canister`, `ball`), `shell-breaks` (count), `caliber-mm` (positive), `shell-height-mm` (positive), `payload` (`color`, `report`, `shell_of_shells`, `mixed`), `shells`, `reloadable-kit` (boolean) |
| `SINGLE_SHOT_ARTILLERY` | A preloaded, single-use shell product. | `shell-diameter-inches` (integer), `shell-per-pack` (count), `shell-height-inches` (integer), `shell-type` (`canister`, `ball`), `shell-breaks` (count), `caliber-mm` (positive), `shell-height-mm` (positive), `form` (`shell`, `mine_and_shell`, `report`) |
| `SINGLE_SHOT` | A shot tube or one-shot product without a more specific family. | `caliber-mm` (positive), `effect-label` (text) |
| `MINE` | A mine as the primary product. | `caliber-mm` (positive), `form` (`tube`, `bag`, `shell`, `preloaded`, `confetti`, `streamer`), `reloadable-kit` (boolean) |
| `COMET` | A standalone comet. | `caliber-mm` (positive), `form` (`standard`, `crossette`, `pearl`) |
| `ROCKET` | A rocket sold individually or in a pack. | `form` (`sky`, `bottle`, `mini`, `line`) |
| `MISSILE` | An individual missile. | `stabilization` (`fin`, `spin`) |
| `AERIAL_SPINNER` | Flying spinner, including a helicopter. | `form` (`spinner`, `helicopter`) |
| `GIRANDOLA` | Rising wheel, also called an aerial wheel. | `stage-count` (count) |
| `PARACHUTE` | A parachute product. | `parachute-count` (count), `display` (`day`, `night`, `both`) |
| `WATER_EFFECT` | A product identified as an aquatic effect. | `form` (`shell`, `mine`, `fountain`, `other`) |

## Sprays, light, smoke and display pieces

| `type` | Choose this for | Allowed `type_data` fields |
| --- | --- | --- |
| `FOUNTAIN` | Individual fountain, including volcanoes. | `form` (`cone`, `cylinder`, `fan`, `ice`, `pulsing`, `other`), `reloadable-kit` (boolean) |
| `GERB` | A narrow spark jet. | `spray-height-m` (positive) |
| `WATERFALL` | A curtain or cascade of sparks. | `span-m` (positive), `drop-m` (positive) |
| `WHEEL` | A rotating display wheel. | `form` (`wheel`, `saxon`), `stage-count` (count) |
| `GROUND_SPINNER` | A spinner that stays low, including ground blooms. | `form` (`bloom`, `jumping`, `standard`) |
| `GROUND_MOVER` | Mobile ground novelty. | `form` (`chaser`, `vehicle`, `jumping`, `nezumi_hanabi`, `other`) |
| `LANCE` | An individual display lance. | `light-color` (hex) |
| `SET_PIECE` | A complete sign, image or other display piece. | `motif` (text), `animated` (boolean) |
| `FLARE` | An illumination flare, torch or Bengal light. | `form` (`flare`, `torch`, `bengal_flame`, `bengal_stick`, `bengal_match`) |
| `FLAME_POT` | A flame effect. | `form` (`pot`, `column`, `fireball`) |
| `STROBE` | A flasher or strobe pot. | `form` (`pot`, `pellet`, `other`) |
| `SMOKE` | A smoke article. | `form` (`ball`, `tube`, `cartridge`, `flare`, `gerb`, `other`), `color-changes` (count) |
| `LANTERN` | A lantern listed as a display product. | `form` (`sky`, `floating`, `stationary`) |
| `STAGE_EFFECT` | Specialty stage effects that lack a more specific family above. | `form` (`airburst`, `flash_pot`, `flash_curtain`, `spark_effect`, `simulator`, `other`), `label` (text) |

## Sound, sparklers and novelties

| `type` | Choose this for | Allowed `type_data` fields |
| --- | --- | --- |
| `FIRECRACKER` | Individual cracker, banger, strip or roll. | `form` (`single`, `string`, `roll`, `jumping`, `double`, `flash`, `double_flash`), `report-count` (count) |
| `GROUND_REPORT` | A stand-alone sound effect. | `report-count` (count) |
| `CRACKLING_DEVICE` | A product sold for its crackle. | `form` (`ball`, `strip`, `tube`, `granules`) |
| `SPARKLER` | Handheld or fixed sparkler. | `form` (`wire`, `dipped_stick`, `flitter`, `senko_hanabi`, `other`), `handheld` (boolean) |
| `SNAKE` | A growing snake or serpent novelty. | `pellet-count` (count) |
| `SNAPPER` | A snap or throwdown. | `form` (`throwdown`, `pull_apart`) |
| `PARTY_POPPER` | Party and table novelties. | `form` (`popper`, `table_bomb`, `christmas_cracker`), `fill` (`confetti`, `streamer`, `mixed`, `other`) |
| `NOVELTY` | Other novelty devices such as novelty matches or shaped items. | `label` (text), `theme` (text) |

## Sets, supplies and fallback values

| `type` | Choose this for | Allowed `type_data` fields |
| --- | --- | --- |
| `ASSORTMENT` | Different products packaged together for independent use. | `contents` |
| `FUSE` | A separately cataloged length of fuse. | `variety` (text), `length-mm` (positive), `color` (hex), `burn-rate-sec-per-ft` (positive) |
| `GENERIC` | A deliberately generic BYH library entry. | `label` (text) |
| `UNKNOWN` | The source does not identify the family. | `source-label` (text) |
| `OTHER` | Known family outside the registry. Keep its original label. | `source-label` (text) |

## Parts of an item

### Sections

Use `type_data.sections` for a product with named parts in one sequence. Keep array order and a stable, unique `id` for each section. IDs match `^[A-Za-z0-9_-]{1,80}$`. A section may carry a `name`, positive `duration_ms`, timeline label `color` in hex and one of the following visual representations.

- **Shared timeline.** A section's `simulationRange.startId` identifies its first block in the parent v2 timeline. The next section's boundary ends this one. The last runs to the end. An empty section uses `{"afterId":"block-id"}` or `{"afterId":null}` at the beginning. These names match BYH. Resolve IDs against blocks in ascending `at` order, preserving ties. Each boundary must follow or equal the last. Empty sections consume no blocks. See [Blue Hour](ops/v1/examples/northstar-blue-hour-bh03.ops.json).
- **Standalone preview.** Embed a complete `3d` object on the section, with its own local zero. To convert a [BYH section set](3D-Effect-JSON#section-sets), match each `sections[].id` and copy its `effect` to the corresponding section's `3d`. Preserve item section names and durations separately. Reject unknown IDs.

A section can omit its visual entirely. If explicit ranges are used to partition a timeline, resolve the whole partition before export so each block belongs to one section. A section cannot carry both a range and an inline preview.

### Numbered shells

Use `type_data.shells` for a pack sold as `AERIAL_SHELL`. Each entry requires `number`, starting at 1 and increasing by one in array order. Optional fields are `description`, `colors`, `effects` and `3d`. Use the [OPS tag conventions](OpenPyroSchema#search-tags) for colors and effects. A shell's own preview takes precedence over the product's default preview. Keep a numbered placeholder when an individual description is unknown. If supplied alongside the array, `shell-per-pack` must equal its length.

The [Twin Lights example](ops/v1/examples/northstar-twin-lights.ops.json) embeds a v1 visual for shell 1 and a v2 visual for shell 2. The pack has no assumed playback order.

### Assortments

Use `type_data.contents` for independently usable products sold together. Each row requires a positive `quantity` and a product `slug`, a display `name` or both. Resolve slugs within the library. Names support uncataloged contents. Reject circular references. This example lists two cakes and one retail shell pack.

```json
{
  "ops_version": 1,
  "slug": "northstar-evening-set",
  "name": "Evening Set",
  "manufacturer_id": "northstar",
  "manufacturer_name": "Northstar Fireworks",
  "manufacturer_sku": "ES01",
  "type": "ASSORTMENT",
  "type_data": {
    "contents": [
      { "slug": "northstar-blue-hour-bh03", "quantity": 2 },
      { "slug": "northstar-twin-lights", "quantity": 1 }
    ]
  }
}
```

## Backyard Hero compatibility

OPS retains the current inventory and Pyro Library product codes verbatim.

| BYH group | Existing codes |
| --- | --- |
| Multishot | `CAKE_FOUNTAIN`, `CAKE_200G`, `CAKE_350G`, `CAKE_500G`, `COMPOUND_CAKE`, `GENERIC` |
| Single shot | `SINGLE_SHOT`, `SINGLE_SHOT_ARTILLERY`, `COMET`, `MINE` |
| Artillery and fuse | `AERIAL_SHELL`, `FUSE` |
| Unidentified catalog entry | `UNKNOWN`, which the current BYH inventory importer displays as `GENERIC` |

The remaining codes extend the draft vocabulary. The hub preserves them in OPS downloads and displays the original type. The inventory copy uses `GENERIC` for unsupported families. Some older catalog rows used `CAKE_FOUNTAIN` for slices, gerbs or girandolas, and `AERIAL_SHELL` for comets, mines or missiles. Keep the source code unless a label or another source confirms a more precise family. Fused lines and rack selections describe show arrangements and have no product code here.

## Sources and coverage

The product names draw on several overlapping lists. OPS groups variants under a common product type where their fields are similar. For an unlisted regional name, record the source label under `OTHER` until it can be mapped.

- The U.S. Department of Transportation's [consumer device tables for APA 87-1A](https://www.phmsa.dot.gov/sites/phmsa.dot.gov/files/2022-06/Fireworks%20APA%2087-1%20A.pdf) cover consumer items, novelty devices, kits and combinations. Its [display tables for APA 87-1B](https://www.phmsa.dot.gov/sites/phmsa.dot.gov/files/2022-06/Fireworks-APA-87-1B.pdf) distinguish display shells, mines and ground pieces.
- [ISO 25947-5:2017, scope](https://www.iso.org/standard/65069.html) provides international names for families such as batteries, compounds, Bengal lights, spinners and table novelties.
- [Natural Resources Canada, Display Fireworks Manual, sections 2.3–2.4](https://natural-resources.canada.ca/minerals-mining/explosives-fireworks-ammunition/explosives/display-fireworks-manual-2010) describes multishot products, sprays, waterfalls and lancework. The [APA 87-1C device tables](https://www.phmsa.dot.gov/sites/phmsa.dot.gov/files/2022-06/Fireworks%20APA%2087-1%20C.pdf) inform the stage and special-effect terms.
