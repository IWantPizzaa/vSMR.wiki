# Backup and rollback

vSMR has several recovery layers. Choose the smallest one that matches the problem: Revert for pending editor changes, a legacy Profiles backup for an old recoverable configuration, bundled defaults for a reset, or a complete installer backup for a release-level rollback.

> [!WARNING]
> Close EuroScope before copying, replacing, or restoring `vSMR.dll`, `vSMR_Data`, an external Profiles file, an external AVISO file, or an installer backup.

## Choose a recovery method

| Problem | Use |
| --- | --- |
| Current Control Center edit should be discarded | **Revert to saved configuration** |
| Primary Profiles file is damaged and a validated old `.bak` exists | **Restore legacy .bak** |
| Profiles—and the active airport's AVISO when a bundled map exists—should return to installed defaults | **Bundled defaults** |
| One protected AVISO should be compared with the Beta 5 release copy | `AVISO_Updates\2.0.0-beta.5\` or the manual backup |
| Loader, runtime, or release data is missing or mismatched | Complete installer rollback or reinstall |
| A verified automatic update failed during initialization | Let the startup updater perform its verified rollback |

## Make a manual backup

Before an update or major configuration change, copy:

- `vSMR.dll`;
- the complete `vSMR_Data` directory;
- every active Profiles or AVISO source stored outside `vSMR_Data`;
- EuroScope ASR files that contain Runtime Menu position, active airport, and airport-scoped inset state;
- any custom alias file used by PDC;
- any older flat JSON/GeoJSON files retained from vSMR 1.x.

A complete copy is safer than copying only `vSMR_Profiles.json`: vSMR requires a matching loader/runtime/data set, and active imports may live elsewhere.

## Revert a Control Center edit

Beta 5 applies every valid field to its live model immediately and writes the latest valid state after a short debounce. It has no Undo or Redo history.

Use the rail's **Revert to saved configuration** action while an edit is still pending or invalid. Revert reloads the current validated files; it does not return to the state from the beginning of the EuroScope session and does not undo a change that has already been saved.

If another vSMR window or an external editor changed the active data, stop editing and Revert/reload before continuing. Beta 5 refuses to overwrite a newer disk revision with stale editor state.

## Restore a legacy Profiles `.bak`

Beta 5 does not create `.bak` files during normal profile or AVISO saves. It can still validate and restore an existing `<Profiles path>.bak` from an earlier release or migration.

1. Open **Control Center → Settings → Data files**.
2. Hover or focus **Restore legacy .bak** and check its modification date and age.
3. Make a separate copy of the current Profiles file.
4. Select **Restore legacy .bak** and confirm.
5. Verify the active profile, mode, tags, rules, alerts, and airport presets.

The action is unavailable when no validated backup exists. Restoring a legacy `.bak` replaces the primary Profiles file atomically; it is not a complete installation rollback.

## Restore bundled defaults

Use **Control Center → Settings → Data files → Bundled defaults** only when you intentionally want the profile configuration shipped with the installed release and, when one exists, the bundled AVISO map for the active airport.

This is broader than Revert. The loaded defaults become dirty editor data and valid changes save automatically to the current Profiles and active-airport AVISO sources. Back up both active files first, confirm the reset, then re-check every operational setting. Updater state, ASR state, CPDLC credentials, and AVISO files for other airports are separate and are not reset by this action.

## Installer backups

The packaged installer creates a complete timestamped pre-install backup before staging or replacing files. A normal manual installation stores it under:

```text
<EuroScope plug-in directory>\vSMR_Backups\
  vSMR-before-<version>-<UTC timestamp>-<id>\
```

The backup contains the previous `vSMR.dll` and/or `vSMR_Data`, plus:

- `BACKUP-METADATA.json`, identifying the destination and what existed;
- `TRANSACTION-OUTCOME.json`, recording `prepared`, `committed`, or `rolled_back`;
- the previous installation's own metadata when it existed.

The newly installed `vSMR_Data\INSTALLATION.json` records the exact `rollback_backup` path and transaction ID.

Automatic updater backups use an installation-specific directory under `%LOCALAPPDATA%\vSMR\Updater\backups\` instead of the manual installer's default `vSMR_Backups` directory.

## Restore a complete installer backup

1. Close every EuroScope process using the installation.
2. Open `vSMR_Data\INSTALLATION.json` and copy the `rollback_backup` path.
3. Confirm that the backup contains `BACKUP-METADATA.json` and belongs to the intended destination.
4. Run the packaged helper:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR_Data\Tools\restore_vsmr_backup.ps1 `
     -DestinationDirectory "C:\path\to\EuroScope\Plugins" `
     -BackupDirectory "C:\path\to\vSMR-before-version-timestamp-id"
   ```

