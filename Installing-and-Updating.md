# Installing and Updating

This manual covers the beta.6 development source. Download links and update eligibility must be checked against the **actual published package**, not inferred from the version shown in source code.

## Requirements

- Windows and 32-bit EuroScope.
- [Microsoft Visual C++ x86 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).
- [Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section), with support for the 32-bit host.
- A complete matching release: `vSMR.dll` and `vSMR_Data\`.

Optional CDM, Ramp Agent and vSID features require separately loaded bridge-enabled providers and EuroScope Plugin Bridge. See [Integrations](Integrations). Hoppie and TrackAudio have their own requirements.

## Install or upgrade

1. Close all EuroScope sessions.
2. Back up the full existing installation, external Profiles/AVISO files and ASRs.
3. Choose the appropriate published package at [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases). For beta.6, use its complete versioned package only when published.
4. Extract the complete package into the EuroScope plug-in directory, preserving the layout specified by that release. Keep the loader and matching data/runtime together.
5. Start EuroScope and load `vSMR.dll` through Other Settings → Plug-ins.
6. Open an SMR radar display, enter `.smr`, and verify airport, paths, profile, palette, EuroScope runway assignments, alerts and any providers.

Do not use GitHub's Source code ZIP as a ready-to-load package. Do not mix a loader from one package with the runtime/data from another.

## Updates and custom data

Settings exposes channel and verified-update preferences, plus protection for locally edited AVISOs. These options do not make an unsigned or untrusted installed package capable of authenticating remote updates.

When the installed loader cannot verify an update or requires replacement, use the release's complete manual-install procedure. Do not bypass verification. Check beta.6 release notes for its actual signing, loader and migration policy.

The current source bundles 160 maps. Removal from the source bundle alone does not guarantee removal of an old installed map: installed-data migration follows the package's update policy and modified-map protection. Preserve custom maps before upgrading.

## Backup, rollback and verification

Restore a **complete known-good installation backup** with EuroScope closed if a package-level update fails. Avoid mixing individual DLLs. External Profiles/AVISO sources and ASRs need their own backups if stored elsewhere.

The Control Center's Revert reloads saved configuration; it is not a release rollback. Bundled defaults is configuration recovery, not recovery of custom edits. Legacy profile .bak restoration and Undo/Redo controls are no longer available.

After installation or rollback, run `.smr diagnostics` and verify representative displays and alerts away from live traffic.
