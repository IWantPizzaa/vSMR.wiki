# AVISO maps and groups

AVISO is vSMR's airport-map system. It renders validated GeoJSON `FeatureCollection` documents on the main surface display and in the AVISO inset.

Version 2.0.0-beta.4 introduces the combined Night/Day map schema, grouped Geometry and Text editors, automatic background saving, consistent zoom visibility, and safer airport-file validation. It also removes the former LFPG Dyna map and all of its dynamic ownership logic.

## Select the airport and source

The packaged map for an airport uses the canonical path:

```text
vSMR_Data\AVISO\<ICAO>.geojson
```

For example, LFPG loads `vSMR_Data\AVISO\LFPG.geojson`. A canonical filename always wins over the legacy `AVISO_<ICAO>.geojson` compatibility fallback.

To activate another map:

1. Select the intended airport from the Runtime Menu.
2. Open **Control Center > Settings > Data files**.
3. Under **AVISO GeoJSON**, select **Computer...** or **GitHub...**.
4. Confirm that the displayed active path is the file you selected.

A computer file remains in its original location. A supported GitHub file is downloaded to a collision-safe path under `vSMR_Data\AVISO\`. The explicit selection is stored for that airport and remains authoritative until it is changed or becomes unavailable.

The selected document must identify the active airport. Prefer `metadata.icao`; the canonical forms `<ICAO>.geojson`, `<ICAO>_AVISO.geojson`, and `AVISO_<ICAO>.geojson` can also identify it. A custom name such as `LFPG_Custom.geojson` should therefore include `metadata.icao: "LFPG"`. vSMR refuses to activate a map for a different airport.

Use either command to open or reload AVISO:

```text
.smr aviso editor
.smr aviso reload
```

## Filename and schema validation

Before activation or saving, vSMR checks that:

- the root is a GeoJSON `FeatureCollection`
- `features` is an array
- `metadata`, when present, is an object
- `metadata.schema_version`, when present, is an integer from 1 to 2
- persisted feature IDs are not duplicated
- every feature has a properties object and supported, valid geometry
- the detected airport matches the currently selected airport

A future schema version is rejected instead of being partially interpreted. Invalid primary data is not silently overwritten.

Schema-2 files do not have to contain Day colors. A custom file without palette metadata remains usable as a Night-only map.

## Night and Day palettes

The **Night** and **Day** buttons are in the AVISO editor toolbar. The selection is saved with the radar screen's ASR state and switches the main view and every AVISO inset together.

Both palettes live in one GeoJSON document:

- Existing `paint` values are the complete Night palette.
- `paint.palette-overrides.day` contains only changed Day colors for a reusable style.
- `properties.palette-overrides.day` contains a feature-specific Day override.
- A missing Day color inherits the corresponding Night color.

Geometry and Text editor swatches follow the selected palette. Editing a Night color changes base paint; editing a Day color changes the compact Day override. Visibility, opacity, line width, font, size, halo width, and zoom visibility are shared between palettes.

LFMN intentionally uses the same colors in both palettes. Other bundled airports can also inherit a Night color wherever no Day-specific override is necessary.

## Edit geometry styles

Open **Control Center > AVISO > Geometry**.

The left list contains reusable geometry styles grouped by their map layer. It does not expose thousands of individual polygons and lines.

- Click a style to select it.
- Ctrl-click toggles an additional style.
- Shift-click selects a contiguous range.
- Click the eye beside a style to show or hide that style.
- The swatch previews the selected Night or Day color.

The editor changes the primary color and opacity of every selected style. For an area, the primary color is its fill; for a line, it is its stroke. Polygon outlines are not rendered in beta.4, so changing an area cannot leave an unrelated outline color around it. Line features continue to use their stroke color.

Hex, Hue, Red, Green, Blue, and Opacity values can be edited as text as well as with the visual controls, which makes copy and paste possible. Invalid hexadecimal colors are rejected.

## Edit text styles

Open **Control Center > AVISO > Text**.

Like Geometry, Text shows reusable styles grouped by layer. Individual label strings come from the GeoJSON source and are intentionally not editable in the Control Center.

Select one or several styles with click, Ctrl-click, or Shift-click. The eye beside each style controls its visibility. The editor can then change only the properties you touch across the whole selection:

- text or halo color
- font
- text size, from 6 to 32
- halo width, from 0 to 6
- zoom visibility, from level 0 to 14

Mixed values remain mixed until that field is changed, so selecting several styles does not accidentally flatten their other settings.

## Zoom visibility

`zoomLevel` is the minimum close-range level at which a feature or label becomes visible. Beta.4 calculates it from the geographic distance between opposite viewport corners and applies the same rule to labels, lines, and polygons in both the main view and the AVISO inset.

| Level | Visible at |
| ---: | --- |
| 0 | All ranges |
| 1 | 34 km or closer |
| 2 | 28 km or closer |
| 3 | 22 km or closer |
| 4 | 18 km or closer |
| 5 | 14 km or closer |
| 6 | 12 km or closer |
| 7 | 9.5 km or closer |
| 8 | 8 km or closer |
| 9 | 6 km or closer |
| 10 | 5 km or closer |
| 11 | 4 km or closer |
| 12 | 3 km or closer |
| 13 | 2.5 km or closer |
| 14 | 2 km or closer |

Because each viewport has its own dimensions and geographic span, the main view and an inset can cross a threshold at different times even though they use the same calculation.

The bundled beta.4 maps use zoom level 9 for gate/stand labels and level 7 for taxiway labels outside LFPG and LFMN. LFPG and LFMN retain their airport-specific thresholds.

## Automatic saving, Undo, and Revert

There is no Save button. Every valid AVISO, group, profile, and display change is saved in the background after a short 300 ms debounce. The Control Center remains usable while the write is in progress, and a newer edit is queued rather than discarded.

- **Undo** and **Redo** apply and persist editor history snapshots.
- **Revert** cancels queued writes and reloads the last validated files.
- If the source changes outside vSMR while an edit is pending, vSMR refuses to overwrite it and asks for a reload.
- Validated writes are transactional and retain recovery data where applicable.

## Create and manage groups

Groups combine map content into operational visibility switches.

1. Open **Control Center > Groups**.
2. Use the larger buttons at the bottom of the group list to create, duplicate, or delete a group.
3. Give the group a clear name.
4. Select **Add/remove...** under Contents.
5. Switch between **Text**, **Lines**, and **Areas**.
6. Select individual entries, or use **Select shown** and **Clear shown** with the current filter.
7. Close the selector when finished.

Use **Clear** to remove every member without deleting the group. Groups can be dragged to reorder them. New, duplicated, deleted, and reordered groups appear immediately; no manual list refresh or Save action is required.

To use a group operationally, open the Runtime Menu's **Groups** popup and toggle its eye. The main AVISO and AVISO inset update together.

## Beta.4 bundled-map migration

Beta.4 is an intentional all-airport AVISO migration because every bundled map needs the Night/Day-capable data format. Its installer policy replaces every bundled map after creating a complete rollback backup, even when normal local-edit protection is enabled.

The beta.4 dataset also:

- replaces the bundled LFPG and LFMN maps
- removes AMSR, TMA, and VFR labels from every bundled airport
- removes obsolete `LFMM.geojson`
- removes `LFPG_Dyna_fixed.geojson` and all LFPG dynamic frequency-ownership behavior
- keeps `LFPG.geojson` as the only automatic LFPG default
- retains supported packaged variants such as `LFPG_Custom.geojson` without selecting them automatically

Later releases can explicitly update no AVISOs, selected canonical airport files, or every bundled file. See [[Installation and updates|Installation-and-Updates]] for local-edit protection, staged replacements, reports, and rollback behavior.

## Troubleshooting

If a map does not load, check the active airport, actual source path, filename/`metadata.icao`, schema version, and GeoJSON validity. If text exists in the source but is not visible, check the style eye, group visibility, selected Night/Day palette, and `zoomLevel` threshold.

If a reload is required after an external edit, use `.smr aviso reload`. Use Revert only when you intend to discard Control Center changes and restore the last validated files.

See [[Insets and presets|Insets-and-Presets]] for AVISO inset movement, rotation, backgrounds, and saved layouts.
