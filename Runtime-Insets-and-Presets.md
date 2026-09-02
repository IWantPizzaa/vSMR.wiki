# Insets and presets

The **Insets** popup has two jobs: operate each inset window now, and manage named arrangements for the active airport.

```mermaid
flowchart LR
    W["WINDOWS<br/>show / hide · Reset"] --> L["Live state<br/>this radar / ASR"]
    P["PRESET<br/>save / load / manage"] --> D["Definitions<br/>shared Profiles source + airport"]
    D --> L
```

## Open the popup

Select the monitor-symbol rail button. Its four small dots show, in order, whether **AVISO**, **SRW 1**, **Weather**, and **Timer** are visible. A bright dot means visible.

The popup header is **Insets**; select its **x** to close it. If the complete popup cannot fit into the usable radar height, its only body message is **Increase radar height.** Enlarge the radar area before trying to operate it.

## Operate one inset

The upper block always uses these exact rows:

| Row | Window | Eye / slashed eye | **Reset** |
| --- | --- | --- | --- |
| **AVISO** | Secondary AVISO map | Show / hide | Restore this AVISO inset's default view and interaction state |
| **SRW 1** | Secondary radar window | Show / hide | Restore its pan, scale, altitude/rotation, layout, and interaction defaults |
| **Weather** | METAR-derived weather panel | Show / hide | Restore its layout and interaction defaults |
| **Timer** | Four one- to four-minute timers | Show / hide | Restore its window layout and interaction defaults |

Selecting the visibility region toggles that window immediately. Hiding a window also clears its active mouse interaction. Selecting **Reset** preserves whether the window is visible while resetting that inset's view/layout state; its tooltip is **Reset this inset view**.

Both actions save the live state for this radar and active airport in the ASR, and the popup remains open.

> [!NOTE]
> **Reset** is not a preset action. It neither leaves the active preset nor rewrites, reloads, or deletes that preset. Use **Update** if the reset arrangement should replace the saved definition.

> [!IMPORTANT]
> **Timer → Reset** restores the Timer window's placement/view state; it does **not** clear a running countdown. Hiding **Timer** or selecting **No preset** also leaves countdowns running. Operate or cancel countdowns inside the Timer window itself.

## Read the PRESET list

Below the four windows, **PRESET** introduces the saved arrangements for the active airport.

| Visible state | Meaning |
| --- | --- |
| Radio marker + accent row | The active preset on this radar |
| Preset-name row | Load that preset immediately; the popup stays open |
| **No inset presets.** | Exact empty state for this airport/source |
| **Previous** / **Next** | Move back/forward by four presets when more than four exist; unavailable direction is non-clickable |

Loading a row replaces the live arrangement with its saved state and records that active preset in this radar's ASR.

## Use every preset action

| Button | When enabled | Exact result |
| --- | --- | --- |
| **No preset** | Always | Clears the active-preset link and linked movement; hides all four insets; resets their interactions; saves the ASR. It does not delete any definition or reset the main radar's geographic bounds. |
| **Save current** | Always; shown as the primary/accent action | Saves and activates the present arrangement immediately. No name prompt appears; vSMR chooses **Inset Preset**, then **Inset Preset 2**, and so on, case-insensitively avoiding duplicates. |
| **Update** | A valid preset is active | Overwrites that definition with the current arrangement, including the current linked-movement state. |
| **Rename** | A valid preset is active | Opens an inline editor prefilled with its name. Blank input is ignored; a duplicate name fails. |
| **Duplicate** | A valid preset is active | Immediately creates and activates a copy named **Copy of _name_**, adding a suffix if needed. |
| **Set default** | See the default-state table below | Makes the active preset the airport default. |
| **Clear default** | See the default-state table below | Removes the airport's default marker without deleting the preset. |
| **Reload** | A valid preset is active | Discards unsaved live arrangement changes and reloads that active definition. |
| **Delete** | A valid preset is active; danger styling | Immediately removes the shared definition, clears its default marker if necessary, and clears active/link state on affected open screens. There is no confirmation. |

> [!WARNING]
> **Delete** happens immediately and has no confirmation dialog. Check the active radio row before selecting it. **No preset** is the non-destructive way to leave preset mode.

After a successful rename, EuroScope reports **Renamed inset preset: _name_** under **Inset Presets**. A failure reports **Failed to rename active inset preset.** under Config.

### Read Set default / Clear default

The same button location changes label and availability:

| Current state | Label | Enabled? | Selecting it |
| --- | --- | --- | --- |
| No active preset, no default | **Set default** | No | Nothing |
| Active preset, no default | **Set default** | Yes | Makes active preset default |
| Active preset is already default | **Clear default** | Yes | Clears default |
| Active preset differs from default | **Set default** | Yes | Replaces default with active preset |
| No active preset, but a default exists | **Clear default** | Yes | Clears existing default |

The default is consulted for this airport when a radar has no saved live arrangement to restore. It is not an instruction to force every open radar into that preset immediately.

## Know what a preset captures

```mermaid
flowchart TB
    P["Inset preset"] --> M["Main radar<br/>geographic bounds"]
    P --> A["AVISO<br/>area · center · scale · layout · visibility"]
    P --> S["SRW 1<br/>area · pan · scale · altitude filter<br/>rotation · layout · visibility"]
    P --> W["Weather<br/>area · layout · visibility"]
    P --> T["Timer<br/>area · layout · visibility"]
    P --> L["linked_movement"]
```

The saved main-view data also contains zoom information; loading restores the geographic bounds. Timer countdown values are **not** captured.

### Linked movement

There is no **Linked movement** button, toggle, or slider in the native Beta 5 Runtime Menu. A preset can store the state, and **Update**, **Reload**, preset selection, and **No preset** preserve or apply it as described above. When active, it links the secondary AVISO center/scale to the main view; **No preset** clears it.

The hidden browser preview contains a linked-movement control, but that preview is not loaded as operational host UI and must not be treated as a native menu control.

There is likewise no operational inset-preset page in the Control Center host. Manage these actions with the native popup; use reviewed Profiles JSON only for metadata not exposed in the interface.

## Understand ownership and persistence

| State | Storage and scope |
| --- | --- |
| Window visibility, size/location/view, active preset | Current radar's ASR, keyed to airport |
| Preset definition | Shared Profiles source under the active four-letter airport |
| Airport default | Same shared Profiles source and airport |
| Timer countdowns | Live only; never part of a preset |

```mermaid
flowchart LR
    F["Profiles source"] -->|"preset definitions for ICAO"| R1["Radar A · its active preset + live layout"]
    F -->|"same definitions"| R2["Radar B · independent active preset + live layout"]
```

Thus two screens can see the same preset names but use different selected presets, visibility, positions, and views. Changing airport saves the outgoing live state and restores the incoming airport's live state or default.

For detailed inset interaction, filters, timer operation, and linked movement, see [[Insets]]. For the Profiles-file relationship, see [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]] and [[Control Center — Settings|Control-Center-Settings]].
