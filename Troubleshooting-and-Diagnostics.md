# Troubleshooting and diagnostics

Start by preserving evidence. A diagnostics report and the exact installed files are more useful than reinstalling first and losing the state that caused the problem.

> [!CAUTION]
> Do not mix files from different releases, bypass update-signature checks, disable Windows security globally, or delete updater journals one file at a time.

## First response

1. Note the symptom, approximate UTC time, active airport, and action that triggered it.
2. Enter `.smr diagnostics` while EuroScope is still running, if possible.
3. If the issue is repeatable, enable normal logging with `.smr log normal` and reproduce it once.
4. Copy the diagnostics report, `vsmr.log`, and any matching crash report before changing the installation.
5. Review every file for callsigns, local paths, and other operational information before sharing it.

See [[Command reference|Command-Reference]] for the complete Beta 5 command set.

## Common problems

| Symptom | Checks and action |
| --- | --- |
| `vSMR.dll` will not load | Confirm 32-bit EuroScope, the x86 Visual C++ 2015–2022 Redistributable, the complete matching package, and Windows Security/antivirus history |
| Loader starts but no SMR display appears | Confirm `vSMR_Data\Runtime\vSMR.Runtime.dll`, `RELEASE-METADATA.json`, and the rest of the Beta 5 data tree are beside the loaded DLL |
| Diagnostics reports an older version | EuroScope is loading another plug-in directory, was not closed during install, or the loader/runtime/data were mixed; reinstall the complete package |
| `.smr` says no active SMR radar screen exists | Create or open the **SMR radar display**, then retry |
| Control Center is blank | Install the x86 WebView2 Evergreen Runtime and confirm `vSMR_Data\vSMR_webUI` contains the packaged local UI |
| Control Center opens off-screen | Close EuroScope, move `%LOCALAPPDATA%\vSMR\control-center-window.json` aside, then reopen the window |
| A change does not persist | Wait for the short automatic-save debounce, check that the intended profile/airport is active, and inspect the status message for invalid input or a file-revision conflict |
| Another vSMR window changed the data | Preserve any text you need, then Revert before editing again; stale editor state is not allowed to overwrite the newer file |
| Profiles fail to load | Check the active path and JSON validity; use **Restore legacy .bak** only if its displayed date is acceptable, or restore a manual Profiles backup. **Bundled defaults** can also reset the active airport's AVISO, so back up both sources first |
| AVISO map is missing | Confirm the active airport, active AVISO path, matching ICAO metadata/filename, valid GeoJSON `FeatureCollection`, palette/background, group visibility, and zoom threshold; use `.smr reload` after fixing a local file |
| A locally edited official AVISO was not replaced | Check `AVISO-UPDATE-REPORT.json`; Beta 5 protects modified official maps by default and stores the incoming copy under `AVISO_Updates\2.0.0-beta.5` |
| Aircraft are unexpectedly hidden | Check the mode's statuses, squawk/clearance/VACDM requirements, maximum airborne altitude, maximum ground speed, and the active profile |
| RIMCAS behavior is unexpected | Verify airport, protected geometry, runway pairs, ARR/DEP/Closed states, Normal/LVP timing, alert types, and aircraft ground status on **Control Center → Alerts** |
| Inset layout is wrong | Confirm the airport-scoped preset, reset the affected inset, or choose **No preset** to return to the main AVISO-only layout |
| CPDLC will not connect | Use the Runtime Menu's **CPDLC / PDC** popup; confirm EuroScope controller connection, login, protected Hoppie code, internet access, and Hoppie availability |
| Automatic PDC reminders are unavailable | Confirm one unambiguous active airport, fresh VACDM data, a readable `.cdm` alias, eligible nearly stationary traffic within 5 NM, and that **Run** was selected |
| Native RDF is missing | Start TrackAudio, confirm its local WebSocket at `ws://127.0.0.1:49080/ws`, enable RDF with `.smr rdf on`, and ensure a second RDF plug-in is not drawing on **SMR radar display** |
| METAR is missing | Confirm the active airport, EuroScope weather, and internet access for fallback retrieval |
| Timer is silent | Confirm `vSMR_Data\Audio\Alarm.wav` exists and Windows audio is available |

## Package and Windows checks

Beta 5 must be installed from `vSMR-2.0.0-beta.5.zip`, not GitHub's generated source archive. Keep EuroScope closed and use the packaged installer from the extracted directory.

The installer validates every package file against the internal `vSMR_Data\SHA256SUMS.txt` before copying it. There is no separate `.sha256` file.

If Windows Security or another product quarantines a file:

1. Keep EuroScope closed.
2. Confirm the archive came from the official project release.
3. Record the exact detection and affected path from protection history.
4. Re-extract the complete archive and rerun the packaged installer.
5. If the detection is not clearly a reputation warning, stop and request review rather than creating a broad exclusion.

Restoring one DLL from quarantine can create a mismatched loader/runtime installation. Use [[Installation and upgrades|Installation-and-Upgrades]] for a complete repair.

