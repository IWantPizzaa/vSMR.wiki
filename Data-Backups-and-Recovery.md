# Data, backups, and recovery

vSMR keeps its normal runtime data in `vSMR_Data` beside `vSMR.dll`. Beta.4 also records package ownership, AVISO migration results, and transactional installer backups so an update can be audited or reversed.

## Runtime data reference

| Path | Purpose |
| --- | --- |
| `vSMR_Profiles.json` | Profiles, modes, tags, rules, colors, presets, and metadata |
| `vSMR_Profiles.json.bak` | Last validated profile backup used by the Control Center recovery action |
| `AVISO\<ICAO>.geojson` | Airport map containing geometry, text styles, and Night/Day palette data |
| `AVISO-INVENTORY.json` | Installed official baseline hash for each package-owned AVISO map |
| `AVISO-UPDATE-POLICY.json` | This release's none/selected/all AVISO migration instructions |
| `AVISO-UPDATE-REPORT.json` | Result of the most recent install or verified AVISO reload |
| `AVISO_Updates\<version>\` | Incoming official maps retained separately when a modified local map is protected |
| `airports_hp.json` | Package-owned airport/runway holding-point catalogue |
| `ICAO_Aircraft.json` | Aircraft dimensions used for target sizing |
| `aircraft_icons\*.png` | Aircraft silhouettes used by the Icon target style |
| `Audio\Alarm.wav` | Timer-expiry sound |
| `Audio\Ding.wav` | CPDLC clearance-request notification |
| `Profiles\*.json` | Collision-safe downloaded/imported profile variants, when created |
| `Runtime\vSMR.Runtime.dll` | Versioned plug-in runtime loaded by the top-level `vSMR.dll` loader |
| `CrashReporter\vSMRCrashHandler.dll` | Out-of-process Windows Error Reporting callback |
| `vSMR_webUI\` | Local Control Center application and bundled recovery defaults |
| `Tools\` | Package installation, rollback, and RDF compatibility helpers |
| `RELEASE-METADATA.json` | Installed release, loader, runtime, and build metadata |
| `SHA256SUMS.txt` | Internal package file-hash manifest validated by the installer |
| `INSTALLATION.json` | Installed-version details and rollback-backup path |
| `Diagnostics\` | Support/performance reports created when writable |
| `CrashReports\` | Secondary crash-report location when Local AppData is unavailable |

`LFPG_Dyna_fixed.geojson` and `LFMM.geojson` are obsolete and are removed by the beta.4 installer. LFPG uses `AVISO\LFPG.geojson`. `vSMR_Maps.json` is no longer bundled; AVISO GeoJSON is the supported airport-map format.

## What to back up

Before an update or substantial configuration change, close EuroScope and copy:

- `vSMR.dll`
- the complete `vSMR_Data\` directory
- any Profiles or AVISO source stored outside `vSMR_Data`
- legacy flat JSON/GeoJSON files when upgrading from vSMR 1.x
- the current ASR files if airport-specific Runtime Menu and inset layouts are important

A complete copy is safer than saving only `vSMR_Profiles.json`: an active AVISO/import may be stored separately, and a matching loader/runtime pair is required for reliable recovery.

## How automatic configuration saves protect data

There is no manual Save button in beta.4. Valid Control Center changes are automatically committed after a short debounce, normally about 300 ms. The save system:

- validates the complete affected document before writing
- writes configuration transactionally instead of editing a live file in place
- keeps validated backup data
- applies the committed configuration to open radar screens
- rolls back the companion document if a multi-file Profiles/AVISO transaction cannot complete
- queues an edit made while another save is in progress
- refuses to overwrite a Profiles or AVISO file changed externally while an edit is pending

The Control Center remains usable during background saving; it no longer displays a blocking “Saving data” overlay. **Undo**, **Redo**, and **Revert** update and persist configuration. Revert cancels queued writes before restoring the last validated files.

When supported legacy profile data is migrated, the prior valid profile file is retained as `vSMR_Profiles.json.bak` after the migrated document is committed. Invalid primary data is not silently overwritten.

## Restore the profile `.bak`

1. Open **Control Center → Settings → Data files**.
2. Select **Restore .bak**.
3. Confirm the recovery action.
4. Wait for the automatic background commit to complete.
5. Verify the active profile, mode, AVISO map, groups, tags, and alerts.

This restores the validated profile backup; it is not a full installation rollback.

## Restore bundled defaults

Use **Settings → Data files → Bundled defaults** to restore the validated default configuration shipped with the installed release.

This is broader than undoing one field. Make a separate backup first, read the confirmation dialog, and verify every operational setting afterward.

## Installer backups

The packaged installer validates the release before it changes the destination and creates a complete timestamped backup by default at:

```text
<EuroScope plug-in directory>\vSMR_Backups\vSMR-before-<version>-<timestamp>-<id>\
```

The backup contains the previous `vSMR.dll` and/or `vSMR_Data`, `BACKUP-METADATA.json`, and a durable `TRANSACTION-OUTCOME.json` state (`prepared`, `committed`, or `rolled_back`). The installed `vSMR_Data\INSTALLATION.json` records the exact `rollback_backup` path and transaction ID.

### Restore an installer backup

Close EuroScope, then run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\restore_vsmr_backup.ps1 `
  -DestinationDirectory "C:\path\to\EuroScope\Plugins" `
  -BackupDirectory "C:\path\to\the\vSMR-backup"
```

