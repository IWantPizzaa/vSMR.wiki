# Development and Releases

This page describes the 2.0.0 release-preparation source. End users should install a complete published package, not a raw source checkout. Source version metadata does not mean that the final release is available.

## Build

Use Windows, Visual Studio C++ tools with MFC support, a Windows SDK and the project's required toolset/libraries. The build script defaults to **v145, Release | Win32**. Microsoft Edge is required for browser regressions.

From the repository root:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR\tools\build_project.ps1
```

The script checks generated Control Center assets, restores dependencies, rebuilds the solution, then runs native and browser tests.

After building, run tests independently with:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR\tests\run_tests.ps1
```

## Current validation status

Release-input checks are intended to enforce consistent product versions, reviewed hashes of all 160 maps, stable feature/group identities and an update policy that does not delete a bundled airport. The latest 18-map refresh must be reconciled with inventories/default baselines and regressions before final packaging; do not assume old fixtures validate new geometry.

At the **2026-10-06** source snapshot (`main cb5557e`, `dev 0cf67b2`), both branches have the same application files. The latest Release/Win32 compilation succeeded and RDF/recent-airport tests passed, but the full native suite was **not green**: two LFPG assertions still expect 1,474 features/1,468 ungrouped features, whereas the current map has 1,476 features. A local run also reported an updater regression (`disabled auto-download does not report an already installed update`); reproduce and resolve it before claiming release validation. These are validation findings, not a reason to disable tests or silently change airport geometry.

Run the complete native, browser and packaging regressions for the exact release commit. A previous development run is not a substitute for validating the final build. Do not disable tests to conceal a failure.

EuroScope 3.2.3.2 has been reported working by the maintainer. EuroScope 3.2.9 and 3.2.13 have not been runtime-validated; the experimental compatibility changes were reverted. Successful compilation alone does not establish host-version compatibility.

## Source and installed filenames

Project-owned C++/C#/resource files use PascalCase, with `Owner.Feature.cpp` for split units. JavaScript/CSS use kebab-case; scripts, source JSON, sounds and cursors use descriptive snake_case. ICAO identifiers, third-party files, license notices and public binary names retain their established names.

The shared [DistributionAssets.props](https://github.com/IWantPizzaa/vSMR/blob/main/vSMR/DistributionAssets.props) maps source names to the installed paths expected by loaders and migration code:

| Source under `vSMR/data/` | Installed under `vSMR_Data/` |
| --- | --- |
| `aircraft_types.json` | `ICAO_Aircraft.json` |
| `holding_points.json` | `airports_hp.json` |
| `profile_templates.json` | `vSMR_Profiles.json` |
| `aviso_update_policy.json` | `AVISO-UPDATE-POLICY.json` |
| `Audio/timer_alarm.wav` | `Audio/Alarm.wav` |
| `Audio/cpdlc_notification.wav` | `Audio/Ding.wav` |

These are source renames, not instructions to rename installed files. The legacy profile-template file is excluded from the managed per-file feed. Configuration filenames and stable profile identities are unchanged.

Keep includes, project entries, generators and tests aligned when renaming files. The regression suite includes `test_file_naming.ps1` and `test_distribution_assets.ps1`. Source naming conventions are maintained in [README](https://github.com/IWantPizzaa/vSMR/blob/main/README.md#generated-files-and-cleanup).

Only README.md and CHANGELOG.md remain as Markdown documents in the application repository. This separate wiki continues to hold the detailed manual. Bundled notices are [DEPENDENCIES.txt](https://github.com/IWantPizzaa/vSMR/blob/main/vSMR/data/Licenses/DEPENDENCIES.txt) and [ASSET_PROVENANCE.txt](https://github.com/IWantPizzaa/vSMR/blob/main/vSMR/data/Licenses/ASSET_PROVENANCE.txt).

## Release preparation

Before publishing 2.0.0:

1. Keep product metadata, package parameters, AVISO inventory/policy and CI settings aligned at 2.0.0. The loader's own version remains 1.3.0 and runtime ABI remains 1.
2. Finish the resource/dependency provenance review. Checked on 2026-10-06: the original GPL CPDLC sound is identified, but aircraft silhouettes, the timer alarm, aircraft dimensions, historical/local AVISO additions and the compiled bridge client shim still require evidence.
3. Run the complete required validation and inspect generated packages.
4. Resolve every outstanding [bundled-asset provenance entry](https://github.com/IWantPizzaa/vSMR/blob/main/vSMR/data/Licenses/ASSET_PROVENANCE.txt).
5. Build from a clean commit contained in main. Signing is optional; explicitly configured signer pins or `-RequireSignature` still enforce signing. Preserve the matching symbols archive for crash diagnosis.
6. Set the changelog date only when publication is unblocked, create tag `v2.0.0`, and publish a non-prerelease GitHub release with the complete Win32 ZIP and matching ZIP update manifest.
7. Publish the separately generated per-file stable feed from the same source. A push to main or a GitHub release alone does not publish that feed.

The packager is fail-closed. Explicit non-publishable validation packages are not production releases and must not be used to bypass outstanding provenance or explicitly required signing checks. Until the permissions above are resolved, leave the release as a draft and do not publish a tag or stable feed.

## Per-file feed generation

`vSMR/tools/build_config_defaults.ps1` generates `default.json` from the profile templates and official AVISO hashes. Regenerate after changing those inputs, keeping stable IDs intact.

`vSMR/tools/create_update_feed.ps1 -Phase Prepare` builds/tests and stages the managed payload. In a separate update-feed checkout, commit the exact payload bytes first, then use `-Phase Manifest -ContentCommit <full-40-character-payload-commit>` to generate the channel manifest. Keep `payload/** -text` in that checkout's .gitattributes to avoid byte conversion. Publish the payload before the manifest.

See the [complete staging commands](https://github.com/IWantPizzaa/vSMR/blob/main/README.md#per-file-update-feed) for required arguments. Preparation is not publication. Validation-only artifacts and their `version.validation-only.json` must not be promoted to a public feed.

## Documentation checks

Keep wiki controls, token sources, screenshots and package instructions aligned with the source/package being described. Home records the source snapshot; the [project changelog](https://github.com/IWantPizzaa/vSMR/blob/main/CHANGELOG.md) maintains version history and [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases) lists published packages. Older screenshots are examples only; remove or replace any that show removed controls.

The wiki is a separate Git repository (`https://github.com/IWantPizzaa/vSMR.wiki.git`). A documentation push does not modify application main/dev or publish a release/feed. Update the source snapshot in Home when branch availability changes; the overlay-off RDF item and EGKK-history exclusion are now included in main.
