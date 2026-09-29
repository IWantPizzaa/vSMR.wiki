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

Release-input checks enforce consistent product versions, the reviewed hashes of all 160 maps, stable feature/group identities and an update policy that does not delete a bundled airport. LFPG's East and West arrow groups have been restored and are covered by the current inventory and regressions.

Run the complete native, browser and packaging regressions for the exact release commit. A previous development run is not a substitute for validating the final build. Do not disable tests to conceal a failure.

## Release preparation

Before publishing 2.0.0:

1. Keep product metadata, package parameters, AVISO inventory/policy and CI settings aligned at 2.0.0. The loader's own version remains 1.3.0 and runtime ABI remains 1.
2. Finish the resource/dependency provenance review. As of 2026-09-29, the original GPL CPDLC sound is identified, but aircraft silhouettes, the timer alarm, aircraft dimensions, historical/local AVISO additions and the compiled bridge client shim still require evidence.
3. Run the complete required validation and inspect generated packages.
4. Resolve every outstanding [bundled-asset provenance entry](https://github.com/IWantPizzaa/vSMR/blob/dev/vSMR/data/Licenses/ASSET_PROVENANCE.md).
5. Build from a clean commit contained in main. Signing is optional; explicitly configured signer pins or `-RequireSignature` still enforce signing. Preserve the matching symbols archive for crash diagnosis.
6. Set the changelog date only when publication is unblocked, create tag `v2.0.0`, and publish a non-prerelease GitHub release with the complete Win32 ZIP and matching ZIP update manifest.
7. Publish the separately generated per-file stable feed from the same source. A push to main or a GitHub release alone does not publish that feed.

The packager is fail-closed. Explicit non-publishable validation packages are not production releases and must not be used to bypass outstanding provenance or explicitly required signing checks. Until the permissions above are resolved, leave the release as a draft and do not publish a tag or stable feed.

## Documentation checks

Keep wiki controls, token sources, screenshots and package instructions aligned with the release being described. The [2.0.0 notes](Release-2.0.0) distinguish release preparation from package availability. [Beta 6 notes](Beta-6-Release-Notes) are historical. Older screenshots are examples only; remove or replace any that show removed controls.
