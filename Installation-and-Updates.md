# Installation and updates

This page covers fresh installation, the mandatory beta.3-to-beta.4 migration, package validation, rollback, automatic-update limitations, and removal.

## Requirements

Before installing, make sure you have:

- Windows and **32-bit EuroScope**
- The **x86** Microsoft Visual C++ 2015–2022 Redistributable
- The **x86** [Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section)
- The complete `vSMR-2.0.0-beta.4.zip` release package

The architecture matters: EuroScope and vSMR are 32-bit, so install the x86 runtimes even on 64-bit Windows.

## Before installing beta.4

> [!IMPORTANT]
> **Every beta.3 user must install beta.4 manually.** Beta.3 has bootstrap loader `1.0.0`, while beta.4 requires loader `1.1.0`. The already loaded DLL cannot replace itself, and the older loader cannot activate beta.4 automatically.

The released beta.4 package is unsigned and its update metadata is explicitly non-publishable. It therefore cannot be installed by vSMR's automatic updater. Download the full release ZIP, close EuroScope, and perform a complete installation. Do not use `-PreserveLoader` or `-RuntimeUpdate` for this migration.

The beta.4 GitHub release does **not** require or provide a separate `.sha256` sidecar. The package contains its own `vSMR_Data\SHA256SUMS.txt`, which the installer validates before copying any file. Download the release asset named `vSMR-2.0.0-beta.4.zip`, not GitHub's automatically generated “Source code” archive.

## Recommended installation

1. Download `vSMR-2.0.0-beta.4.zip` from [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases/tag/2.0.0-beta.4).
2. Completely close EuroScope.
3. Extract the ZIP to a temporary directory. Do not run the installer from inside the ZIP.
4. Open PowerShell in the extracted directory.
5. Run the packaged installer, replacing the destination with the directory that contains your EuroScope plug-ins:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\install_vsmr.ps1 `
     -DestinationDirectory "C:\path\to\EuroScope\Plugins"
   ```

6. Start EuroScope.
7. Open **Other Settings → Plug-ins** and load `vSMR.dll` if it is not already configured.
8. Create or open a vSMR radar screen and follow [[First run|First-Run]].

The destination must be an existing plug-in directory, must not be the extracted package itself, and must not contain that extracted package inside its existing `vSMR_Data` tree.

### What the installer does

Before changing the installation, the installer:

- validates every packaged file against the internal `SHA256SUMS.txt`
- validates the release metadata, Win32 loader/runtime layout, AVISO policy, and AVISO inventory, and requires the package-owned holding-point catalogue
- creates a complete timestamped backup under `vSMR_Backups` beside the installed `vSMR_Data`
- stages the new installation and swaps it into place transactionally
- records the installed version, loader details, transaction ID, AVISO results, and rollback path

By default, an upgrade preserves user-managed profiles, downloaded/imported resources, aircraft data and icons, audio files, and unknown files under `vSMR_Data`. It replaces package-owned runtime files and applies the release's explicit AVISO policy.

Use `-ReplaceUserData` only when you deliberately want to reset user-managed data to the bundled defaults.

## Beta.4 AVISO migration

Beta.4 introduces combined Night/Day palettes and is deliberately marked as a mandatory **all-airport** AVISO migration. During a normal beta.4 upgrade, the installer:

- replaces every official bundled `<ICAO>.geojson`, including locally edited official maps
- installs the beta.4 AVISO hash inventory
- removes obsolete `LFMM.geojson` and `LFPG_Dyna_fixed.geojson`
- preserves unknown custom airport filenames, such as an independently named custom variant
- records the result in `vSMR_Data\AVISO-UPDATE-REPORT.json`

The usual “Protect locally edited AVISOs” preference cannot override this required beta.4 conversion. The complete pre-install backup remains available if an older local map must be recovered manually.

Later releases can explicitly update no AVISOs, selected AVISOs, or all AVISOs. Their policy can preserve local edits, follow the protection setting, or require replacement. See [[Data, backups, and recovery|Data-Backups-and-Recovery]].

## Manual clean installation

The packaged installer is preferred. If you must install by hand, close EuroScope and copy the complete matching package so the plug-in directory contains:

