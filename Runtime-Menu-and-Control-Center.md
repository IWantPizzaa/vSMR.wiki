# Runtime Menu and Control Center

The Runtime Menu and Control Center are two views of the same live vSMR system. The Runtime Menu keeps operational actions inside EuroScope; the Control Center gives persistent definitions enough room to be edited clearly. A change made in either interface can therefore affect what the other interface lists, selects, or displays.

```mermaid
flowchart TB
    R[Runtime Menu] -->|select airport, profile, mode, groups, insets, datalink actions| S[(Live vSMR state)]
    C[Control Center] -->|define profiles, modes, presentation, maps, alerts, groups, sources| S
    S --> V[Main EuroScope view]
    S --> A[AVISO inset]
    S --> W[SRW 1]
    S --> O[Alerts and overlays]
    S --> R
    S --> C
```

## Use the Runtime Menu to operate

The native Runtime Menu contains the current airport indicator and six principal actions:

| Control | Immediate purpose |
| --- | --- |
| **Airport ICAO** | Edit the active airport for this radar screen |
| **Mode** | Select one of the active profile's display modes |
| **Groups** | Show or hide AVISO groups for this screen and session |
| **Insets** | Show, reset, and manage or recall inset layouts |
| **Profile** | Select the presentation and behavior definition |
| **CPDLC / PDC** | Manage connection and PDC-reminder actions |
| **Open Control Center** | Open the persistent configuration editor |

Drag the striped handle to move the menu. Right-click it to minimize or expand the menu. See [[Runtime Menu overview|Runtime-Menu-Overview]] for the rail and common popup behavior; [[Runtime Menu and daily use|Runtime-Menu-and-Daily-Use]] is the index and session checklist for every detailed popup guide.

## Use the Control Center to define

![vSMR 2.0 Control Center Settings page](assets/screenshots/control-center-settings.png)

*An authentic render of the bundled vSMR 2.0 Beta 5 Control Center. Paths and values are sanitized sample state.*

The Control Center rail opens **Display**, **AVISO**, **Alerts**, **Groups**, **Modes**, **Profiles**, and **Settings**. Display is divided into **Colors**, **Icons**, **Tags**, and **Rules**; AVISO is divided into **Geometry** and **Text**.

Valid field edits apply to the live model and are written automatically after a short debounce. Use the circular-arrow rail action, **Revert to saved configuration**, to cancel queued writes and restore the last validated data on disk.

## Follow a setting to its result

| Define or edit in the Control Center | Select or observe in EuroScope |
| --- | --- |
| **Profiles** | The entry appears in Runtime Menu -> **Profile**; activation loads its complete presentation |
| **Modes** | The entry appears in Runtime Menu -> **Mode**; its requirements and filters change target/tag presentation |
| **Groups** | The entry appears in Runtime Menu -> **Groups**; the runtime action changes map visibility |
| **Display -> Colors** | Target, tag, RIMCAS, and SRW colors change in the rendered views |
| **Display -> Icons** | Symbol style, scale, and moving-aircraft trails change in the main and radar-inset views |
| **Display -> Tags / Rules** | Normal and detailed tag content and conditional colors change on matching targets |
| **AVISO -> Geometry / Text** | Airport geometry, background, labels, and halos change in the map views |
| **Alerts** | RIMCAS monitoring and presentation use the configured alert types, timings, runways, and visibility mode |
| **Settings** | Resolution, display diagnostics, data sources, and update behavior change for their documented scope |

## Know who owns the state

The visible screen is assembled from several scopes. This is why two open radar screens can share a profile but use different airports and inset layouts.

| Scope | Examples | Consequence |
| --- | --- | --- |
| One radar screen / ASR | Active airport, Night/Day palette, menu position, inset state, active preset, selected Profiles/AVISO sources, Show FPS | These choices persist independently per screen; a Control Center palette save additionally applies the chosen palette live to open screens using the same Profiles source |
| One radar screen, current session | AVISO group visibility | A group toggle is neither broadcast nor restored as an ASR choice |
| Shared Profiles source | Active profile and mode, airport-keyed inset-preset definitions, resolution preset | Profile or mode activation reloads every open screen using that file |
| Active profile | Colors, symbols, trails, tags, rules, RIMCAS settings, available modes | Selecting another profile changes the complete reusable presentation |
| Active airport's AVISO data | Geometry, Night/Day styles, text, groups, background | Editing the map changes the airport-specific presentation |
| EuroScope plug-in settings | Hoppie login, DPAPI-protected password, reminder Delay and Cooldown | These values persist for the plug-in and are common to its radar screens |
| Loaded plug-in session | CPDLC connection/polling state, PDC runner, tracking, and queued reminders | Every radar menu observes the same live state; reloading the plug-in resets it |
| Windows user | Updater preferences | These settings are not tied to one radar screen |

An inset preset has two parts: its definition is stored in shared Profiles metadata under an airport, while the currently active preset and live placement belong to one radar screen's ASR.

## A safe working sequence

1. Set the active airport in the Runtime Menu.
2. Select the intended profile and mode, remembering that both choices are shared with screens using the same Profiles file.
3. Make persistent changes in the relevant Control Center page.
4. Return to EuroScope and verify the result in the main view and any affected inset.
5. Test Night and Day palettes, representative target states, and RIMCAS behavior where relevant.

Continue with [[Control Center]] for saving and recovery behavior, or [[Concepts and Architecture|Concepts-and-Architecture]] for the deeper runtime and data model.
