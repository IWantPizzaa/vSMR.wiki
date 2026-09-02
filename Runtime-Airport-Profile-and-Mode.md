# Airport, Profile, and Mode

These three controls establish the context in which the rest of the radar display operates:

```mermaid
flowchart LR
    A["Airport<br/>this radar / ASR"] --> X["airport data + runway context<br/>groups + inset presets"]
    P["Profile<br/>shared Profiles source"] --> Y["complete presentation<br/>and available modes"]
    M["Mode<br/>inside active profile"] --> Z["requirements + filters<br/>for the current task"]
```

Set the airport first, then the profile, then the mode.

## Airport — choose this radar's operating context

The narrow text button at the top of the expanded rail displays the current airport. Its tooltip is **Edit active airport**.

1. Select the airport text.
2. EuroScope opens an inline edit field prefilled with the current value.
3. Enter the exact four-letter ICAO and confirm.

vSMR trims the entry and converts it to uppercase. A blank entry is ignored. The field does not itself reject every non-four-character value, so treat the four-letter format as an operational requirement rather than relying on validation.

> [!WARNING]
> Use one unambiguous four-letter ICAO. Automatic PDC reminders resolve one plug-in-wide airport from all open vSMR radar screens. If even one live screen has a different or invalid value, **Run** and **Check now** cannot become ready.

Changing the airport performs a complete context handover for this radar:

```mermaid
flowchart TB
    E["Confirm new ICAO"] --> S["Save outgoing airport's live inset state"]
    S --> L["Load new AVISO + runway / RIMCAS context"]
    L --> I["Load this airport's ASR inset state<br/>or its default preset"]
    I --> C["Refresh Control Center + prewarm AVISO"]
```

The new airport is stored with this radar screen's ASR. It changes the active AVISO source, available groups, weather and runway context, and airport-keyed preset state. It does **not** select another profile or mode. The Night/Day palette is also separate ASR state; changing airport does not choose it for you. There is no equivalent active-airport field in the Control Center: set it here.

The Control Center follows the new airport context. Its AVISO and Groups pages now edit what belongs to that airport; the active AVISO file must also validate for it. See [[Control Center — AVISO Geometry|Control-Center-AVISO-Geometry]], [[AVISO Text|Control-Center-AVISO-Text]], [[Groups|Control-Center-Groups]], and [[Settings|Control-Center-Settings]].

## Profile — choose the complete presentation

Select the card-symbol rail button. Its tooltip is **Profile: _name_** when a profile is active.

### Popup anatomy

| Visible part | Meaning or action |
| --- | --- |
| Header **Profile** | Identifies the popup |
| Header **x** | Closes it without changing the profile |
| Radio marker + accent row | The active profile |
| Any profile row | Selects that profile immediately |
| **Previous** / **Next** | Moves through a long list; the unavailable direction is non-clickable |
| **No profiles.** | Exact empty state when the Profiles source contains no entries |

**Default** is listed first. Other names follow in case-insensitive alphabetical order. Page controls appear only when the available radar height cannot show every row; each action advances or returns five source entries.

Selecting a row saves the active choice in the shared Profiles source, updates the ASR's active-profile reference, reloads every open radar using that source, refreshes open Control Centers, and closes the popup. This is true even though the rail itself belongs to one screen.

> [!NOTE]
> Profile activation is shared, not a private per-screen preview. Coordinate it if multiple open radar screens use the same Profiles file.

If the choice cannot be saved, EuroScope reports the title **Profile** and the message **The profile could not be saved. vSMR reloaded the current file.** The previous valid file is reloaded.

A profile supplies the reusable presentation: display colors, symbols and trails, tag layouts, conditional rules, RIMCAS configuration, and its modes. It does not replace this radar's airport, live inset positions, or active preset. Preset definitions remain shared airport-keyed metadata, not a separate list inside each profile.

Use [[Control Center — Profiles|Control-Center-Profiles]] to create, duplicate, rename, delete, or activate profiles. Its result appears here:

```mermaid
flowchart LR
    C["Control Center · Profiles<br/>name / duplicate / delete / active"] --> R["Runtime · Profile<br/>rows + active marker"]
    R --> V["Radar result<br/>colors · icons · tags · rules · alerts"]
```

The visible result is defined further in [[Display Colors|Control-Center-Display-Colors]], [[Display Icons|Control-Center-Display-Icons]], [[Display Tags|Control-Center-Display-Tags]], [[Display Rules|Control-Center-Display-Rules]], and [[Alerts|Control-Center-Alerts]].

## Mode — filter the active profile

Select the eye-symbol rail button. Its tooltip is **Mode: _name_** when a mode is active. Only modes belonging to the active profile appear.

### Popup anatomy

| Visible part | Meaning or action |
| --- | --- |
| Header **Mode** | Identifies the popup |
| Header **x** | Closes it without changing the mode |
| Radio marker + accent row | This profile's active mode |
| Any mode row | Selects that mode immediately |
| **Previous** / **Next** | Moves through a long list by five source entries; unavailable direction is non-clickable |
| **No modes in this profile.** | Exact empty state |

Selecting a row saves the active mode inside the current profile, reloads every open radar using the same Profiles source, re-evaluates display rules, refreshes open Control Centers, and closes the popup.

If saving fails, EuroScope reports the title **Display mode** and the message **The display mode could not be saved. vSMR reloaded the current file.**

Each profile owns its own active mode. When several screens share the Profiles source, selecting a mode changes that stored choice everywhere; returning to a different profile restores that profile's own active-mode selection. A mode change does not alter airport, insets, or presets.

Use [[Control Center — Modes|Control-Center-Modes]] to create, duplicate, rename, delete, or activate modes and to edit their requirements, visible statuses, airborne altitude/speed limits, and structured-rules option:

```mermaid
flowchart LR
    C["Control Center · Modes<br/>requirements · status · limits · rules"] --> R["Runtime · Mode<br/>name + active marker"]
    R --> T["Main radar + SRW 1<br/>targets / tags included by that mode"]
```

Those options affect the radar result; they do not create extra controls inside the Runtime Menu popup.

## Profile or mode?

| Change | Choose when... | Shared effect |
| --- | --- | --- |
| **Profile** | The complete presentation or behavior set must change | Reloads all screens using the source and changes the available Mode list |
| **Mode** | The same profile needs a different operational filter | Reloads those screens using the active profile's newly selected mode |

Continue with [[AVISO Groups|Runtime-AVISO-Groups]], [[Insets and presets|Runtime-Insets-and-Presets]], or the complete [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]] relationship map.
