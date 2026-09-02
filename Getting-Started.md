# Getting started

Use this checklist after installing vSMR 2.0 Beta 5, changing its data, or preparing a different airport. Complete the first run away from live traffic; the aim is to prove that the installation, sources, presentation, and safety configuration agree before controlling.

## Before opening EuroScope

- Install the complete matching release: `vSMR.dll` and its `vSMR_Data` directory. Never mix the loader or runtime from one build with another build's data. See [Installing and Updating](Installing-and-Updating).
- Use 32-bit EuroScope and confirm the required Visual C++ and WebView2 x86 runtimes are installed.
- Keep a known-good backup and rollback route as described in [Installing and Updating](Installing-and-Updating).
- Plan to use an offline, simulation, or otherwise non-operational session for validation.

## First-session checklist

### 1. Load vSMR

Load `vSMR.dll` from EuroScope's **Other Settings → Plug-ins** menu, then create or open **SMR radar display**. The native Runtime Menu should appear on the radar canvas.

If the display type or menu is missing, stop and use [Commands and Troubleshooting](Commands-and-Troubleshooting) before changing configuration files.

### 2. Establish the screen context

Follow [Runtime Menu](Runtime-Menu) to confirm the four-letter airport, active profile, and active mode. Remember that the airport belongs to this radar screen, while profile and mode activation are shared by open screens using the same Profiles source.

Do not infer the active airport from visible map geometry. Check the airport control on every open vSMR screen, especially before using PDC reminders.

### 3. Verify the sources

Open the [Control Center](Control-Center) from the Runtime Menu or with `.smr`, then review the source controls described in [Profiles, Modes and Settings](Profiles-Modes-and-Settings).

![Beta 5 Settings data-source controls](assets/screenshots/details/settings-files.png)

Confirm the intended Profiles document and the active airport's AVISO GeoJSON. If PDC reminders are required, confirm that EuroScope has discovered the correct read-only alias path. Resolve any validation, recovery, or write error before continuing. Control Center edits save automatically; there is no routine Save button.

### 4. Validate the display

Use representative ground, airborne, correlated, and uncorrelated targets. Check the result in EuroScope, not only in a Control Center preview.

| Area to verify | Guide |
| --- | --- |
| Profile choice, mode requirements, visible statuses, and airborne limits | [Profiles, Modes and Settings](Profiles-Modes-and-Settings) |
| Symbols, trails, normal/detailed tags, and conditional rules | [Targets and Tags](Targets-and-Tags) |
| Airport geometry, text, Night/Day styling, and map groups | [AVISO and Groups](AVISO-and-Groups) |
| Runway pairs, Normal/LVP timing, alert types, and presentation | [RIMCAS](RIMCAS) |

Treat RIMCAS as advisory. Validate airport geometry, runway directions/state, and locally appropriate timing before relying on its indications.

### 5. Add daily-use tools

Arrange only the windows needed for the position and, if useful, save an airport preset. See [Insets](Insets) and the preset controls in [Runtime Menu](Runtime-Menu).

Configure optional integrations only after the base display is stable:

- [Datalink](Datalink) for VACDM, Hoppie CPDLC, PDC composition, and reminders;
- [Native RDF](Native-RDF) for TrackAudio direction finding.

Never expose a Hoppie logon code in a screenshot, log excerpt, or issue report.

### 6. Record a baseline

Run `.smr diagnostics` and confirm Beta 5, the selected sources, and the expected crash-reporter state. Review a report before sharing it: credentials and endpoint query strings are redacted, but local paths and operational callsigns can remain.

Before controlling, confirm:

- [ ] airport, profile, and mode are correct on every screen;
- [ ] Night and Day presentations are legible;
- [ ] groups, insets, and RIMCAS match the intended operation;
- [ ] optional integrations are deliberately ready or deliberately off;
- [ ] no Control Center error remains;
- [ ] a known-good backup can be restored.
