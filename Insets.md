# Insets and presets

Beta 5 provides four native inset windows: **AVISO**, **SRW 1**, **Weather**, and **Timer**. Their visibility, placement, and preset actions are controlled from the native Runtime Menu. The native popup does not provide a **Linked movement** toggle; loading a preset retains the <code>linked_movement</code> value already saved in the Profiles configuration.

For the button-by-button Runtime Menu flow, see [[Insets and presets|Runtime-Insets-and-Presets]]. This page focuses on inset behavior, scope, and edge cases.

> [!NOTE]
> The scheme below represents the native Beta 5 workflow. The bundled browser preview is intentionally not pictured because it omits current native actions.

~~~mermaid
flowchart TD
    I[Runtime Menu: Insets] --> A[AVISO]
    I --> S[SRW 1]
    I --> W[Weather]
    I --> T[Timer]
    A --> P[Current airport layout]
    S --> P
    W --> P
    T --> P
    P --> N[Save current preset]
    N --> D{Saved linked movement state}
    D -->|Yes| L[AVISO inset follows main center and scale]
    D -->|No| U[AVISO inset moves independently]
~~~

## Open and reset an inset

In Runtime Menu -> **Insets**, use the visibility action on the relevant row to open or hide a window. **Reset** returns that one inset's view or interaction state to its default.

Reset affects one inset. It does not delete a preset or invoke **No preset**.

For Timer, the Runtime Menu **Reset** restores window placement but does not clear running countdown cells. Hiding Timer or selecting **No preset** does not cancel them either: a hidden countdown continues and can still sound its alarm. Right-click a cell to reset that timer.

## Move, resize, pan, and zoom

- Select an inset to bring it to the front.
- Drag its title bar to move a floating inset.
- Resize AVISO, SRW 1, or Weather from its border; moving and resizing can snap to screen edges and corners.
- Right-drag inside an AVISO or SRW map to pan it.
- Use the mouse wheel inside an AVISO or SRW map to zoom it.
- Select the title-bar **X** to close an inset.

Map panning and zooming do not apply to Weather or Timer.

AVISO, SRW 1, and Weather can be floating or fill split-left, split-right, split-top, split-bottom, or corner layouts. Timer has a fixed compact size: snapping anchors it to an edge or corner without stretching it. Arrange the screen at its real EuroScope resolution before saving a preset.

## Screen rotation

Use EuroScope's native **Rotate screen** setting as the rotation authority; vSMR has no separate global screen-rotation control. AVISO geometry, aircraft, trails, tags, RIMCAS and RDF overlays, and their hit areas use the transformed viewport, so panning and cursor-anchored zoom continue in the direction displayed after rotation.

## AVISO

The AVISO inset is an independent secondary viewport of the active airport map. It shares the main screen's current Night/Day palette and runtime group visibility.

When **Linked movement** is enabled in a preset, the AVISO inset follows the main view's geographic center and scale. Leaving linked movement disabled lets it retain an independent map view.

## SRW 1

SRW 1 is a secondary radar window using the same captured target scene, effective profile colors, tag definitions, RIMCAS state, and AVISO palette as the main view.

When SRW is floating, select the title-bar **F** to set **SRW Filter (ft)**. Presets include:

<code>UNL</code>, <code>9500</code>, <code>8500</code>, <code>7500</code>, <code>6500</code>, <code>5500</code>, <code>4500</code>, <code>3500</code>, <code>2500</code>, <code>1500</code>, and <code>500</code>, plus the current EuroScope transition altitude.

Right-clicking an SRW tag background opens EuroScope's Assume/Handoff interaction.

## Weather

The Runtime Menu calls this inset **Weather**; its window title is **Metar**. It presents the current METAR in a responsive layout, including:

- **QNH**
- **VAR**
- **HEAD**
- **XWIND**
- highlighted raw-METAR groups for wind, variation, visibility, weather, cloud, temperature, and QNH.

The headwind and crosswind context depends on the active airport/runway data. Treat missing or stale weather as unavailable rather than inferring a value from an old display.

## Timer

Timer contains four cells: **1M**, **2M**, **3M**, and **4M**.

- Left-click a cell to start its countdown.
- Right-click a cell to reset it.
- At expiry, it displays <code>0:00</code> and plays the configured alarm.

Reset a timer before relying on it for a new interval.

## Save a preset

Arrange the required insets, map views, and SRW altitude filter, then use **Save current** as shown in [[Insets and presets|Runtime-Insets-and-Presets]]. Beta 5 immediately creates and activates a unique **Inset Preset** name; rename it descriptively and load it once to verify the result. The capture preserves the currently loaded linked state. The native popup cannot newly enable or disable **Linked movement**, so load an existing preset with the required saved state first.

Presets are stored in the shared metadata of the selected profiles file and scoped by active airport. Changing profile does not create a separate preset list; changing airport or profiles file can.

A preset captures the main AVISO bounds/zoom, AVISO inset viewport and layout, SRW position/pan/scale/rotation/altitude filter, Weather and Timer placement, inset visibility, snap layout, and linked-movement choice. A running Timer countdown is session state and is not stored in the preset. The currently active preset and live inset state are persisted separately in that radar screen's ASR.

## Manage presets

The **PRESET** section uses these exact actions:

| Action | Result |
| --- | --- |
| **No preset** | Leaves preset mode, clears linked movement, hides all four insets, and restores the main AVISO-only layout |
| **Save current** | Stores the current inset arrangement under a unique auto-generated name |
| **Update** | Replaces the active preset with the current arrangement |
| **Rename** | Changes the active preset's name |
| **Duplicate** | Creates a copy under a unique/new name |
| **Set default** | Marks the active preset as the default for this scope |
| **Clear default** | Removes that default selection |
| **Reload** | Reloads the active preset's saved arrangement |
| **Delete** | Removes the active preset |

Use **Previous** and **Next** when the preset list has more entries than fit in the popup.

> [!IMPORTANT]
> **No preset** does not mean “reset the selected inset.” It clears the active preset and linked state, hides AVISO, SRW 1, Weather, and Timer, and resets their interactions. Saved preset definitions remain available.

## Troubleshoot a layout

- Wrong airport's layout: check the active ICAO first.
- Preset missing: check the active airport and selected profiles file. Changing profile alone should not select a different preset store.
- AVISO keeps moving with the main view: load a preset whose saved **Linked movement** state is disabled, or select **No preset**. The native popup cannot toggle that setting.
- SRW omits traffic: check both the SRW altitude filter and the active mode's airborne altitude/speed limits.
- Colors differ from expectation: verify active profile plus Night/Day palette.

## Related pages

- [[Insets and presets|Runtime-Insets-and-Presets]]
- [[Runtime Menu and Daily Use|Runtime-Menu-and-Daily-Use]]
- [[AVISO]]
- [[Profiles and Display|Profiles-and-Display]]
