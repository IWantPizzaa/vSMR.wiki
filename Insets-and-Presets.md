# Insets and presets

vSMR 2.0.0-beta.4 provides four native inset windows: AVISO, SRW 1, METAR, and Timer. Open, hide, or reset them from the Runtime Menu's **Insets** popup.

Inset state and presets are stored per airport, not per profile. Changing profile therefore keeps the active airport's inset layout available.

## Move, resize, close, and snap

- Drag an inset by its striped title bar.
- Resize AVISO, SRW 1, or METAR from any valid edge or corner.
- Use the horizontal, vertical, or diagonal cursor to confirm the active resize edge.
- Click the small `x` at the far-right end of the title bar to hide the inset.
- Use the inset's Runtime Menu reset action if it becomes unusable or off-screen.

As an inset approaches a valid screen edge or corner, vSMR shows a preview of the exact placement before the mouse button is released.

- **Edge snapping** creates a left, right, top, or bottom split and gives the remaining area back to the main AVISO view.
- **Corner snapping** anchors the inset at its current size; it does not expand it to a quarter of the screen.
- Floating and snapped windows remain resizable from their exposed valid edges and corners.

Moving, resizing, snapping, hiding, and resetting are persisted with the active airport's ASR state.

## Background and border

The AVISO and SRW 1 inset content uses EuroScope's live **Symbology Settings > Sector > Inactive Sector Background** color. A thin black frame separates an inset from the real main radar view.

The inset color stays inactive even when zooming the main view causes EuroScope to use its active-sector background there. Until the live inactive color can be sampled, vSMR falls back to `#434A4F`.

The old per-profile SRW background override is no longer used.

## EuroScope Rotate screen

Beta.4 uses EuroScope's native **Rotate screen** setting as the rotation authority; there is no separate vSMR screen-rotation option.

AVISO geometry, aircraft, trails, tags, RIMCAS overlays, RDF, and clickable hit areas use the viewport's transformed projection. Panning and cursor-anchored zoom therefore continue in the direction shown on screen after EuroScope rotation is applied. The AVISO inset derives its orientation from the same EuroScope projection while retaining its own center and scale.

If a rotated map briefly disappears or interaction moves in the opposite direction, confirm that beta.4 is installed completely rather than combining its DLL with beta.3 data or runtime files.

## Save an inset preset

1. Select the correct airport in the Runtime Menu.
2. Show and arrange the required insets.
3. Set the main AVISO, AVISO inset, and SRW 1 views as required.
4. Open the Runtime Menu's **Insets** popup and save the current layout.
5. Enter a preset name of up to 40 characters.
6. Enable **Linked movement** only when compatible AVISO viewports should move together.
7. Confirm the save.

A preset can contain:

- main AVISO bounds and zoom
- AVISO inset position, visibility, center, scale, and snap mode
- SRW 1 position, visibility, pan/scale state, and altitude filter
- METAR position and visibility
- Timer position and visibility

Timer countdown progress is session-only and is never stored in a preset.

The Runtime Menu can load, replace, rename, delete, or make a preset the airport default where the corresponding action is shown. Reset an inset before saving a replacement when an old layout no longer fits the current monitor geometry.

## AVISO inset

The AVISO inset is a second viewport of the active airport map.

- Right-drag inside its content to pan.
- Use the mouse wheel to zoom around the cursor.
- Use the Night/Day buttons in **Control Center > AVISO** to switch both AVISO viewports.
- Toggle a group from the Runtime Menu to update both viewports.
- Resize, float, or snap it independently of the main view.

The inset shares the loaded GeoJSON document, palette, and group visibility with the main AVISO, but it keeps an independent center and scale. While a new raster is building, vSMR keeps and transforms the previous valid raster instead of intentionally drawing a blank frame.

The same corner-to-corner geographic zoom calculation controls feature and label visibility in each viewport. A differently sized inset can therefore cross a `zoomLevel` threshold at a different wheel position than the main view.

## SRW 1

SRW 1 is a secondary surface-radar viewport based on the same immutable per-frame radar scene as the main display.

- Pan and zoom its airport-relative view independently.
- Use cursor-anchored mouse-wheel zoom.
- Select the floating altitude filter from the inset control.
- Drag tags within the SRW view.
- Move, resize, float, or snap the inset.

Target symbols, trails, tags, colors, and rounded-corner behavior follow the active profile. Tag text uses the same left-aligned layout as the normal radar tag. Right-clicking an SRW tag background opens EuroScope's **Assume/Handoff** list. Individual interactive tag cells keep their normal vSMR/EuroScope actions.

The former SRW 2/Approach Path inset and its editor are not part of vSMR 2.0.

## METAR inset

The METAR inset follows the active airport and changes automatically between wide, stacked, and compact layouts as it is resized. It uses the available area to keep the raw report and operational values readable instead of shrinking every item to one fixed design.

Depending on its size and available data, it shows:

- wind rose or compact wind summary
- QNH
- reported wind variation
- runway headwind and crosswind components
- observation time in UTC
- a large, wrapped raw METAR

The raw report highlights wind, variation, visibility, significant weather, cloud, and QNH tokens. Local controller time is intentionally omitted.

Numeric wind bearings retain the meteorological **direction from** convention. The wind needle points in the direction the air is moving. A reported variation range uses a translucent compass band with highlighted endpoints; unrestricted `VRB` wind uses a full dashed band. The center information plate is clipped so it does not cover the wind arrow.

vSMR uses EuroScope weather when available. It can request a bounded online fallback without blocking EuroScope's UI thread. Runway components use EuroScope's active runways; vSMR refreshes them after **Active Airports/Runways** is accepted with OK.

## Timer inset

The Timer contains four independent countdowns in a compact 2 x 2 grid:

```text
1M  2M
3M  4M
```

- Left-click a duration to start it.
- Right-click the duration to reset it.
- `vSMR_Data\Audio\Alarm.wav` plays once when a countdown reaches zero.

The beta.4 package uses the restored ESTimer alarm sound. Countdown state ends with the EuroScope session; only Timer placement and visibility are stored.

## Troubleshooting layouts

If a layout changes unexpectedly after selecting another airport, load that airport's preset. Airport scoping is intentional.

If an inset is off-screen or too small:

1. Open Runtime Menu > Insets.
2. Use the reset action beside that inset.
3. Load a known-good preset or arrange the inset again.
4. Replace or save the corrected airport preset.

See [[AVISO maps and groups|AVISO-Maps-and-Groups]] for palette, grouped-style, and zoom configuration.
