**Control Center:** [Overview](Control-Center) · [Display](Control-Center-Display) · [AVISO](Control-Center-AVISO) · [Alerts](Control-Center-Alerts) · [Groups](Control-Center-Groups) · [Modes](Control-Center-Modes) · [Profiles](Control-Center-Profiles) · **Settings**

The Settings page manages display options, data sources, updater preferences and recovery. The command `.smr` opens it.

## Display

**UI theme — Night/Day** changes the interface colors independently from the AVISO Dark/Light/Real palette. It affects the Control Center, Runtime Menu and themed inset presentation.

**Resolution** is stored with the active profile:

| Preset | Rendering scale |
| --- | --- |
| 1080p | 100% |
| 2K | 133% |
| 4K | 200% |

It scales AVISO label/line rendering and aircraft icons, trails, tags and their hit areas, including radar insets. It does **not** resize menus, the Control Center, inset borders/buttons, Weather, Timer or FPS text. Geographic coordinates and radar zoom are unchanged.

**Show FPS** controls the screen's FPS overlay. UI theme and Show FPS are screen/ASR settings; resolution belongs to the shared profile.

## Update preferences

Preferences belong to the Windows user. Channel selects Stable or Beta eligibility. Download verified updates depends on checking GitHub at startup; automatic runtime activation depends on download being enabled.

Protect locally edited AVISOs governs optional reload/migration handling. Contextual actions can queue Retry next startup, Reload AVISOs, clear a skipped release or open validated release notes.

Update support depends on the actual installed package's trusted signer, metadata and loader. Do not assume beta.6 is automatically installable merely because these controls are visible. See [Installing and Updating](Installing-and-Updating).

## Data sources

The Profiles and AVISO GeoJSON path fields are read-only in the hosted Control Center. Computer opens the native picker. GitHub accepts supported credential-free HTTPS file URLs and validates the downloaded document before replacement.

The selected Profiles source and definitions are shared. Reloading or replacing definitions preserves each ASR's active-profile name where possible; a missing profile falls back to Default or the first available profile. AVISO editing applies to the selected airport/source. Verify the displayed paths and airport before replacing data.

EuroScope alias shows the detected alias-file path. It does not enable the removed PDC/CDM reminder workflow.

## Recovery

Use Revert to saved configuration in the rail to reload saved data. **Bundled defaults** provides recovery to supplied configuration; read the confirmation before replacing custom definitions.

There are no Undo/Redo controls or legacy profile .bak restore action. Keep external backups of custom profiles, maps and ASRs.
