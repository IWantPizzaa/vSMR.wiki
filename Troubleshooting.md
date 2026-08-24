# Troubleshooting

Start with the symptom table. If the cause is not obvious, create a support diagnostics report before resetting files or reinstalling.

## Common problems

| Symptom | What to check |
| --- | --- |
| `vSMR.dll` does not load | EuroScope is 32-bit; the x86 Visual C++ 2015–2022 Redistributable is installed; the complete beta.4 package is present; security software did not quarantine a DLL |
| Loader starts but vSMR does not appear | `vSMR_Data\Runtime\vSMR.Runtime.dll`, `RELEASE-METADATA.json`, and the rest of the matching package exist; loader/runtime files were not mixed between releases |
| EuroScope still reports beta.3 | Beta.4 was installed to the wrong plug-in directory, EuroScope was not closed, or the top-level DLL was preserved; rerun the full beta.4 installer without `-PreserveLoader` |
| Control Center is blank or unavailable | The x86 WebView2 Evergreen Runtime is installed and `vSMR_Data\vSMR_webUI\` is complete |
| Control Center opens off-screen | Close EuroScope and remove `%LOCALAPPDATA%\vSMR\control-center-window.json`; only window placement is reset |
| Profiles fail to load | Check the active path, validate `vSMR_Profiles.json`, try **Restore .bak**, and create diagnostics before replacing data |
| A Control Center change does not appear | There is no Save button; wait for the short automatic-save debounce, confirm the intended profile/mode and Day/Night palette are active, then use Revert/reload only if needed |
| vSMR refuses an edit after an external file change | The active Profiles or AVISO file changed on disk while an edit was pending; reload the external version before continuing so vSMR does not overwrite it |
| AVISO map is missing | Confirm the active airport and AVISO path, verify the file is a valid GeoJSON `FeatureCollection`, and run `.smr aviso reload` |
| LFPG Dyna cannot be selected | This is expected: `LFPG_Dyna_fixed.geojson` and its ownership logic were removed; use `LFPG.geojson` |
| An official AVISO edit disappeared after beta.4 installation | Beta.4 deliberately replaces all official maps for the Night/Day migration; recover the previous file from the installer's complete rollback backup |
| AVISO labels or styles do not change | Confirm the selected Text/Geometry style, active Day/Night palette, zoom visibility, and whether the edited file is the active AVISO source |
| AVISO or aircraft disappears while panning a rotated display | Set rotation only through EuroScope's native **Rotate screen**, then reload the radar screen/map; beta.4 has no independent vSMR rotation setting |
| Aircraft silhouettes are missing | Confirm `ICAO_Aircraft.json`, `aircraft_icons\`, and that the target style is Icon rather than NOVA/Triangle |
| Aircraft are unexpectedly hidden | Check the active mode's visible statuses, assigned-squawk/clearance/TSAT requirements, tower filter, and VACDM state |
| Line Up aircraft disappears on a runway | Both `Line Up` and `On runway` display-mode visibility must allow it |
| Holding point is blank or cannot be edited in an EuroScope list | Configure both Tag Item Type and left/right function as `vSMR / Holding Point`; an empty normal-tag token intentionally creates no row, while the detailed tag shows clickable `HP` |
| RIMCAS runway pairs are empty | An empty saved list inherits EuroScope's selected runways; verify EuroScope Active Airports/Runways and reopen the Alerts page |
| A RIMCAS alert type will not remain changed | Wait for autosave, confirm the active profile did not change, then collect diagnostics; beta.4 includes a fix for live selection overwriting the edit |
| VACDM values are empty | Confirm the configured service, `/api/v1/pilots` access, callsign match, backend data, and snapshot freshness |
| CPDLC cannot connect | Use the Runtime Menu's **CPDLC / PDC** popup; confirm EuroScope connection, login callsign, protected Hoppie password, internet access, and Hoppie availability |
| PDC reminders are unavailable | Confirm active airport/controller state, the read-only EuroScope `.cdm` alias path, VACDM freshness, reminder Delay/Cooldown, and that **Run** was pressed |
| Inset layout is wrong after an airport change | Load or reset that airport's preset; inset layouts and presets are airport-scoped |
| METAR is missing | Confirm the active airport and EuroScope weather; check internet access for bounded fallback retrieval |
| Timer is silent | Confirm `vSMR_Data\Audio\Alarm.wav` exists and Windows audio is available |
| Native RDF rings are missing | TrackAudio is running at `ws://127.0.0.1:49080/ws`, native RDF is enabled, and `.smr rdf status` reports a usable connection |
| External RDF draws over vSMR | Patch the pinned official RDF build to skip `SMR radar display`; `.RDF ASR DRAW 0` alone is unreliable across concurrent screens |
| Beta.3 does not find/install beta.4 | Expected: beta.4 requires loader `1.1.0` and is an unsigned manual release; close EuroScope and run the complete beta.4 package installer |
| Beta.4 updater reports `signature_required` or cannot reload AVISOs | Expected for the released unsigned/non-publishable beta.4 build; automatic installation needs a later trusted loader/release installed manually |
| No crash report appears | Check `crash_reporter_status` and `crash_report_directory` in `.smr diagnostics`; reports are best effort and are not produced for hangs, normal exits, or every termination path |

## Package and Windows security checks

Beta.4 is an unsigned manual-install package, so Windows or antivirus reputation checks may warn about it. Use only the `vSMR-2.0.0-beta.4.zip` asset from the project's [official release](https://github.com/IWantPizzaa/vSMR/releases/tag/2.0.0-beta.4). There is no separate `.sha256` sidecar for this release.

