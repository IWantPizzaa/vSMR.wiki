# Profiles, modes and settings

Profiles contain Display definitions, modes, and RIMCAS settings. Profile and mode activation are shared by every open vSMR screen using the same Profiles source; selecting a row alone changes nothing in the runtime.

## Profiles

![Active and selected profiles](assets/screenshots/details/profiles-selection-state.png)

The dot identifies the active profile; blue identifies the row selected for management. **New** clones the active profile as `New profile`. **Duplicate** copies the selected row and appends ` copy`. **Delete** confirms and cannot remove the final profile. If the active profile is deleted, a remaining profile becomes both active and selected after the save/reload completes.

**Name** identifies the profile in this list and the Runtime Menu; an empty value becomes `Profile`. An inactive selection shows **Set active**. Activation is refused while dirty or unapplied input remains, so let autosave finish or use Revert first. After host confirmation, the button reads **Active** and all same-source screens reload the profile.

## Modes

![Mode requirements, limits, and statuses](assets/screenshots/control-center-modes.png)

A mode is a presentation/filter definition inside the active profile. The active mode is dotted. **New**, **Duplicate**, **Delete**, **Name**, and **Set active** behave like their profile counterparts; the final mode cannot be deleted, and activation is likewise refused until current edits are saved or reverted. New modes start with all statuses visible, Accept pilot squawk and Structured rules enabled, the other requirements clear, and 5,500 ft / 250 kt limits. An empty name becomes `Mode`.

Requirements are evaluated together:

| Toggle | Effect |
| --- | --- |
| **Assigned squawk** | Requires the assigned-squawk match for tag visibility; the target symbol may remain |
| **Accept pilot squawk** | Accepts valid pilot correlation, without bypassing an Assigned-squawk mismatch |
| **Clearance** | Requires vSMR clearance state |
| **Valid TSAT** / **Active TOBT** | Require current VACDM states; missing or stale data correctly filters the target |
| **Tower filter** | Applies the tower-oriented target-role filter |
| **Structured rules** | Enables the conditional colors on [Display](Display-Configuration#rules) |

**Max altitude (ft)** accepts 0–60,000 in 100 ft steps; **Max speed (kt)** accepts 0–1,000 in 10 kt steps. Zero disables that limit. Above 50 kt, the limits can omit a target from the main display and radar insets, but never remove it from RIMCAS processing.

Under **Visible statuses**, **All** or **None** changes the complete set. Individual choices are No Status, Push, Startup, Taxi, Line Up, Departure, On Runway, Airborne, Arrivals, No FPL, and Uncorrelated.

## Settings

![Settings page](assets/screenshots/control-center-settings.png)

**Resolution** offers 1080p, 2k, and 4k and writes `small_icon_boost_resolution_preset` across every profile in the active source. The declared scales are 1.00, 1.25, and 1.55, but this version's target renderer does not consume the getter, so the setting does not currently guarantee a visible size change. **Show FPS** is stored only in the current radar's ASR.

Automatic-update preferences belong to the Windows user. **Channel** selects Stable or Beta eligibility. **Download verified updates** is disabled when **Check GitHub when EuroScope starts** is off; **Activate verified runtime before load** is disabled when download is off. **Protect locally edited AVISOs** governs optional reload/migration handling. Contextual buttons can queue **Retry next startup**, **Reload AVISOs**, clear a skipped release, or open validated release notes. Beta 5 itself remains manual-install only; see [Installing and Updating](Installing-and-Updating).

The **Profiles** and **AVISO GeoJSON** source fields are read-only. **Computer…** opens a native picker; **GitHub…** accepts a credential-free HTTPS file URL from `github.com` or `raw.githubusercontent.com`, then validates the downloaded Profiles array or GeoJSON FeatureCollection before replacement. Both source paths are stored per radar/ASR, and replacement first warns if it would discard unsaved edits.

**EuroScope alias** shows the discovered alias path. **Restore legacy .bak** is enabled only for a validated older Profiles backup and restores Profiles only. **Bundled defaults** confirms before loading bundled Profiles and, when available, the active airport AVISO; it does not reset updater preferences, ASR settings, CPDLC credentials, or other airports.
