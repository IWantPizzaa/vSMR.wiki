# Data, backups, and recovery

vSMR keeps its normal runtime data in `vSMR_Data` beside `vSMR.dll`. Knowing the main files helps you back up custom configuration and recover from a bad change.

## Runtime data reference

| Path | User-facing role |
| --- | --- |
| `vSMR_Profiles.json` | Profiles, modes, tags, rules, colors, filters, presets, and metadata |
| `AVISO\<ICAO>.geojson` | Default airport map |
| `AVISO\LFPG_Dyna_fixed.geojson` | LFPG map with dynamic frequency-ownership data |
| `Profiles\*.json` | Collision-safe downloaded/imported profile variants |
| `ICAO_Aircraft.json` | Aircraft dimensions used for target sizing |
| `aircraft_icons\*.png` | Aircraft silhouettes used by the Icon target style |
| `Audio\Alarm.wav` | Timer-expiry sound |
| `Audio\Ding.wav` | CPDLC-request notification |
| `vSMR_webUI\` | Local Control Center application and recovery defaults |
| `Tools\` | Installation and rollback helpers |
| `Diagnostics\` | Support and performance reports |
| `CrashReporter\` | Packaged crash-report callback |
| `Runtime\vSMR.Runtime.dll` | Versioned plug-in runtime loaded by `vSMR.dll` |
| `INSTALLATION.json` | Installation and rollback-backup information |
| `RELEASE-METADATA.json` | Installed package/version metadata |
| `SHA256SUMS.txt` | Package file-hash manifest |

`vSMR_Maps.json` is no longer bundled. Airport maps use AVISO GeoJSON. A legacy maps file can still be used as a fallback when an airport has no AVISO data.

## What to back up

Before an upgrade or substantial configuration edit, close EuroScope and copy:

- `vSMR.dll`
- the complete `vSMR_Data\` directory
- any local profile or AVISO source located outside `vSMR_Data`
- legacy flat JSON/GeoJSON files if upgrading from v1

A complete backup is safer than copying only `vSMR_Profiles.json`, because an active AVISO source or imported profile may be stored separately.

## How normal saves protect data

The Control Center validates the whole draft before writing. A save:

- writes configuration transactionally
- rotates validated backups
- applies the saved configuration to open radar screens
- rolls back the other file if a multi-file profile/AVISO transaction cannot complete
- refuses to overwrite a file that changed externally while edits were pending

When supported legacy profile data is migrated, the prior valid profile file is retained as `vSMR_Profiles.json.bak` after the migrated document is committed.

## Restore a profile backup

1. Open **Control Center → Settings → Data files**.
2. Click **Restore .bak**.
3. Confirm the backup is the one you intend to use.
4. Save/reload as requested.
5. Verify the active profile, mode, map, groups, and alerts.

## Restore bundled defaults

Use **Settings → Bundled defaults** when you want to return to the validated recovery defaults shipped with the installed package.

This is broader than undoing one field. Back up custom data first and review what the confirmation dialog says will be replaced.

## Restore an installer backup

The packaged installer creates a timestamped rollback backup and records its path in `vSMR_Data\INSTALLATION.json`.

Close EuroScope, then run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\restore_vsmr_backup.ps1 `
  -DestinationDirectory "C:\path\to\EuroScope\Plugins" `
  -BackupDirectory "C:\path\to\the\vSMR-backup"
```

The tool validates ownership and runtime metadata and creates a safety backup of the current installation before restoring.

## Other local state

Some settings intentionally live outside profile JSON:

- CPDLC credentials/settings use protected EuroScope settings; the Hoppie code is DPAPI-encrypted for the current Windows user.
- Updater preferences and journals use `%LOCALAPPDATA%\vSMR\Updater\`.
- Control Center window placement uses `%LOCALAPPDATA%\vSMR\control-center-window.json`.
- Crash reports normally use `%LOCALAPPDATA%\vSMR\CrashReports\`.
- Runtime Menu and inset state are also stored with the EuroScope ASR for the airport/screen.

Changing or restoring `vSMR_Profiles.json` therefore does not reset every part of vSMR.

## Importing files

Under **Settings → Data files**:

- **Computer…** activates a supported local Profiles or AVISO file in place.
- **GitHub…** accepts a `github.com` file URL or `raw.githubusercontent.com` URL, validates it, downloads it under `vSMR_Data\Profiles\` or `vSMR_Data\AVISO\`, and activates the downloaded file.

The field always shows the actual active path. Keep imported files in your backup if they contain local changes.
