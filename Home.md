# vSMR 2.0 — beta 6

This manual describes **2.0.0-beta.6 on the dev branch**, including its current bundled data. It does not announce that a downloadable beta.6 package has been published. Check [Installing and Updating](Installing-and-Updating) and the release notes for the package you actually install.

vSMR is an airport surface-movement display for 32-bit EuroScope. It combines airport mapping, aircraft targets and tags, runway monitoring, inset tools, and optional controller integrations.

> Beta software requires testing away from live traffic. Keep a known-good backup and verify airport, map, profile, runway monitoring, and alerts before controlling.

## Current features

- NOVA, aircraft-silhouette Icon, and Triangle symbols, configurable trails, normal/detailed tags, and conditional color rules.
- 160 bundled airport AVISO maps with shared geometry, labels and groups; Dark/Light palettes and Real where supplied.
- Rendering resolution presets for AVISO and aircraft icons/tags, without resizing menus or other UI.
- Independent active profiles for each ASR, reusable display modes, and airport-scoped inset presets.
- RIMCAS runway monitoring that follows EuroScope's active-airport runway selection.
- AVISO, SRW 1, Weather and Timer insets.
- Optional CDM, Ramp Agent and vSID data through EuroScope Plugin Bridge.
- Manual Hoppie CPDLC/PDC workflows and native TrackAudio RDF.

The former VACDM HTTP integration and automatic PDC/CDM reminder workflow are no longer available. See [Beta 6 Release Notes](Beta-6-Release-Notes) for migration differences.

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

Screenshots retained in individual guides are illustrative examples from earlier builds, not a specification of beta.6 controls. Outdated configuration screenshots have been removed where they would advertise controls that no longer exist.
