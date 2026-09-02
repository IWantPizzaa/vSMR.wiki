# Control Center: Settings

Settings combines per-screen presentation choices, per-user updater preferences, validated data sources, and recovery actions. These controls do not all share the same persistence scope; the final section maps each one.

![Beta 5 Settings page](assets/screenshots/control-center-settings.png)

*Orientation view. Paths, versions, and values are sanitized preview state, not installed operational defaults.*

## Display

![Resolution preset and Show FPS](assets/screenshots/details/settings-display.png)

| Control | Behavior |
| --- | --- |
| **Resolution** | Offers **1080p**, **2k**, and **4k**. It stores `small_icon_boost_resolution_preset` across every profile; the declared scale mapping is 1.00, 1.25, and 1.55. It does not resize the Control Center. In Beta 5, the source exposes that mapping but the target-rendering path does not consume its getter, so treat it as stored compatibility metadata rather than a promised visible resize. |
| **Show FPS** | Shows or hides the FPS counter on the current radar screen and saves that choice in its ASR state. |

Always verify a presentation effect in EuroScope. The close-up documents the controls; it is not a before/after radar result.

## Automatic updates

![Automatic-update controls](assets/screenshots/details/settings-updater.png)

The heading reports installed and, when known, available versions. The notice below the toggles reports last-check state, disabled checks, a queued action, or an error.

| Control | Behavior and dependency |
| --- | --- |
| **Channel — Stable** | Offers stable releases only |
| **Channel — Beta** | Allows eligible beta and stable releases, choosing the newest eligible version |
| **Check GitHub when EuroScope starts** | Enables release discovery before the runtime loads |
| **Download verified updates** | Requires automatic checking; it becomes unavailable when checking is off |
| **Activate verified runtime before load** | Requires download; it becomes unavailable when download is off |
| **Protect locally edited AVISOs** | Preserves modified official AVISOs during optional reload/migration policy where permitted |

The dependency chain is deliberate:

```mermaid
flowchart LR
    C[Check GitHub] --> D[Download verified update]
    D --> A[Activate verified runtime]
    C -- Off --> X[Download disabled]
    D -- Off --> Y[Activation disabled]
```

Contextual actions appear only when useful:

| Action | When and what |
| --- | --- |
| **Retry next startup** | Appears after an updater error or rate limit and queues another startup attempt |
| **Reload AVISOs** | Queues a verified refresh from the installed release for next startup; warns first when AVISO protection is off |
| **Clear skipped release** | Appears when a version is skipped and makes it eligible again |
| **Release notes** | Appears only for a validated official GitHub release URL and opens it through the native host |

![Reload AVISOs close-up](assets/screenshots/details/settings-reload-aviso.png)

> [!IMPORTANT]
> The currently published Beta 5 package is manual-install only: its loader has no trusted signer identity and its GitHub release lacks the detached signature required for authenticated automatic updates. These controls expose the update framework but do not authorize bypassing it. See [[Automatic Updates|Automatic-Updates]].

## Profiles source

![Profiles data-source row](assets/screenshots/details/settings-profiles-file.png)

The source path is read-only in the real host. **Computer…** opens a native file picker. **GitHub…** opens the validated URL dialog. Replacing the source warns first if unsaved Profiles edits would be discarded. A successfully loaded Profiles file supplies profile records, metadata, and its saved active-profile choice.

## AVISO GeoJSON source

![AVISO GeoJSON data-source row](assets/screenshots/details/settings-aviso-file.png)

This path is also read-only in the real host. **Computer…** selects a local `.json` or `.geojson` file; **GitHub…** uses the same URL workflow. Loading validates a GeoJSON FeatureCollection before replacing the active airport map. Unsaved AVISO edits require confirmation first.

## Load from GitHub

![Authentic Beta 5 GitHub file URL dialog](assets/screenshots/details/settings-github-dialog.png)

The dialog is cropped from a genuine deterministic Beta 5 state capture.

- **GitHub file URL** accepts credential-free HTTPS URLs from `github.com` or `raw.githubusercontent.com`.
- A normal GitHub file URL must use a `blob` or `raw` file path; repository and folder URLs are rejected.
- Custom ports, embedded credentials, and non-HTTPS URLs are rejected.
- **Load** validates and requests the resource; Enter performs the same action.
- **Cancel** or the title **×** closes the dialog without loading.

## Alias and recovery

![EuroScope alias and recovery actions](assets/screenshots/details/settings-alias-recovery.png)

| Control | Behavior |
| --- | --- |
| **EuroScope alias** | Read-only path discovered from EuroScope; shows **No alias file found** when absent. It supplies `.cdm` reminder text and does not prefill the manual PDC dialog. |
| **Restore legacy .bak** | Enabled only when a validated Profiles backup exists. Its tooltip reports backup age; confirmation warns that normal Beta 5 saves do not refresh that legacy file. It restores Profiles only. |
| **Bundled defaults** | Confirms before loading bundled Profiles and, when available, the active airport's bundled AVISO. The loaded valid state then follows normal autosave to the current sources. |

Back up both active sources before using **Bundled defaults**. It does not reset updater state, ASR settings, CPDLC credentials, or other airports' AVISO files.

## Persistence map

| Setting | Scope |
| --- | --- |
| Resolution preset | Stored across the profiles in the active Profiles source |
| Show FPS | Current radar screen / ASR |
| Profiles and AVISO source paths | Current radar screen / ASR |
| Updater channel and toggles | Current Windows user under `%LOCALAPPDATA%\vSMR\Updater` |
| Alias path | Discovered from EuroScope |

## Safe exercise

1. Record both source paths before replacing either file.
2. Back up the current Profiles and active-airport AVISO files.
3. Load only a trusted local file or reviewed GitHub file URL.
4. Wait for validation and autosave to complete.
5. Verify active airport, profile, mode, map, groups, and alerts before operational use.

## Related pages

- [[Automatic Updates|Automatic-Updates]]
- [[Data Files and Schemas|Data-Files-and-Schemas]]
- [[Backup and Rollback|Backup-and-Rollback]]
- [[Datalink|Datalink]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
