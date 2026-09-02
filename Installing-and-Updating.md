# Installing and updating

vSMR 2.0.0-beta.5 is a Windows plug-in for **32-bit EuroScope**. It is not a standalone program: the top-level `vSMR.dll`, its runtime, and the complete `vSMR_Data` directory form one matching installation.

> [!IMPORTANT]
> The currently published Beta 5 package is unsigned and has no detached update-manifest signature. Treat it as **manual-install only**. Its loader cannot authenticate a later remote update even though update controls are visible. Install the first future package containing a trusted signed loader manually, and never bypass verification or preserve the Beta 5 loader to force an update.

## Requirements

- Windows with 32-bit EuroScope.
- Windows PowerShell 5.1 or later.
- [Microsoft Visual C++ 2015–2022 Redistributable (x86)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).
- [Microsoft Edge WebView2 Evergreen Runtime (x86)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section).
- The complete `vSMR-2.0.0-beta.5.zip` release asset.

Install the **x86** prerequisites even on 64-bit Windows: EuroScope loads a Win32 plug-in, and the Control Center uses the x86 WebView2 runtime.

## Install the complete package

1. Close EuroScope completely. Check Task Manager if another EuroScope process may still be running.
2. Back up the existing installation and active user data as described below.
3. Download `vSMR-2.0.0-beta.5.zip` from the official [Beta 5 release](https://github.com/IWantPizzaa/vSMR/releases/tag/2.0.0-beta.5). Do **not** use GitHub's generated **Source code** archive.
4. Extract the ZIP to a temporary directory outside the destination plug-in directory.
5. Open PowerShell in the extracted package directory and run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\install_vsmr.ps1 `
  -DestinationDirectory "C:\path\to\EuroScope\Plugins"
```

`DestinationDirectory` must already exist and must be the directory that will contain `vSMR.dll`. The packaged installer validates the package, creates a complete rollback backup, preserves user-managed data during a normal upgrade, and installs the loader and data together.

Beta 5 refreshes unmodified official AVISO maps. With the default **Protect locally edited AVISOs** policy, an edited official map remains active and the incoming release copy is retained under `vSMR_Data\AVISO_Updates\2.0.0-beta.5\`. Custom airport filenames are preserved.

### File-copy fallback

If the packaged installer cannot be used, keep EuroScope closed, make a complete manual backup, then copy both `vSMR.dll` and the entire matching `vSMR_Data` directory from the extracted release. At minimum, that directory must contain the packaged `Runtime`, `CrashReporter`, `vSMR_webUI`, `AVISO`, `Audio`, `Tools`, metadata, and data files.

> [!CAUTION]
> Never replace only `vSMR.dll`, only `vSMR.Runtime.dll`, or only part of `vSMR_Data`. A direct file copy also does not create the installer's rollback backup or installation record.

If Windows Security quarantines a file, record the exact detection and path, confirm that the archive came from the official release, and re-extract and install the **complete** package. Do not restore one DLL into a mixed installation or create a broad security exclusion.

## Verify the installation

1. Start EuroScope and load the destination `vSMR.dll` from **Other Settings → Plug-ins**.
2. Create or open an **SMR radar display**.
3. Enter `.smr diagnostics` and open the path EuroScope reports.
4. Confirm `version=v2.0.0-beta.5`, `architecture=x86`, and the intended plug-in, data, and Profiles paths.
5. Open the Control Center with `.smr`, then follow [Getting Started](Getting-Started).

Before controlling, verify the airport, profile, mode, AVISO palette and groups, RIMCAS runways and timings, and inset preset.

## Update Beta 5

Beta 5 cannot authenticate a later remote package, so its visible automatic-update controls are not a usable update route. To update, close EuroScope, make the backups below, download the complete official release ZIP, and repeat the packaged installation procedure. Keep **Protect locally edited AVISOs** enabled when local map changes must be preserved.

Do not use GitHub's generated source archive, replace individual DLLs, or copy only the data directory. A future release containing a trusted signed loader must first be installed manually before authenticated in-app updates can work.

## Back up before changing anything

Copy these items while EuroScope is closed:

- `vSMR.dll` and the complete `vSMR_Data` directory;
- every active Profiles or AVISO source stored elsewhere;
- important EuroScope ASR files, which retain Runtime Menu and inset state;
- any custom alias file used by PDC.

The packaged installer also creates a timestamped backup under `vSMR_Backups` and records its exact path as `rollback_backup` in `vSMR_Data\INSTALLATION.json`. A manual copy is still valuable, especially for external data.

## Restore or roll back

Choose the smallest recovery that matches the problem:

| Problem | Recovery |
| --- | --- |
| A pending or invalid Control Center edit should be discarded | Use **Revert to saved configuration**. It reloads saved data; it cannot undo a change that has already auto-saved. |
| Only the Profiles file is damaged and an older validated `.bak` exists | In **Settings → Data files**, inspect its date, back up the current file, then use **Restore legacy .bak**. |
| Installed profile defaults are required | Back up Profiles and the active AVISO first, then use **Bundled defaults**. This can also reset the active airport's bundled AVISO map. |
| Loader, runtime, or release data is missing or mixed | Restore a complete installer backup or reinstall the complete matching package. |

For a complete installer rollback:

1. Close every EuroScope process using the installation.
2. Read the `rollback_backup` path from `vSMR_Data\INSTALLATION.json` and confirm that directory contains `BACKUP-METADATA.json` for the intended destination.
3. Run the packaged restore helper:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\restore_vsmr_backup.ps1 `
  -DestinationDirectory "C:\path\to\EuroScope\Plugins" `
  -BackupDirectory "C:\path\to\vSMR-before-version-timestamp-id"
```

4. Restart EuroScope, run `.smr diagnostics`, and repeat the operational checks above.

If only a manual backup exists, restore the complete matching `vSMR.dll` and `vSMR_Data` pair together. For load failures, updater messages, or evidence collection, continue with [Commands and Troubleshooting](Commands-and-Troubleshooting).