5. Start EuroScope and use `.smr diagnostics` to confirm the restored version and paths.

The helper verifies that the backup belongs to the destination, validates recorded Win32 loader/runtime identity where available, creates a new **pre-rollback safety backup** of the current installation, and swaps the selected backup into place transactionally.

Do not add `-PreserveLoader` or `-RuntimeUpdate` to a normal manual rollback. Those modes are for a rollback coordinated by the verified startup updater.

## How automatic rollback works

```mermaid
flowchart TD
    A[Verified update begins] --> B[Write durable health marker]
    B --> C[Create complete backup]
    C --> D[Install and verify runtime/data]
    D --> E[Construct new vSMR runtime]
    E -->|Healthy| F[Confirm runtime and clean old staging]
    E -->|Fails or startup was interrupted| G[Quarantine failed version]
    G --> H[Verify backup and restore complete previous data]
    H --> I[Load only the proven runtime/data pair]
    H -->|Cannot prove safe state| J[Fail closed and preserve evidence]
```

Do not manually delete the health marker or updater journal. An inconsistent journal is intentionally treated as unsafe; preserve `%LOCALAPPDATA%\vSMR\Updater` and collect diagnostics.

## AVISO recovery

Beta 5 updates the official AVISO collection while following **Protect locally edited AVISOs** by default.

- Protected local maps remain active.
- Incoming release maps are retained under `vSMR_Data\AVISO_Updates\2.0.0-beta.5\`.
- `vSMR_Data\AVISO-UPDATE-REPORT.json` lists updated, added, preserved, deleted, and custom-preserved files.
- The complete installer backup retains the pre-install AVISO directory.

Compare the old and new GeoJSON rather than copying an older file over Beta 5 without validation. See [[AVISO|AVISO]].

## Where related state is stored

| Location | State |
| --- | --- |
| EuroScope ASR | Runtime Menu position/minimized state, active airport, Night/Day palette, inset visibility/layout, and active preset selection |
| Profiles source metadata | Persisted active profile/mode and airport-keyed inset preset definitions |
| EuroScope plug-in settings | CPDLC login/settings and the Hoppie code protected with Windows DPAPI |
| `%LOCALAPPDATA%\vSMR\Updater` | Updater configuration, journals, cache, staging, quarantine, and updater backups |
| `%LOCALAPPDATA%\vSMR\WebView2` | Control Center WebView2 user data |
| `%LOCALAPPDATA%\vSMR\control-center-window.json` | Control Center placement |
| `%LOCALAPPDATA%\vSMR\CrashReports` | Preferred local crash-report directory |

Restoring `vSMR_Profiles.json` therefore does not reset the entire plug-in.

## Recovery sequence

```mermaid
flowchart TD
    A[Something is wrong] --> B[Create diagnostics and copy relevant files]
    B --> C{Only a pending editor change?}
    C -- Yes --> D[Revert to saved configuration]
    C -- No --> E{Intentional installed-defaults reset?}
    E -- Yes --> F[Back up Profiles and active AVISO; load bundled defaults]
    E -- No --> G{Profiles only?}
    G -- Yes --> H[Restore validated legacy .bak or manual Profiles backup]
    G -- No --> I{One AVISO only?}
    I -- Yes --> J[Recover or compare the protected/release copy]
    I -- No --> K[Restore complete installer backup]
    K --> L[Reinstall complete matching package if needed]
```

After any recovery, verify the version, active airport, profile/mode, AVISO palette/background/groups, RIMCAS runways/timing, and inset layout before controlling. For symptom-specific checks, see [[Troubleshooting and diagnostics|Troubleshooting-and-Diagnostics]].
