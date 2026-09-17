# Control Center

Open the Control Center from the Runtime Menu. `.smr` opens Settings; `.smr editor` opens Display. Drag the title bar to move it and use its close button to hide it.

| Page | Configuration |
| --- | --- |
| [Display](Control-Center-Display) | Colors, icons, trails, tags and Rules |
| [AVISO](Control-Center-AVISO) | Airport geometry and text styles |
| [Alerts](Control-Center-Alerts) | Alert types, timing, visibility and manual runway closure state |
| [Groups](Control-Center-Groups) | AVISO content groups |
| [Modes](Control-Center-Modes) | Requirements, limits and visible target states |
| [Profiles](Control-Center-Profiles) | Manage definitions and select this screen's active profile |
| [Settings](Control-Center-Settings) | UI theme, rendering resolution, FPS, sources, updates and recovery |

Display has Colors, Icons, Tags and Rules tabs; AVISO has Geometry and Text. Focused tab bars support Left/Right and Home/End. Delayed tooltips explain controls.

## Editing and scope

Display, Modes and Alerts edit the **active profile**. A selected row on Profiles is only a management selection; the dot marks the active profile. Use Set active to change what the editors operate on.

Active-profile selection is independent for each radar screen and saved with its ASR. Profile definitions, their display modes and the Profiles source remain shared. Editing a definition can affect another screen using it, but selecting a different profile does not select it in other ASRs.

AVISO Geometry, Text and Groups edit the active airport's validated GeoJSON. Palette choices are separate from the Night/Day interface theme. Settings explains which choices are screen-local and which belong to a profile.

## Saving and recovery

Valid edits are applied and saved through a serialized, debounced save queue. Watch the status message; invalid or conflicting edits must be resolved. A newer edit is queued while an earlier save is in progress.

**Revert to saved configuration** reloads the last validated files. It is not an undo history and cannot recover edits already overwritten by autosave. Undo/Redo and legacy profile .bak restoration are no longer provided. Settings also offers Bundled defaults; keep separate backups before recovery or source replacement.

Copy/Paste is available for profile colors, tags, Rules and AVISO geometry/text styles. Multi-selection applies where supported by the editor.

## Operational controls

The Runtime Menu selects airport, mode and profile, toggles map groups/insets, manages inset presets and opens the vSID/CPDLC panels. See [Runtime Menu](Runtime-Menu).

Resolution presets change AVISO and aircraft rendering only; the Control Center and menu dimensions stay unchanged.







