# Loadout

The packing list for the field: what to bring and where each item goes. The tab is only in the navigation while a show is staged. The Receivers page header also links here.

![Show Loadout with Garden left assignments and Print, Wire Labels and Export PDF in the header](images/app/loadout.png)

## Review a plan

1. Choose **Console → Stage** on the correct card. Select **Loadout** and check the name under **Show Loadout**.
2. Compare the cards with [Editor → Target Grid](UI-Editor-Page#target-grid). In the sample, Garden left has four assigned slots and four marked **No item assigned**. Read the printed slot numbers because the upper row runs in reverse order.
3. Scroll to **Rack Loadouts**, **Shells**, **Items to Pack** and **Spatial Layout**. Sections depend on the data in the show. Empty rack and shell lists are normal for the practice show.
4. If an assignment is wrong, correct it in Editor, save and reopen Loadout. Check the preview before printing or exporting.

## What's on the page

For the staged show, top to bottom:

### Per-receiver cards

One card for each receiver (or Bilusocn zone) that has cues in the show:

- Header: label, ident and zone.
- A **numbered grid of cues**. Each cue shows:
  - The cue number.
  - The item: image thumbnail if there is one, name, type and duration.
  - For a **fused line** on one cue, the line's label and the step list, with each step's delay on the right.
  - *No item assigned* for an empty cue.

### Rack loadouts

For each rack in the show, a grid of its cells: the shell in each cell (pack + shell number), the receiver and cue that fires it, and the fuse runs. Each fuse shows its **total length**, worked out from the cell spacing and lead-in plus a 1" safety margin, so you can cut fuse in advance.

### Shells

The aerial shells to pack, grouped by shell pack, then shell number and description, with a `×count` for each.

### Items to pack

Cake and fountain cards show photo, name, type and **Count**. Counts include multiples and eligible items in lines. For a product divided into sections, the most-used section determines the number of whole pieces needed for those sections. One use each of two different sections can come from one piece.

### Spatial layout

The same `SpatialLayoutMap` the Editor uses, with the show's saved receiver positions and item locations.

## Export

- **Print**: opens the browser print dialog. A print stylesheet hides the app chrome and adds a "Generated on <date>" header.
- **Wire Labels** opens a separate print layout with a fold-over label for each assigned cue. Empty slots are skipped. If nothing is assigned, the app explains why there are no labels.
- **Export PDF**: builds an A4 portrait PDF in the browser with `html2canvas` + `jspdf`, section by section, so racks don't split across pages. It downloads as `<show_name>_loadout.pdf`.

The browser generates these outputs. Export a fresh copy after changing the plan.

## Mobile

The [phone layout](UI-Mobile-Web) uses stacked, collapsible cards. Use a wide screen for printing and export. That's handy for checking a cue while standing at a rack.

## When the page is hidden

The Loadout tab disappears when no show is staged, for example after you unstage or delete the staged show. If you were on it, the UI goes back to the Console.

## Implementation

- `src/components/receivers/ShowLoadout.jsx`: the page.
- `src/components/mobile/panels/MobileShowLoadout.jsx`: the mobile layout.
- `src/components/builder/SpatialLayoutMap.jsx`: the map, shared with the editor.
- `src/utils/shellUsageCounts.js`: shell counts per pack.
- `html2canvas` + `jspdf` for the PDF.
