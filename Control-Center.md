# Control Center

The Control Center is vSMR 2.0's persistent configuration workspace. Use it to define how targets and tags look, which operational modes exist, how an airport map is styled, how RIMCAS is configured, and where vSMR loads its data. Open it from **Open Control Center** in the native Runtime Menu, or enter `.smr` in EuroScope.

![Beta 5 Control Center Settings page](assets/screenshots/control-center-settings.png)

*Orientation view. This is the genuine Beta 5 interface in its 728 × 500 host area; the paths and values are sanitized preview data.*

> [!NOTE]
> Every close-up in this manual is a deterministic crop of an authentic Beta 5 Control Center screenshot. It does not depict an AI-generated or reconstructed interface.

## Window and navigation

| Interface | What it does |
| --- | --- |
| ![vSMR title bar and Close button](assets/screenshots/details/common-title-close.png) | Drag the striped title bar to move the window. **×** closes it. Wait for the saved confirmation and resolve any error banner before closing. |
| ![Control Center page rail](assets/screenshots/details/common-page-rail.png) | From top to bottom: **Display**, **AVISO**, **Alerts**, **Groups**, **Modes**, **Profiles**, **Settings**, then **Revert to saved configuration**. The blue button is the current page. |

The seven page areas are:

| Page | Purpose |
| --- | --- |
| **Display** | [[Colors|Control-Center-Display-Colors]], [[Icons and trails|Control-Center-Display-Icons]], [[Tags|Control-Center-Display-Tags]], and [[structured color rules|Control-Center-Display-Rules]] |
| **AVISO** | [[Geometry and palette colors|Control-Center-AVISO-Geometry]] or [[text, halos, and zoom visibility|Control-Center-AVISO-Text]] |
| **Alerts** | [[RIMCAS alert types, countdown timing, visibility, and runway pairs|Control-Center-Alerts]] |
| **Groups** | [[Named AVISO layers and their text, line, and area contents|Control-Center-Groups]] |
| **Modes** | [[Requirements, presentation limits, and visible target states|Control-Center-Modes]] |
| **Profiles** | [[Create, duplicate, rename, delete, select, and activate profiles|Control-Center-Profiles]] |
| **Settings** | [[Resolution preset, FPS, updater preferences, data sources, and recovery|Control-Center-Settings]] |

## Saving and Revert

There is no Save button. On profile-backed and AVISO editor pages, each complete, valid edit updates the live editor model, then a short debounce starts a serialized save. An edit made while an earlier snapshot is being written is queued and saved afterward.

```mermaid
flowchart LR
    E[Valid control edit] --> M[Live editor model]
    M --> D[Short debounce]
    D --> Q[Serialized save]
    Q --> F[Profiles and/or AVISO file]
    F --> R[Matching runtime state refreshes]
    I[Invalid or unfinished value] --> V[Validation feedback]
    V --> N[No invalid write]
```

Not every Control Center action ends in those two data files. Owner-screen choices such as **Show FPS** and the selected Night/Day palette also stage ASR state, while updater preferences use per-user updater storage. The palette is persisted per owner screen, but a Control Center save also applies it live to other open radars using the same Profiles source. [[Settings|Control-Center-Settings]] maps the individual persistence scopes.

The circular-arrow rail button is **Revert to saved configuration**. It reloads the last validated files from disk. If the current value is invalid or changes are still unsaved, vSMR asks before discarding them. Revert is not an Undo history and cannot reverse an edit that is already present in the saved file.

Beta 5 deliberately has no Undo, Redo, or routine per-save `.bak` creation. [[Settings|Control-Center-Settings]] always shows **Restore legacy .bak**, but enables it only when a separately validated legacy Profiles backup exists.

A persistent status banner can include its own **× / Dismiss status** action. That hides the message only; it does not repair a failed save, invalid source, or updater error. Depending on the condition, the banner can also offer **Restore legacy .bak**, **Defaults**, **Settings**, or **Assign to _ICAO_**. Restore and Defaults replace configuration data, Settings only navigates, and Assign moves airport-less legacy inset-preset metadata into the named active airport.

## Which configuration are you editing?

```mermaid
flowchart TD
    P[Active profile] --> D[Display pages]
    P --> M[Modes]
    P --> A[Alerts]
    ICAO[Active airport / AVISO source] --> G[AVISO Geometry and Text]
    ICAO --> GR[Groups]
    S[Owner radar screen / ASR] --> FPS[Show FPS and persisted active palette]
    FPS -. Control Center save live-syncs palette .-> O[Open radars sharing the Profiles source]
```

Selecting a row on the **Profiles** page does not activate it. Until **Set active** succeeds, Display, Modes, and Alerts continue to edit the active profile. AVISO and Groups operate on the active airport's validated AVISO source.

For the complete Runtime Menu relationship—including which choices are shared and which remain per radar screen—see [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]].

## Lists and selection

Manager pages place a list on the left and the selected item's editor on the right. Their bottom icons mean **New**, **Duplicate**, and **Delete**. Colors and Tags add collapsible section headings. Tags and AVISO styles also support Ctrl-click for additive selection and Shift-click for a range; their detailed pages explain batch-edit behavior.

With keyboard focus in a list, use Up/Down or Home/End to move through rows. Left/Right and Home/End move through a tab bar.

## Safe first exercise

1. Duplicate a profile rather than experimenting in the operational one.
2. Wait for the saved confirmation before activating that copy.
3. Change one visible property and verify it in a non-operational EuroScope session.
4. Restore the old active profile when the exercise is complete.
5. If an error banner appears, stop and resolve it before changing another source or profile.

## Related pages

- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
- [[Getting Started|Getting-Started]]
- [[Backup and Rollback|Backup-and-Rollback]]
- [[Troubleshooting and Diagnostics|Troubleshooting-and-Diagnostics]]
