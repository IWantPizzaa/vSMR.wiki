# First run

Use this checklist after a new installation, update, or airport configuration change.

## 1. Create a vSMR radar screen

In EuroScope, create or open the radar display named **SMR radar display**. vSMR is a plug-in screen, not a standalone application.

If the display is unavailable, check **Other Settings → Plug-ins** and confirm `vSMR.dll` is loaded.

## 2. Select the active airport

Open the vSMR Runtime Menu and set the active airport using its four-letter ICAO code, for example `LFPG`.

The active airport controls:

- the default AVISO map
- weather shown in the METAR inset
- inset state and presets
- RIMCAS context
- CPDLC/PDC eligibility
- airport-specific dynamic features

When EuroScope has exactly one active airport and the current vSMR airport is no longer active, vSMR can adopt that unambiguous airport. With multiple active airports, select the airport separately on each vSMR surface screen.

## 3. Choose a profile and mode

Use the Runtime Menu to choose:

- a **profile** for the target, tag, color, filter, and alert configuration
- a **display mode** for the current operational visibility requirements

The package contains five example profiles: `Default`, `Custom 1`, `Custom 2`, `Custom LFPG`, and `Custom LFMN`. Treat them as starting points and verify them against local procedures.

See [[Profiles and display modes|Profiles-and-Display-Modes]] before making permanent changes.

## 4. Open the Control Center

Open it from the Runtime Menu, or enter:

```text
.smr
```

The navigation rail contains:

| Page | What it configures |
| --- | --- |
| Display | Colors, target symbols, tags, typography, and rules |
| AVISO | Map geometry, labels, style, visibility, and source |
| Alerts | RIMCAS alert types, runway monitoring, timing, and appearance |
| Groups | Named AVISO visibility groups and their contents |
| Modes | Status visibility and operational requirements |
| Profiles | Create, duplicate, rename, delete, activate, and filter profiles |
| Settings | Data files, display resolution, CPDLC/PDC, and updates |

The Control Center is modeless: you can leave it open while working in EuroScope.

## 5. Verify the data sources

Open **Settings → Data files** and confirm:

- **Profiles** points to the intended `vSMR_Profiles.json`.
- **AVISO GeoJSON** points to the airport map you intend to use.
- **EuroScope alias** resolves to the `.cdm` template required for PDC.

The normal airport map is `vSMR_Data\AVISO\<ICAO>.geojson`. LFPG prefers `LFPG_Dyna_fixed.geojson` when present.

If a source is wrong, use **Computer…** to select a local file or **GitHub…** to import a supported GitHub file URL. Imported GitHub resources are downloaded to a collision-safe file and activated from there.

## 6. Verify AVISO and groups

Confirm that the airport surfaces, lines, and labels appear in the main display. Use the Runtime Menu's Groups control to enable only the layers needed for the current position.

If the map is missing, first re-check the active airport and the AVISO path. Then use `.smr aviso reload` or the Control Center reload action.

## 7. Verify RIMCAS

Open **Alerts → RIMCAS runways** and check every runway pair:

- arrival monitoring
- departure monitoring
- closed-runway state
- Normal and LVP visibility

Then review alert types, conflict countdowns, stage-two speed threshold, and colors. These settings are independent of EuroScope's **Active Airports/Runways** selections.

Do not use RIMCAS operationally until the map geometry, runway directions, and timing have been checked for the airport. See [[RIMCAS alerts|RIMCAS-Alerts]].

## 8. Arrange the insets

Use the Runtime Menu's Insets control to open the views you need:

- AVISO
- SRW 1
- METAR
- Timer

Drag, resize, or snap them into place. Save an airport-specific preset when the layout is ready. See [[Insets and presets|Insets-and-Presets]].

## 9. Check optional services

- For native RDF, start TrackAudio and use `.smr rdf status`.
- For VACDM, confirm the configured service URL and that current values appear.
- For CPDLC/PDC, configure the Hoppie callsign/code and confirm a `.cdm` alias is resolved before connecting.

These features are described on their own pages.

## 10. Run diagnostics

Enter:

```text
.smr diagnostics
```

Open the report from `vSMR_Data\Diagnostics\` and check the version, active sources, runtime, and expected configuration. Review it before sharing because operational callsigns and local paths may be included.

## Before controlling

- The correct airport is active.
- The intended profile and display mode are selected.
- The map and group visibility are correct.
- RIMCAS monitors the intended runways and alert types.
- Insets do not obscure important information.
- External integrations show current, plausible data.
- Any pending Control Center edits have been saved.

Operational data included with vSMR is a starting point, not a substitute for local validation.