The rollback helper:

- verifies that the backup belongs to the selected destination
- verifies a canonical Win32 runtime against its recorded size and SHA-256 when present
- creates a pre-rollback safety backup of the current installation
- restores the selected loader/data transactionally

Use `-PreserveLoader`/`-RuntimeUpdate` only for a rollback initiated by the verified startup-updater workflow. A normal manual beta.4 rollback should restore the full matching package without those options.

## AVISO ownership and update policy

Every packaged release declares one of three AVISO scopes:

- `none`: do not replace official AVISO maps
- `selected`: replace only the named official maps
- `all`: replace every official bundled map

It also declares how modified official maps are handled:

- `preserve`: retain local modifications
- `protect_setting`: follow **Protect locally edited AVISOs**
- `replace`: require the release copy

`AVISO-INVENTORY.json` stores the official baseline hashes used to distinguish an untouched bundled map from a locally modified one. When protection applies, the edited map remains active and the incoming official copy is written under `AVISO_Updates\<version>\`. Unknown custom filenames are preserved during ordinary upgrades. `AVISO-UPDATE-REPORT.json` lists updated, added, protected, deleted, and custom-preserved files.

### Beta.4 policy

Beta.4's Night/Day schema conversion declares:

- scope: `all`
- modified official maps: `replace`
- delete: `LFMM.geojson` and `LFPG_Dyna_fixed.geojson`

Consequently, every official beta.3 AVISO is replaced during the manual beta.4 installation even if edited locally. The protection toggle cannot override this mandatory conversion. Recover required local edits from the complete installer backup and reapply them to the new combined-palette document only after checking schema compatibility.

The **Reload AVISOs** Control Center action is designed to queue a verified GitHub release for the next EuroScope startup. With protection enabled, a normal optional reload preserves modified maps and stores incoming copies separately. The unsigned beta.4 GitHub asset cannot pass the updater's release authentication, so do not rely on that action until a later trusted release has been manually installed.

## Other local state

Some state intentionally lives outside `vSMR_Profiles.json`:

- protected CPDLC credentials/settings use EuroScope settings; the Hoppie password is DPAPI-encrypted for the current Windows user
- updater preferences and durable journals use `%LOCALAPPDATA%\vSMR\Updater\`
- Control Center WebView data and native window placement use `%LOCALAPPDATA%\vSMR\`
- crash reports prefer `%LOCALAPPDATA%\vSMR\CrashReports\`
- Runtime Menu and airport/screen inset state are saved in the EuroScope ASR

Restoring `vSMR_Profiles.json` therefore does not reset every vSMR setting.

## Importing Profiles and AVISO files

Under **Settings → Data files**:

- **Computer…** validates and activates a supported local Profiles or AVISO file in place.
- **GitHub…** accepts a `github.com` file URL or `raw.githubusercontent.com` URL, validates it, downloads it under `vSMR_Data\Profiles\` or `vSMR_Data\AVISO\`, and activates the downloaded copy.

The source field shows the effective path. Include imported files in backups if they contain changes not present in the upstream resource.

## Recommended recovery order

When something is wrong, use the least disruptive recovery that fits the problem:

1. Use **Revert** for an uncommitted/current editing mistake.
2. Use **Restore .bak** for a damaged profile configuration.
3. Use **Bundled defaults** for a deliberate configuration reset.
4. Recover one AVISO from the installer backup or `AVISO_Updates` when only map data is affected.
5. Use `restore_vsmr_backup.ps1` for a failed or incompatible full installation.
6. Reinstall the complete matching release if package files are missing or mixed.

See [[Troubleshooting|Troubleshooting]] for diagnostics, logs, and crash-report locations.
