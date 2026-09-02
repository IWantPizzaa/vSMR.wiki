# Control Center — Settings

**Control Center:** [Overview](Control-Center) · [Display](Control-Center-Display) · [AVISO](Control-Center-AVISO) · [Alerts](Control-Center-Alerts) · [Groups](Control-Center-Groups) · [Modes](Control-Center-Modes) · [Profiles](Control-Center-Profiles) · **Settings**

The **Settings** page manages screen-local presentation options, data sources, updater preferences, and recovery actions. The `.smr` command opens the Control Center on this page.

![Settings page](assets/screenshots/control-center-settings.png)

## Display options

**Resolution** offers 1080p, 2k, and 4k and writes `small_icon_boost_resolution_preset` across every profile in the active source. The declared scales are 1.00, 1.25, and 1.55, but Beta 5's target renderer does not consume the getter, so the setting does not guarantee a visible size change. **Show FPS** is stored only in the current radar's ASR.

## Update preferences

Automatic-update preferences belong to the Windows user. **Channel** selects Stable or Beta eligibility. **Download verified updates** depends on **Check GitHub when EuroScope starts**; **Activate verified runtime before load** depends on download being enabled. **Protect locally edited AVISOs** governs optional reload/migration handling.

Contextual buttons can queue **Retry next startup**, **Reload AVISOs**, clear a skipped release, or open validated release notes. Beta 5 itself remains manual-install only; see [Installing and Updating](Installing-and-Updating).

## Data sources

The **Profiles** and **AVISO GeoJSON** fields are read-only. **Computer…** opens a native picker. **GitHub…** accepts a credential-free HTTPS file URL from `github.com` or `raw.githubusercontent.com`, then validates the downloaded Profiles array or GeoJSON FeatureCollection before replacement.

Both paths are stored per radar/ASR. Replacement warns before discarding unsaved edits. The Profiles source feeds [Profiles](Control-Center-Profiles), [Modes](Control-Center-Modes), [Display](Control-Center-Display), and [Alerts](Control-Center-Alerts). The AVISO source feeds [AVISO](Control-Center-AVISO) and [Groups](Control-Center-Groups) for the airport selected in the Runtime Menu.

## Recovery

**EuroScope alias** shows the discovered alias path. **Restore legacy .bak** is enabled only for a validated older Profiles backup and restores Profiles only. **Bundled defaults** confirms before loading bundled Profiles and, when available, the active airport AVISO. It does not reset updater preferences, ASR settings, CPDLC credentials, or other airports.

Use the Control Center's **Revert to saved configuration** action to reload the current validated files. Revert is not history and cannot recover a value already written to disk. See [Commands and Troubleshooting](Commands-and-Troubleshooting) for diagnostics and recovery order.

## Related runtime controls

- [Airport](Runtime-Menu#airport) determines which AVISO document is active.
- [Mode](Runtime-Menu#mode) and [Profile](Runtime-Menu#profile) activate definitions from the selected Profiles source.
- [Open Control Center](Runtime-Menu#open-control-center) raises this radar screen's editor.
