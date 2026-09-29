# vSMR 2.0.0

This manual describes the **2.0.0 release-preparation source**, including its current bundled data. The final package has not been published: outstanding resource/dependency permissions are listed under [Development and Releases](Development-and-Releases). Check the release notes for the package you actually install.

vSMR is an airport surface-movement display for 32-bit EuroScope. It combines airport mapping, aircraft targets and tags, runway monitoring, inset tools, and optional controller integrations.

> Verify airport, map, profile, runway monitoring, and alerts before controlling. Development and validation-only packages are not official releases.

## Current features

- NOVA, aircraft-silhouette Icon, Triangle and Diamond symbols, configurable trails, normal/detailed tags, and conditional color rules. Tag font sizes are entered in pixels.
- 160 bundled airport AVISO maps with shared geometry, labels and groups; Dark/Light palettes and Real where supplied.
- Rendering resolution presets for AVISO and aircraft icons/tags, without resizing menus or other UI.
- Independent active profiles for each ASR, reusable display modes, and airport-scoped inset presets.
- Select All in multi-selection editors and confirmed, scoped Reset actions for selected styles and profile sections.
- RIMCAS runway monitoring that follows EuroScope's active-airport runway selection.
- AVISO, SRW 1, Weather and Timer insets; clearer METAR QNH and Day/Night Timer colors.
- Optional CDM, Ramp Agent and vSID data through EuroScope Plugin Bridge.
- Manual Hoppie CPDLC/PDC workflows and native TrackAudio RDF.

The former VACDM HTTP integration and automatic PDC/CDM reminder workflow are no longer available. See [2.0.0 Release Notes](Release-2.0.0) for current highlights; [Beta 6 Release Notes](Beta-6-Release-Notes) remain historical.

## Manual contents

- [Installing and Updating](Installing-and-Updating)
- [Runtime Menu](Runtime-Menu)
- [Control Center](Control-Center): [Display](Control-Center-Display), [AVISO](Control-Center-AVISO), [Alerts](Control-Center-Alerts), [Groups](Control-Center-Groups), [Modes](Control-Center-Modes), [Profiles](Control-Center-Profiles), [Settings](Control-Center-Settings)
- [Targets and Tags](Targets-and-Tags)
- [Insets](Insets) and [RIMCAS](RIMCAS)
- [Integrations](Integrations) and [Paris vSID Configuration](Paris-vSID-Configuration)
- [Datalink](Datalink) and [Native RDF](Native-RDF)
- [Commands and Troubleshooting](Commands-and-Troubleshooting)
- [Development and Releases](Development-and-Releases)

Screenshots retained in individual guides are illustrative examples from earlier builds, not a specification of current controls. Text descriptions take precedence when an older screenshot differs.
