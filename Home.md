# vSMR 2.0.0

This manual describes the **2.0.0 release-preparation source**, including its current bundled data. The final package has not been published: outstanding resource/dependency permissions are listed under [Development and Releases](Development-and-Releases). Check the release notes for the package you actually install.

Documentation checked on **2026-10-06** against `main` at [`d298fe7`](https://github.com/IWantPizzaa/vSMR/commit/d298fe76ebcad792d7bb7a20f3856e2be2a00473) and `dev` at [`0cf67b2`](https://github.com/IWantPizzaa/vSMR/commit/0cf67b2de0d7e7b35fb04118a51be8f64ba0ade4). At this snapshot, RDF list operation with the overlay off and exclusion of EGKK from recent airports are **dev-only fixes**; the other features below are also in main. Updating this wiki does not publish a package or an update feed.

vSMR is an airport surface-movement display for 32-bit EuroScope. It combines airport mapping, aircraft targets and tags, runway monitoring, inset tools, and optional controller integrations.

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

The former VACDM HTTP integration and automatic PDC/CDM reminder workflow are no longer available. See [2.0.0 Release Notes](Release-2.0.0) for current highlights; [Beta 6 Release Notes](Beta-6-Release-Notes) remain historical.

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

Screenshots retained in individual guides are illustrative examples from earlier builds, not a specification of current controls. Text descriptions take precedence when an older screenshot differs.
