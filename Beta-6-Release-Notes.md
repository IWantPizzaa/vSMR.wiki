# Beta 6 Release Notes

These are **historical notes for 2.0.0-beta.6**, not a description of today's dev/main branches. For current behavior, use [2.0.0 Release Notes](Release-2.0.0) and [Installing and Updating](Installing-and-Updating). Confirm package availability at [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases).

## Changed behavior

- Active-profile selection is independent for each ASR. Profile definitions and their modes remain shared.
- CDM through EuroScope Plugin Bridge replaces VACDM HTTP. Ramp Agent supplies stand/remark, and vSID supplies SID/runway/cleared-flight-level values and supported Runtime Menu actions.
- Ready Startup is a clickable CDM-backed tag field; Modes includes a Ready requirement.
- RIMCAS runway pairs and ARR/DEP assignments follow the active airport's EuroScope selection. Manual Closed state remains independent.
- Night/Day UI theme is separate from AVISO Dark/Light/Real palettes.
- AVISO palettes share geometry, text configuration and groups; only colors vary by palette.
- Settings resolution presets scale AVISO labels/lines and aircraft icons/trails/tags and hit regions, not the interface.
- Tags support backgrounds fitted to each line, detailed hover interactions in radar insets and AVISO tag deconfliction.
- Runtime Menu offers the five recent airports for each screen's session and separate vSID/CPDLC panels from one button.
- Symbol size spans 0.25–5.00×; Rules and AVISO geometry/text styles support validated Copy/Paste.
- Native RDF can be hidden immediately; ground-aircraft indications are suppressed in SRW.

## Removed or replaced

- Automatic PDC/CDM reminders, their timer/queue, Delay, Cooldown, Run/Stop and Check now controls.
- Auto runways and automatic Paris custom-rule changes. Manual Paris selections and the separate vSID Auto mode remain.
- Manual RIMCAS runway-pair creation/deletion and ARR/DEP assignment controls.
- Flight-strip annotations 3/4 as the source of Ramp Agent stand/remark values.
- Legacy profile .bak restoration and Control Center Undo/Redo. Revert, atomic saves and bundled-default recovery remain.
- Runtime popup header close buttons; use the rail button again to close a popup.

## Bundled maps and migration

The beta.6 source contained 160 converter-supplied GeoJSON files: 159 replacements, one addition (LFRJ), and 33 removals relative to the preceding 192-map set. The supplied files were copied unchanged.

Dark/Light is present throughout this set. Real is supplied for LFML, LFMN, LFPG and LFPO. The supplied LFPG map lacks the former East/West arrow-control groups. These map groups are not the operational Paris vSID controls.

Keep custom maps and ASRs backed up. The source bundle is not an installed-data deletion policy: actual migration follows the released package's policy and modified-map protection.

## Current release-readiness caveats

The native regression suite reports **two LFPG assertions** that expect the removed East/West groups and their feature counts. Those expectations/data must be reconciled before claiming a passing release gate; they have not been bypassed.

Packaging defaults and AppVeyor release settings still name beta.5, and bundled-asset provenance contains unresolved entries. These are release-preparation items, not instructions for users to bypass verification. See [Development and Releases](Development-and-Releases).

For operational instructions start with [Installing and Updating](Installing-and-Updating), [Integrations](Integrations) and [Runtime Menu](Runtime-Menu).
