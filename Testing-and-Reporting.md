# Test a build and report a problem

Use a separate test library on a host without connected equipment. Begin with [Your first test](Getting-Started). Keep the exact name of your practice show and the version shown at the bottom of the window.

## Checks you can repeat

| Try this | Expected result |
| --- | --- |
| Save an empty Timeline show | The timeline asks for a receiver. Loadout appears. |
| Rename it in Editor → Show Details, save, unstage and reopen the app | Search finds the new name. Stage opens the same show. |
| Unstage, open Editor and choose Stepped for a second test show | The editor shows a step area instead of the audio timeline. |
| [Add a sample inventory item](UI-Inventory-Page) with quantity 3 and unit cost 18 | The new row shows 3 and $18.00. On an otherwise empty list the total is $54.00. |
| Stage the empty show and open Loadout | The name matches. Empty rack and shell sections are expected. Unstage hides Loadout. |
| Open Settings → Data → Download database | A dated .db file downloads. Stop before importing anything. |
| On a test web host, narrow the browser window | Navigation moves to the bottom. More opens additional tabs. |

## When something goes wrong

| Symptom | First check |
| --- | --- |
| Desktop reports a port in use | Close another Backyard Hero instance or the Docker stack you started on this computer. Retry once. Record the port and full message if it persists. |
| Browser cannot open the page | Confirm the host is running and the address is for that host. The desktop installer serves its own computer only. |
| Disconnected, but saved shows open | Library requests and live status use different connections. Record Link, Daemon and Base from the [status bar](UI-Status-Bar-and-Modes). |
| Missing show | Check the host or cloud account, clear the search, expand **Archived** and check whether another show is staged. |
| Missing Loadout or Editor | Stage your test show. For Editor, widen the window to at least 768 pixels. |
| Save failed | Keep the tab open. Record the exact message and retry **Save** once. Avoid clearing browser data or importing a database to fix it. |
| Audio or images missing after a move | Check the [transfer guide](Library-and-Cloud). A database file by itself contains references to media. |

## Send a useful report

1. On the wide local app select **Report a problem** at the top right. If the app cannot open, copy the template below into your test notes instead.
2. Give it a specific title, choose the impact and fill in **What happened?**. Include the smallest sequence you can reproduce, what you expected and what you saw. Email is optional.
3. Review what will be shared. **Submit report** sends a diagnostic snapshot including version information, receiver state, staged show information and recent logs. Use test data. Leave out passwords, arm codes and private location details. Choose **Cancel** if the information should stay local.
4. Keep the ticket ID after success. The form needs internet access and a host configured for reporting. If submission fails, keep your notes and the error message for your test coordinator.

![Report a problem form showing the impact, reproduction and expected result fields](images/app/report-a-problem.png)

### Example test notes

```text
Title        Renamed practice show keeps its old name after reopening
Build        Host version, installer or source revision, operating system
Screen       Wide desktop window, local app, no hardware connected
Steps        Save Practice night → rename to Practice night 2 → Save → Unstage → reopen
Expected     Search finds Practice night 2
Observed     Record the exact name or error here
Frequency    Number of failures out of attempts, time and time zone
```

[App guide](App-Guide) · [Desktop log locations](Host-Installer-Downloads#where-your-data-lives) · [API reference](API-Reference)
