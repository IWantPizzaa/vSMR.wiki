# Troubleshooting

Start with the symptom table, then create a diagnostics report if the cause is not obvious.

## Common problems

| Symptom | What to check |
| --- | --- |
| `vSMR.dll` does not load | EuroScope is 32-bit; the x86 Visual C++ 2015–2022 Redistributable is installed; the package is complete |
| Control Center is blank/unavailable | The x86 WebView2 Evergreen Runtime is installed; `vSMR_Data\vSMR_webUI\` is complete |
| Control Center opens off-screen | Close EuroScope and remove `%LOCALAPPDATA%\vSMR\control-center-window.json` |
| Profiles fail to load | Validate `vSMR_Data\vSMR_Profiles.json`; inspect `.bak`; create diagnostics |
| Changes do not appear | Check for pending global Save; confirm the correct profile/mode is active; reload if appropriate |
| Save refuses an external change | The active profile or AVISO file changed on disk while a draft was pending; reload before editing again |
| AVISO map is missing | Confirm the active airport and AVISO path; check the GeoJSON is a valid `FeatureCollection`; reload it |
| AVISO labels/styles do not change | Check the editing scope and whether a per-feature override takes precedence over the shared style |
| Aircraft silhouettes are missing | Confirm `ICAO_Aircraft.json`, `aircraft_icons\`, and Icon target style |
| Aircraft are unexpectedly hidden | Check profile altitude/speed/range filters, mode status filters, squawk/clearance requirements, and VACDM requirements |
| Line Up aircraft disappears on runway | Both Line Up and On-runway mode filters must be enabled |
| VACDM values are empty | Confirm server URL, `/api/v1/pilots` access, callsign match, backend data, and snapshot freshness |
| CPDLC cannot connect | Confirm EuroScope connection, callsign/code, internet access, Hoppie availability, and sanitized logs |
| PDC reminders are unavailable | Confirm active airport, controller connection, `.cdm` alias, VACDM freshness, and that Run was pressed |
| Inset layout is wrong after an airport change | Load or reset that airport's preset; presets are airport-scoped |
| METAR is missing | Confirm active airport and EuroScope weather; check internet access for fallback retrieval |
| Timer is silent | Confirm `vSMR_Data\Audio\Alarm.wav` exists and Windows audio is available |
| Native RDF rings are missing | TrackAudio is running at `ws://127.0.0.1:49080/ws`; native RDF is enabled |
| External RDF is misaligned on vSMR | Patch the pinned official RDF build to skip `SMR radar display`; ASR DRAW alone is unreliable across screens |
| Update is not activated | Review updater notice/channel/options; some updates require a manual full-package install/new loader |
| No crash report appears | Check crash-reporter status/directory in diagnostics; WER may be disabled or callback unavailable |

## Create a support report

Enter:

```text
.smr diagnostics
```

The report is written to:

1. `vSMR_Data\Diagnostics\`, or
2. `%TEMP%\vSMR_Diagnostics\` when the normal folder is not writable.

It includes version, data sources, runtime state, and recent log information while redacting known credentials and sensitive endpoints.

Review every report before sharing. Callsigns and local paths can still be present. Never share a Hoppie code or raw CPDLC message.

## Logging

Use:

```text
.smr log status
.smr log normal
.smr log verbose
.smr log off
```

The log is normally `vsmr.log` beside `vSMR.dll`. At about 4 MiB it rotates to `vsmr.log.1`.

- Use normal logging for routine troubleshooting.
- Use verbose only while reproducing a difficult problem.
- Turn logging off after collecting what is needed.

## Crash reports

vSMR uses Windows Error Reporting to create reports outside the failed EuroScope process. Reports are local and are never uploaded automatically.

The preferred folder is:

```text
%LOCALAPPDATA%\vSMR\CrashReports\
```

If that cannot be used, vSMR tries `vSMR_Data\CrashReports\` and then `%TEMP%\vSMR\CrashReports\`.

During normal startup, vSMR keeps at most 10 report sets within a 256 MiB total budget. A report generally contains a text summary and possibly a matching minidump.

Crash reporting is best effort. A report may not be created when WER is disabled by policy, a debugger/other WER component takes control, the callback is missing, the process is terminated without crash dispatch, or corruption prevents the reporter from starting.

For private diagnosis, keep together:

- the `.txt` summary
- the matching `.dmp`
- the exact `vSMR.Runtime.dll` that was loaded
- `vSMRCrashHandler.dll`
- matching private PDBs, if available
- the top-level `vSMR.dll` and PDB for startup/update issues

Minidumps can contain callsigns, local paths, typed text, credentials, and other process memory. Review and share them only through a trusted private channel.

## Safe reset sequence

When configuration is badly broken:

1. Close EuroScope and make a full copy of `vSMR.dll` and `vSMR_Data\`.
2. Reopen EuroScope and try **Settings → Restore .bak**.
3. If that fails, try **Bundled defaults** after confirming the scope.
4. If the installation itself is inconsistent, close EuroScope and use the installer rollback helper.
5. Reinstall the complete matching package if necessary; never mix runtime and data from different builds.

See [[Data, backups, and recovery|Data-Backups-and-Recovery]] for locations and rollback instructions.
