# Runtime Menu

The Runtime Menu is the compact control rail drawn by vSMR inside the EuroScope radar display. Use it for immediate operational choices; use the [Control Center](Control-Center) to define profiles, modes, map content, presentation, and alerts.

> [!IMPORTANT]
> This page describes the **native Beta 5 menu in EuroScope**. The hidden browser preview is not operational and omits current controls. No native Runtime Menu screenshot is included here; the scheme below records control order and is not a reconstructed interface.

## The rail

```mermaid
flowchart TB
    H[Striped handle] --> A[Airport ICAO]
    A --> M[Mode]
    M --> G[Groups]
    G --> I[Insets]
    I --> P[Profile]
    P --> D[CPDLC / PDC]
    D --> C[Open Control Center]
```

| Control | Immediate action |
| --- | --- |
| **Striped handle** | Left-drag to move; right-click to minimize or expand |
| **Airport ICAO** | Edit this radar screen's active airport |
| **Mode** | Select a display mode from the active profile |
| **Groups** | Show or hide AVISO groups for this screen and session |
| **Insets** | Operate AVISO, SRW 1, Weather, Timer, and their presets |
| **Profile** | Select the complete presentation and behavior definition |
| **CPDLC / PDC** | Operate Hoppie CPDLC and the separate PDC-reminder path |
| **Open Control Center** | Open or raise this screen's configuration window |

The four small dots on **Insets** represent **AVISO**, **SRW 1**, **Weather**, and **Timer**; a bright dot means visible. Profile, Mode, and preset rows use a radio marker for the active choice. Groups and inset rows use an eye or slashed eye.

Select a popup button again to close it, select another to switch popup, or use the header **x**. Moving the rail or selecting another EuroScope screen object also closes the popup. The rail position and minimized state are saved in this radar screen's ASR.

## Airport

Select the airport text and enter the exact four-letter ICAO. vSMR trims the entry and converts it to uppercase; a blank entry is ignored. The field itself does not reject every malformed value, so verify it rather than inferring the airport from the map.

Changing airport saves the outgoing live inset state, then loads the new airport's AVISO, groups, weather, runway/RIMCAS context, and airport-keyed inset state or default preset. It does not change the profile or mode. The airport belongs to this radar screen and is saved in its ASR.

> [!WARNING]
> Automatic PDC reminders require every open vSMR radar screen to agree on one valid four-letter airport. A different or invalid airport on one screen makes **Run** and **Check now** unavailable.

## Mode

The **Mode** popup lists modes in the active profile. The active row is highlighted. **Previous** and **Next** page a long list; an unavailable direction is disabled. **No modes in this profile.** is the empty state.

Selecting a row saves that profile's active mode, reloads every open radar using the same Profiles source, refreshes the Control Center, and closes the popup. A mode controls requirements, visible statuses, airborne limits, and whether structured rules apply; it does not change airport or insets. See [Profiles, Modes and Settings](Profiles-Modes-and-Settings).

## Groups

The **Groups** popup lists the active airport's AVISO groups in their configured order. Select a row to alternate between visible and hidden; the popup remains open. **Previous** and **Next** page long lists, and **No AVISO groups.** is the empty state.

One toggle affects both the main AVISO map and this radar's AVISO inset. It is a **per-radar, current-session** choice: it is not saved to the ASR or AVISO file and is not sent to another radar screen. Define names, order, and text/line/area membership through [AVISO and Groups](AVISO-and-Groups).

## Insets and presets

The upper block has four rows: **AVISO**, **SRW 1**, **Weather**, and **Timer**. Select the eye area to show or hide a window. **Reset** restores that inset's placement/view state while preserving visibility; it does not update or leave the active preset. If the popup cannot fit, it shows **Increase radar height.**

> [!IMPORTANT]
> Timer **Reset**, hiding Timer, and **No preset** do not cancel a running countdown. Presets do not store countdown values. Operate or cancel a countdown inside the Timer window.

Under **PRESET**, selecting a named row loads it immediately. At most four names are shown at once; use **Previous** and **Next** for more. **No inset presets.** means the active airport has none.

