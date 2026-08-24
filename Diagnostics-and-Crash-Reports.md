# Diagnostics and crash reports

vSMR provides a redacted support report, rotating logs, bounded performance measurements, and a Windows Error Reporting callback. Nothing is uploaded automatically.

## Create a support report

Enter this in EuroScope's command line:

```text
.smr diagnostics
```

`.smr diag` is an alias. EuroScope reports the exact file path after a successful export.

The normal destination is:

```text
<EuroScope plug-in directory>\vSMR_Data\Diagnostics\
```

If that location cannot be written, vSMR falls back to:

```text
%TEMP%\vSMR_Diagnostics\
```

The text report includes the plug-in version and architecture, selected data paths, active airport, logging state, crash-reporter registration, CPDLC/VACDM state, worker queues, open radar-screen count, and recent bounded log entries. Known credentials, message payloads, and endpoint query strings are omitted or redacted.

Always review a report before sharing it. Callsigns and local paths can remain. Never publish a Hoppie password, raw CPDLC message, or unreviewed process dump.

## Logging

When enabled, `vsmr.log` is stored beside `vSMR.dll`. It rotates to `vsmr.log.1` at approximately 4 MiB.

| Command | Result |
| --- | --- |
| `.smr log status` | Show whether logging is enabled, its level, and its path |
| `.smr log normal` | Enable concise operational logging |
| `.smr log verbose` | Enable detailed diagnostics while reproducing a problem |
| `.smr log off` | Disable logging |
| `.smr log` | Toggle normal logging |

Use verbose logging only long enough to reproduce the problem, then return to normal or off.

### Frame performance entries

The renderer keeps bounded timing, cache, worker-queue, target, GDI, bitmap, and AVISO rebuild counters. Periodic `FramePerf` entries can appear in the log and include the complete-frame time plus major render stages. Refresh reasons distinguish view movement, profile/controller/airport changes, AVISO worker completion, and other triggers where available.

These measurements are diagnostic slices and some stages may overlap. AVISO raster construction runs on a worker thread, so its rebuild duration must not be added directly to a foreground frame time.

## Automatic crash reports

Beta.4 packages `vSMR_Data\CrashReporter\vSMRCrashHandler.dll` and registers it with Windows Error Reporting (WER). When Windows attributes an unhandled fatal failure to the vSMR runtime, stack, or a registered vSMR worker, the external callback can create:

- a `.txt` summary;
- a matching `.dmp` minidump when dump creation succeeds.

The default folder is:

```text
%LOCALAPPDATA%\vSMR\CrashReports\
```

If it is not writable, vSMR tries `vSMR_Data\CrashReports\` and then `%TEMP%\vSMR\CrashReports\`. The active location and registration result are included in `.smr diagnostics` as `crash_report_directory` and `crash_reporter_status`.

Reports are retained as bounded sets: normally at most 10 sets within a 256 MiB total budget. A stack association means correlation, not proof that vSMR caused the crash.

### Why no crash report may appear

A report is best effort and may be absent when:

- the failure occurred outside vSMR and no vSMR worker/runtime association was found;
- EuroScope was terminated normally, force-closed, or killed without Windows crash dispatch;
- WER is disabled by Windows or organizational policy;
- a debugger or another WER runtime module takes control first;
- `vSMRCrashHandler.dll` is missing or blocked;
- severe corruption prevents Windows from starting the reporting process;
- the problem is a hang rather than a crash.

Start with `.smr diagnostics` and check the two crash-reporter fields before assuming the callback failed.

## Capturing a hang

A frozen EuroScope process does not trigger the crash callback. Use Microsoft Sysinternals ProcDump from an elevated or ordinary PowerShell session where `procdump.exe` is installed or addressed by its full path:

```powershell
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\vSMR\HangDumps"
& "C:\path\to\procdump.exe" -accepteula -ma -h -w EuroScope.exe "$env:LOCALAPPDATA\vSMR\HangDumps"
```

Start ProcDump before reproducing the hang. `-w` waits for EuroScope and `-h` writes a dump when Windows classifies the process as hung. If PowerShell says `procdump.exe` is not recognized, download the official Sysinternals ProcDump package and use the executable's full extracted path.

## What to keep for investigation

For a crash, keep together:

- the `.txt` and `.dmp` report pair;
- the exact `vSMR.dll` loader from that installation;
- the exact canonical or shadow-loaded `vSMR.Runtime.dll` identified by the report;
- `vSMRCrashHandler.dll`;
- matching private PDB files, when available;
- the generated `.smr diagnostics` report and relevant `vsmr.log` files;
- clear reproduction steps and the approximate UTC time.

Minidumps can contain process memory, typed text, callsigns, local paths, and credentials. Share them only through a trusted private channel after review.

Return to [[Troubleshooting]] for symptom-specific checks.
