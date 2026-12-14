# Your first test

By the end of this test you will have saved a show, closed it and found it again. Use a computer with a wide window and a test library. Leave the base and receivers disconnected. You need no music, inventory, cloud account or hardware for this exercise.

## 1. Open Backyard Hero

- **Windows or Apple Silicon Mac** — [download and install the desktop app](Host-Installer-Downloads), then open **Backyard Hero**. The app opens its own window. You can skip the source guides.
- **Someone already set up a host** — open the address they gave you. On the host itself try `http://localhost:1776`. On a configured Pi network try `http://backyardhero/`. On a second device, “localhost” means that second device.
- **Other setups** — see [Linux](Getting-Started-Linux), [Intel Mac](Getting-Started-macOS), [Pi installation](Pi-Install-Script) or [development options](Production-vs-Development-Mode).

You should see **Console** across the top. On an empty installation, **No shows yet** is the expected result. The screenshots use a test host without live status, so they show **Disconnected**. Your badge may differ. The library can still work while the status link is down.

![Empty Console with the Editor tab in the top row and No shows yet in the center](images/app/first-console.png)

If you see a show already open, use a separate test library or check with the person who set it up. Staging a different show can change which receivers the host monitors. Leave someone else's session alone.

## 2. Make a practice show

1. Select **Editor**. Leave **Timeline** selected.
2. Enter **Practice night** in **Show name**. Use a unique name if another tester already used it.
3. Enter a disposable four-digit **Arm code**. Write it down privately. Use a test value unrelated to any other password or PIN.
4. Select **Save show**. Both fields must have a value.

![The new show form with Timeline selected, a practice name and masked arm code](images/app/new-show.png)

**Look for** the timeline and **Add a receiver to start building**. Saving also selects the show for the rest of the app. The app calls this *staging*. **Loadout** now appears at the top. You can leave the show empty.

![After the first save the timeline opens, Target Grid is selected and Loadout appears](images/app/editor-start.png)

## 3. Check that a change sticks

1. Under the timeline, choose **Show Details**. Change the name to **Practice night 2**.
2. Select **Save** and wait for **Saved**. If you see **Save failed**, keep this window open and [record the error](Testing-and-Reporting).
3. Select **Console**. Check the name and **Not loaded**. **Awaiting ARM** is fine. You can ignore the next-action prompt during this test.
4. Choose **Unstage**. This closes the selection and keeps your saved show. Avoid the trash icon.
5. Refresh the page or reopen the app. Type **Practice** in **Search shows**. You should see the updated name. Search can match more than one card, so check the full title.

![Search results showing Practice night 2 beside a second sample show](images/app/saved-search.png)

6. Choose **Stage** on your card. Check that **Loadout** returns and **Editor → Show Details** still has the updated name. Finish with **Console → Unstage**.

**Pass** means the renamed show survived reopening and Loadout followed your selection. Stop here. Loading, launching and Manual are outside this test.

## If your screen looks different

| What you see | What to try |
| --- | --- |
| Bottom buttons or a message about a larger screen | Widen the window or use a computer. See [Phone layout](UI-Mobile-Web). |
| **Shows** instead of **Console** | This is the desktop Cloud Builder. Open the local host for this test. |
| An existing timeline instead of the form | On your test host, unstage your own practice show in Console first. |
| No window, a blank page or missing work | Follow [Troubleshooting and reporting](Testing-and-Reporting). |

Next, try [adding a sample item](UI-Inventory-Page) or take the [app tour](App-Guide).
