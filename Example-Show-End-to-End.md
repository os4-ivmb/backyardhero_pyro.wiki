# Garden rehearsal

[First test](Getting-Started) · [App guide](App-Guide) · [Editor](UI-Editor-Page)

This example follows one practice show from an empty timeline to a saved packing list. The final plan has **8 items**, lasts **39 seconds** and costs **$108**. You can follow the pictures without touching the app.

To recreate it, use a separate test library with no connected equipment. The example records do not come with the installer. Adding receivers changes the host's registry, so skip those steps on a shared host.

## 1. Prepare five inventory records

Use [Add a practice item](UI-Inventory-Page#add-a-practice-item) for each row. Choose **200G Cake** in Inventory. If you already added Golden garden, reuse it. The colors are optional.

| Name | Duration in seconds | Quantity available | Unit cost |
| --- | ---: | ---: | ---: |
| Golden garden | 12 | 3 | $18 |
| Blue horizon | 6 | 3 | $8 |
| Coral bloom | 9 | 4 | $11 |
| Mint ribbons | 5 | 5 | $14 |
| Violet sky | 10 | 6 | $17 |

## 2. Create the plan and two rows

1. Unstage your own practice show on **Console**. Open **Editor → Timeline**. Enter **Garden rehearsal** and a disposable arm code, then select **Save show**.
2. Go to **Target Grid → Add Receiver / Zone → Native**. If the test library already has **Garden left (RX101)**, select it. Otherwise choose **+ New receiver**, enter just **101** after the fixed RX prefix, label it **Garden left**, choose **8** cues and select **Create**.
3. In the outer form check the receiver, set the show label to **Garden left**, select **8** cues and choose **Add**. The grid should now have eight numbered slots. A slot is also called a *cue*.
4. Repeat for **Garden right (RX102)**. The two records can stay offline throughout this test.

![Add receiver dialog with the Native tab, receiver list, optional label and number of cues](images/app/add-row.png)

## 3. Put one item on the timeline

1. In **Target Grid**, choose the **+** in slot **1** on the **Garden left** row.
2. In **Add item to timeline**, choose **Cake 200g** and **Golden garden**. The type appears in a different word order here than in Inventory.
3. Set **Start at (mm:ss)** to **00:01**. Leave **Fire multiple** unchecked and **Additional delay** at zero. Check **Zone** and **Target** against the row and slot you selected.
4. Choose **Add to timeline**. Open **Show Details** and wait for **Saved**.

![Golden garden selected with start time 00:01.00 and the Add to timeline button](images/app/choose-item.png)

**Check the first result.** A 12-second item that starts one second in should give you **00:13**, one used cue and **$18.00**. If you see 01:12, check whether you entered one minute instead of one second.

## 4. Complete the grid

Use the same dialog for the seven remaining assignments. The first entry is included for comparison. Leave slots 5 through 8 empty in both rows.

| Slot | Garden left | Start | Garden right | Start |
| --- | --- | --- | --- | --- |
| 1 | Golden garden | 00:01 | Blue horizon | 00:03 |
| 2 | Coral bloom | 00:13 | Mint ribbons | 00:10 |
| 3 | Blue horizon | 00:23 | Violet sky | 00:16 |
| 4 | Mint ribbons | 00:30 | Golden garden | 00:27 |

Choose **Show Details → Save**. Under **Show statistics**, check for **8** items, **2** used zones, **8** used cues, **2** maximum concurrency and **$108.00** total cost. The last Golden garden ends at 27 + 12 = 39 seconds. Overlapping bars explain why adding every duration gives a different answer.

![Show Details with all eight bars, the 39-second duration and total cost of 108 dollars](images/app/show-details.png)

## 5. Compare the saved views

1. Open **Console**. Check the name and **Not loaded**. Use **Play preview** beside **Scrub** to check the moving cursor and pause it. Offline receiver counts are expected. Leave the main action alone.
2. Open **Loadout**. Check the numbered slots against the table. In **Items to Pack** expect two each of Golden garden, Blue horizon and Mint ribbons, plus one Coral bloom and one Violet sky.
3. Choose **Console → Unstage**. Refresh the page, search for **Garden rehearsal** and select **Stage**. Check the duration and packing list again. Finish with **Unstage**. Inventory quantities should be unchanged.

![Loadout with the assignments grouped under Garden left and Garden right](images/app/loadout.png)

If the numbers disagree, compare the start times, item durations, prices and **Fire multiple** setting. [Report the first discrepancy](Testing-and-Reporting) with the screen name and the value you expected.

## How the views agree

The [show record](Database-Schema#show) stores the plan and assignments. The editor uses item start times and durations for the timeline. The console reads that same saved plan. Loadout groups assignments by receiver and slot, then counts whole inventory items. The [live status stream](Subsystem-WS-Server) supplies connection counts independently. No device needs to report in for these three views to agree.

See [Show lifecycle](Show-Lifecycle) for host state transitions beyond the preview.
