# 3D effect JSON

[Block fields](#version-2) · [Breaks](#breaks) · [Rising effects](#rising-effects) · [Ground effects](#ground-effects) · [Worked example](#worked-example) · [Version 1](#version-1) · [Section sets](#section-sets) · [Validation](#checking-generated-files) · [Break styles](#break-styles)

Use **BYH JSON version 2** to describe one 3D preview. A single effect and a whole sequence use the same file format. Each object in `timeline` is a **block** that starts at a time you specify. The file controls the animation only. Importing it leaves show cues, device settings and saved shot profiles unchanged.

The [OpenPyroSchema draft](OpenPyroSchema) embeds this visual under `3d` alongside product details, media and a separate shot profile.

## A first effect

Save this complete file as `blue-peony.byh.json`.

```json
{
  "version": 2,
  "timeline": [
    { "at": 0, "style": "peony", "colors": ["#4294ff"] }
  ]
}
```

In **[Inventory](UI-Inventory-Page) → Edit item → 3D simulation**, choose **Import effect**. If the panel is hidden, turn on **Enable 3D previews in this browser** under **Settings → Show config**. The blue peony starts rising at 0 s and opens at 1.4 s. Use **Export JSON** to inspect the defaults the importer filled in. Choose **Save changes** to keep the preview on the item.

## Version 2

Write one JSON object with the number `2` in `version` and an array of **1–500 blocks** in `timeline`. Put the object directly in the file, without an `effect` or `simulation3d` wrapper. Inventory accepts `.json` files up to **512 KiB** and exports them with the suffix `.byh.json`.

The importer sorts blocks by `at`. Blocks can overlap or share a start time. A timeline allows **up to 2,000 launches**. Count each block once or use its `multiFire.count` when present. A nested `liftMine` or `endBreak` adds nothing to that total.

### Fields on every block

| Field | JSON type | Meaning and limits |
| --- | --- | --- |
| `at` | number, required | Start in seconds from the beginning of the preview, 0–3600. For a break this is the start of the lift. |
| `style` | string, required | One [break name](#break-styles), one [rising name](#rising-effects) or `"fountain"` for any [ground effect](#ground-effects). Use the exact lowercase spelling, including spaces. |
| `colors` | array of strings, required | 1–4 starting colors. Each is a `"#RRGGBB"` string with six hex digits, in either case. The first is the primary color. |
| `fadeTo` | string | One `"#RRGGBB"` target for the entire palette. Omit for no added fade. |
| `id` | string | Optional unique block ID matching `^[A-Za-z0-9_-]{1,80}$`. Keep it stable when editing a block referenced by an inventory section. |

Times can be fractional. Ranges include both endpoints unless stated otherwise. Write numbers and booleans without quotes. One invalid block can reject the whole file. The importer silently drops unknown or inapplicable fields, including those inside nested objects.

Each launch fades independently. The blend runs from 20% to 70% of the relevant animation. A comet fades during its lift, a crossette after it splits and a fountain over its run. A tail, lift mine and end break can each have their own fade.

### Choose the block shape

| What to draw | `style` | Required in addition to `at`, `style` and `colors` |
| --- | --- | --- |
| A [burst after a lift](#breaks) | Any [break style](#break-styles), e.g. `"peony"` | Nothing for a preset size. Supply `height` if `diameter` is `"original"`. |
| A [rising effect](#rising-effects) | `"mine"`, `"comet"`, `"crossette"`, `"pearl"` or `"girandola"` | `height` |
| A [ground effect](#ground-effects) | `"fountain"` | `height` and `duration` |

## Aerial placement and repetition

Breaks and rising effects accept these optional fields. Angles use the audience view. The preview adds any cue or rack tilt to the local direction.

| Field | Value and default | Meaning |
| --- | --- | --- |
| `angle` | Number, 0–180°, default `90` | Single launch direction. 90° is vertical, smaller angles point right and larger angles point left. |
| `elevation` | Number, 0–500 m, default `0` | Height of the starting point above the cue's base. |
| `multiFire` | Object, defaults to a single launch | Repeats this block using the angles below in place of `angle`. Each launch gets its own lift and any attached effects. |

### Fields inside `multiFire`

| Field | Value and default | Meaning |
| --- | --- | --- |
| `count` | Integer, required, 1–500 | Total launches, including the first. With `1` only `startAngle` is used. |
| `startAngle`, `endAngle` | Numbers, 0–180°, each defaults to `90` | Two endpoints. Use equal angles for a straight sequence. |
| `direction` | `"ltr"` or `"rtl"` | Left to right starts at the larger angle. Right to left starts at the smaller angle. Omit to follow the supplied endpoint order. |
| `firePeriod` | Number, 0–3600 s, default `0` | Time from the first lift to the last. Zero starts them all together. |

For `count > 1`, the preview spaces launches evenly between the two angles. Launch `i` starts at `at + i × firePeriod / (count − 1)`, counting from zero. The primary color cycles through `colors` in launch order. The [worked example](#worked-example) shows how the timing works.

## Breaks

A break rises, then opens into the selected [burst pattern](#break-styles). All fields below are optional unless a condition is given.

| Field | Value and default | Meaning |
| --- | --- | --- |
| `diameter` | Number from the preset table, default `1.75`, or `"original"` | Sets the scale and nominal height of the burst. A numeric preset overrides any supplied `height`. |
| `height` | Number, 1–500 m | Required with `"diameter": "original"` to preserve a custom height. |
| `liftDelay` | Number, 0–60 s, default `1.4` | Time from each lift to its break. Zero opens the burst immediately. |
| `decay` | Number, 0.01–100, default `1` | Divide the style's base duration by this value. A 2.3 s peony lasts 4.6 s at `0.5` or 1.15 s at `2`. Lift and spacing stay fixed. |
| `finish` | String, default `"none"` | Texture of the burst sparks. See [spark and trail options](#spark-and-trail-options) for choices and exceptions. |
| `tail` | `"none"` (default), `"gold"`, `"silver"` or `"color"` | Visible trail during the lift. |
| `tailColor`, `tailFadeTo` | `"#RRGGBB"` strings | Only for `"tail": "color"`. The trail starts at `tailColor` or `colors[0]` and optionally fades to `tailFadeTo`. |
| `tailEffect` | String, default `"none"` | [Texture](#spark-and-trail-options) of the rising trail. Choose a visible `tail` to see it. |
| `liftMine` | Object | Adds a spray at the start of each lift. Requires its own `height` (1–500 m) and `colors`. Accepts `fadeTo` and `finish`. It shares the parent launch time and direction. |

These are visual presets. The renderer uses the same sizes for a comet's `endBreak`, where they control spread only.

| `diameter` in inches | `0.5` | `1` | `1.25` | `1.75` | `2` | `3` |
| --- | --- | --- | --- | --- | --- | --- |
| Nominal height in meters | 15 | 30 | 39 | 54 | 66 | 90 |

### Spark and trail options

- **`finish`** accepts `"none"`, `"glitter"` (individual glints), `"strobe"` (repeated blinking) or `"crackle"` (clusters of flashes). Mines use the same choices. Ground sprays also accept `"fish"` (wandering sparks).
- The importer resets `finish` to `"none"` for `salute`, `titanium salute`, `multi salute`, `popcorn crackle`, `lace`, `smoke` and `lampare`. These breaks have a fixed finish.
- **`tailEffect`** accepts `"none"`, `"glitter"`, `"strobe"`, `"crackle"`, `"tiger"` (orange embers) or `"spinning"` (a coiling trail). Comets and crossettes use their own palette for the trail.

## Rising effects

Each of these blocks requires a numeric `height` of **1–500 m**. All support [aerial placement and repetition](#aerial-placement-and-repetition).

| `style` | Appearance | Additional options |
| --- | --- | --- |
| `mine` | A spray that rises all at once | `finish` |
| `comet` | One bright head with a continuous trail | `tailEffect`, `liftDuration`, `scrambler`, `endBreak` |
| `crossette` | A single comet that splits into four | `tailEffect` and `liftDelay` (0–60 s, default `1.4`) until the split. Zero splits immediately. |
| `pearl` | A point of color without a trail | None |
| `girandola` | A spinning wheel that climbs with two spiraling streams | None |

The importer also reads `"crosette"` as `"crossette"`. Use `"crossette shell"` for a break in which several comets split.

### Comet options

| Field | Value and default | Meaning |
| --- | --- | --- |
| `liftDuration` | Number, 0.01–60 s, default `1.4` | Time for the head to reach the tip of its path. |
| `scrambler` | Boolean, default `false` | Set to `true` for a wandering path that repeats on replay. |
| `endBreak` | Object, omitted for no burst | Opens at the comet's tip after `liftDuration`. Requires a [break `style`](#break-styles) and its own `colors`. Optional fields are a numeric preset `diameter`, `decay`, `finish` and `fadeTo`, with the same defaults as a break. |

The comet supplies the height, direction and timing. An `endBreak` has no independent launch and cannot use `"diameter": "original"`.

## Ground effects

Use `"style": "fountain"` for every ground effect. A ground block runs once at `at`. The importer drops `angle`, `elevation` and `multiFire` on these blocks.

| Field | Value and default | Meaning |
| --- | --- | --- |
| `height` | Number, required, 1–500 m | Visual height of the effect. |
| `duration` | Number, required, 0.01–3600 s | Total run time. |
| `fountainType` | String, default `"cone"` | Selects one of the shapes below. |
| `finish` | String, default `"none"` | [Spark texture](#spark-and-trail-options) for sprays. The other types always use `"none"`. |

| `fountainType` | Appearance | Accepts a spark finish |
| --- | --- | --- |
| `cone` | Broad, arching spray | Yes |
| `gerb` | Narrow vertical jet | Yes |
| `fan` | Three streams pointing left, up and right | Yes |
| `spinner` | Two rotating jets | Yes |
| `pulsing` | Spray that rises and falls in waves | Yes |
| `waterfall` | Hanging curtain of falling sparks | Yes |
| `wheel` | Spinning vertical circle | Yes |
| `ground bloom` | Low spinning spray | Yes |
| `flare` | Steady light at one point | No |
| `ground flash` | Single short flash | No |
| `ground strobe` | Repeated flashes at one point | No |
| `smoke plume` | Drifting puffs of smoke | No |
| `fireball` | One rising ball of flame | No |

## Worked example

This file layers a gold fountain, three blue peonies with lift mines and a comet that ends in a ring. The three blocks count as five launches toward the file limit.

```json
{
  "version": 2,
  "timeline": [
    {
      "id": "base",
      "at": 0,
      "style": "fountain",
      "fountainType": "gerb",
      "height": 8,
      "duration": 4,
      "colors": ["#ffc454"],
      "finish": "glitter"
    },
    {
      "id": "fan",
      "at": 1,
      "style": "peony",
      "colors": ["#4294ff"],
      "fadeTo": "#ffffff",
      "diameter": 2,
      "liftDelay": 1.4,
      "tail": "color",
      "tailColor": "#ffc454",
      "tailEffect": "strobe",
      "liftMine": { "height": 18, "colors": ["#ff354b"] },
      "multiFire": {
        "count": 3,
        "startAngle": 120,
        "endAngle": 60,
        "direction": "ltr",
        "firePeriod": 2
      }
    },
    {
      "id": "finale",
      "at": 4,
      "style": "comet",
      "height": 48,
      "colors": ["#ffc454"],
      "liftDuration": 1.5,
      "scrambler": true,
      "endBreak": { "style": "ring", "diameter": 1.25, "colors": ["#ff354b"] }
    }
  ]
}
```

| Preview time | What to check |
| --- | --- |
| 0–4 s | The gold jet runs continuously. |
| 1, 2, 3 s | The fan lifts at 120°, 90° and 60° from left to right. A red mine appears at each lift. |
| 2.4, 3.4, 4.4 s | Each blue peony opens 1.4 s after its lift and fades to white. |
| 4 and 5.5 s | The comet starts as the fountain ends. The red ring opens 1.5 s later, at the tip of the comet. |

## Version 1

Older files and automatic previews can describe one repeating visual with optional stages. The cue or item supplies the timing. A version 2 timeline supplies its own launch times and plays once even when a shot profile exists.

```json
{
  "version": 1,
  "style": "peony",
  "colors": ["#4294ff"],
  "height": 54,
  "shots": 6,
  "fanSize": 3,
  "fanSweep": 1,
  "previewSeconds": 12,
  "stages": [
    { "at": 75, "version": 1, "style": "willow", "colors": ["#ffc454"], "height": 66, "shots": 1 }
  ]
}
```

| Field | Version 1 rules |
| --- | --- |
| `version`, `style`, `colors` | Required. Use the number `1` and the same names and palette rules as version 2. |
| `height`, `shots` | Both required for every style. Height is 1–500 m. Shot count is an integer from 1 to 500. An existing shot profile supplies its own count and times. A single aerial shell uses one shot. |
| `fadeTo`, `finish`, `decay`, `scrambler` | Optional. Use the same color and finish choices. `decay` applies to breaks and `scrambler` to comets. |
| `tail`, `tailColor`, `tailFadeTo` | `tail` defaults to `"none"` and can take any version 2 `tail` or `tailEffect` value. A `"color"` tail can have its own start and fade colors. |
| `fountainType` | Same ground choices, default `"cone"`. A fountain uses the available duration, one shot and no tail. |
| `fanSize` | Integer, 1–12, default `1`. Groups the existing shots into fans of this width. |
| `fanSweep` | Number, 0–30 s, default `0`. Time for one pass. Zero groups the shots together. |
| `fanDirection` | For a positive sweep, use `"ltr"` (default) or `"rtl"` for one direction. `"alternate-ltr"` and `"alternate-rtl"` reverse each pass. `"inward"` moves from the edges to the center and `"outward"` from the center to the edges. |
| `previewSeconds` | Optional fallback duration at the root, greater than 0 and at most 600 s. |
| `stages` | Up to 15 additional visuals. Each repeats the required fields, including `"version": 1`, and adds `at` as a **percentage** strictly between 0 and 100. Starts must increase. Stages cannot nest. |

In the example, the willow replaces the peony at 75% of the preview. For a 12 s preview that is 9 s. In version 2, `"at": 75` would mean 75 seconds.

## Section sets

**Export section set** produces a separate `.sections.byh.json` format for an item already divided into sections. Its root contains `"version": 1` and a `sections` array. Each entry has an existing inventory section `id` and an `effect` containing a complete version 1 or version 2 object. Include every section ID from the item exactly once. Use the section IDs from `metadata.segments[]` here and keep block IDs inside `timeline`.

```json
{
  "version": 1,
  "sections": [
    {
      "id": "seg_intro",
      "effect": {
        "version": 2,
        "timeline": [{ "at": 0, "style": "mine", "height": 20, "colors": ["#ffc454"] }]
      }
    },
    {
      "id": "seg_finale",
      "effect": {
        "version": 2,
        "timeline": [{ "at": 0, "style": "ring", "colors": ["#4294ff"] }]
      }
    }
  ]
}
```

Replace the example IDs with the IDs from the item's export. **Import effect** combines the sections in inventory order into one timeline. A section preview starts its first block at zero and preserves the spacing between blocks.

## Checking generated files

The host's [effect reader](https://github.com/os4-ivmb/backyardhero_pyro/blob/main/host/byh_app/backyardhero/src/util/simulation/effects.js) exposes `validateEffect(object)` for a single visual, `validateEntry(block)` for one version 2 block and `readSectionSet(text, item)` for a section set. The first two return normalized objects or throw on invalid input. Compare their output with what you wrote to catch fields dropped for the selected style.

In [inventory metadata](Database-Schema#inventory_metadata), the effect object lives at `metadata.simulation3d` or `metadata.pack_shell_data.shells[].simulation3d` for a numbered shell. Older sections can have their own `metadata.segments[].simulation3d`. With a shared timeline, `simulationRange.startId` on a section points to its first block.

## Break styles

Use these exact strings in `style` on a break block or inside `endBreak`. The [effect catalog](https://github.com/os4-ivmb/backyardhero_pyro/blob/main/host/byh_app/backyardhero/src/util/simulation/catalog.js) also supplies the descriptions in **Effect legend**. Durations start when the burst opens and assume `decay` is `1`. The [renderer](https://github.com/os4-ivmb/backyardhero_pyro/blob/main/host/byh_app/backyardhero/src/util/simulation/scene.js) divides these times by `decay`.

### Flowers

| `style` | Appearance | Base duration (s) |
| --- | --- | --- |
| `peony` | Short, tapered streaks of color shoot outward in a round burst. | 2.3 |
| `dahlia` | Fewer, larger points travel farther apart and hold their color. | 2.6 |
| `chrysanthemum` | Fine spark trails trace every spoke of a round bloom. | 2.3 |
| `wave` | Fast metallic trails burn away to leave bare colored tips. | 2.3 |
| `cycas` | A few thick bright rays turn into large colored points. | 2.3 |
| `pistil` | A small contrasting sphere opens inside a larger sphere. | 2.3 |
| `diadem` | A tight, slow cluster hangs in the center of a trailing bloom. | 2.3 |
| `half and half` | Two differently colored hemispheres share a clean dividing line. | 2.3 |
| `color change` | The stars switch color together as the shell opens. | 2.3 |
| `ghost` | A band of changing color sweeps across the expanding sphere. | 2.3 |
| `spider` | Fast, straight spokes reach out from the center with very little droop. | 1.5 |
| `irregular` | Uneven speeds give the edge of the break a ragged outline. | 2.3 |

### Trails and cascades

| `style` | Appearance | Base duration (s) |
| --- | --- | --- |
| `willow` | Long, soft trails arch over and weep toward the ground. | 3.6 |
| `nishiki willow` | Fine glitter hangs in long, nearly vertical strands as the canopy fades. | 4.6 |
| `brocade` | A round canopy of bright, closely woven sparkling trails. | 3.3 |
| `crown` | The outer points of a broad, long-lived bloom bend down together. | 3.4 |
| `palm` | A handful of heavy, bright fronds arch over like palm branches. | 2.3 |
| `coconut` | A compact palm with more short, thick sprays that burn out quickly. | 2.3 |
| `horsetail` | A narrow bundle coasts up briefly, then pours down together. | 2.6 |
| `time rain` | Large, slow stars shed coarse, crackling sparks along their paths. | 3.8 |
| `falling leaves` | Light points flutter from side to side as they sink. | 4.4 |
| `parachute` | Widely spaced flares hang and sway as they descend slowly. | 5.2 |
| `mobiles` | Pairs of linked lights twirl slowly as they fall. | 4.5 |
| `jellyfish` | A domed cap of stars floats above a skirt of trailing tentacles. | 3.3 |

### Rings and patterns

| `style` | Appearance | Base duration (s) |
| --- | --- | --- |
| `ring` | A single circle of evenly spaced stars expands in one plane. | 2.3 |
| `ghost ring` | A dark gap travels around the circle, revealing a new color. | 2.3 |
| `half ring` | One open semicircle expands above the break. | 2.3 |
| `double half ring` | Two adjacent arches of stars open side by side. | 2.3 |
| `double ring` | Two parallel circles expand and separate. | 2.3 |
| `triple ring` | Three parallel circles spread out in a stack. | 2.3 |
| `concentric rings` | Two circles of different sizes expand in the same plane. | 2.3 |
| `barrel` | A stack of parallel circles forms a hollow cylinder. | 2.3 |
| `maltese ring` | Closely spaced rings outline a thick, rounded torus. | 2.3 |
| `atomic` | Three perpendicular hoops expand around the same center. | 2.3 |
| `saturn` | A tilted ring wraps around a smaller globe of stars. | 2.3 |
| `sunflower` | A ring of bright tips trails spokes toward the center. | 2.3 |
| `spiral` | A curling line of stars unwinds outward from the middle. | 2.3 |
| `heart` | Two round lobes taper to a point. | 2.3 |
| `smiley face` | A circular outline surrounds two eyes and a curved smile. | 2.3 |
| `star` | Colored points trace a five-pointed star. | 2.3 |
| `cube` | Twelve edges of light draw a box in depth. | 2.3 |
| `bowtie` | Two cones of stars open in opposite directions. | 2.3 |
| `bowtie rings` | Two rings spread apart on a shared horizontal axis. | 2.3 |
| `butterfly` | Two flared wings open with a pair of bright antennae. | 2.3 |
| `aniseed` | Groups of stars pull apart, each leaving a spray of fine gold threads. | 2.3 |
| `octopus` | Eight tightly grouped arms spread from a common center. | 2.3 |
| `stained glass` | Separate clusters form patches of contrasting color. | 2.3 |

### Moving stars

| `style` | Appearance | Base duration (s) |
| --- | --- | --- |
| `fish` | Stars swim away, making several independent turns with short trails. | 3.3 |
| `bees` | A restless swarm curls and buzzes around the break. | 2.3 |
| `go getters` | Each light accelerates away on a different heading. | 2.3 |
| `serpents` | Bright trailing stars corkscrew downward. | 2.3 |
| `farfalle` | A ring of spinning inserts casts paired sprays of sparks. | 2.3 |
| `whirls` | Small spinning sprays wander away from their original circle. | 2.3 |
| `ear` | A one-sided cone of stars sprays out of the break. | 2.3 |

### Split and multiple breaks

| `style` | Appearance | Base duration (s) |
| --- | --- | --- |
| `crossette shell` | Each outward-moving comet splits into four smaller branches. | 3.1 |
| `scattering` | After a dark interval, pairs of stars shoot in opposite directions. | 2.3 |
| `double break` | Two blooms open in succession at different heights. | 3.3 |
| `triple break` | Three successive blooms step through the air. | 3.9 |
| `shell of shells` | Small shells spread out, then bloom together across the sky. | 3.5 |
| `multi salute` | Scattered inserts flash in quick succession. | 1.8 |

### Flashes, spark textures and smoke

| `style` | Appearance | Base duration (s) |
| --- | --- | --- |
| `glitter` | Individual sparks flash once at different points behind the stars. | 2.3 |
| `strobe` | Each star blinks repeatedly on its own rhythm. | 2.3 |
| `crackle` | Small, sharp clusters of sparks pop across the spread. | 1.85 |
| `popcorn crackle` | Delayed bursts of crackle appear in distinct puffs. | 2.3 |
| `lace` | Gentle, delayed colored flashes leave delicate amber sparks. | 2.3 |
| `salute` | One brief white flash with a tinted halo. Sound is omitted. | 0.32 |
| `titanium salute` | A white flash scatters a dense spray of silver sparks. | 1.05 |
| `lampare` | A compact fireball rolls outward and dims to embers. | 1.35 |
| `smoke` | Colored puffs spread out and dissipate like a daylight shell. | 4.2 |