Do not disable Microsoft Defender or another security product globally. If a file was quarantined:

1. Keep EuroScope closed.
2. Confirm the download came from the official release URL.
3. Review **Windows Security → Protection history** for the exact detection and file.
4. Re-extract the complete package and run its installer; it validates every packaged byte against the internal `vSMR_Data\SHA256SUMS.txt` before copying.
5. If the detection is not clearly reputation-only, do not create an exclusion—retain the detection details and ask for support.

Copying back only one blocked DLL can create a mismatched loader/runtime installation. Always restore or reinstall the complete matching package.

## Create a support diagnostics report

Enter:

```text
.smr diagnostics
```

EuroScope reports the exact output path. vSMR tries:

1. `<EuroScope plug-in directory>\vSMR_Data\Diagnostics\`
2. `%TEMP%\vSMR_Diagnostics\` if the normal data folder cannot be written

The report includes the vSMR version and architecture, plug-in/data/WebView paths, active Profiles path, log status, crash-reporter state and selected directory, active airport, CPDLC/VACDM state, worker queues, open radar screens, and a bounded set of recent logs.

Credentials, message payloads, and endpoint query strings are intentionally omitted or redacted. Nevertheless, review the report before sharing because callsigns and local paths can remain. Never publish a Hoppie password, raw CPDLC message, or private dump.

## Logging

Use:

```text
.smr log status
.smr log normal
.smr log verbose
.smr log off
```

The log is normally `vsmr.log` beside `vSMR.dll`. At approximately 4 MiB it rotates to `vsmr.log.1`.

- Use normal logging for routine troubleshooting.
- Enable verbose logging only while reproducing a difficult problem.
- Return to normal or off after collecting the evidence.

Logs can contain operational callsigns and state. Review them before sharing.

## Crash reports

Beta.4 registers the packaged `vSMR_Data\CrashReporter\vSMRCrashHandler.dll` as an out-of-process Windows Error Reporting callback. Reports remain local and are never uploaded automatically.

The report-directory order is:

1. `%LOCALAPPDATA%\vSMR\CrashReports\`
2. `<EuroScope plug-in directory>\vSMR_Data\CrashReports\`
3. `%TEMP%\vSMR\CrashReports\`

The selected path and registration result appear as `crash_report_directory` and `crash_reporter_status` in `.smr diagnostics`. During normal startup, vSMR retains at most 10 crash-report sets within a 256 MiB total budget.

A report set normally contains:

- `vSMR-crash-....txt`, written and flushed first
- a matching `vSMR-crash-....dmp` when Windows can create the minidump

### Why a report may not be created

Crash reporting is best effort. A report may be absent when:

- Windows Error Reporting is disabled by policy
- the packaged callback is missing, blocked, or cannot register
- a debugger or another WER component takes control
- EuroScope hangs but does not crash
- the process is forcibly terminated or Windows shuts it down without fatal-crash dispatch
- memory/process corruption prevents the external helper from starting or reading its prepared state

A hang dump is different from a crash report. If EuroScope is frozen, use Task Manager's **Create memory dump file** or Sysinternals ProcDump only when requested by support; ending the task first loses the opportunity to capture the hang.

### Keep matching evidence together

For private diagnosis, retain:

- the `.txt` summary and matching `.dmp`
- the support diagnostics report and relevant `vsmr.log`
- the exact `vSMR_Data\Runtime\vSMR.Runtime.dll`
- `vSMR_Data\CrashReporter\vSMRCrashHandler.dll`
- `vSMR_Data\RELEASE-METADATA.json`
- the top-level `vSMR.dll` for startup/update failures
- matching private PDBs, if supplied privately by the developer

Minidumps can contain callsigns, local paths, typed text, credentials, network data, and other process memory. Share them only through a trusted private channel.

## Automatic-update troubleshooting

For beta.4, first distinguish an expected limitation from a broken installation:

- `manual_loader_update_required` while coming from beta.3 is expected; perform the full manual beta.4 install.
- `signature_required`, missing detached signature, or a non-publishable-release notice on beta.4 is expected; the released build is unsigned.
- Offline operation, GitHub rate limits, timeouts, missing assets, incompatible versions, or verification failures should leave the installed runtime available.
- An inconsistent durable updater transaction fails closed. Do not delete individual journal or runtime files; preserve `%LOCALAPPDATA%\vSMR\Updater\`, create diagnostics, and reinstall/restore the complete matching package if directed.

The updater never needs a GitHub token. Do not place one in a vSMR configuration file.

## Safe recovery sequence

When configuration or installation data appears damaged:

1. Create `.smr diagnostics` and save the relevant logs.
2. Close EuroScope and make a full copy of `vSMR.dll`, `vSMR_Data\`, and any external active data sources.
3. Reopen EuroScope and try **Settings → Data files → Restore .bak** for profile-only problems.
4. Use **Bundled defaults** only after confirming its wider reset scope.
5. Recover an AVISO from the timestamped installer backup when only beta.4 map migration is involved.
6. For a package-level problem, close EuroScope and use `restore_vsmr_backup.ps1` with the `rollback_backup` recorded in `INSTALLATION.json`.
7. Reinstall the complete `vSMR-2.0.0-beta.4.zip` package if files are missing or mixed.

Never combine a DLL, runtime, or data tree from different releases. See [[Data, backups, and recovery|Data-Backups-and-Recovery]] for the detailed file and rollback model.
