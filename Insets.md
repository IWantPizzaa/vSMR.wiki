# Insets

Beta 5 provides four native inset windows: **AVISO**, **SRW 1**, **Weather**, and **Timer**. Open, arrange, and save them from **Runtime Menu -> Insets**.

> [!NOTE]
> The Runtime Menu is native EuroScope UI. The diagram below represents that workflow; the bundled browser preview is not an operational substitute.

~~~mermaid
flowchart LR
    R[Runtime Menu] --> I[Insets]
    I --> A[AVISO]
    I --> S[SRW 1]
    I --> W[Weather]
    I --> T[Timer]
    I --> P[Preset actions]
~~~

## Open and arrange a window

Use the visibility action beside an inset to show or hide it. **Reset** restores that inset's view or placement; it does not delete a preset.

- Drag a title bar to move a floating inset.
- Resize AVISO, SRW 1, or Weather from its border.
- Right-drag inside AVISO or SRW 1 to pan.
- Use the mouse wheel inside AVISO or SRW 1 to zoom.
- Select the title-bar **X** to close a window.

AVISO, SRW 1, and Weather can float or snap into split and corner layouts. Timer has a fixed compact size and only anchors to an edge or corner. Arrange the screen at the EuroScope resolution you actually use before saving a preset.

EuroScope's **Rotate screen** setting is the rotation authority. vSMR applies that transformed view to maps, targets, trails, tags, RIMCAS and RDF overlays, and their clickable areas.

## AVISO

AVISO is a second viewport of the active airport map. It shares the main screen's current Night/Day palette and Runtime group visibility.

When a preset contains **Linked movement**, AVISO follows the main geographic center and scale. Otherwise it keeps an independent view.

The native Beta 5 Runtime popup has no **Linked movement** switch. To change this state, load a preset that already contains the required value or select **No preset** to clear linked movement.

## SRW 1

SRW 1 uses the same captured target scene, profile colors, tag definitions, RIMCAS state, and AVISO palette as the main view.

When it is floating, select **F** in its title bar to choose the altitude filter. Available values run from `500` to `9500`, plus `UNL` and the current EuroScope transition altitude. If traffic is missing, check this filter and the active mode's altitude and speed limits.

Right-clicking an SRW tag background opens EuroScope's Assume/Handoff interaction.

## Weather

The Runtime Menu calls this inset **Weather**; its window title is **Metar**. It shows the current METAR with QNH, variation, headwind, crosswind, and highlighted raw groups.

Headwind and crosswind depend on the active airport/runway context. Treat missing or stale weather as unavailable.

## Timer

Timer contains **1M**, **2M**, **3M**, and **4M** cells.

- Left-click starts a countdown.
- Right-click resets that cell.
- At expiry, the cell shows `0:00` and plays the configured alarm.

Runtime Menu **Reset**, hiding Timer, and selecting **No preset** do not cancel a running countdown. A hidden timer continues and may still sound. Right-click the cell when a countdown must be cleared.

## Save and manage presets

After arranging the insets, choose **Save current**. Beta 5 creates and activates a unique preset name; rename it and load it once to verify the layout.

| Action | Result |
| --- | --- |
| **No preset** | Leaves preset mode, clears linked movement, hides all four insets, and restores the main AVISO-only layout |
| **Save current** | Stores the current arrangement under a new name |
| **Update** | Replaces the active preset with the current arrangement |
| **Rename** / **Duplicate** | Renames or copies the active preset |
| **Set default** / **Clear default** | Sets or removes the default for this scope |
| **Reload** | Restores the saved arrangement |
| **Delete** | Removes the active preset |

**No preset** does not delete saved definitions and is not the same as resetting one inset.

Presets belong to the selected Profiles file and active airport, not to an individual profile. They store positions, visibility, map views, SRW filtering, snap layout, and linked movement. Running countdowns are session state and are never stored in a preset. The currently active preset and live layout are persisted separately in the radar screen's ASR.

For the exact popup order and airport/profile selection, see [[Runtime Menu|Runtime-Menu]].
