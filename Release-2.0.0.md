# vSMR 2.0.0 Release Notes

**Status: release preparation, not yet published.** Outstanding resource and
dependency permissions must be resolved before a final package or stable feed
can be distributed. See [Development and Releases](Development-and-Releases).

Updated **2026-10-06**. Most features below are in `main` at `d298fe7`; the RDF overlay-off fix and EGKK-history exclusion are additionally in `dev` at `0cf67b2`, not yet main. See [documentation scope](Home).

## Highlights

- Configurable profiles, display modes, target symbols, conditional colors and
  normal/detailed tags through the Control Center.
- Select All in color, tag-definition and AVISO style lists, plus filtered group
  content selection. Confirmed section resets restore defaults without resetting
  unrelated settings or runway states.
- 160 AVISO maps, with an 18-airport geometry refresh, screenshot-inspired LFBO/LFLL/LFSB Real palettes and a shared LFBO / LFLL profile. LFBO retains a uniform ground fill with fine grass boundaries; LFSB keeps both runways neutral and avoids artificial runway/apron seams.
- LFPG East/West arrow visibility follows selected 08/09 or 26/27 runways. User JSON rules can monitor any airport/runway set; manual group choices remain until the source runway selection or rule changes.
- Independent active profiles per radar screen and airport-specific inset
  presets. Insets can also be hosted on CoFrance v2.
- METAR detail adapts to size/airport count, down to ICAO, wind and QNH. Settings offers all-open-airports or single-airport selection; paging keeps every AVISO/CoFrance airport accessible without growing a snapped weather window. No manual Full/Compact/Mini selector remains.
- Four timer countdowns are synchronized across native AVISO/CoFrance views, with one shared expiration alarm and Day/Night colors.
- Tag font sizes entered in pixels and closely spaced Diamond trail circles.
- Refreshed PDC/CPDLC composers: editable light-grey fields, dark read-only
  fields, full-height message areas and X behaving like Cancel.
- Optional vSID, CDM and Ramp Agent integration through EuroScope Plugin Bridge;
  generic vSID rules/areas/automatic-configuration snapshots, airport-scoped explicit assignments, independent LFPG link/taxi controls and Resume auto config for a manual override.
- Optional EuroScope RDF list item (width 2): yellow/grey blinking `TX` for ground speakers, latched after a call and individually acknowledged by RDF reset. Current dev keeps this working with the map RDF overlay off.
- Per-file updates with immutable content references, SHA-256 verification,
  staged application and interruption recovery. Signing is optional.

## Behavior changes and fixes

- No automatic PDC/CDM reminders or legacy vACDM HTTP integration.
- The former vSID Auto mode button remains removed. Automatic SID assignment and runway-based configuration detection belong to vSID; vSMR reflects automatic/manual/error status and can resume configuration after an override without changing EuroScope runways.
- Ramp Agent supplies `uk_stand` and `remark`, not strip annotations 3 and 4.
- Line Up state is shared between vSMR clients while preserving real assigned
  speeds and respecting aircraft ownership.
- Tag hover no longer requires a drag. Native RDF points toward an aircraft
  obscured by an inset. Runway refreshes read EuroScope's committed selections.
- AVISO inset left/right tag actions match the main view, including CoFrance. Opening HP immediately sets an eligible ground aircraft to Taxi, even if the selector is cancelled; scratchpad/real speeds and ownership checks are preserved.
- Past-position dots/rings and strokes follow the rendered icon size at every zoom on main AVISO, AVISO/CoFrance insets and SRW.
- Current dev excludes EGKK from recent-airport history without preventing normal airport selection.
- Rotated AVISO views preserve small polygon corners when zoomed out. Inset
  labels retain their font size while visibility adapts to the drawing area.
- A draggable north indicator appears on rotated AVISO views when enabled, hides north-up and remains beneath insets; placement is saved in the ASR.
- Timer and CPDLC sounds have embedded fallbacks; Windows mute/output settings
  remain authoritative.
- Consistent source-file naming with a shared distribution mapping that keeps
  established installed filenames compatible. Project documentation is kept in
  README, changelog and this wiki; bundled provenance/dependency notices use TXT.

Product **2.0.0**, loader **1.3.0**, runtime ABI **1**. Detailed history is in the
[changelog](https://github.com/IWantPizzaa/vSMR/blob/dev/CHANGELOG.md).
