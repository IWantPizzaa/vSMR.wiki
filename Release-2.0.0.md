# vSMR 2.0.0 Release Notes

**Status: release preparation, not yet published.** Outstanding resource and
dependency permissions must be resolved before a final package or stable feed
can be distributed. See [Development and Releases](Development-and-Releases).

## Highlights

- Configurable profiles, display modes, target symbols, conditional colors and
  normal/detailed tags through the Control Center.
- Select All in color, tag-definition and AVISO style lists, plus filtered group
  content selection. Confirmed section resets restore defaults without resetting
  unrelated settings or runway states.
- 160 AVISO maps, including LFBO/LFLL Real palettes and a shared LFBO / LFLL
  profile; independent LFPG East Arrows and West Arrows groups.
- Independent active profiles per radar screen and airport-specific inset
  presets. Insets can also be hosted on CoFrance v2.
- Larger, clearer METAR QNH, a refined wind rose and Day/Night Timer colors.
- Tag font sizes entered in pixels and closely spaced Diamond trail circles.
- Refreshed PDC/CPDLC composers: editable light-grey fields, dark read-only
  fields, full-height message areas and X behaving like Cancel.
- Optional vSID, CDM and Ramp Agent integration through EuroScope Plugin Bridge;
  independent LFPG link/taxi controls and live taxi status when supplied.
- Per-file updates with immutable content references, SHA-256 verification,
  staged application and interruption recovery. Signing is optional.

## Behavior changes and fixes

- No automatic PDC/CDM reminders or legacy vACDM HTTP integration.
- No Auto mode button in vSMR's vSID popup and no runway-driven automatic
  configuration selector; vSID's own automatic SID assignment is unaffected.
- Ramp Agent supplies `uk_stand` and `remark`, not strip annotations 3 and 4.
- Line Up state is shared between vSMR clients while preserving real assigned
  speeds and respecting aircraft ownership.
- Tag hover no longer requires a drag. Native RDF points toward an aircraft
  obscured by an inset. Runway refreshes read EuroScope's committed selections.
- Rotated AVISO views preserve small polygon corners when zoomed out. Inset
  labels retain their font size while visibility adapts to the drawing area.
- Timer and CPDLC sounds have embedded fallbacks; Windows mute/output settings
  remain authoritative.
- Consistent source-file naming with a shared distribution mapping that keeps
  established installed filenames compatible. Project documentation is kept in
  README, changelog and this wiki; bundled provenance/dependency notices use TXT.

Product **2.0.0**, loader **1.3.0**, runtime ABI **1**. Detailed history is in the
[changelog](https://github.com/IWantPizzaa/vSMR/blob/dev/CHANGELOG.md).
