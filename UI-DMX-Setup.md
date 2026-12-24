# Set up DMX lights

[App guide](App-Guide) · [Inventory](UI-Inventory-Page) · [Receivers](UI-Receivers-Page) · [Editor](UI-Editor-Page) · [Manual](UI-Manual-Fire-Page)

This walkthrough puts a **two-second blue look** on the center ball of a KTV Laser Light RGBW. The arms have their own color controls. You can build the whole example in the local desktop app with the lights disconnected.

![KTV fixture diagram showing center RGBW on channels 7–10, both arms on 11–14, ring controls on 17–18 and start address 1 on the base](images/app/dmx-map.png)

**Source preview** — use a build with **Inventory → DMX**. The UI illustrations follow the desktop forms and a saved KTV profile. Check the channel chart for your exact model and mode before using it with a light.

| Where | What you save | Example |
| --- | --- | --- |
| **Inventory → DMX** | A **device type** describes the channels for one model. | KTV Laser Light RGBW, Main, 19 channels |
| **Receivers** | A **fixture** is one light on a receiver at a specific start address. | RX303, Laser Light RGBW, addresses 1–19 |
| **Editor** | A **look** tells one or more groups on that light what to do and when. | Center Ball Color, blue from 00:05 to 00:07 |

## 1. Find or create the device type

Open the top-level **Inventory** tab and choose **DMX**. If your model is already listed, select its row to check the mode and groups. You only need one device type for two identical lights. **On receivers** shows where it's already in use.

![Inventory with the DMX tab selected, the KTV moving head and buttons to import or add a device type](images/app/dmx-inventory.png)

- **Import from library** lets you start with an existing profile. Check the channel order against your manual before saving it.
- **Add device type** starts with a four-channel example. For this light, enter **KTV** for Manufacturer, **Laser Light RGBW** for Model and **Moving head** for Kind. Set **Mode name** to **Main** and **Channels** to **19**. Replace the first four example rows too.

If the manual lists several channel counts, choose the one set on the light. **Add mode** copies the current mode so you can give the next one a different name and channel map.

## 2. Map the channels

Read the manual's table from channel 1 down. Each channel takes a value from **0 to 255**. **Name** is the label you'll recognize. **What it does** tells the app how to group the controls. **At rest** is the value to return to when the fixture is released. This profile uses 0 throughout. Check each resting value on your own model.

| Ch | Name on this light | What it does |
| --- | --- | --- |
| 1–2 | Pan Position, Pan Speed | Pan, Movement speed |
| 3–4 | Arm 1 Tilt, Arm 2 Tilt | Tilt for each arm |
| 5–6 | Master Dimmer, Beam Strobe | Dimmer, Strobe |
| 7–10 | Center Ball | Red, Green, Blue, White in that order |
| 11–14 | Arms | Red, Green, Blue, White in that order |
| 15–16 | Red Laser, Green Laser | Red, Green |
| 17–19 | LED Ring Mode, LED Ring Effect Speed, Operating Mode | Other, Movement speed, Other |

The **Ch** column always starts at 1. A light's **start address** comes later. Channel 9 is center blue on both lights, even when the second light starts at address 20.

## 3. Give the center and arms separate color controls

Choose **Suggest groups** after setting the channel roles. It replaces the current groups, so do this before customizing them. If you're reviewing a finished profile, expand its groups instead.

1. Open **Color 1**. Name it **Center Ball Color** and choose **Color** for Type. Set Red, Green, Blue and White to **7, 8, 9 and 10**. Leave Amber and UV at **None**.
2. Under **Also opens**, check for **5 Master Dimmer** at **255**. If it's missing, choose **+ Add channel to open**. With the dimmer closed, the ball can stay dark even when blue is at full.
3. Rename **Color 2** to **Arms Color**. Use **11, 12, 13 and 14** in the same order and the same dimmer setting.
4. Check **Color 3**. In this profile it controls the lasers on channels **15 and 16**. Name it **Laser Color** so it's easy to recognize. Leave it out of the blue look.

![The expanded Center Ball Color group maps RGBW to channels 7–10 and opens Master Dimmer on channel 5 at 255](images/app/dmx-groups.png)

**Skip Identify on this fixture.** It requests full output from every color group for two seconds. That includes **Laser Color** in this profile. **Test on a light** also sends live values as you move sliders. Neither control is needed for this walkthrough.

### Optional practice with channel ranges

Channel 17 is an example of **Ranges**. Select the range link on the **LED Ring Mode** row. Use **+ Add range** and choose **One setting** for each band. This profile labels 0–12 **Off**, 13–75 **7 Fixed Color** and 76–255 **20 Animated Effects**.

To make these settings selectable in a look, choose **Add group**, name it **LED Ring**, select **Choice** and pick channel **17**. **Use the channel's ranges** fills the choices with the first value of each band.

![Channel 17 ranges at left and the matching LED Ring choices with values 0, 13 and 76 at right](images/app/dmx-ranges.png)

### Save the profile

Choose **Save device type** even if you skipped the ranges. Check that **Main** appears in the **Modes** column. The example profile also has custom movement controls. Only **Center Ball Color** is needed for the blue look.

## 4. Assign the light to a receiver

Open **Receivers → Edit** with no show loaded. Use the ID of your lighting receiver. **RX303** is the example here. A connected setup requires a DMX-capable base and an Omni receiver with the DMX expansion and compatible firmware.

