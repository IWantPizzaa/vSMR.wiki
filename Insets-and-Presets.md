# Insets and presets

vSMR provides four native inset windows: AVISO, SRW 1, METAR, and Timer. Open or hide them from the Runtime Menu's Insets control.

Inset state and presets are stored per airport. They remain available when the active profile changes.

## Move, resize, and snap

- Drag an inset by its title bar.
- Resize AVISO, SRW 1, or METAR from any valid edge or corner.
- Use the matching horizontal, vertical, or diagonal resize cursor as a guide.
- Click the title-bar close button to hide the inset.

When an inset approaches an edge or corner, vSMR shows a preview of the final placement before you release the mouse.

- **Edge snapping** creates a left, right, top, or bottom split and adjusts the main render area to the remaining space.
- **Corner snapping** anchors the inset at its current size; it does not expand it to one quarter of the screen.
- Floating and snapped windows remain resizable through their exposed valid edges and corners.

Movement and resizing are stored with the airport's ASR state.

## Save an inset preset

1. Select the correct active airport.
2. Open the required insets and arrange them.
3. Set the AVISO and SRW views as required.
4. Open the Runtime Menu's preset controls and choose to save the current layout.
5. Enter a preset name, up to 40 characters.
6. Enable **Linked movement** only when the preset should use linked compatible viewport movement.
7. Save the preset.

A preset can include:

- main AVISO view state
- secondary AVISO window position, visibility, and view
- one or more SRW 1 window states
- METAR placement and visibility
- Timer placement and visibility

Timer countdown progress is not saved.

Use the Runtime Menu to load, replace, delete, or set a preset as the airport default where offered. Reset an inset when a saved layout no longer fits the current screen.

## AVISO inset

The AVISO inset is a second viewport of the active airport map.

- Drag inside its map area to pan.
- Use the mouse wheel to zoom around the cursor position.
- Toggle AVISO groups from the Runtime Menu; both AVISO views update together.
- Resize or snap the window like the other resizable insets.

It shares the document and group visibility with the main map but has an independent viewport.

## SRW 1

SRW 1 is a secondary surface-radar viewport.

- Pan the radar content independently.
- Use cursor-anchored mouse-wheel zoom.
- Set the floating altitude filter.
- Move, resize, or snap the window.

Target and tag configuration comes from the active profile, including SRW-specific colors. The former SRW 2/Approach Path inset is not part of vSMR 2.0.

## METAR inset

The METAR inset follows the active airport and automatically changes between wide, stacked, and compact layouts as it is resized.

It can show:

- wind rose or compact wind summary
- QNH
- reported wind variation
- runway headwind and crosswind components
- observation time in UTC
- wrapped raw METAR text with highlighted wind, variation, visibility, weather, cloud, and QNH tokens

Numeric wind bearings use the meteorological direction the wind comes **from**. The rose needle points toward the direction the air is moving. A reported variation range appears as a translucent band with marked endpoints; unrestricted `VRB` wind uses a full dashed band.

vSMR uses EuroScope weather when available and can request a bounded online fallback without blocking EuroScope's user interface.

Runway components depend on EuroScope's active runways, which vSMR reloads after the **Active Airports/Runways** dialog is accepted with OK.

## Timer inset

The Timer contains four independent countdowns in a 2×2 grid:

```text
1M  2M
3M  4M
```

- Left-click a duration to start its countdown.
- Right-click that duration to reset it.
- `vSMR_Data\Audio\Alarm.wav` plays once when it reaches zero.

Countdowns are session state. Presets save only Timer visibility and placement.

## Layout troubleshooting

If a layout looks wrong after switching airports, load or reset the preset for the new airport. Presets are intentionally airport-scoped.

If an inset is off-screen or unusable:

1. Use its Runtime Menu reset action.
2. Load a known-good airport preset.
3. Save a replacement after arranging it for the current monitor geometry.
