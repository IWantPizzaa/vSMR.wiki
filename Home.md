# vSMR 2.0 user guide

vSMR is a 32-bit EuroScope plug-in that provides a configurable surface movement radar for ground and low-level airport traffic. It combines aircraft targets and tags, airport maps, safety alerts, secondary views, weather, timers, VACDM data, and Hoppie CPDLC/PDC tools in one surface display.

> [!WARNING]
> This guide covers **vSMR 2.0.0-beta.3**. It is a beta intended for controlled operational testing. Keep a known-good backup and verify the active airport, map, runway monitoring, alert timing, and display configuration before controlling.

## Start here

New users should follow these pages in order:

1. [[Installation and updates|Installation-and-Updates]]
2. [[First run|First-Run]]
3. [[Runtime menu and daily use|Runtime-Menu-and-Daily-Use]]

Use the feature guides when you want to customize or enable more of vSMR:

- [[Profiles and display modes|Profiles-and-Display-Modes]]
- [[Targets, tags, and color rules|Targets-Tags-and-Rules]]
- [[AVISO maps and groups|AVISO-Maps-and-Groups]]
- [[Insets and presets|Insets-and-Presets]]
- [[RIMCAS alerts|RIMCAS-Alerts]]
- [[Native RDF|RDF]]
- [[VACDM|VACDM]]
- [[CPDLC and PDC|CPDLC-and-PDC]]

For reference and support:

- [[EuroScope commands|Commands]]
- [[Data, backups, and recovery|Data-Backups-and-Recovery]]
- [[Troubleshooting|Troubleshooting]]

## What vSMR includes

- `NOVA`, aircraft-silhouette `Icon`, and `Triangle` target styles
- Normal and detailed tags with status-specific layouts
- Configurable target, tag, and text colors with structured matching rules
- Profiles and lighter-weight operational display modes
- Surface ground statuses, including vSMR's session-local `Line Up` state
- Airport-specific AVISO GeoJSON maps, styles, labels, and visibility groups
- AVISO, SRW 1, METAR, and Timer inset windows
- Native TrackAudio RDF rings on the main display and radar insets
- Configurable RIMCAS runway and movement alerts
- VACDM times and states for tags, filtering, and color rules
- Hoppie CPDLC, PDC composition, and automatic PDC reminders
- Verified automatic updates after the initial v2 full-package installation

## Important concepts

**Active airport** determines the AVISO map, airport-scoped inset layout, presets, weather, and operational context for the current vSMR screen.

**Profile** controls the visual and behavioral configuration: target symbols, colors, tags, rules, filters, RIMCAS appearance, and SRW styling.

**Display mode** is a quick operational filter inside a profile. It decides which statuses are visible and whether aircraft must meet requirements such as an assigned squawk or valid TSAT.

**Control Center** is the full configuration window. Open it from the Runtime Menu or with `.smr`.

**Runtime Menu** provides immediate actions during a session: change airport, profile, or mode; toggle groups and insets; and load or save inset presets.

## Saving behavior

Most Control Center fields edit a shared in-memory draft. Press the single global **Save** button to validate, write, and apply those changes. Closing and reopening the Control Center does not discard the draft.

Operational actions are immediate. This includes changing the active profile or mode, toggling an AVISO group or inset, loading a preset, connecting or polling CPDLC, checking for an update, and starting or stopping reminders.

If you are unsure whether a change is saved, check whether the global Save button indicates pending changes.

## Requirements at a glance

- Windows
- 32-bit EuroScope
- x86 Microsoft Visual C++ 2015–2022 Redistributable
- x86 Microsoft Edge WebView2 Evergreen Runtime
- A complete matching release containing both `vSMR.dll` and `vSMR_Data\`

The Control Center runs locally and does not require a web server. Internet access is needed only for features that contact external services, including updates, GitHub imports, Hoppie CPDLC, VACDM, and fallback METAR retrieval.