- **Existing receiver** — find its card, check **Enabled (poll from base)** and choose **DMX receiver** under **Receiver type**.
- **New receiver** — choose **Add Receiver**, enter the numeric part of the ID and a label, then choose **BYH Receiver** for **Type** and **DMX receiver** for **Receiver type**. Select **Add**.

![The Add Receiver form with ID 303, hardware type BYH Receiver and receiver type DMX receiver](images/app/dmx-receiver.png)

Under **DMX fixtures**, choose **+ Add fixture**. Select **KTV Laser Light RGBW** and **Main**. Leave the name as **Laser Light RGBW** and set **Start address** to **1**. Check that the form says **Uses 1 to 19, all free.** Choose **Add fixture**, then **Save & Lock**. The receiver card should now show **1 to 19**.

For a physical setup, the receiver's DMX output goes to the first light's **DMX IN**. On the light itself, select its 19-channel DMX mode and set its start address to **1**. Saving the form records what the app expects. It doesn't change the light's front-panel settings.

### Add a second light

A receiver has 512 DMX addresses. Each light uses a consecutive block. A 19-channel light starting at 1 uses address 19 too, so start the next one at **20**.

For a second light, choose **Edit → + Add fixture** on the same receiver. Give it a distinct name and check that **20 to 38** are free. Choose **Add fixture → Save & Lock**. On a physical chain, connect the first light's **DMX OUT** to the second light's **DMX IN** and set the second light's address to **20**.

![Two Add fixture forms for RX303, with start address 1 on the first light and 20 on the second](images/app/dmx-fixtures.png)

| Fixture | Start address | Addresses used | Master dimmer (Ch 5) | Center blue (Ch 9) |
| --- | --- | --- | --- | --- |
| Laser Light RGBW | 1 | 1–19 | 5 | 9 |
| Laser Light RGBW 2 | 20 | 20–38 | 24 | 28 |

To find any control's address, add the channel number to the start address and subtract one. If two identical lights share a physical start address, they respond together. Use separate blocks for independent control.

## 5. Check the look in Manual

Open **Manual → DMX**. Choose **RX303** and **Laser Light RGBW**. The line below the fixture should show the model and **address 1**. If **Also run on** appears, leave the second light unchecked.

Select only **Center Ball Color** and choose the **Blue** swatch. Set **White** to **0**, **Fade in (s)** to **0** and **Hold (s)** to **2**. Check that **Then** shows **Off**. Leave **Hold until changed** unchecked.

![Manual DMX with Center Ball Color selected, blue chosen, a two-second hold and the receiver connection warning](images/app/dmx-manual.png)

**Stop here for the offline check.** The warning in the picture means the host can't confirm the DMX board. Seeing the fixture in the list only confirms that the host has a saved record.

**Run now** sends the look immediately on a connected system, without firing keys. It updates the selected groups and the channels they open. Other groups can keep their previous values. **Release** returns the selected fixtures to their resting values. **All lights off** applies the resting values to all saved fixtures on connected DMX receivers.

## 6. Put the look on a timeline

1. Open a practice **Timeline** show in [Editor](UI-Editor-Page#create-a-show). In **Target Grid → Add Receiver / Zone → Native**, select **RX303**. Check **DMX receiver** and the fixture count, then choose **Add**. If RX303 is already in the grid, use its existing row.
2. Adding a receiver copies its saved fixtures into the show. Look for **Laser Light RGBW** at **1 to 19**. If it's the only fixture, **20 to 512** should be free. With both lights, the next free address is **39**.

   ![Target Grid shows the two fixtures at 1 to 19 and 20 to 38, leaving addresses 39 to 512 free](images/app/dmx-rows.png)

3. Double-click empty timeline space. Choose **DMX light** for **Item type** if **Add look to timeline** hasn't opened already. Select the same fixture and repeat the blue settings from Manual.
4. Enter **Blue center** for **Label** and **00:05.00** for **Start at**. Check for **2.0 s long · 1 group · 1 fixture**. Choose **Add look** and wait for **Saved**.

![Add look to timeline with Center Ball Color set to blue, a two-second hold, label Blue center and start time 00:05.00](images/app/dmx-look.png)

**Check your result.** The look starts at five seconds and ends at seven. Starting from rest at address 1, only the master dimmer (5) and center blue (9) rise to 255. Both return to 0 at seven seconds. You can review the timing without loading or launching the show.

## If something looks wrong

| What you see | What to check |
| --- | --- |
| The fixture is missing in Manual | Check **Enabled (poll from base)**, the saved device type and mode, and **Save & Lock** on Receivers. |
| The fixture is missing in an existing show | In **Target Grid**, use **+ Add fixture** on the receiver. Leave **Also save to the receiver** unchecked if the host already has that light. |
| The second fixture won't fit | Check the entire span. With 19 channels, the highest possible start is 494. |
| The wrong part lights up | Compare the physical mode and start address with the fixture row. Then check whether you selected the center or arms group. |
| The color stays dark | Check **Also opens** for the master dimmer. Verify the operating mode and shutter values against your manual. |
| **No DMX board is reported** | Check the receiver ID, connection, DMX expansion and firmware support. Changing **Receiver type** alone can't make a cue board output DMX. |
| An old show still has the previous groups | Shows keep their own copy of the mode. Open the fixture in **Target Grid**, choose **Use the current version** when offered, then **Save**. Recheck each affected look. |
