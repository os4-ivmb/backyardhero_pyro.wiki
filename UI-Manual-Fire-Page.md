# Manual

[App guide](App-Guide) · [Status bar](UI-Status-Bar-and-Modes) · [Console sequences](UI-Console-Page#sequence-shows)

**Manual is a live control surface.** For an app walkthrough, inspect the status and leave the controls alone. Use [Editor](UI-Editor-Page) to change a plan or the [Console preview](UI-Console-Page#preview-a-show) to review timing.

![Manual in the Idle state with Daemon link is down and the grid hidden](images/app/manual.png)

## Understand what you see

The status card explains why the controls are unavailable. In this example the host has no current telemetry. A loaded show, missing protocol or hardware state can also keep the grid hidden. **Idle** and the top-left connection badge answer different questions. Record both when reporting an unexpected screen.

When available, the **Native** view has a searchable receiver list and a separate grid for the selection. The search accepts a name, ID or zone. Check the selected label, online state and grid heading together. A staged show's assignments may appear beside the cues. **Bilusocn / 433 MHz** has a separate zone view without two-way receiver status.

A cue button can issue a live command on a single click. A planned **Stepped** show uses its own sequence screen on Console. Neither is part of the [first test](Getting-Started).

## Implementation

`src/components/manualFire/ManualFiring.jsx` hosts `ManualFirePanel.jsx`. The compact layout uses `src/components/mobile/panels/MobileManualFiring.jsx`. The daemon handles commands separately from the display.
