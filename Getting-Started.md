# Getting started

Use this first-session route after installing vSMR 2.0 Beta 5, changing its data, or moving to a different airport. Complete it away from live traffic so that the display, map, and alert configuration can be checked deliberately.

## Before opening EuroScope

Keep the loader and its data directory from the same release. At minimum, the plug-in folder should contain:

```text
EuroScope\Plugins\
  vSMR.dll
  vSMR_Data\
    Runtime\vSMR.Runtime.dll
    vSMR_Profiles.json
    AVISO\
    vSMR_webUI\
```

Do not combine `vSMR.dll` from one build with `vSMR_Data` from another. If the package is incomplete, stop here and follow [[Installation and Upgrades|Installation-and-Upgrades]].

## 1. Load the display

1. Start 32-bit EuroScope.
2. Open **Other Settings → Plug-ins** and load `vSMR.dll`.
3. Create or open the radar display type **SMR radar display**.
4. Confirm that the native Runtime Menu appears on the radar screen.

If the display type is missing, use [[Troubleshooting and Diagnostics|Troubleshooting-and-Diagnostics]] before configuring anything else.

## 2. Establish the operational context

In the Runtime Menu, select the screen's four-letter **Airport**, then choose the intended **Profile** and **Mode**. The airport selects airport-dependent map, weather, RIMCAS, reminder, and inset context. It is local to that radar screen. Profile and mode activation are stored in the selected Profiles document and reload every open vSMR screen using that source.

Start with [[Runtime Menu overview|Runtime-Menu-Overview]], then use [[Airport, Profile, and Mode|Runtime-Airport-Profile-and-Mode]] for the exact controls and ownership rules. Do not infer the active airport from the map alone.

## 3. Verify the configuration sources

Open the Control Center from the Runtime Menu, or enter:

```text
.smr
```

![Authentic crop of the Beta 5 Settings page showing Profiles, AVISO GeoJSON, and EuroScope alias sources](assets/screenshots/details/settings-files.png)

*Authentic Control Center crop. The bundled preview paths shown here are sanitized examples; verify the paths on your own installation.*

On **Settings**, confirm the selected **Profiles** document and the active airport's **AVISO GeoJSON**. If PDC reminders are used, also confirm the read-only **EuroScope alias** path. Choose local or GitHub data only when its provenance is trusted.

Control Center edits are applied to the live configuration and written automatically; there is no Save button. Learn the common editing and recovery behavior in [[Control Center|Control-Center]], and use [[Control Center: Settings|Control-Center-Settings]] for the source and update controls.

## 4. Check presentation and safety

Use representative ground, airborne, correlated, and uncorrelated targets. Verify the result in the EuroScope radar view—not only in a Control Center sample or preview.

| Check | Where to continue |
| --- | --- |
| Profile, mode requirements, status filters, and airborne limits | [[Profiles and Display|Profiles-and-Display]] |
| Symbols, trails, tag rows, and structured color rules | [[Targets, Tags, and Rules|Targets-Tags-and-Rules]] |
| AVISO geometry, labels, Night/Day palettes, and runtime groups | [[AVISO]] and [[AVISO Groups|Runtime-AVISO-Groups]] |
| Runway pairs, Normal/LVP timing, alert types, and alert colors | [[RIMCAS]] and [[Control Center: Alerts|Control-Center-Alerts]] |

Treat RIMCAS as advisory. Do not rely on it until the airport geometry, runway directions, current runway state, and locally appropriate timings have been validated in a safe session.

## 5. Arrange daily-use tools

Open only the insets needed for the position, arrange them at the real EuroScope resolution, and save an airport-scoped preset if useful. The practical flow is in [[Insets and presets|Runtime-Insets-and-Presets]]; detailed inset behavior and preset scope are in [[Insets]].

Configure optional services only after the base display is stable:

- use [[CPDLC and PDC|Runtime-CPDLC-and-PDC]] and [[Datalink]] for Hoppie, PDC composition, and reminders;
- use [[Targets, Tags, and Rules|Targets-Tags-and-Rules]] for synchronized holding points;
- use [[Native RDF|Native-RDF]] for TrackAudio direction finding.

Never expose a Hoppie logon code in a screenshot, log excerpt, or issue report.

## 6. Record a known-good baseline

Enter `.smr diagnostics` and confirm that the report identifies `2.0.0-beta.5`, the intended source files, and the expected crash-reporter state. Review the report before sharing it: credentials and endpoint query strings are redacted, but local paths and operational callsigns can remain.

Before controlling, confirm:

- [ ] the intended airport, profile, and mode are active;
- [ ] Night and Day presentation are legible;
- [ ] runtime groups and insets behave as expected;
- [ ] RIMCAS monitors the intended runway configuration;
- [ ] optional integrations show current, plausible state;
- [ ] no Control Center write or validation error is present;
- [ ] a known-good backup and rollback path are available.
