# Control Center

The Control Center edits vSMR's reusable presentation, airport map, alert configuration, profiles, and data sources. Open it from **Open Control Center** in the native Runtime Menu. The command `.smr` opens **Settings**; `.smr editor` opens **Display**.

![Control Center Settings page](assets/screenshots/control-center-settings.png)

## Open and navigate

Drag the striped title bar to move the window. The title-bar **×** closes it. The vertical rail changes page; its blue button is the current page.

![Control Center page rail](assets/screenshots/details/common-page-rail.png)

| Rail button | Configuration |
| --- | --- |
| **Display** | [Colors, icons, trails, tags, and rules](Control-Center-Display) |
| **AVISO** | [Airport geometry and text styles](Control-Center-AVISO) |
| **Alerts** | [RIMCAS types, countdown bins, visibility, and runway pairs](Control-Center-Alerts) |
| **Groups** | [Named AVISO content layers](Control-Center-Groups) |
| **Modes** | [Requirements, limits, and visible target states](Control-Center-Modes) |
| **Profiles** | [Profile creation, selection, and activation](Control-Center-Profiles) |
| **Settings** | [Display options, sources, updates, and recovery](Control-Center-Settings) |
| **Revert to saved configuration** | Reloads the last validated Profiles and AVISO files from disk |

Display has **Colors**, **Icons**, **Tags**, and **Rules** tabs. AVISO has **Geometry** and **Text** tabs. Left/Right or Home/End moves through a focused tab bar.

Each rail page has its own guide. The navigation row at the top of every guide moves directly between all seven Control Center pages.

## Runtime controls and configuration

| Runtime Menu control | Related configuration |
| --- | --- |
| **Airport** | [AVISO geometry and text](Control-Center-AVISO), [Groups](Control-Center-Groups), and the [AVISO source](Control-Center-Settings#data-sources) |
| **Mode** | [Mode requirements, limits, statuses, and structured rules](Control-Center-Modes) |
| **Groups** | [Group names, order, and AVISO membership](Control-Center-Groups) |
| **Insets** | Operated and saved from the Runtime Menu; see [Insets](Insets) |
| **Profile** | [Profile creation, selection, and activation](Control-Center-Profiles) |
| **CPDLC / PDC** | Operated from the Runtime Menu; see [Datalink](Datalink) |
| **Open Control Center** | Opens or raises the editor described on this page |

Return to the [Runtime Menu](Runtime-Menu) for operational controls.

## Know what you are editing

```mermaid
flowchart TD
    P[Active profile] --> D[Display]
    P --> M[Modes]
    P --> A[Alerts]
    I[Active airport AVISO] --> V[Geometry and Text]
    I --> G[Groups]
    S[Owner radar / ASR] --> F[Show FPS, palette, source paths]
    U[Windows user] --> X[Updater preferences]
```

Display, Modes, and Alerts always edit the **active** profile. On the Profiles page, a blue row is merely selected for management; the dot marks the active profile. Selecting another row does not redirect those editors. Use **Set active** when the intended profile is ready.

Profile and mode activation are shared through the Profiles source. Every open vSMR screen using that file reloads the confirmed choice. AVISO Geometry, Text, and Groups instead edit the active airport's validated GeoJSON source.

Some settings remain local to one radar screen. **Show FPS**, the selected Profiles and AVISO paths, and the persisted Night/Day palette belong to its ASR. A palette saved through the Control Center is also applied live to other open radars using the same Profiles source, but those screens keep their own persisted ASR choice. Updater preferences belong to the current Windows user.

## Saving, errors, and Revert

There is no Save button. A complete, valid profile or AVISO edit enters the live model and is written automatically after a short delay. Saves are serialized, so a newer edit made while a write is in progress is queued behind it. Wait for the saved confirmation before activating another profile or mode or replacing a source.

Invalid or unfinished fields are not written. A persistent banner reports validation, source, save, or updater failures. Its **×** dismisses the message only; it does not fix the condition.

**Revert to saved configuration** reloads the validated files. If a value is invalid or work is still unsaved, vSMR asks before discarding it. Revert is not an edit history: there is no Undo or Redo, and once a change has reached the file, Revert cannot recover the earlier value. Normal saves do not create or refresh a `.bak`; **Restore legacy .bak** is enabled in Settings only when an older validated Profiles backup exists.

## Lists and manager actions

Manager pages put a list on the left and the selected record on the right. Their lower buttons are **New**, **Duplicate**, and **Delete**. Colors and Tags use collapsible headings. Tags and AVISO styles accept Ctrl-click for additive selection and Shift-click for a range; only the changed properties are propagated where batch editing is supported.

With a list focused, Up/Down moves one row and Home/End moves to the first or last row. Before a broad change, duplicate the relevant profile or data file, make one coherent edit at a time, and resolve any error before continuing.

## Make a controlled change

1. Confirm the dotted active profile, active mode, airport, and source paths.
2. Duplicate the profile or back up the AVISO file before a broad edit.
3. Change the smallest useful set of controls and wait for the saved confirmation.
4. If a profile or mode must change, select it and use **Set active** only after the editor is clean.
5. Verify the affected main view, insets, tags, groups, or RIMCAS behavior before relying on it operationally.
