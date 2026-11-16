# UI: Loadout page

The packing list for the field: what to bring and where each item goes. The tab is only in the navigation while a show is staged. The Receivers page header also links here.

> 📷 *Screenshot placeholder: the Loadout view with one card per receiver, listing items per cue, rack loadouts, and the spatial map.*

## What's on the page

For the staged show, top to bottom:

### Per-receiver cards

One card for each receiver (or Bilusocn zone) that has cues in the show:

- Header: label, ident and zone.
- A **2×4 grid of cues**. Each cue shows:
  - The cue number.
  - The item: image thumbnail if there is one, name, type and duration.
  - For a **fused line** on one cue, the line's label and the step list, with each step's delay on the right.
  - *No item assigned* for an empty cue.

### Rack loadouts

For each rack in the show, a grid of its cells: the shell in each cell (pack + shell number), the receiver and cue that fires it, and the fuse runs. Each fuse shows its **total length**, worked out from the cell spacing and lead-in plus a 1" safety margin, so you can cut fuse in advance.

### Shells

The aerial shells to pack, grouped by shell pack, then shell number and description, with a `×count` for each.

### Items to pack

Cakes and fountain cakes only, as a card grid with photo, name, type and **Count**.

### Spatial layout

The same `SpatialLayoutMap` the Editor uses, with the show's saved receiver positions and item locations.

## Export

- **Print**: opens the browser print dialog. A print stylesheet hides the app chrome and adds a "Generated on <date>" header.
- **Export PDF**: builds an A4 portrait PDF in the browser with `html2canvas` + `jspdf`, section by section, so racks don't split across pages. It downloads as `<show_name>_loadout.pdf`.

Both run entirely in the browser; nothing is uploaded.

## Mobile

On a phone, `MobileShowLoadout` shows the same data as stacked, collapsible cards. That's handy for checking a cue while standing at a rack.

## When the page is hidden

The Loadout tab disappears when no show is staged, for example after you unstage or delete the staged show. If you were on it, the UI goes back to the Console.

## Implementation

- `src/components/receivers/ShowLoadout.jsx`: the page.
- `src/components/mobile/panels/MobileShowLoadout.jsx`: the mobile layout.
- `src/components/builder/SpatialLayoutMap.jsx`: the map, shared with the editor.
- `src/utils/shellUsageCounts.js`: shell counts per pack.
- `html2canvas` + `jspdf` for the PDF.
