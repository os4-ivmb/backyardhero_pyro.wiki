# Inventory

[App guide](App-Guide) · [Editor](UI-Editor-Page) · [Loadout](UI-Loadout-Page)

Use the top-level **Inventory** tab to manage the library shared by your shows. The **Inventory** tab inside Editor lets you place items from this library into the current plan.

![Inventory showing five sample Multishot rows, quantities, prices, category tabs and total value](images/app/inventory.png)

## Add a practice item

Use a test library. This example adds one reusable record and does not need an open show.

1. Select **Add item** at the top right. Set **Type** to **200G Cake**. The fields change with the type.
2. Enter **Golden garden** for **Name**, **3** for **Quantity available** and **18** for **Unit cost**. Leave the optional image blank.
3. Scroll **inside the form**. Enter **12** for **Duration (seconds)**. Leave the optional video fields empty.
4. Choose **Add item** at the bottom. Under **Multishot**, find **Golden garden** and check the quantity and price. This item contributes $54 to total value.

![Add item dialog with the sample name, quantity and unit cost filled in](images/app/add-item.png)

## Find or edit a record

- Choose **Multishot**, **Artillery** or **Fuse**. Select a sortable column heading to change the order. If a cake seems missing, clear **Hide out of stock**. The filter is remembered by the browser and leaves shells and fuse visible.
- Use the pencil marked **Edit item**, change the fields, then select **Save changes**. A blank cost means unknown. Review any affected plans in Editor, especially before deleting a record. Show references are not protected by a database foreign key.
- **Timeline colour** changes the default appearance. **Reset** returns to the type color. For **Image**, paste a URL or choose **Upload** on a local host. A remote URL still depends on its original source.
- Under **3D simulation**, choose **Import effect** to load a preview or **Export JSON** to save a copy. The [3D effect JSON reference](3D-Effect-JSON) includes a sample file, field limits and the full list of effects.
- To bring stock from the catalog, choose **Import**. Expand the filters, search by name, brand or description, check the desired rows, then verify the count on **Import … Item(s)**. **Refresh Catalog** needs network access and the host crawler. This is separate from [importing a show](UI-Console-Page#importing-a-show).

## DMX device types

Under **Inventory → DMX**, choose **Import from library** or **Add device type**. Save the channel map once per model. Assign each physical light its own name and start address in **Receivers**. See [Set up DMX lights](UI-DMX-Setup) for a 19-channel moving head with separate colors for the center and arms.

## Sections, packs and profiles

| Feature | Use it for |
| --- | --- |
| **Break down into sections** | Give a cake, fountain or compound ordered sections with their own names, durations and colors. When different sections of one product appear in a plan, check the whole-piece count in Loadout. |
| Shell pack editor | Review the individual shells on an Artillery record. Paste descriptions and use **Parse and Create Shells**. Review the entries before saving. The local parser is available without a cloud key. **Use AI Parser** sends the descriptions for processing and needs a configured host. |
| **Generate shot profile** / **View shot profile** | Analyze an item's linked video, then review the shot windows and colors that appear on the timeline. Video processing requires the host tools and network access. |
| **Estimate lift delay from video** | For a shell with a video, inspect the proposed value. Only a saved change updates the record. |
| **Batch tools → Start batch** | Reprocess eligible profiles together. Review the options and scope before starting. |

**Stock and show cost are separate.** Placing an item on a timeline does not deduct it from the library. Read the **Update inventory** preview when [archiving a show](UI-Console-Page#show-details-and-archive). Un-archiving does not restore stock.

## Technical notes

`InventoryManager.jsx` owns the form and `InventoryList.jsx` owns the table. `metadata.segments` holds ordered sections and `metadata.pack_shell_data.shells` holds a pack's entries. A firing profile has a separate `inventoryFiringProfile` row. See [Schema](Database-Schema#inventory_metadata), [Inventory API](API-Reference#inventory) and [backup options](Library-and-Cloud).
