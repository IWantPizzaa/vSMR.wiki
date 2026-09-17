# Development and Releases

This page describes the current beta.6 dev source. End users should install a complete published package, not a raw source checkout.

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

The supplied 160-map set loads through the native map-validation checks, but two existing LFPG assertions still require the old East/West arrow-control groups and counts. The suite reports those failures with the current dataset. The combined test script stops at native failure, so do not interpret that invocation as a completed browser-test run.

Resolve the expected map behavior before declaring a release gate green. Do not disable tests or alter supplied maps solely to conceal the mismatch.

## Release preparation

Before publishing beta.6:

1. Align version metadata, package parameters and CI release settings. The plugin metadata and AVISO policy name beta.6, but the packaging script's default version and AppVeyor settings still name beta.5.
2. Reconcile bundled-map documentation/provenance records and the installed AVISO migration policy with the current 160-file set. Source-file removals do not themselves update an installed package's deletion policy.
3. Run the complete required validation and inspect generated packages.
4. Resolve every outstanding [bundled-asset provenance entry](https://github.com/IWantPizzaa/vSMR/blob/dev/vSMR/data/Licenses/ASSET_PROVENANCE.md).
5. Build from a clean source commit, sign executable components, and use the matching pinned update signer and release metadata.
6. Verify manual installation/rollback and updater eligibility with the actual packaged loader/runtime before announcing support.

The packager is fail-closed. Explicit non-publishable validation packages are not production releases and must not be used to bypass provenance or signing checks.

## Documentation checks

Keep wiki controls, token sources, screenshots and package instructions aligned with the release being described. The [beta.6 notes](Beta-6-Release-Notes) distinguish source behavior from package availability. Older screenshots are examples only; remove or replace any that show removed controls.