```text
EuroScope\Plugins\
  vSMR.dll
  vSMR_Data\
    Runtime\
      vSMR.Runtime.dll
    CrashReporter\
      vSMRCrashHandler.dll
    vSMR_Profiles.json
    airports_hp.json
    ICAO_Aircraft.json
    AVISO\
    aircraft_icons\
    Audio\
    Licenses\
    Tools\
    vSMR_webUI\
```

Do not copy only `vSMR.dll`, and do not mix the loader, runtime, or data from different releases. A manual file copy does not provide the installer's package validation, transactional swap, AVISO migration report, or rollback backup.

## Upgrade from vSMR 1.x

1. Close EuroScope.
2. Back up the existing `vSMR.dll`, the complete `vSMR_Data\` directory, and any legacy flat JSON/GeoJSON files.
3. Extract the full beta.4 package to a temporary directory.
4. Run the packaged installer without `-PreserveLoader`.
5. Start EuroScope and verify the active airport, profile, mode, AVISO map/groups, RIMCAS runways, and inset layout.

Supported legacy profile data is normalized to schema 2 when necessary. After a migrated document is committed, the previous valid file is retained as `vSMR_Profiles.json.bak`. Invalid primary data is not silently overwritten.

## Confirm the installation

After loading vSMR, open a vSMR radar screen and enter:

```text
.smr diagnostics
```

The report and EuroScope confirmation message should identify **vSMR 2.0.0-beta.4**, the expected data directory, and the crash-reporter state. Beta.4's top-level loader version is `1.1.0`; the plug-in runtime is `vSMR_Data\Runtime\vSMR.Runtime.dll`.

See [[Troubleshooting|Troubleshooting]] if the plug-in or Control Center does not open.

## Automatic updates in beta.4

vSMR's updater architecture can activate a compatible runtime/data release at the beginning of the same EuroScope startup while retaining the already loaded top-level loader. A production update requires all three assets:

```text
vSMR-<version>.zip
vSMR-<version>.update.json
vSMR-<version>.update.json.p7s
```

The manifest must be marked publishable and its detached signature must match a certificate trusted by the installed loader. The archive hash, internal package hashes, Win32 architecture, runtime ABI, and minimum-loader version are then validated before installation.

**The released beta.4 build does not meet that trust requirement.** It is unsigned, has no detached `.p7s`, is marked `publishable: false`, and its loader contains no usable trusted release-certificate identity. Its Automatic updates controls remain visible, but beta.4 will reject production remote installation with a signature-required/authentication notice. The `Reload AVISOs` action likewise requires a verified published release and cannot safely fetch the unsigned beta.4 asset.

Automatic updating can resume only after a later release with a signed or correctly pinned loader is installed manually as a complete package. Do not disable Windows security or replace package files to bypass this check.

Updater preferences and durable state are stored under:

```text
%LOCALAPPDATA%\vSMR\Updater\
```

No GitHub token is required or stored. Ordinary discovery, network, compatibility, or authentication failures leave the installed runtime available. An inconsistent durable installation/rollback journal fails closed rather than guessing which runtime is safe.

## Roll back an installation

The installer writes its backup path to `vSMR_Data\INSTALLATION.json`. By default, backups are under:

```text
<EuroScope plug-in directory>\vSMR_Backups\vSMR-before-<version>-<timestamp>-<id>\
```

To restore one:

1. Close EuroScope.
2. Read `rollback_backup` in `vSMR_Data\INSTALLATION.json` and confirm that directory exists.
3. Run the packaged rollback helper:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\restore_vsmr_backup.ps1 `
     -DestinationDirectory "C:\path\to\EuroScope\Plugins" `
     -BackupDirectory "C:\path\to\the\vSMR-backup"
   ```

The helper verifies that the backup belongs to the selected installation, validates a canonical Win32 runtime when present, and creates a new safety backup of the current installation before restoring the requested one.

## Uninstall

1. Close EuroScope.
2. Back up `vSMR_Data\vSMR_Profiles.json`, custom AVISOs, and any imported resources you want to keep.
3. Remove `vSMR.dll` and its matching `vSMR_Data\` directory from the EuroScope plug-in directory.
4. Start EuroScope and confirm vSMR is no longer loaded.

Optionally remove `%LOCALAPPDATA%\vSMR\` to discard updater state, Control Center window placement, and local crash reports. Remove `vSMR_Backups\` only after confirming that no rollback is needed.
