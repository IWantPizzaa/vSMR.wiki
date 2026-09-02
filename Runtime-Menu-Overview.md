# Runtime Menu overview

The native Runtime Menu stays on the radar canvas so that the choices needed during a session remain close to the display they affect. It is a quick-operation surface; profiles, modes, map groups, styles, alerts, and data sources are defined in the [[Control Center|Control-Center]].

> [!IMPORTANT]
> This draft does not yet contain a genuine native Beta 5 Runtime Menu screenshot. The browser preview bundled with the Control Center is hidden in operational host mode and omits current native controls, including **Airport**, **CPDLC / PDC**, inset **Reset**, and **No preset**. It is not operational UI and is not reproduced here. Publication should add tightly cropped screenshots from a sanitized, offline EuroScope session only.

## Read the rail

This scheme records the real top-to-bottom order; it is a navigation diagram, not a substitute UI screenshot.

```mermaid
flowchart TB
    H["Striped handle<br/>move · minimize / expand"]
    A["Airport ICAO<br/>edit this screen's airport"]
    M["Mode · eye icon<br/>choose active display mode"]
    G["Groups · layers icon<br/>toggle AVISO groups"]
    I["Insets · monitor icon<br/>show · reset · recall layouts"]
    P["Profile · card icon<br/>choose presentation"]
    D["CPDLC / PDC · envelope icon<br/>connect · poll · reminders"]
    C["Open Control Center · sliders icon<br/>edit reusable definitions"]
    H --> A --> M --> G --> I --> P --> D --> C
```

| Rail control | What is visible | Tooltip | Action |
| --- | --- | --- | --- |
| Striped handle | A 10 px grip across the top | **Drag vSMR runtime menu; right-click to minimize** or **...expand** | Left-drag moves the rail; right-click changes its expanded state |
| Airport | Current airport text | **Edit active airport** | Opens EuroScope's inline airport editor |
| Mode | Eye symbol | **Mode: _active mode_** when one is active | Opens **Mode** |
| Groups | Layered symbol | **Groups: _visible_/_total_ visible** | Opens **Groups** |
| Insets | Monitor symbol and four small status dots | **Insets** | Opens **Insets** |
| Profile | Card symbol | **Profile: _active profile_** | Opens **Profile** |
| CPDLC / PDC | Envelope symbol | **CPDLC / PDC** | Opens **CPDLC / PDC** |
| Open Control Center | Sliders symbol; unlike popup buttons, no corner triangle | **Open Control Center** | Opens or raises this radar screen's Control Center |

The four dots on **Insets**, in order, represent **AVISO**, **SRW 1**, **Weather**, and **Timer**. A bright dot means that inset is visible.

The expanded rail is 48 px wide and 296 px high: a 10 px handle, the 22 px airport row, then six 40 px icon buttons. It first appears 14 px from the left of the radar and vertically centered. Standard Profile, Mode, and Groups popups are 170 px wide; Insets is 196 px; CPDLC/PDC is 220 × 230 px.

## Open and close a popup

- Select a popup button once to open it; select the same button again to close it.
- Select another popup button to switch directly to that popup. Its list returns to the first page.
- Select the header **x** to close the popup.
- Selecting another EuroScope screen object closes an open Runtime Menu popup.
- Moving the rail closes its popup. Selecting a profile or mode also closes it; group, inset, preset, and datalink actions leave it open so that another related action can follow.
- A popup normally opens immediately to the right of the rail. Near the right edge it opens to the left, and its height is constrained to the usable radar area above chat.

Rows use two visual languages:

| Indicator | Meaning |
| --- | --- |
| Radio marker and accent fill | The active **Profile**, **Mode**, or inset preset |
| Eye / slashed eye | A visible / hidden AVISO group or inset |
| Small corner triangle on a rail button | This button opens a popup |
| Red / green dot in **CPDLC / PDC** | Not connected / connected |

Long Profile, Mode, and Groups lists show **Previous** and **Next** when more entries exist than fit vertically. Presets show the same controls after four entries. A direction that has no page is unavailable and has no click action. Each detailed page records the exact empty state.

## Move, minimize, and recover the rail

1. Left-drag the striped handle to a useful location.
2. Right-click the handle to leave only the striped 10 px grip.
3. Right-click the grip again to expand the rail.

The x/y position and minimized state are stored in the current radar screen's ASR. They do not move other screens. vSMR keeps the rail at least 4 px inside the usable radar area; the chat area is excluded. If the available canvas is too small for the rail—approximately 56 × 304 px expanded or 56 × 18 px minimized—it is not drawn. Enlarge the radar area to recover it.

## Open the Control Center

**Open Control Center** has no popup. It closes any open Runtime Menu popup, synchronizes current state, and opens or brings forward the Control Center belonging to this radar screen. Its normal starting size is 728 × 500 px, centered and constrained inside EuroScope. The window opens on its last page, not necessarily **Settings**. If it cannot open, EuroScope reports **Failed to open vSMR window.**

Use the Control Center rail to reach these definitions:

| Runtime result | Definition page |
| --- | --- |
| Profile list and complete presentation | [[Control Center — Profiles|Control-Center-Profiles]] |
| Mode list, requirements, limits, and visibility filters | [[Control Center — Modes|Control-Center-Modes]] |
| AVISO group names, order, and membership | [[Control Center — Groups|Control-Center-Groups]] |
| AVISO lines, areas, styles, and labels | [[Control Center — AVISO Geometry|Control-Center-AVISO-Geometry]] and [[AVISO Text|Control-Center-AVISO-Text]] |
| Main/SRW colors, symbols, trails, tags, and conditional rules | [[Display Colors|Control-Center-Display-Colors]], [[Icons|Control-Center-Display-Icons]], [[Tags|Control-Center-Display-Tags]], and [[Rules|Control-Center-Display-Rules]] |
| RIMCAS types, timing, runway, and Normal/LVP presentation | [[Control Center — Alerts|Control-Center-Alerts]] |
| Profiles/AVISO sources and PDC alias readiness | [[Control Center — Settings|Control-Center-Settings]] |

Replacing the Profiles source changes the Profile and Mode lists and the shared airport preset definitions. Replacing the active airport's AVISO source changes its rendered map and Groups list. **Show FPS** affects this screen's rendering, while updater options affect maintenance. **Resolution** stores compatibility metadata in the Profiles source, but Beta 5's target renderer does not currently consume it; none of these settings adds another Runtime Menu control.

The command `.smr` opens **Settings**, while `.smr editor` opens **Display**. The Runtime Menu button instead returns to the Control Center's last page.

## Know what is shared

```mermaid
flowchart LR
    R["One radar / ASR"] --> R1["airport · rail position<br/>inset state · active preset"]
    S["One radar / session"] --> S1["AVISO group visibility"]
    F["Shared Profiles source"] --> F1["active profile + mode<br/>airport preset definitions"]
    P["Plug-in session"] --> P1["CPDLC state<br/>PDC runner and queue"]
```

That distinction explains why one radar can have a different airport and inset layout while several radars change profile or mode together. See [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]] for the complete setting-to-result map.

## Continue

- [[Airport, Profile, and Mode|Runtime-Airport-Profile-and-Mode]]
- [[AVISO Groups|Runtime-AVISO-Groups]]
- [[Insets and presets|Runtime-Insets-and-Presets]]
- [[CPDLC and PDC|Runtime-CPDLC-and-PDC]]
- [[Daily checklist|Runtime-Menu-and-Daily-Use]]
