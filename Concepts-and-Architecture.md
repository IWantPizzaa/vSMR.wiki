# Concepts and architecture

This page explains how vSMR’s user-facing parts fit together. It is useful when a change appears on one screen but not another, or when deciding whether a setting belongs to the Runtime Menu, a profile, a display mode, or an airport map.

## Runtime and data layout

```mermaid
flowchart TB
    ES[32-bit EuroScope] --> L[vSMR.dll\nstable bootstrap loader]
    L --> U{Verified compatible\nruntime available?}
    U -->|installed or authenticated update| R[vSMR_Data/Runtime/vSMR.Runtime.dll]
    U -->|ordinary update failure| R
    U -->|inconsistent recovery journal| F[Fail closed and require recovery]
    R --> S[Radar screens and shared scene]
    R --> C[Local WebView2 Control Center]
    R --> D[(Profiles, AVISO, settings, and airport state)]
    S --> V1[Main surface view]
    S --> V2[AVISO inset]
    S --> V3[SRW 1 inset]
    S --> V4[Native RDF overlay]
```

The top-level DLL is a stable loader. Most plug-in behavior lives in the runtime DLL below `vSMR_Data`. This split lets a compatible authenticated runtime/data update activate before the plug-in object is created during the same EuroScope startup.

## One captured scene, several views

For each rendered frame, a vSMR radar screen captures target positions, flight-plan classifications, effective colors, tag elements, RIMCAS state, controller context, and airport state into one immutable scene. The main view and radar insets consume that same scene.

```mermaid
flowchart LR
    E[EuroScope targets and flight plans] --> C[UI-thread scene capture]
    W[Weather, VACDM, CPDLC, and ground state] --> C
    P[Profile, mode, AVISO, and RIMCAS config] --> C
    C --> M[Main display]
    C --> A[AVISO inset]
    C --> S[SRW 1]
    C --> R[Native RDF]
```

This is why a profile color, tag definition, or rotation change can remain aligned across all radar views. It also explains an important Beta 5 rule: display-mode airborne limits filter presentation views, while RIMCAS continues processing the captured target for safety.

## Scope and ownership

| Scope | Examples | Where to change it |
| --- | --- | --- |
| Per radar screen / ASR | Active airport, Night/Day palette, Runtime Menu placement, inset state and active preset, Profiles/AVISO source paths, Show FPS | Runtime Menu or Settings; persisted in that screen's ASR |
| Per radar screen, session-only | AVISO group visibility | Runtime Menu; initialized from AVISO defaults but neither saved to the ASR nor broadcast to another screen |
| Shared Profiles source | Active profile/mode, airport-keyed inset preset definitions, and display-resolution preset | Runtime Menu or Control Center; profile/mode activation updates every open screen using that Profiles file, while resolution is stored across its profiles |
| Per airport map | AVISO geometry, styles, groups, default group visibility, palettes, and background | Control Center and AVISO data |
| Per profile | Icons, trails, tag definitions, colors, rules, RIMCAS configuration, modes | Control Center |
| Per display mode | Status filters, clearance/TSAT requirements, airborne altitude/speed limits | Control Center → Modes |
| Per Windows user | Updater channel and check/download/activation/protection preferences | Control Center → Settings; stored under `%LOCALAPPDATA%\vSMR\Updater` |

Profile and mode activation are persistent shared-file transactions, not private screen toggles. Changing either reloads every open radar screen that uses the same Profiles source. It does not change each screen's active airport, inset layout, or active preset; preset definitions remain keyed by airport in the shared Profiles metadata.

## Persistent edits versus runtime actions

```mermaid
flowchart TD
    A[User action] --> Q{Persistent editor field?}
    Q -->|Yes| L[Apply to live in-memory model]
    L --> V{Valid?}
    V -->|Yes| D[Short debounce]
    D --> S[Serialized latest-state save queue]
    S --> T[Atomic file replacement]
    V -->|No| E[Keep editor feedback; do not write invalid state]
    Q -->|No| R[Send immediate runtime command]
    R --> O[Apply to the action's defined runtime scope]
```

Runtime scope depends on the action: airport and inset choices stay with one radar screen, while profile or mode activation updates all screens sharing the Profiles source. If a source file changes outside vSMR while an edit is pending, vSMR refuses to overwrite it and asks for reload/reconciliation. **Revert** cancels queued writes before restoring the last validated files.

## Active airport is a safety boundary

The active airport is not just a map selector. It binds multiple behaviors:

```mermaid
mindmap
  root((Active airport))
    AVISO
      GeoJSON source
      Night/Day background
      Groups
    Insets
      Visibility and placement
      Presets
      Linked movement
    Safety
      RIMCAS runway context
      Automatic PDC reminder airport binding
    Services
      Weather
```

For automatic PDC reminders, Beta 5 requires one unambiguous active airport and binds each queued reminder to it. If airport or target eligibility is ambiguous, the reminder fails closed instead of guessing.

## Next steps

- [[Runtime Menu and Daily Use|Runtime-Menu-and-Daily-Use]]
- [[Control Center|Control-Center]]
- [[Profiles and Display|Profiles-and-Display]]
- [[AVISO]]
- [[Automatic Updates|Automatic-Updates]]
