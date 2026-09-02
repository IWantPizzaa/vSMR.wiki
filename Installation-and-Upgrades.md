# Installation and upgrades

This page installs **vSMR 2.0.0-beta.5** as a plug-in for 32-bit EuroScope. vSMR is not a standalone program: the top-level `vSMR.dll`, its runtime, and the complete `vSMR_Data` directory must remain together.

> [!WARNING]
> Beta software must be checked away from live traffic before operational use. Keep a known-good backup and verify the airport, profile, display mode, AVISO map, and RIMCAS settings after every install or upgrade.

## Requirements

- Windows and **32-bit EuroScope**
- Windows PowerShell 5.1 or later
- [Microsoft Visual C++ 2015–2022 Redistributable (x86)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
- [Microsoft Edge WebView2 Evergreen Runtime (x86)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section)
- The complete release asset named `vSMR-2.0.0-beta.5.zip`

Install the x86 runtimes even on 64-bit Windows. EuroScope loads a Win32 plug-in, and the Control Center uses the x86 WebView2 runtime.

## Choose the correct upgrade path

| Current installation | Required action |
| --- | --- |
| No vSMR installation | Install the complete Beta 5 package manually |
| vSMR 1.x | Back up the old DLL, data, and ASR files; then install the complete Beta 5 package manually |
| 2.0.0-beta.3 | Install manually; its loader is older than Beta 5's minimum loader `1.1.0` |
| Unsigned 2.0.0-beta.4 package | Install manually; that loader cannot authenticate Beta 5 remotely |
| 2.0.0-beta.5 | Use the same complete manual procedure to repair or reinstall it |
| A later trusted loader and a compatible signed release | The startup updater may activate the runtime/data update; see [[Automatic updates|Automatic-Updates]] |

Do not use `-PreserveLoader` or `-RuntimeUpdate` for an ordinary manual installation. Those switches belong to the verified startup-updater workflow.

> [!IMPORTANT]
> The Beta 5 ZIP currently published on GitHub is an unsigned, internally non-publishable manual-install package, and the release has no detached update-manifest signature. Its loader cannot authenticate a future remote update. Install a future complete package with a trusted signed loader manually; do not preserve the Beta 5 loader or bypass verification.

## Before installing

1. Download `vSMR-2.0.0-beta.5.zip` from the project's [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases/tag/2.0.0-beta.5) page. Do not download GitHub's generated **Source code** archive.
2. Completely close EuroScope. Check Task Manager if another EuroScope process may still be running.
3. Make a manual copy of the current `vSMR.dll`, `vSMR_Data`, any external Profiles or AVISO file, and important ASR files. See [[Backup and rollback|Backup-and-Rollback]].
4. Extract the ZIP to a temporary directory outside the destination plug-in directory. Do not run the installer from inside the ZIP.

The release uses the internal `vSMR_Data\SHA256SUMS.txt` manifest. There is no separate `.sha256` sidecar to download.

## Install with the packaged installer

Open PowerShell in the extracted package directory and run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\install_vsmr.ps1 `
  -DestinationDirectory "C:\path\to\EuroScope\Plugins"
```

`DestinationDirectory` must already exist and must be the directory that will contain `vSMR.dll`. It cannot be the extracted package itself, a directory below the package, or a filesystem root.

The installer performs this transaction:

```mermaid
flowchart LR
    A[Validate package files and metadata] --> B[Create complete rollback backup]
    B --> C[Stage Beta 5 data]
    C --> D[Preserve user-managed data]
    D --> E[Apply Beta 5 AVISO policy]
    E --> F[Swap loader and data into place]
    F --> G[Write INSTALLATION.json and commit journal]
    F -. failure .-> H[Restore the pre-install files]
```

Before copying anything into EuroScope, the installer checks every packaged file against `SHA256SUMS.txt`, validates release and AVISO metadata, and checks the required package layout. A package marked publishable must also have the expected Authenticode signer on the loader, runtime, and crash handler.

### What a normal upgrade preserves

Unless `-ReplaceUserData` is deliberately supplied, a normal install preserves user-managed and unknown files under the existing `vSMR_Data` tree, including the active Profiles file, imported resources, aircraft data/icons, and audio customizations. Package-owned runtime, Control Center, tools, licenses, release metadata, and the holding-point catalogue are replaced by the matching release files.

AVISO data follows the release policy rather than the general file-preservation rule.

### Beta 5 AVISO policy

Beta 5 refreshes the full official AVISO collection and uses the **Protect locally edited AVISOs** setting by default.

- An untouched official map is replaced by the Beta 5 copy.
- A modified official map remains active when protection is enabled; the incoming official copy is stored under `vSMR_Data\AVISO_Updates\2.0.0-beta.5\`.
- Unknown custom airport filenames are preserved.
- Obsolete `LFMM.geojson` and `LFPG_Dyna_fixed.geojson` are deleted only when they are not protected as modified files.
- The result is recorded in `vSMR_Data\AVISO-UPDATE-REPORT.json`.

Use `-ReplaceModifiedAviso` only when you intentionally want the release copies to replace locally modified official maps. Use `-ReplaceUserData` only for a deliberate reset to packaged data. Both choices should follow a separate manual backup.

## Manual clean installation

The installer is preferred because it validates, backs up, stages, and swaps the installation transactionally. If it cannot be used, close EuroScope and copy the complete matching package so the destination contains at least:

```text
EuroScope\Plugins\
  vSMR.dll
  vSMR_Data\
    Runtime\vSMR.Runtime.dll
    CrashReporter\vSMRCrashHandler.dll
    vSMR_webUI\
    AVISO\
    Audio\
    Licenses\
    Tools\
    aircraft_icons\
    airports_hp.json
    ICAO_Aircraft.json
    vSMR_Profiles.json
    AVISO-INVENTORY.json
    AVISO-UPDATE-POLICY.json
    RELEASE-METADATA.json
    SHA256SUMS.txt
```

> [!CAUTION]
> Never copy only `vSMR.dll`, only `vSMR.Runtime.dll`, or only `vSMR_Data`. Mixing releases can prevent loading and makes recovery ambiguous.

A direct file copy does not create the installer's timestamped rollback backup, transaction journal, `INSTALLATION.json`, or AVISO update report. Make and label a complete manual backup first.

## Verify the installation

1. Start EuroScope.
2. Open **Other Settings → Plug-ins** and load the destination `vSMR.dll`.
3. Create or open the **SMR radar display**.
4. Enter `.smr diagnostics` in the EuroScope command bar.
5. Open the generated report and confirm `version=v2.0.0-beta.5`, `architecture=x86`, and the intended plug-in, data, and Profiles paths.
6. Open the Control Center with `.smr` and complete [[Getting started|Getting-Started]].

Before controlling, verify the active airport, Night/Day AVISO palette and background, map groups, profile, display mode, RIMCAS runways and timings, and inset preset.

## Roll back

The installer prints its rollback directory and records the same path in `vSMR_Data\INSTALLATION.json`. Close EuroScope before restoring it. Follow [[Backup and rollback|Backup-and-Rollback]] rather than copying individual files from the backup.

## Uninstall

1. Close EuroScope.
2. Back up any Profiles, AVISO, ASR, audio, or imported data you want to retain.
3. Remove the matching `vSMR.dll` and `vSMR_Data` from the EuroScope plug-in directory.
4. Start EuroScope and confirm the plug-in is no longer loaded.

Optionally remove `%LOCALAPPDATA%\vSMR` to discard updater state, WebView2 data, Control Center placement, and local crash reports. Remove `vSMR_Backups` only after confirming that no rollback is needed.

For load failures or a blank Control Center, continue with [[Troubleshooting and diagnostics|Troubleshooting-and-Diagnostics]].