## Create a support diagnostics report

Enter:

```text
.smr diagnostics
```

`.smr diag` is an alias. EuroScope displays the exact output path.

vSMR first tries:

```text
<EuroScope plug-in directory>\vSMR_Data\Diagnostics\
```

If that directory cannot be created, it falls back to:

```text
%TEMP%\vSMR_Diagnostics\
```

The report includes:

- version, architecture, process ID, and UTC generation time;
- plug-in, data, WebView, and active Profiles paths;
- logging state and path;
- crash-reporter registration and selected directory;
- active airport and bounded CPDLC/VACDM state;
- network/weather worker counts and open radar-screen count;
- up to 64 recent bounded log entries.

Secrets, message payloads, and endpoint query strings are omitted, and the known Hoppie password is redacted. Callsigns and local paths can still remain. Always review the report before sharing it.

## Logging

The log is stored beside the loaded `vSMR.dll`:

```text
<EuroScope plug-in directory>\vsmr.log
```

It rotates to `vsmr.log.1` at approximately 4 MiB.

```text
.smr log status
.smr log normal
.smr log verbose
.smr log off
```

Use normal logging first. Verbose mode includes high-volume trace information intended for a short reproduction; switch it off when finished.

## Automatic-update problems

The startup updater normally fails open to the installed runtime when discovery, network, signature, compatibility, or download checks fail before a transaction. It fails closed when it finds an inconsistent durable transaction and cannot prove a safe runtime/data pair.

The currently published Beta 5 package has no trusted signer identity or detached update signature. It therefore cannot authenticate a future remote update even though the settings are visible; install the first future trusted complete package manually.

| Error or state | Action |
| --- | --- |
| `manual_loader_update_required` | Close EuroScope and install the complete package without `-PreserveLoader` |
| `signature_required` | The installed loader cannot authenticate releases; install a complete trusted package manually |
| `github_rate_limited` | Wait and use **Retry next startup** later; no GitHub token is required |
| Deferred because another session is active | Close other EuroScope processes using the same installation and restart |
| Download deadline/timeout | Leave the installed runtime in place and retry on a later startup |
| Update was rolled back | Preserve `%LOCALAPPDATA%\vSMR\Updater`, diagnostics, logs, and the rollback metadata before retrying |
| AVISO reload could not find/authenticate the installed release | No map was changed; keep the report and use the packaged/manual recovery path if needed |

Do not delete `action.json`, health markers, quarantine records, or transaction files independently. See [[Automatic updates|Automatic-Updates]] and [[Backup and rollback|Backup-and-Rollback]].

## Crash reports

Beta 5 packages `vSMR_Data\CrashReporter\vSMRCrashHandler.dll` and registers an out-of-process Windows Error Reporting callback. Nothing is uploaded automatically.

The first writable directory is selected in this order:

1. `%LOCALAPPDATA%\vSMR\CrashReports\`
2. `<EuroScope plug-in directory>\vSMR_Data\CrashReports\`
3. `%TEMP%\vSMR\CrashReports\`

A report set normally contains a `vSMR-crash-....txt` summary and, when Windows can create it, a matching `.dmp` minidump. Retention is bounded to at most 10 report sets and 256 MiB in total.

A crash report may be absent when the failure was not associated with vSMR, EuroScope was ended normally or force-killed, Windows Error Reporting is disabled, a debugger took control, the crash handler is missing/blocked, or the process hung without crashing. Check `crash_reporter_status` and `crash_report_directory` in `.smr diagnostics`.

## Capture a hang

A frozen process does not trigger the crash callback. Before ending EuroScope, use Task Manager's **Create memory dump file** or a support-requested ProcDump workflow. Record the UTC time and preserve the resulting dump with the matching diagnostics and log files.

## Evidence to keep together

- diagnostics report;
- `vsmr.log` and `vsmr.log.1`;
- crash `.txt` and matching `.dmp`, or a hang dump;
- exact installed `vSMR.dll`, `vSMR_Data\Runtime\vSMR.Runtime.dll`, and `vSMRCrashHandler.dll`;
- `RELEASE-METADATA.json`, `INSTALLATION.json`, and relevant transaction outcome;
- active Profiles and AVISO files when configuration is involved;
- concise reproduction steps and UTC timestamp.

Minidumps can contain process memory, typed text, callsigns, local paths, credentials, and network data. Share them only through a trusted private channel.

## Safe recovery order

1. Preserve diagnostics and logs.
2. Close EuroScope and copy the complete installation and active external data.
3. Use Revert for a pending Control Center problem.
4. Restore a validated legacy `.bak` or manual Profiles backup for a Profiles-only failure. Use bundled defaults only after backing up both Profiles and the active airport's AVISO source.
5. Recover one AVISO from `AVISO_Updates` or the installer backup when only that map is affected.
6. Restore the complete installer backup for a package-level failure.
7. Reinstall the complete matching Beta 5 package if files are missing or mixed.

Detailed recovery procedures are in [[Backup and rollback|Backup-and-Rollback]].