| Action | Result |
| --- | --- |
| **No preset** | Clears the active preset and linked movement, hides all four insets, and resets their interactions; it neither deletes a preset nor resets main-radar bounds |
| **Save current** | Immediately saves and activates the current arrangement as **Inset Preset**, **Inset Preset 2**, and so on |
| **Update** | Replaces the active preset with the current arrangement |
| **Rename** / **Duplicate** | Renames the active preset or creates and activates **Copy of _name_** |
| **Set default** / **Clear default** | Sets or clears the default for this airport |
| **Reload** | Restores the active preset's saved arrangement |
| **Delete** | Immediately removes the active preset; there is no confirmation |

Actions that require an active preset are disabled when none is active. **No preset** and **Save current** remain available. A preset records main-radar bounds; inset area, layout, visibility, and view/filter state; and linked-movement state. Its definition and airport default are shared through the Profiles source, while the selected preset and live layout belong to one radar screen's ASR.

There is **no Linked movement toggle** in the native Beta 5 Runtime Menu. A saved preset can retain that state, and **No preset** clears it. See [Insets](Insets) for window interaction and preset detail.

## Profile

The **Profile** popup lists **Default** first, then other profiles alphabetically. The active row is highlighted. **Previous** and **Next** page a long list; **No profiles.** is the empty state.

Selecting a profile saves the shared active choice, reloads every open radar using that Profiles source, refreshes the Control Center, and closes the popup. A profile supplies colors, target symbols and trails, tags, rules, RIMCAS settings, and its modes. It does not replace each screen's airport, inset layout, or active preset. Manage definitions through [Profiles, Modes and Settings](Profiles-Modes-and-Settings).

> [!NOTE]
> Profile and mode activation are shared by screens using the same Profiles file. Coordinate a change when several displays use it.

## CPDLC / PDC

The popup header dot is green only when Hoppie is connected; disconnected and connecting states are red.

| Control | State and action |
| --- | --- |
| **Login** | **Set...** when blank, otherwise the saved callsign; accepts 1–16 letters, numbers, `_`, or `-` |
| **Password** | **Set...** when absent or **Change...** when saved; opens **CPDLC Password** |
| **Poll** | Enabled only while connected; changes to disabled **Polling...** during a request |
| Connection | **Connect**, **Cancel** while connecting, or **Disconnect** when connected |

Login and Password cannot be edited while connecting or connected. **Connect** is enabled only with a EuroScope controller connection, a non-empty Login, and a saved Password. The Hoppie code is protected with Windows DPAPI; never expose it in a screenshot or log.

Under **PDC REMINDERS**, **Delay** and **Cooldown** use **-**, a numeric minute value, **+**, and **min**. They accept 0–1440 minutes and initially use 5 and 60. Timing controls are disabled while automatic reminders run.

**Check now** immediately queues reminders for eligible callsigns. It bypasses Delay but still applies cooldown and safety gates—it is **not a dry run**. **Run** starts automatic checks; **Stop** remains available if readiness is later lost and clears automatic tracking and queued automatic reminders. Readiness requires a controller connection, one agreed active airport, configured/current VACDM data, and a valid `.cdm` alias.

Hoppie connection is not required for PDC reminders, which post EuroScope `.msg` commands. Login, protected password, Delay, and Cooldown persist in EuroScope plug-in settings. Connection, polling, and **Run/Stop** are plug-in-wide session state; a reload starts disconnected/stopped. See [Datalink](Datalink) for aircraft eligibility, the PDC composer, and queue safeguards.

## Open Control Center and state ownership

**Open Control Center** closes any popup and opens or raises this radar's window on its last page. The Control Center defines reusable Profiles, Modes, Groups, Display, AVISO, Alerts, and data sources; it has no operational inset-preset or CPDLC page. See [Control Center](Control-Center).

| Scope | Examples |
| --- | --- |
| One radar / ASR | Airport, palette, menu position, live insets, active preset, selected data sources, Show FPS |
| One radar / session | AVISO group visibility |
| Shared Profiles source | Active profile and each profile's active mode; airport preset definitions/defaults; resolution setting |
| EuroScope plug-in settings | CPDLC Login/Password and PDC Delay/Cooldown |
| Loaded plug-in session | CPDLC connection/polling and PDC runner/queue |
| Windows user | Updater preferences |

Before controlling, confirm the intended airport, profile, and mode; required groups and insets; RIMCAS runway state; and the deliberate on/off state of optional integrations. Validate changes away from live traffic.
