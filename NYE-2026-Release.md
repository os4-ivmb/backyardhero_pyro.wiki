# NYE 2026 Release (v0.44)

[Home](Home) · [Release notes](Release-Notes) · [Desktop downloads](Host-Installer-Downloads) · [Firmware downloads](Firmware-Downloads)

Version 0.44 brings together everything added to Backyard Hero in December 2026. You can watch a show in 3D before you buy or wire anything, run lights and relays from the same timeline as the fireworks, hand the packing list to friends, and see more of what your receivers are doing on the night.

This page explains what each change is for and where to find it. For the version-by-version list, see the [release notes](Release-Notes).

![Console with New Year's Eve 2026 staged. The 3D preview shows red, white and blue comets, gold breaks and cyan light beams from the audience's position, with the timeline underneath](images/nye-2026/3d-preview.png)

The screenshots come from version 0.44.0 with a sample show, sample accounts and simulated receivers. Your names, counts and readings will differ.

## What's in this release

**See and build the show**

- [3D show preview](#3d-show-preview)
- [Build a firework's 3D effect](#build-a-fireworks-3d-effect)
- [Audience position and view](#audience-position-and-view)
- [Pyro Library and sharing](#pyro-library-and-sharing)
- [AI agents](#ai-agents)
- [Update stock from an invoice](#update-stock-from-an-invoice)

**Lights and effects beyond fireworks**

- [DMX lighting](#dmx-lighting)
- [Control actions for relays](#control-actions-for-relays)

**Plan and set up**

- [Loadout checklist and rack diagrams](#loadout-checklist-and-rack-diagrams)
- [Helper sessions](#helper-sessions)
- [Wire labels](#wire-labels)
- [Move or swap a receiver's cues](#move-or-swap-a-receivers-cues)
- [Adding items to the timeline](#adding-items-to-the-timeline)
- [Recover unsaved edits](#recover-unsaved-edits)
- [Export your library with its media](#export-your-library-with-its-media)

**Run the show**

- [Sync test](#sync-test)
- [Beat sync flashes](#beat-sync-flashes)
- [Currently Firing](#currently-firing)
- [Manual fire while a show is loaded](#manual-fire-while-a-show-is-loaded)
- [Virtual switches](#virtual-switches)
- [Stopping, battery checks and music timing](#stopping-battery-checks-and-music-timing)

**Receivers and radio**

- [SX1280 radio settings and signal readings](#sx1280-radio-settings-and-signal-readings)
- [Ignore a receiver](#ignore-a-receiver)
- [Firmware updates over the air and over USB](#firmware-updates-over-the-air-and-over-usb)
- [RF trace viewer](#rf-trace-viewer)

**Apps**

- [Android hub app](#android-hub-app)
- [Mac and Windows app](#mac-and-windows-app)

Read [Before you update](#before-you-update) first if you already have receivers in the field.

## Before you update

- On Windows, skip versions 0.42.16 through 0.43.0. They can report that they "did not finish installing" even though the install is complete. This was fixed in 0.43.1.
- Some features need newer firmware as well as the new app. Get it from [Firmware downloads](Firmware-Downloads).

| Feature | Dedicated receiver and dongle | Omni |
| --- | --- | --- |
| Sync test | v34 or later | v38 or later |
| Control actions | v40 or later | v59 or later |
| DMX lights | Not supported as a DMX receiver | v59 or later, with the DMX expansion |
| Any use of a v12 board | Does not apply | v52 or later |

- The sync test and the newest radio fixes have been checked with simulated receivers but not yet signed off on real hardware. Try them with nothing live connected before you rely on them.

## See and build the show

### 3D show preview

A timeline tells you when each cue fires. It does not tell you whether the left side goes quiet for ten seconds, or whether the finale is just three cakes hiding each other. The 3D preview plays the whole show in the sky above your actual receiver positions, so you can find those problems while they are still free to fix.

It uses each item's own height, color, shot timing and angle. Shells, cakes, comets, mines and fountains are drawn differently, racks fire in fuse order, and [DMX lights](#dmx-lighting) appear with their color, beam and movement. The soundtrack plays along with it.

- Open it from the Console when a show is staged, or from the **3D Preview** tab in the Editor.
- Drag the scrubber to jump to a moment, or press play to watch from there. The timeline follows.
- **Haze** changes how visible the light beams are. **Fit to window** frames every receiver.
- **Effect legend** plays a sample of each effect with a description. It covers 69 break styles, 5 rising effects and 13 ground effects, and it is a quick way to learn what a Nishiki willow or a dahlia looks like before you shop.

![Effect legend open over the 3D preview, with Nishiki willow selected, a looping sample and a short description](images/nye-2026/effect-legend.png)

3D previews are on by default from 0.43.6. Turn them off under **Settings → Show config** if your computer struggles. The preview is a planning aid. It does not model wind, fallout or safe distances.

### Build a firework's 3D effect

The preview is only as good as the item behind it. Each inventory item now has its own effect timeline, where you lay out what the firework really does: a red peony at 0.5 seconds, a dahlia at 2.7, three at once to finish. After you save it, every show that uses the item can show it properly.

![3D simulation editor for a cake. A purple and gold break plays above an effect timeline with nineteen colored peony and dahlia blocks](images/nye-2026/effect-timeline.png)

Open an item from **Inventory**, expand **3D simulation** and press **Add effect**. You can work from the real product instead of from memory:

- **Show video** plays the item's YouTube demo beside the preview, with an offset to line them up.
- **Show waveform** draws the demo's audio under the timeline, so you can drop each break on the bang you can see.
- **Generate from item** makes a starting point from what the item already says about itself.

Double-click a block to edit it. You choose the type of effect, the tube size, tail, colors, angle and lift. **Fade to** blends from one color to another as the stars burn. Comets can wander, or finish with their own break at the tip.

![Edit effect dialog for a chrysanthemum break with a silver rising tail, crackle, white and purple stars and a fade to gold](images/nye-2026/edit-effect.png)

**Save as shot timing profile** turns the finished effect into the item's shot timing. That is the pattern of shots you see inside a cue on the show timeline, and what you use to land shots on a beat. You no longer need a video to get it.

If you would rather write effects as text, see [3D effect JSON](3D-Effect-JSON).

### Audience position and view

A show that looks balanced from above can look lopsided from the lawn chairs. **Show Layout** now lets you mark where people will be watching.

![Show Layout map with five receivers, orange safety rings and an audience marker to the south. The closest receiver is named as 120 feet away](images/nye-2026/show-layout.png)

1. In the Editor, open **Show Layout** and find your site.
2. Drag the receivers to where they will stand.
3. Use **Place audience** to mark the viewing spot, then press **Save layout**.

Receivers turn to face that spot in the preview, and **Audience view** shows the display from there at eye level. The line under the map names the closest receiver and its distance, and **Safety rings** draws a circle for each shell size. Check distances against your local rules and the product label, because the map cannot do that for you.

More in [Editor → Racks, inventory and layout](UI-Editor-Page#racks-inventory-and-layout).

### Pyro Library and sharing

Typing in a cake's shot count, duration, video link and 3D effect takes a while, and someone else has probably done it already. The Pyro Library is a shared catalog of finished items that you can copy into your own inventory.

![Pyro Library dialog with filters for type, manufacturer, 3D and YouTube. Three items are ticked and the button reads Import 3](images/nye-2026/pyro-library.png)

- Choose **Inventory → Import from Pyro Library**. Search by name, type or manufacturer, and filter to items that have a 3D preview or a video.
- Pulls and ratings show which entries other people have found useful. Rate the ones you import to help the next person.
- Imported items start with zero stock, so they never look like something you own.
- A copy of the catalog stays on your computer, so you can still search without internet.

Sharing works one item at a time with **Share to Pyro Library**, or all at once from **Settings → Cloud → Upload entire inventory**. The second option checks everything first and tells you what each unfinished item still needs.

![Upload inventory dialog. 92 items are ready, and 23 incomplete items are listed with what each one is missing](images/nye-2026/upload-inventory.png)

A firework needs shot timing, a 3D preview and a YouTube video before it can be shared. A photo is optional. Your Discord name, or "Mystery user", is shown beside what you share. Photos, stock counts and costs stay on your computer. You cannot edit an entry after uploading it, so check it first. DMX lights have a shared library that works the same way.

You need to sign in to the cloud to share. See [Share the whole inventory](Library-and-Cloud#share-the-whole-inventory).

### AI agents

If you already use Claude or Codex on your computer, you can connect it to Backyard Hero and ask for things in plain language. For example: "Draft a two-minute show to this song using only what I have in stock, and keep it symmetrical." It can look up your inventory and receivers, learn from your saved shows, and hand back a draft.

![Settings, AI agents. Agent access and authentication are on, and two connections are listed, one with five permissions and one with two](images/nye-2026/agent-settings.png)

Access is off until you turn it on under **Settings → AI agents**. It only accepts connections from the same computer. Each connection has its own key and its own list of permissions, and you can pause or revoke one without affecting the others.

**An agent cannot arm or fire anything, and nothing it suggests is saved until you accept it.** Proposals wait behind the robot icon in the top bar, and show drafts also appear on the Console.

![Console with the robot icon menu open, listing a show draft called Countdown to Midnight and a stock update for four items](images/nye-2026/agent-inbox.png)

Opening a show draft tells you how many cues it uses, what it costs, how the agent laid it out and why. You map its receivers onto yours before it becomes a show. Drafts are checked for stock, cue ranges and cues used twice.

![Review a show draft. It uses 14 of 32 cue slots on 2 receivers at a known cost of $349.40, and both receivers are mapped](images/nye-2026/agent-show-draft.png)

Agents can also propose new fireworks with a 3D effect and timing, shell packs and DMX light definitions.

What an agent reads may be sent to the company that runs it. Authorization codes, audio files, addresses and map coordinates are left out. Treat a draft as a first version: watch it in 3D and check it yourself before you wire it.

### Update stock from an invoice

Entering a big order by hand means working out that two cases at 4/1 is eight cakes, then averaging the price with the ones on your shelf. Give your agent the invoice or order confirmation and it proposes the whole order as one table.

![Counts and costs review for a sample invoice. Three lines are ticked, and Silver Screen is left unticked with a warning that the price does not match the line total](images/nye-2026/agent-invoice.png)

- Each line shows the cases, the pack size and where that size came from, so you can check it against the paper.
- **On hand** and **Unit cost** show the value now and the value after saving. The cost is averaged with the stock you already have.
- A line that does not add up starts unticked and says why. In the picture, the case price and the line total disagree.
- Agents can correct a single count or cost in the same way.

The items must already be in your inventory. The review link expires, so ask for a new one if you come back to it later. This needs a connected [AI agent](#ai-agents) with permission to propose inventory changes.

## Lights and effects beyond fireworks

### DMX lighting

Stage lights fill the gaps between cues, light up smoke, and give the audience something to look at before the first shell. Until now they needed their own controller and someone to run it in time with the show. Lights are now cues on the same timeline, on the same clock and in the same 3D preview as the fireworks.

First you describe the light once, or import it from the shared DMX Library. Backyard Hero needs to know what each channel does. Related channels are grouped, so later you pick "Center Ball Color" instead of remembering channels 7 to 10.

![DMX device type editor for a 19-channel moving head, with a function for each channel and groups for color, strobe, tilt and position](images/nye-2026/dmx-device-type.png)

Then assign the light to a DMX receiver, double-click the timeline and add a look. Pick the color and position, how long it takes to fade in, how long it holds and what happens next. **Also run on** copies the look to your other lights, which is the quick way to get a matched set.

![Edit look dialog setting the center and arm colors of a light to pink with a 0.3 second fade and a 4.7 second hold](images/nye-2026/dmx-look.png)

You can also run looks by hand from the **DMX** tab in **Manual**, and **Identify** on the receiver card flashes one fixture so you know which is which. You need an Omni with the DMX expansion as the receiver, and a base that supports DMX.

Follow [Set up DMX lights](UI-DMX-Setup) for a full walkthrough.

### Control actions for relays

A normal cue is a short pulse, which is right for an igniter and useless for a fog machine. A control action holds a cue on, or switches it on and off, for as long as you choose. You can use it with a relay to run a fogger, a beacon, a sign or a bubble machine from the show.

![Edit control action dialog. Beacon relay is intermittent at 2 Hz and 50 percent duty for 20 seconds, starting at 1 minute 50](images/nye-2026/control-action.png)

- **Sustained** stays on for the whole duration. **Intermittent** repeats at 0.1 to 30 Hz with a duty cycle of 10 to 90 percent.
- Control actions sit on the timeline in purple beside your other cues.
- In **Manual**, turn on **Control mode** to switch a cue on and off by hand. It turns off by itself within 15 seconds if the app closes, sleeps or loses its connection.
- When any control cue is on, a strip above the status bar says so, with one button to turn them all off.

![Manual page in control mode. Center cakes cue 6 is ready to switch, and cues assigned in the loaded show are locked](images/nye-2026/control-mode.png)

**A control action fires anything connected to that cue, including an igniter.** Disconnect igniters from any cue you use this way. A relay coil needs its own flyback diode. See [Before you update](#before-you-update) for the firmware you need.

## Plan and set up

### Loadout checklist and rack diagrams

Setup day is a long list of small jobs, often done in fading light. Loadout used to be a page you read. It is now a checklist you work through in three stages, with a running count of what is left.

![Loadout inventory stage. Seven of eighteen items are ticked, each with a photo and a quantity](images/nye-2026/loadout-inventory.png)

1. **Inventory** lists everything to pack, with photos and quantities, including fuse and lights.
2. **Racks** draws a grid of each rack. Every tube shows its shell, and the colored line shows which fuse joins which tubes, how long to cut it and which cue it connects to. Double-tap a tube to check it off.
3. **Receivers** lists what plugs into each cue.

![Loadout rack stage. Rack A has eight of twenty shells checked, with fuse runs drawn between tubes and the cue for each run underneath](images/nye-2026/loadout-racks.png)

Progress is saved on each device. **Print** and **Export PDF** make a blank paper version of all three stages on Letter or A4, for when a phone is the wrong tool. Stage a show to see the **Loadout** tab.

### Helper sessions

One person holding the only list is what slows setup down. A helper session shares your loadout with everyone else's phone, and nobody has to install anything or make an account.

Choose **Loadout → Create helper session**, set a password, and let people scan the code.

![Share helper session dialog with a QR code and a link, and a reminder to give out the password separately](images/nye-2026/helper-share.png)

<img src="images/nye-2026/helper-phone.png" width="320" alt="Helper's phone showing Rack A. Six shells are checked off, each marked with the name Sam and how long ago, and the session has four hours left">

Everyone sees checks as they happen, along with who made them, so two people do not load the same rack. You choose how many helpers can join, from 1 to 50, and how long the session lasts, from 1 to 24 hours. The password needs at least 6 characters, and it is safest to send it separately from the link.

Helpers only see the loadout. They cannot reach playback, settings or anything that fires. Sessions use the cloud, so you need to be signed in and everyone needs internet at the site. You can also start one from the Android app.

### Wire labels

Finding the wrong lead in a bundle of thirty is a slow way to spend the last hour before a show. **Loadout → Wire Labels** prints a label for every assigned cue.

![Sheet of wire labels. Each has a cue number and receiver name on one half and the item name on the other, with a dashed fold line](images/nye-2026/wire-labels.png)

Each label is 2 by 0.375 inches and folds over the wire on the dashed line. One side has the receiver, cue number and receiver name. The other has the item. A US Letter sheet holds 108. Empty cues are skipped. Print a new sheet if you change the plan.

### Move or swap a receiver's cues

A receiver that fails on the day of the show used to mean reassigning every one of its cues by hand. Now you can move them all in one step.

<img src="images/nye-2026/migrate-cues.png" width="460" alt="Migrate cues from Left cakes. Migrate is selected, and Spare RX305 will be added to the show with a matching 16 cues">

In the Editor's **Target Grid**, use the **Migrate or swap all cues to another receiver** button on the receiver, then choose what should happen:

- **Migrate** moves the cues and leaves the old receiver in the show.
- **Swap** moves the cues and removes the old receiver.

The destination can be in the show already or added as you go, and the dialog tells you whether it has enough cues. Afterwards, move the wires to match and check continuity again.

### Adding items to the timeline

This one is a change to get used to. The Editor's Inventory tab, where you dragged items onto the timeline, was removed in 0.42.5. You now pick the item while you add the cue, which puts the item, start time, receiver and cue number in one place.

<img src="images/nye-2026/add-item.png" width="460" alt="Add item to timeline dialog with a list of 200 gram cakes and their durations, a start time, a delay, and a receiver and cue">

Double-click the timeline where you want the cue. Choose a type, pick from the matching items, and check the receiver and cue. **3D launch** tilts or raises that one cue in the preview without changing when it fires. To check stock or edit an item, use the **Inventory** page.

### Recover unsaved edits

The Editor saves as you go, but a save can fail if the host restarts or the connection drops. Before, reloading the page at that point lost the work. The Editor now keeps a draft in the browser tab until the save succeeds.

When you open the show again in the same tab, you are asked whether to restore it. If you accept, your edits come back marked **Unsaved changes**, so you can look them over and press **Save**. If you cancel, the draft is discarded and the saved copy opens.

![Show Details after a draft was restored, with an orange Unsaved changes badge beside Clear and Save](images/nye-2026/restored-draft.png)

The draft belongs to that one tab. Closing the tab removes it, so reload instead of closing if a save fails.

### Export your library with its media

The database export holds your shows, inventory and settings, but not the songs and photos you uploaded. **Settings → Data → Download with media (.tar)** puts both in one file, so moving to a new computer does not mean finding every MP3 again.

![Settings, Data. The export card has Download database and Download with media buttons, beside an import card](images/nye-2026/export-with-media.png)

To restore it, extract the archive, copy the uploads into the new computer's data folder and import the `.db` file. If any file could not be included, it is listed in `missing-media.json`. Importing replaces the library already on that computer. See [Make a backup](Library-and-Cloud#make-a-backup).

## Run the show

### Sync test

Sound and light reach your audience by different routes. Bluetooth speakers alone can lag by a noticeable fraction of a second, enough to pull a choreographed show off the beat. The sync test lets you measure and fix that at the site, in a minute, without loading the show.

![Run sync test dialog. The time is 60 seconds, four receivers will flash, and RX302 is named as unable to take part](images/nye-2026/sync-test-setup.png)

1. Stage the show and connect the speakers you will use on the night.
2. Choose **Run sync test** and pick a length from 10 to 60 seconds.
3. Watch the receivers flash while the 80 bpm click plays.
4. Press **−50** or **+50** until the flash and the click land together, then press **Save**.

![Console during a sync test with a red Stop sync test button, the first beat counting down and the offset buttons beside it](images/nye-2026/sync-test-running.png)

The offset is saved with the show. The test cannot fire a cue, and starting a show or firing by hand is blocked until it ends. A receiver needs at least one output with nothing connected to take part, and the dialog tells you which ones cannot. DMX receivers do not take part. See [Sync test](UI-Console-Page#sync-test) for details and [Before you update](#before-you-update) for the firmware you need.

### Beat sync flashes

The sync test uses a click track. Beat sync flashes do the same check with your real music, as the real show starts. The receivers flash on the beat for the first few beats, so you can see that music and hardware agree before anything important happens.

![Show Details with Beat Sync Flashes set to 8. The note reads 120 BPM, first flash at 0 seconds, every 500 milliseconds](images/nye-2026/beat-flashes.png)

Set the count under **Editor → Show Details**, from 0 to 64. The timing comes from the first track's detected BPM, and the note under the field shows the result. Set it to 0 if you do not want lights before your first cue.

### Currently Firing

During a show, "what is that one?" and "was that supposed to go off yet?" need an answer straight away. **Currently Firing** opens by itself when the show starts and shows a card for each thing in progress.

![Console running a live show at 21 seconds. Currently Firing lists ten active items with their receiver, cue and time left, and a red strip says control cues are on](images/nye-2026/currently-firing.png)

Each card names the item, its receiver and cue, and the seconds left. If a cue on the list is not in the sky, you know which receiver and lead to check once the show is over and the site is safe. Lights and control actions appear beside the fireworks. The view shows what the schedule says should be happening, so it cannot tell you that a firework actually lit.

### Manual fire while a show is loaded

You can now fire a cue by hand without unloading the show. That covers a relight, an extra shell for a slow moment, or a cake you held back.

![Manual page while a show is loaded. Left cakes cues 1 to 7 show their items, and the page says the loaded show keeps its schedule](images/nye-2026/manual-fire-loaded-show.png)

- **Arm**, **Show start** and **Manual fire** must all be on.
- Cues show the item assigned to them, and a green or red dot for continuity.
- **A cue fires when you let go of the button.** Slide off it before letting go to cancel.
- The loaded show keeps its whole schedule. If you fire one of its cues early, the show still sends that cue at its planned time.
- If a manual command does not get through, you are told. It is never sent again automatically, because the cue may already have fired.

See [Manual](UI-Manual-Fire-Page).

### Virtual switches

A dedicated dongle has physical switches for arming and starting. An Omni used as a base may not, which left it without a way to run a show. When the app sees a base like that, it puts **Show start**, **Arm** and **Manual fire** switches in the status bar.

<img src="images/nye-2026/virtual-switch-lock.png" width="560" alt="Virtual switches in the status bar with Arm on, and a prompt above them to set a lock password">

The padlock locks the switches with a password. Use it if the computer is within reach of guests, or if other people have the app open on their own devices. **Use this password for future locks** saves typing it again.

These are software switches. They depend on the computer, the app and the USB link, so keep a physical way to make the site safe. Disconnecting igniters is still what makes a cue safe to approach.

### Stopping, battery checks and music timing

These are fixes to things you may never have noticed, in the places where it matters most.

**Stopping a show.** An aborted show now stays aborted. Some receivers may have fired part of it or missed the stop, so you have to unload it and load it again before it can start. The Console tells you the steps. If the base reconnects during a countdown, that countdown is stopped too. On SX1280 radios, stop and pause go to every receiver at once before being sent to each one.

![Console after an abort. The banner says to turn the start switch off, then unload and load the show again](images/nye-2026/show-aborted.png)

**Battery check.** Before a show starts, the app checks each cue receiver's battery against the minimum in your settings, which is 30 percent unless you change it. It was comparing the wrong number, so a low battery could pass. It now compares real percentages, and skips 433 MHz receivers because they never report one. If a show that used to load is now refused, charge the receiver it names.

**Music timing.** In a show with several songs, one that loaded late used to push back everything after it. Each song now starts from the show clock, and the next one is loaded ahead of time. A song that starts late skips ahead to where it should be. The ±50 ms buttons also move the music by the right amount during playback. Before, +50 did nothing and −50 moved it twice as far.

## Receivers and radio

### SX1280 radio settings and signal readings

Omni boards with the SX1280 radio have more ways to trade speed for range than the older radio. You can now see how good each link is and change the settings from the app, without building firmware.

![Radio power settings with a power cap, a channel and link profile marked as recommended, and transmit power and gain for the base](images/nye-2026/radio-power.png)

- Receiver cards show signal strength in both directions. ↓ is what the base hears from the receiver, and ↑ is what the receiver hears from the base. Numbers closer to zero are stronger. A big gap between the two usually means an antenna or power problem at one end.
- **Settings → Receivers → Radio power** sets a limit for every radio, plus the base's own power and gain. Use low power on the bench and more in the field.
- **Link profile** changes speed and sensitivity. The app recommends one based on your weakest link, and says how much margin it leaves.
- When you change the channel or profile, every connected receiver confirms before they all switch together. A receiver that loses the base goes back to its old settings by itself.

Change radio settings well before a show, then check that every receiver is back. Rules on transmit power differ by country.

### Ignore a receiver

The base spends radio time asking every known receiver how it is doing. One that is switched off, on charge or at a friend's house still costs time, and makes a healthy system look like it has a fault. **Ignore** tells the base to leave it alone.

![Receivers page. RX305 is dimmed and marked Ignored, and the other five receivers show battery, signal and cue status](images/nye-2026/ignored-receiver.png)

The receiver keeps its place in your list, but drops out of polling and totals. **Hide Ignored** tucks ignored cards into a group at the bottom. Press **Ignored** to bring one back. You cannot change this while a show is staged or loaded, so a receiver cannot vanish from a show you are about to run. See [Receivers](UI-Receivers-Page#ignore-hide-or-disable).

### Firmware updates over the air and over USB

Keeping receivers up to date used to mean a command line or a lot of patience. Both ways of updating are now in **Settings → Flash**.

Over the air is the easy one, because the receiver can stay in its case. Open the flasher, pick a receiver and press **Flash latest**. The transfer was reworked in December to cope better with weak links, and receivers with an older version are marked in the list.

![OTA flash receiver dialog for Left cakes with buttons to flash the latest version or start with a chosen file](images/nye-2026/wireless-update.png)

USB is for a new board, or one that no longer answers by radio. Plug it into the computer running Backyard Hero and choose its port and hardware type. **Update** keeps the receiver's identity and settings. **Full install** is for a blank board.

![Receiver over USB card with a port and Omni selected, Update and Full install options, and Flash latest](images/nye-2026/usb-flash.png)

Use a charged receiver, disconnect its igniters and leave it alone until it restarts. You cannot update over the air while a show is loaded. The app also refuses to put Omni firmware older than v52 on a v12 board, because it would drive the wrong pins. More in [Flashing a receiver](Flashing-a-Receiver) and [OTA flashing](OTA-Flashing).

### RF trace viewer

"It drops out sometimes" is hard to fix. The RF trace viewer records what the base and receivers say to each other, with times, so you can see whether a receiver went quiet, answered with nothing or was never asked.

![RF trace filtered to RX301, with one timestamped line a second and buttons to copy or download](images/nye-2026/rf-trace.png)

Open **Settings → Debug → RF trace**. Turn on the base, and any receiver you want to follow, then type a receiver ID to filter. **Summary** adds one line a second for each receiver. **Every frame** records each exchange and is best kept for short tests. Red marks failures and amber marks near misses.

**Copy** and **Download** give you a file to attach when you [report a problem](Testing-and-Reporting), which helps far more than a description. Read it for anything private before you share it.

## Apps

### Android hub app

The Android app runs a show from a phone connected straight to an Omni hub, with no laptop on site. It was reworked in December so that it is also useful before you get there.

![Four Android screens side by side: the show library, a cue sheet, a rack diagram and the receiver list with battery and link readings](images/nye-2026/android-hub.png)

- Import, search and review shows with no hub connected. The cue sheet and the full loadout work offline.
- Get a show onto the phone with **Console → Export to app**, or download a copy from the cloud. Export again if you exported before 0.42.13, so that the rack details are included.
- Receiver filters pick out the ones that need attention, such as those with a low battery, a weak link or no recent contact.
- The log in hub settings can be searched, filtered and paused. It is kept in memory only, so copy anything you need before closing the app.

Designing shows, simulation, audio and firmware updates stay on the computer. The phone app is built separately, so updating the desktop app does not update it. See [Mobile hub app](Mobile-Hub-App).

### Mac and Windows app

These changes have no screen of their own. They are here because they remove ways for the computer to spoil a show.

- The computer stays awake while a show is loaded or running, or while a base is connected. The display can still turn off. Before, the computer could go to sleep and drop every receiver. If it sleeps during a show anyway, for example because the lid was closed, the app tells you when it wakes.
- The first time a new version opens, it makes a checked copy of your database before touching it. The last three copies are kept.
- **Play show audio on this device** now plays the soundtrack in the installed app. The test tone worked before, but the show itself was silent.
- Windows no longer reports that a complete install "did not finish installing".

Keep the computer plugged in on the night, and leave the lid open. Get the current version from [Desktop downloads](Host-Installer-Downloads).

[Back to the list](#whats-in-this-release) · [Release notes](Release-Notes) · [Home](Home)
