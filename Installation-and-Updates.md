# Installation and updates

This page covers installing vSMR 2.0.0-beta.3, upgrading from vSMR 1.x, automatic updates, rollback, and removal.

## Requirements

Before installing, make sure you have:

- Windows and **32-bit EuroScope**
- The **x86** Microsoft Visual C++ 2015–2022 Redistributable
- The **x86** [Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section)
- The complete vSMR release ZIP and its matching checksum file

The architecture matters: EuroScope and vSMR are 32-bit, so install the x86 runtimes even on 64-bit Windows.

## Recommended installation

1. Download `vSMR-2.0.0-beta.3.zip` and the matching `.zip.sha256` from the project's [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases).
2. Close EuroScope.
3. Extract the ZIP into a temporary folder. Do not run vSMR directly from the ZIP.
4. Open PowerShell in that extracted folder.
5. Run the packaged installer, replacing the destination with your EuroScope plug-in folder:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\install_vsmr.ps1 `
     -DestinationDirectory "C:\path\to\EuroScope\Plugins"
   ```

6. Start EuroScope.
7. Open **Other Settings → Plug-ins** and load `vSMR.dll`.
8. Create or open a vSMR radar screen, then continue with [[First run|First-Run]].

The installer validates the package before copying it and creates a complete timestamped rollback backup. During an upgrade it preserves user-managed profiles, AVISO files, imports, aircraft data/icons, audio, and other unknown files under `vSMR_Data` by default.

Use the installer's `-ReplaceUserData` option only if you deliberately want to replace your existing user data with the bundled defaults.

## Verify the download

In PowerShell, calculate the ZIP's SHA-256 value:

```powershell
Get-FileHash .\vSMR-2.0.0-beta.3.zip -Algorithm SHA256
```

Compare the displayed hash with the value in the matching `.zip.sha256` file. Do not install the archive if they differ.

## Manual clean installation

The installer is preferred. If you install manually, close EuroScope and copy the complete matching package so the plug-in directory contains:

```text
EuroScope\Plugins\
  vSMR.dll
  vSMR_Data\
    Runtime\
      vSMR.Runtime.dll
    vSMR_Profiles.json
    ICAO_Aircraft.json
    AVISO\
    aircraft_icons\
    Audio\
    Licenses\
    Tools\
    vSMR_webUI\
```

Do not copy only `vSMR.dll`. The runtime, Control Center, maps, profiles, sounds, and supporting data are all stored under `vSMR_Data`.

Do not mix the DLL or package data from different vSMR builds.

## Upgrade from vSMR 1.x

1. Close EuroScope.
2. Back up the current `vSMR.dll`, `vSMR_Data\`, and any legacy flat JSON or GeoJSON files.
3. Extract the complete v2 package to a temporary directory.
4. Run the packaged installer against the existing EuroScope plug-in directory.
5. Start EuroScope and verify the active airport, profile, map, groups, RIMCAS runways, and inset layout.

Supported legacy profile data is migrated to schema 2 when necessary. When a migrated profile is successfully saved, the previous valid file is retained as `vSMR_Profiles.json.bak`. Invalid primary data is not silently overwritten.

## Automatic updates

The first v2 release using the split loader/runtime design must be installed manually as a complete package. After that migration, compatible runtime updates can be activated during the same EuroScope startup.

Open **Control Center → Settings → Automatic updates**. The controls are:

- **Channel:** choose Stable or Beta.
- **Check GitHub when EuroScope starts:** look for an eligible release during startup.
- **Download verified updates:** allow a matching update package to be downloaded.
- **Activate verified runtime before load:** install and load the verified update before the vSMR runtime starts.
- **Check on next startup:** request one check during the next startup; it does not replace the already running runtime.
- **Retry next startup:** retry a previously failed next-startup operation when offered.
- **Clear skipped release:** allow a previously skipped release to be considered again.
- **Release notes:** open the selected release's notes when available.

Update preferences are saved immediately and are separate from profile Save/Undo history.

vSMR accepts only releases with the expected signed update manifest and validated package hashes. Network failure, GitHub rate limiting, missing assets, incompatible releases, and signature or hash failures leave the proven installed runtime available. If a release requires a newer top-level loader, vSMR asks for a manual full-package update after EuroScope is closed.

Updater state is stored under `%LOCALAPPDATA%\vSMR\Updater\`. No GitHub token is required or stored.

## Roll back an installation

The installer records the backup directory in `vSMR_Data\INSTALLATION.json`.

1. Close EuroScope.
2. Locate the backup path in `INSTALLATION.json`.
3. Run:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\restore_vsmr_backup.ps1 `
     -DestinationDirectory "C:\path\to\EuroScope\Plugins" `
     -BackupDirectory "C:\path\to\the\vSMR-backup"
   ```

The rollback tool validates that the backup belongs to the selected installation and creates a safety backup of the current installation before restoring it.

## Uninstall

1. Close EuroScope.
2. If you want to keep your configuration, back up `vSMR_Data\vSMR_Profiles.json`, `vSMR_Data\AVISO\`, and any imported resources.
3. Remove `vSMR.dll` and the matching `vSMR_Data\` directory from the EuroScope plug-in directory.
4. Start EuroScope and confirm vSMR is no longer listed or loaded.

Optionally remove `%LOCALAPPDATA%\vSMR\` if you also want to discard update state, Control Center window placement, and locally retained crash reports.

## Confirm the installation

After loading vSMR, open a vSMR radar screen and enter:

```text
.smr diagnostics
```

The report should identify vSMR 2.0.0-beta.3 and the intended runtime/data sources. See [[Troubleshooting]] if the plug-in or Control Center does not open.
