# vSMR 2.0

This manual describes vSMR 2.0.4, published in the stable per-file update feed and the `next-airac` Sector-Files pack. The source is on `main`. Check [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases) separately for a downloadable ZIP package.

Documentation refreshed on **2026-10-24** for the [2.0.4 source](https://github.com/IWantPizzaa/vSMR/commit/be152b44966851985e52ed57a015105f23fee8ee). Older screenshots show the labels and controls of the build in which they were captured; the written descriptions below cover the current stable-feed interface.

vSMR is an airport surface-movement display for 32-bit EuroScope. It combines airport mapping, aircraft targets and tags, runway monitoring, inset tools, and optional controller integrations.

![LFPG AVISO in a disconnected EuroScope session, with the runtime rail and Timer](https://raw.githubusercontent.com/wiki/IWantPizzaa/vSMR/assets/screenshots/current-2026-10-06/aviso-lfpg.png)

Actual screenshot captured in EuroScope on 2026-10-06. This locally configured LFPG view illustrates the interface, not the bundled default palette; map colors and visibility depend on the selected settings.

> Verify airport, map, profile, runway monitoring, and alerts before controlling. Development and validation-only packages are not official releases.

## Current features

- NOVA, aircraft-silhouette Icon, Triangle and Diamond symbols, configurable trails, normal/detailed tags, and conditional color rules. Tag font sizes are entered in pixels.
- 161 bundled AVISO GeoJSON files, including the separate LFPO works variant, with shared geometry, labels and groups. New views use Light by default, except LFMN, LFML and LFPO, which use Real. Runway-driven group visibility remains manually overridable until the next runway change.
- Rendering resolution presets for AVISO and aircraft icons/tags, without resizing menus or other UI.
- Independent active profiles for each ASR, reusable display modes, and airport-scoped inset presets.
- Select All in multi-selection editors and confirmed, scoped Reset actions for selected styles and profile sections.
- RIMCAS runway monitoring that follows EuroScope's active-airport runway selection.
- AVISO, SRW, Weather and Timer insets on native vSMR and CoFrance v2. Uncorrelated tags can open EuroScope's acquisition menu with either mouse button; SRW tag backgrounds open Assume/Handoff, and timer countdowns are shared across views.
- Optionally keep the AVISO window's screen position and size across airport/ASR changes while recentering the map on the new airport.
- Automatically sized METAR detail, down to ICAO/wind/QNH, with the current ATIS letter and frequency when available, all-open-airports or single-airport selection, and paging without enlarging snapped windows.
- Optional CDM, Ramp Agent and vSID data through EuroScope Plugin Bridge; current vSID rules/areas/automatic-configuration snapshots drive the Runtime Menu.
- Manual Hoppie PDC and message workflows over CPDLC, native TrackAudio RDF and an optional latched `TX` list item for ground aircraft heard on open RX frequencies.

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

Images under `current-2026-10-06` were captured directly from the installed EuroScope interface, not generated or recreated. They show example user configuration and earlier labels rather than mandatory/default values. Other retained screenshots are examples from earlier builds; current text descriptions take precedence when those differ.
