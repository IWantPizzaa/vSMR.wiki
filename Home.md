# vSMR 2.0.0

This manual describes the **2.0.0 release-preparation source**, including its current bundled data. The final package has not been published: outstanding resource/dependency permissions are listed under [Development and Releases](Development-and-Releases). Check the release notes for the package you actually install.

Documentation checked on **2026-10-06** against `main` at [`cb5557e`](https://github.com/IWantPizzaa/vSMR/commit/cb5557efdbd2f19423ddb9f4f7b8448f25fff1f0), which includes all changes in `dev` at `0cf67b2`. Both branches contain the same application files at this snapshot, including RDF list operation with the overlay off and exclusion of EGKK from recent airports. Updating code or this wiki does not publish a package or an update feed.

vSMR is an airport surface-movement display for 32-bit EuroScope. It combines airport mapping, aircraft targets and tags, runway monitoring, inset tools, and optional controller integrations.

![LFPG AVISO in a disconnected EuroScope session, with the runtime rail and Timer](https://raw.githubusercontent.com/wiki/IWantPizzaa/vSMR/assets/screenshots/current-2026-10-06/aviso-lfpg.png)

Actual screenshot captured in EuroScope on 2026-10-06. This locally configured LFPG view illustrates the interface, not the bundled default palette; map colors and visibility depend on the selected settings.

> Verify airport, map, profile, runway monitoring, and alerts before controlling. Development and validation-only packages are not official releases.

## Current features

- NOVA, aircraft-silhouette Icon, Triangle and Diamond symbols, configurable trails, normal/detailed tags, and conditional color rules. Tag font sizes are entered in pixels.
- 160 bundled airport AVISO maps with shared geometry, labels and groups; Dark/Light palettes and Real where supplied, including LFBO, LFLL and LFSB. Runway-driven group visibility remains manually overridable until the next runway change.
- Rendering resolution presets for AVISO and aircraft icons/tags, without resizing menus or other UI.
- Independent active profiles for each ASR, reusable display modes, and airport-scoped inset presets.
- Select All in multi-selection editors and confirmed, scoped Reset actions for selected styles and profile sections.
- RIMCAS runway monitoring that follows EuroScope's active-airport runway selection.
- AVISO, SRW 1, Weather and Timer insets on native vSMR and CoFrance v2. AVISO tag actions match the main view, and timer countdowns are shared across views.
- Automatically sized METAR detail, down to ICAO/wind/QNH, with all-open-airports or single-airport selection and paging without enlarging snapped windows.
- Optional CDM, Ramp Agent and vSID data through EuroScope Plugin Bridge; current vSID rules/areas/automatic-configuration snapshots drive the Runtime Menu.
- Manual Hoppie CPDLC/PDC workflows, native TrackAudio RDF and an optional latched `TX` list item for ground aircraft.

The former VACDM HTTP integration and automatic PDC/CDM reminder workflow are no longer available. Detailed change history is maintained in the [project changelog](https://github.com/IWantPizzaa/vSMR/blob/main/CHANGELOG.md); package availability is listed on [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases).

## Manual contents

- [Installing and Updating](Installing-and-Updating)
- [Runtime Menu](Runtime-Menu)
- [Control Center](Control-Center): [Display](Control-Center-Display), [AVISO](Control-Center-AVISO), [Alerts](Control-Center-Alerts), [Groups](Control-Center-Groups), [Modes](Control-Center-Modes), [Profiles](Control-Center-Profiles), [Settings](Control-Center-Settings)
- [Targets and Tags](Targets-and-Tags)
- [AVISO and Groups](AVISO-and-Groups) and [Runway-Driven Group Visibility](Runway-Driven-Group-Visibility)
- [Insets](Insets) and [RIMCAS](RIMCAS)
- [Integrations](Integrations) and [Paris vSID Configuration](Paris-vSID-Configuration)
- [Datalink](Datalink) and [Native RDF](Native-RDF)
- [Commands and Troubleshooting](Commands-and-Troubleshooting)
- [Development and Releases](Development-and-Releases)

Images under `current-2026-10-06` were captured directly from the installed vSMR 2.0.0 interface in EuroScope, not generated or recreated. They show example user configuration rather than mandatory/default values. Other retained screenshots are examples from earlier builds; current text descriptions take precedence when those differ.
