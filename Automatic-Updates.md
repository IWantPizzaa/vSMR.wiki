# Automatic updates

vSMR checks for updates before its runtime is loaded into EuroScope. A small top-level loader remains loaded while a compatible release replaces `vSMR_Data\Runtime\vSMR.Runtime.dll` and the matching data transactionally.

> [!IMPORTANT]
> Treat the currently published Beta 5 package as **manual-install only**. Its internal release metadata marks the package and automatic update non-publishable, its executable components are unsigned, and the GitHub release has no detached `.p7s` signature. The Beta 5 loader therefore has no trusted signer identity with which to authenticate a later update. A future complete package containing a trusted signed loader must be installed manually before automatic updates can become available.

The loose Beta 5 `.update.json` asset currently says `publishable: true`, but that does not override the missing detached signature or the archive's fail-closed internal metadata. Do not bypass those checks or treat this manifest mismatch as authorization to update.

See [[Installation and upgrades|Installation-and-Upgrades]] for the complete Beta 5 install.

## Configure update behavior

Open **Control Center → Settings → Automatic updates**.

| Setting | Effect |
| --- | --- |
| **Channel: Stable** | Offer stable versions only |
| **Channel: Beta** | Offer both beta and stable versions and select the newest eligible version |
| **Check GitHub when EuroScope starts** | Discover releases before the vSMR runtime loads |
| **Download verified updates** | Download an eligible release only after its signed manifest is authenticated |
| **Activate verified runtime before load** | Install a verified compatible runtime/data package during startup |
| **Protect locally edited AVISOs** | Preserve modified official maps during optional migrations and AVISO reloads when policy permits |

The Beta 5 defaults enable all four check/download/install/protection options. A prerelease installation defaults to the Beta channel. These settings expose the signed-update framework, but the currently published unsigned Beta 5 loader cannot authenticate a release; use a complete manual install until a trusted loader is supplied.

The page may also show these contextual actions:

- **Retry next startup** after an updater error or GitHub rate limit;
- **Reload AVISOs** to queue a verified copy of the installed release's bundled maps for the next startup;
- **Clear skipped release** when a version was previously skipped;
- **Release notes** when the updater has a validated GitHub release URL.

There is no manual **Check now** action in Beta 5. Changes to updater settings and queued actions are stored for the next startup.

## What the updater trusts

An automatic-update release must provide three matching GitHub Release assets:

```text
vSMR-<version>.zip
vSMR-<version>.update.json
vSMR-<version>.update.json.p7s
```

The updater requires all of the following:

- an official, non-draft release from `IWantPizzaa/vSMR`;
- a valid semantic version accepted by the selected channel;
- a manifest marked `publishable: true`;
- a detached CMS signature made by the certificate trusted by the installed loader;
- matching archive name, size, and SHA-256;
- the expected Win32 loader/runtime layout and runtime ABI;
- a minimum loader version no newer than the installed loader;
- a complete package whose internal hashes and release metadata validate.

The updater does not use or store a GitHub token. Do not put one in a vSMR configuration file.

## Startup workflow

```mermaid
flowchart TD
    A[EuroScope loads vSMR.dll] --> B[Read updater settings and durable journal]
    B --> C{Pending transaction safe?}
    C -- No --> X[Fail closed until verified recovery succeeds]
    C -- Yes --> D{Check enabled or retry queued?}
    D -- No --> R[Load installed runtime]
    D -- Yes --> E[Discover eligible GitHub release]
    E --> F{Manifest signature and hashes valid?}
    F -- No --> R
    F -- Yes --> G{Loader and runtime ABI compatible?}
    G -- No --> M[Request complete manual install]
    G -- Yes --> H{Download and activation enabled?}
    H -- No --> A1[Report update available; load installed runtime]
    H -- Yes --> I[Acquire exclusive installation lock]
    I --> J[Write durable installation marker]
    J --> K[Back up and transactionally install runtime/data]
    K --> V[Verify installed runtime and arm health check]
    V --> L{Runtime initializes successfully?}
    L -- Yes --> N[Confirm healthy and continue]
    L -- No --> O[Restore complete previous runtime/data]
```

Ordinary discovery, network, rate-limit, signature, compatibility, download, or pre-install validation failures leave the current verified runtime available. The updater deliberately fails closed only when a durable installation or recovery journal is inconsistent and it cannot prove a safe runtime/data pair.

If another EuroScope process is using the same installation, activation is deferred. A runtime that fails during construction is quarantined and the previous complete installation is restored when that rollback can be verified.

## AVISO reloads

**Reload AVISOs** is not a local file reload and it does not act immediately. It queues a next-startup action that:

1. finds the installed version on GitHub;
2. authenticates that release's manifest and archive;
3. runs the packaged installer in AVISO-reload mode;
4. applies the **Protect locally edited AVISOs** setting;
5. records the result in `AVISO-UPDATE-REPORT.json`.

With protection enabled, a modified official map stays active and the verified release copy is placed under `vSMR_Data\AVISO_Updates\<version>\`. If the installed release has no authenticatable update assets, no AVISO file is changed.

To reload a locally edited active Profiles or AVISO file without downloading a release, use `.smr reload` after saving valid data. See [[Command reference|Command-Reference]].

## Updater storage

Durable updater state is stored under:

```text
%LOCALAPPDATA%\vSMR\Updater\
```

It includes the settings, last status, queued action, release cache, downloads/staging, recovery helper, quarantine records, and automatic-updater backups. This state is separate from Profiles and ASR files.

Do not delete individual journal, health-marker, staging, or backup files to clear an error. Preserve the directory, create `.smr diagnostics`, and follow [[Troubleshooting and diagnostics|Troubleshooting-and-Diagnostics]].

## Common statuses

| Status or message | Meaning and action |
| --- | --- |
| Up to date | No newer eligible release was found |
| Update available | Download or activation is disabled; review the settings |
| Another updater/session is active | Close the other EuroScope process and retry on the next startup |
| `manual_loader_update_required` | Close EuroScope and install the complete release package manually |
| `signature_required` | The installed loader has no trusted signing identity; install a trusted complete package manually |
| GitHub rate limited | Leave the installed runtime in place and use **Retry next startup** later |
| Deferred or deadline | The installed runtime remains active; the updater can continue on a later startup |
| Runtime rolled back | Keep updater state, collect diagnostics, and review the failed release before retrying |

> [!CAUTION]
> Never bypass signature checks, edit an update manifest, mix an archive with another release's manifest, or use `-PreserveLoader` manually to force an incompatible update.
