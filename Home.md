# vSMR 2.0 user guide

vSMR is a 32-bit EuroScope plug-in that provides a configurable surface movement radar for ground and low-level airport traffic. It combines aircraft targets and tags, AVISO airport maps, RIMCAS alerts, inset views, weather, timers, VACDM data, and Hoppie CPDLC/PDC tools in one surface display.

> [!WARNING]
> This guide covers **vSMR 2.0.0-beta.4**. It is a beta release for controlled operational testing. Keep a known-good backup and verify the active airport, AVISO map, runway monitoring, alert timing, profile, and display mode before controlling.

> [!IMPORTANT]
> **Beta.4 is a manual-install release.** Beta.3 cannot install it automatically because beta.4 replaces loader `1.0.0` with loader `1.1.0`. The released beta.4 package is also unsigned and marked non-publishable, so its updater cannot authenticate beta.4 or future remote packages. Close EuroScope and install the complete beta.4 ZIP with the packaged installer. See [[Installation and updates|Installation-and-Updates]].

## Start here

New users should follow these pages in order:

1. [[Installation and updates|Installation-and-Updates]]
2. [[Beta.4 release notes|Beta-4-Release-Notes]]
3. [[First run|First-Run]]
4. [[Runtime menu and daily use|Runtime-Menu-and-Daily-Use]]

Feature guides:

- [[Profiles and display modes|Profiles-and-Display-Modes]]
- [[Control Center|Control-Center]]
- [[Targets, tags, and rules|Targets-Tags-and-Rules]]
- [[AVISO maps and groups|AVISO-Maps-and-Groups]]
- [[Insets and presets|Insets-and-Presets]]
- [[RIMCAS alerts|RIMCAS-Alerts]]
- [[Native RDF|RDF]]
- [[VACDM|VACDM]]
- [[CPDLC and PDC|CPDLC-and-PDC]]

Reference and support:

- [[EuroScope commands|Commands]]
- [[Diagnostics and crash reports|Diagnostics-and-Crash-Reports]]
- [[Data, backups, and recovery|Data-Backups-and-Recovery]]
- [[Troubleshooting|Troubleshooting]]

## What vSMR includes

- `NOVA`, aircraft-silhouette `Icon`, and `Triangle` target styles
- Normal and detailed tags with status-specific layouts and synchronized holding points
- Configurable position trails for moving aircraft
- Structured rules for target, tag, and text colors
- Profiles and lightweight operational display modes
- Surface ground statuses, including vSMR's session-local `Line Up` state
- A France-wide bundled collection of airport-specific AVISO GeoJSON maps
- Editable AVISO geometry/text styles with Night and Day palettes in one map file
- AVISO, SRW 1, METAR, and Timer inset windows
- Native TrackAudio RDF rings on the main display and radar insets
- Configurable RIMCAS runway and movement alerts
- VACDM times and states for tags, filtering, and rules
- Hoppie CPDLC, PDC composition, and automatic PDC reminders
- Transactional configuration saves, installer backups, support diagnostics, and local crash reports

## New in beta.4

The beta.4 release adds EuroScope-native screen-rotation support, target position trails, Night/Day AVISO palettes, synchronized holding-point fields, and runway-aware holding-point selection. It also reorganizes the Control Center, moves CPDLC/PDC controls into the Runtime Menu, improves AVISO rendering and caching, and introduces release-controlled AVISO data migration.

Beta.4 intentionally replaces every bundled AVISO map to introduce the combined Night/Day format. It also removes the obsolete `LFMM.geojson` and `LFPG_Dyna_fixed.geojson`. The installer creates a complete rollback backup before applying this migration.

See the project's [beta.4 release notes](https://github.com/IWantPizzaa/vSMR/releases/tag/2.0.0-beta.4) for the complete change list.

## Important concepts

**Active airport** determines the AVISO map, airport-scoped inset layout and presets, weather, RIMCAS context, and CPDLC/PDC context for the current vSMR screen.

**Profile** controls visual and behavioral configuration: target symbols, trails, colors, tags, rules, display modes, and RIMCAS settings.

**Display mode** is an operational filter within a profile. It selects visible statuses and requirements such as assigned squawk, clearance, or valid TSAT.

**Control Center** is the configuration window. Open it from the Runtime Menu or enter `.smr`.

**Runtime Menu** contains immediate session actions: select airport, profile, or mode; toggle groups and insets; manage presets; and open the CPDLC/PDC popup.

## Saving behavior

There is no Save button in beta.4. Valid Control Center changes are saved automatically in the background after a short debounce, normally about 300 ms. A newer edit made while a write is in progress is queued instead of discarded, and the window remains usable while saving.

Use the rail's **Undo**, **Redo**, and **Revert** actions when needed. Revert cancels queued writes and restores the last validated files. If a Profiles or AVISO file changes outside vSMR while an edit is pending, vSMR refuses to overwrite the external change and asks you to reload.

Runtime actions such as changing airport/profile/mode, toggling a group or inset, loading a preset, connecting CPDLC, or starting PDC reminders take effect immediately.

## Requirements at a glance

- Windows
- 32-bit EuroScope
- x86 Microsoft Visual C++ 2015–2022 Redistributable
- x86 Microsoft Edge WebView2 Evergreen Runtime
- The complete matching release containing both `vSMR.dll` and `vSMR_Data\`

The Control Center runs locally and does not require a web server. Internet access is needed only for external services such as GitHub, Hoppie CPDLC, VACDM, and fallback METAR retrieval.
