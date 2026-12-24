# Manual

[App guide](App-Guide) · [Status bar](UI-Status-Bar-and-Modes) · [Console sequences](UI-Console-Page#sequence-shows)

**Manual is a live control surface.** For an app walkthrough, inspect the status and leave the controls alone. Use [Editor](UI-Editor-Page) to change a plan or the [Console preview](UI-Console-Page#preview-a-show) to review timing.

![Manual in the Idle state with Daemon link is down and the grid hidden](images/app/manual.png)

## DMX lights

**Manual → DMX** uses the fixtures saved on [Receivers](UI-Receivers-Page#dmx-receivers). You can select a color and review timing without a staged show. **Run now** sends live lighting commands without the firing keys. See [Set up DMX lights](UI-DMX-Setup) for an offline example.

## Understand what you see

The status card explains why the cue controls are unavailable. In this example the host has no current telemetry. The cue grid requires a live daemon link, an active protocol and all three switches on (**ARM**, **Show Start** and **Manual Fire**).

On the host, you can use **Manual** during a timeline show. The Manual Fire key has no effect on loading, launching or stopping the show. **Show Start still controls the loaded show**. Turning it on makes **Launch** available on the Console, or starts the show directly if delegated launch is off.

**Firing a cue manually leaves its scheduled time unchanged.** The host does not remove or reschedule it. Use **Abort** on the Console or disarm to stop the show.

When available, the **Native** view has a searchable receiver list and a separate grid for the selection. The search accepts a name, ID or zone. Check the selected label, online state and grid heading together. A staged show's assignments may appear beside the cues. **Bilusocn / 433 MHz** has a separate zone view without two-way receiver status.

**A cue fires when you let go of the button, not when you press it.** Holding the button down does nothing until you release it, however long you wait. To cancel, slide off the button before letting go. The fire key in a **Stepped** show is different: it fires as soon as you press it.

A cue button can issue a live command on a single click. A planned **Stepped** show uses its own sequence screen on Console. Neither is part of the [first test](Getting-Started).

## Implementation

`src/components/manualFire/ManualFiring.jsx` hosts `ManualFirePanel.jsx`. The compact layout uses `src/components/mobile/panels/MobileManualFiring.jsx`. The daemon handles commands separately from the display.
