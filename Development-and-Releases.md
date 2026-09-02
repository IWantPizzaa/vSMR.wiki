# Development and releases

This page is for contributors building or validating vSMR. End users should install the packaged release described in [[Installation and upgrades|Installation-and-Upgrades]].

> [!CAUTION]
> A locally built or `-ForceNonPublishable` package is a validation artifact. Do not publish it as a release or place it in an automatic-update feed.

## Runtime architecture

```mermaid
flowchart LR
    ES[32-bit EuroScope] --> L[vSMR.dll bootstrap loader]
    L --> U[Startup updater and recovery]
    U --> R[vSMR_Data/Runtime/vSMR.Runtime.dll]
    R --> P[Plug-in services]
    P --> S[Radar screens and immutable frame scenes]
    P --> C[Local WebView2 Control Center]
    P --> D[AVISO, RIMCAS, insets, datalink, RDF]
    R --> W[WER crash reporter registration]
    W --> H[vSMR_Data/CrashReporter/vSMRCrashHandler.dll]
```

The stable top-level loader performs update/recovery checks before constructing the real runtime. Loader, canonical runtime, package metadata, and data must remain a verified matching set.

## Source layout

| Path | Responsibility |
| --- | --- |
| `vSMR/src/bootstrap` | Top-level loader, runtime selection, and loader resources |
| `vSMR/src/plugin` | EuroScope plug-in integration, commands, runtime services, and datalink coordination |
| `vSMR/src/radar`, `scene`, `rendering`, `tags` | Radar-screen state, per-frame scene capture, symbols, tags, and interaction |
| `vSMR/src/aviso` | GeoJSON model, validation, raster processing, groups, and presets |
| `vSMR/src/safety` | RIMCAS processing |
| `vSMR/src/insets`, `weather`, `rdf`, `datalink` | Insets and external integrations |
| `vSMR/src/config`, `profiles` | Profiles, migrations, modes, validation, and persistence |
| `vSMR/src/control_center` | Native WebView2 host, bridge, and local web application |
| `vSMR/src/updater` | Discovery, trust verification, staging, activation, health checks, and rollback |
| `vSMR/src/crash` | Runtime crash state and out-of-process WER callback |
| `vSMR/tests` | Native and headless-browser regression tests |
| `vSMR/data` | Packaged profiles, AVISOs, aircraft data/icons, audio, tools, and licenses |

## Build prerequisites

- Windows PowerShell 5.1 or later
- Visual Studio/MSBuild with C++ x86/x64 tools and ATL/MFC
- A Windows SDK
- NuGet restore access for Microsoft WebView2 SDK `1.0.4078.44`
- Microsoft Edge for the headless Control Center browser tests
- The repository-provided EuroScope SDK header/import library under `lib`

The project targets C++17 and `Release | Win32`. The local build helper defaults to platform toolset `v145`; AppVeyor compatibility CI overrides it with `v143`.

## Build and test

From the repository root, run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR\tools\build_project.ps1
```

The helper:

1. checks that the generated Control Center JavaScript and CSS bundles are current;
2. locates MSBuild with C++ and MFC support;
3. restores dependencies;
4. rebuilds `Release | Win32`;
5. runs the native and browser regression suites.

To use the Visual Studio 2022 toolset explicitly:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR\tools\build_project.ps1 -Toolset v143
```

The release loader is written to `Release\vSMR.dll`; the packaging script collects the separately built canonical runtime, crash handler, data, and PDBs from their expected output paths.

Run the regression suite again without rebuilding with:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR\tests\run_tests.ps1
```

The suite checks the generated web bundles, style ownership, native configuration/AVISO/tag/holding-point/RIMCAS/radar/updater behavior, and the Control Center in headless Edge. CI compiles with warnings treated as errors.

## Edit the Control Center safely

Edit the feature source files under `vSMR\src\control_center\web`, not the generated bundle directly.

After JavaScript changes:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR\tools\build_control_center_bundle.ps1
```

After CSS source or `styles\sources.txt` changes:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR\tools\build_control_center_styles.ps1
```

Commit the regenerated `app-bundle.js` and/or `styles.css` with their source changes. The build and test helpers fail when either generated file is stale.

## Prepare a local validation package

Start from a clean, tested tree. For a package that is explicitly forbidden from automatic-update publication, run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\vSMR\tools\create_release_package.ps1 `
  -Version 2.0.0-beta.5 `
  -ForceNonPublishable
```

