**Control Center:** [Overview](Control-Center) · [Display](Control-Center-Display) · [AVISO](Control-Center-AVISO) · [Alerts](Control-Center-Alerts) · [Groups](Control-Center-Groups) · [Modes](Control-Center-Modes) · [Profiles](Control-Center-Profiles) · **Settings**

The **Settings** page manages screen-local presentation options, data sources, updater preferences, and recovery actions. The `.smr` command opens the Control Center on this page.

![Settings page](assets/screenshots/control-center-settings.png)

## Update preferences

Automatic-update preferences belong to the Windows user. **Channel** selects Stable or Beta eligibility. **Download verified updates** depends on **Check GitHub when EuroScope starts**; **Activate verified runtime before load** depends on download being enabled. **Protect locally edited AVISOs** governs optional reload/migration handling.

Contextual buttons can queue **Retry next startup**, **Reload AVISOs**, clear a skipped release, or open validated release notes. Beta 5 itself remains manual-install only; see [Installing and Updating](Installing-and-Updating).

## Data sources

The **Profiles** and **AVISO GeoJSON** fields are read-only. **Computer…** opens a native picker. **GitHub…** accepts a credential-free HTTPS file URL from `github.com` or `raw.githubusercontent.com`, then validates the downloaded Profiles array or GeoJSON FeatureCollection before replacement.

Both paths are stored per radar/ASR. Replacement warns before discarding unsaved edits. The Profiles source feeds [Profiles](Control-Center-Profiles), [Modes](Control-Center-Modes), [Display](Control-Center-Display), and [Alerts](Control-Center-Alerts). The AVISO source feeds [AVISO](Control-Center-AVISO) and [Groups](Control-Center-Groups) for the airport selected in the Runtime Menu.
