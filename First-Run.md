# First run

Use this checklist after a fresh installation, an update, or an airport-configuration change. Beta.3 users must first complete the manual beta.4 migration described in [[Installation and updates|Installation-and-Updates]].

## 1. Confirm that the complete package is loaded

In EuroScope, open **Other Settings → Plug-ins** and confirm `vSMR.dll` is loaded. Then create or open the radar display named **SMR radar display**. vSMR is a plug-in screen, not a standalone application.

The beta.4 installation must contain both the top-level loader and its runtime/data tree:

```text
vSMR.dll                         loader 1.1.0
vSMR_Data\Runtime\vSMR.Runtime.dll
vSMR_Data\vSMR_webUI\
```

If the screen is unavailable or the Control Center is blank, stop here and use [[Troubleshooting|Troubleshooting]].

## 2. Select the active airport

Open the vSMR Runtime Menu and set the active airport using its four-letter ICAO code, for example `LFPG`.

The active airport determines:

- the default `vSMR_Data\AVISO\<ICAO>.geojson` map
- weather shown in the METAR inset
- inset state and presets
- RIMCAS runway context
- CPDLC/PDC context

When EuroScope has exactly one active airport and the current vSMR airport is no longer active, vSMR can adopt the unambiguous airport. With multiple active airports, select the airport separately on each vSMR surface screen.

LFPG now uses the standard `LFPG.geojson`. The obsolete `LFPG_Dyna_fixed.geojson` and all related dynamic-ownership selection logic were removed in beta.4.

## 3. Choose a profile and display mode

Use the Runtime Menu to choose:

- a **profile** for targets, trails, tags, colors, rules, display modes, and alerts
- a **display mode** for current operational visibility and requirements

The package contains five example profiles: `Default`, `Custom 1`, `Custom 2`, `Custom LFPG`, and `Custom LFMN`. Treat them as starting points and verify them against local procedures.

See [[Profiles and display modes|Profiles-and-Display-Modes]] before making permanent changes.

## 4. Open the Control Center

Open it from the Runtime Menu's settings button, or enter:

```text
.smr
```

The beta.4 navigation rail contains:

| Page | What it configures |
| --- | --- |
| Display | Profile colors, target symbols/trails, tags, typography, and structured rules |
| AVISO | Geometry styles, text styles, zoom visibility, and Night/Day palette |
| Alerts | RIMCAS alert types, timings, runway pairs, and Normal/LVP monitoring |
| Groups | AVISO group creation, order, membership, and default visibility |
| Modes | Status visibility and operational requirements |
| Profiles | Profile creation, duplication, naming, deletion, and activation |
| Settings | Display preferences, automatic-update state, and data-file paths |

CPDLC connection and PDC reminders are not Control Center pages in beta.4; they are in the Runtime Menu's **CPDLC / PDC** popup.

There is no Save button. Valid edits are saved automatically in the background after a short delay. Use **Undo**, **Redo**, or **Revert** on the rail when necessary.

## 5. Verify data sources

Open **Settings → Data files** and confirm:

- **Profiles** points to the intended `vSMR_Profiles.json`.
- **AVISO GeoJSON** points to the intended airport map.
- **EuroScope alias** shows the `.cdm` alias source detected from EuroScope for PDC use.

Use **Computer…** to select a supported local Profiles or AVISO file. Use **GitHub…** to import a supported GitHub file URL; vSMR validates the resource, downloads it to a collision-safe file, and activates that copy.

The EuroScope alias field is read-only. If it is empty, verify EuroScope's active alias configuration rather than trying to type a path into vSMR.

## 6. Verify AVISO, palette, and groups

Confirm that airport surfaces, lines, and labels appear on the main radar. On the **AVISO** page:

1. Switch between **Night** and **Day** and confirm both palettes are appropriate.
2. Check that geometry and text categories appear at suitable zoom levels.
3. Use the Runtime Menu's Groups control to show only the operational layers you need.

Beta.4 stores both palettes in the same GeoJSON file; it does not use separate Day and Night maps. LFMN intentionally uses the same colors in both modes.

If the map is missing, re-check the active airport and AVISO path, then run `.smr aviso reload`. Beta.4's installer should have replaced all official maps and removed the obsolete LFMM and LFPG Dyna files; review `vSMR_Data\AVISO-UPDATE-REPORT.json` if that migration looks incomplete.

## 7. Verify RIMCAS

Open **Alerts** and verify:

- active alert types
- Normal and LVP conflict timings
- each runway pair's arrival, departure, and closed-runway state
- the currently selected Normal or Low visibility configuration

If a profile has no saved runway pairs, vSMR inherits EuroScope's selected runways. Once pairs are explicitly configured, review them whenever airport/runway operations change.

RIMCAS alert rendering is always enabled; obsolete enable, label-only, emergency-symbol, appearance-color, and stage-two-speed controls are no longer present. Do not use RIMCAS operationally until map geometry, runway directions, alert types, and timing have been checked for the airport. See [[RIMCAS alerts|RIMCAS-Alerts]].

## 8. Arrange insets

Use the Runtime Menu's Insets control to open the views you need:

- AVISO
- SRW 1
- METAR
- Timer

Drag, resize, or snap them into place. Save an airport-specific preset when the layout is ready. Insets and presets are scoped by airport rather than profile. See [[Insets and presets|Insets-and-Presets]].

AVISO and SRW inherit EuroScope's **Sector → Inactive Sector Background** and retain a thin black border. Screen rotation comes from EuroScope's native **Rotate screen** setting; vSMR no longer has its own rotation field.

## 9. Check optional services

- **Holding point:** add `vSMR / Holding Point` as both the Tag Item Type and left/right action for any EuroScope list column where it is needed. A tag's `HP` placeholder appears only in a detailed tag while empty. Clicking it opens runway-aware choices plus `[...]` for manual entry.
- **Native RDF:** start TrackAudio and enter `.smr rdf status`.
- **VACDM:** confirm the configured service and that current values appear.
- **CPDLC/PDC:** open the Runtime Menu's **CPDLC / PDC** popup, set the login callsign, configure the protected Hoppie password, confirm the alias path, and connect. Configure reminder Delay/Cooldown there and press **Run** only when ready.

See [[Targets, tags, and rules|Targets-Tags-and-Rules]], [[Native RDF|RDF]], [[VACDM|VACDM]], and [[CPDLC and PDC|CPDLC-and-PDC]] for details.

## 10. Run support diagnostics

Enter:

```text
.smr diagnostics
```

EuroScope displays the exact file path. The preferred location is:

```text
<EuroScope plug-in directory>\vSMR_Data\Diagnostics\
```

If that directory is not writable, vSMR falls back to `%TEMP%\vSMR_Diagnostics\`. Confirm that the report identifies `2.0.0-beta.4`, the expected data/profile paths, and an appropriate crash-reporter status and directory.

Review reports before sharing: known credentials and endpoint query strings are omitted, but operational callsigns and local paths may still appear.

## Before controlling

- The complete beta.4 loader/runtime/data package is installed.
- The correct airport, profile, and display mode are active.
- The AVISO map, palette, labels, and groups are correct.
- RIMCAS monitors the intended runways and alert types.
- EuroScope rotation and all inset layouts behave correctly.
- Optional integrations show current, plausible data.
- Control Center edits have finished their automatic background save.
- A known-good backup and rollback path are available.

Bundled operational data is a starting point, not a substitute for local validation.