The packager is production-safe by default. `-ForceNonPublishable` is required to create an unsigned local validation artifact. `-SkipBuild` is accepted only for explicitly non-publishable validation packages, and dirty/unresolved source still requires an explicit override; neither option turns the result into a releasable package.

Normal package outputs are staged under `artifacts`:

| Artifact | Purpose |
| --- | --- |
| `vSMR-<version>.zip` | Complete user installation package |
| `vSMR-<version>.update.json` | Archive, loader, ABI, channel, and compatibility manifest |
| `vSMR-<version>.update.json.p7s` | Detached CMS signature; created only for a publishable signed update |
| `vSMR-<version>-symbols.zip` | Matching loader/runtime/crash-handler binaries and PDBs for diagnosis |

The user ZIP includes `RELEASE-METADATA.json` and an internal `SHA256SUMS.txt`. The project intentionally does not create a separate ZIP `.sha256` sidecar.

## Publishable release gates

```mermaid
flowchart TD
    A[Clean source commit and aligned version] --> B[Generated UI bundles current]
    B --> C[Release Win32 rebuild]
    C --> D[Native and browser tests pass]
    D --> E[License and bundled-asset provenance resolved]
    E --> F[AVISO policy and inventory validate]
    F --> G[Loader, runtime, and crash handler Authenticode-signed]
    G --> H[Signer certificate identity pinned]
    H --> I[Package hashes and metadata generated]
    I --> J[Detached update manifest signature generated]
    J --> K[Release assets may be published]
```

The packaging script refuses a publishable release unless:

- the Git commit and clean source state are verified;
- the version, platform, loader version, runtime ABI, and package paths are valid;
- the project and packaged GPL text match and contain no merge-conflict markers;
- every bundled asset has an accepted provenance status;
- the AVISO policy/inventory controls every packaged map and contains safe filenames;
- a code-signing certificate and pinned DER SHA-256 identity are available;
- loader, runtime, and crash handler Authenticode signatures are valid;
- the signed update manifest is created.

### Current Beta 5 public-asset exception

At the time this draft was prepared, the Beta 5 GitHub release exposed the ZIP and `.update.json`, but no detached `.update.json.p7s`. The loose manifest says `publishable: true`, while the matching ZIP's internal `RELEASE-METADATA.json` says both the package and automatic update are non-publishable, records an empty trusted signer identity, and marks the loader, runtime, and crash handler `NotSigned`.

The missing signature and archive metadata are authoritative fail-closed conditions. Treat Beta 5 as manual-install only. Before publishing a production release, the release owner must generate one coherent package/manifest/signature set through the gated packager; do not hand-edit the manifest to paper over the mismatch.

At the Beta 5 source state, `vSMR\data\Licenses\ASSET_PROVENANCE.md` still marks several historical asset groups **Verification required**. That intentionally blocks a publishable production package until the release owner records their source, date, license/permission, and attribution. Do not remove the gate or relabel an asset without evidence.

## Keep versioned files aligned

Before a release candidate, review at least:

- `CHANGELOG.md` and `README.md`;
- `appveyor.yml`;
- `vSMR\src\plugin\PluginMetadata.hpp`;
- loader, runtime, and crash-handler Windows resource files;
- `vSMR\tools\create_release_package.ps1` defaults;
- `vSMR\data\AVISO-UPDATE-POLICY.json`;
- `vSMR\data\Licenses\DEPENDENCIES.md`.

The packaging version creates release metadata; it does not excuse stale compiled resource versions or documentation.

## Release review checklist

1. Confirm the release commit is contained in the protected release branch and the tree is clean.
2. Review the changelog and migration/rollback instructions.
3. Run the full Release Win32 build and regression suite.
4. Resolve every asset-provenance entry and verify all license copies.
5. Review AVISO update scope, modified-file policy, deletions, and inventory hashes.
6. Build with the intended signing identity and verify all executable signatures.
7. Inspect `RELEASE-METADATA.json`, `SHA256SUMS.txt`, update manifest, and detached signature.
8. Test a fresh installation, supported upgrade, automatic runtime update, failed-runtime rollback, and manual rollback.
9. Keep the matching symbols and source commit for crash diagnosis.
10. Publish only the reviewed production artifacts, then update the wiki and release notes.

For the user-facing trust and rollback model, see [[Automatic updates|Automatic-Updates]] and [[Backup and rollback|Backup-and-Rollback]].
