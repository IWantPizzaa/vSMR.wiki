# Control Center: AVISO — Text

The Text editor styles label groups in the active airport's AVISO source. It controls text and halo colors, font, size, halo width, and the zoom range at which labels appear.

![Beta 5 AVISO Text editor](assets/screenshots/control-center-aviso-text.png)

*Orientation view using compact sample labels. These values are not packaged operational requirements.*

## Choose labels and palette

| Close-up | Control behavior |
| --- | --- |
| ![Geometry/Text tabs and Night/Day palette](assets/screenshots/details/aviso-text-header.png) | **Text** selects this editor. **Night** or **Day** selects the palette being changed and is shared with Geometry. Its owner-ASR persistence and save-time live synchronization to screens using the same Profiles source are explained under [[AVISO — Geometry|Control-Center-AVISO-Geometry]]. |
| ![AVISO text style list](assets/screenshots/details/aviso-text-list.png) | The eye button shows or hides every label using that style. Select its name/swatch to edit it. Ctrl-click adds/removes a style; Shift-click selects a range; Ctrl+A selects all; Escape keeps the current style. |

As in Geometry, multi-selection preserves untouched properties. Mixed fields remain independent until you deliberately change them.

## Text and halo color

| Close-up | Control behavior |
| --- | --- |
| ![Text color editor](assets/screenshots/details/aviso-text-color.png) | **Text** edits the label glyph color. Use the saturation/brightness field, preview, **Hex**, **Hue** 0–360, and **Red**, **Green**, and **Blue** channels 0–255. Text paint has no opacity slider. |
| ![Halo selected in the real Beta 5 editor](assets/screenshots/details/aviso-text-halo-editor.png) | **Halo** switches those same controls to the outline color. The heading identifies Halo and the current Night/Day palette, preventing an edit from being mistaken for Text color. |

The Halo close-up is derived from an authentic deterministic Beta 5 state capture, not a reconstructed control.

## Font and zoom visibility

| Close-up | Control behavior |
| --- | --- |
| ![Font, size, and halo-width controls](assets/screenshots/details/aviso-text-font.png) | **Font** is editable and suggests Arial, Tahoma, Segoe UI, Verdana, and Consolas. **Size** accepts 6–32. **Halo width** accepts 0–6 in 0.5 steps. |
| ![Zoom level and synchronized slider](assets/screenshots/details/aviso-text-zoom.png) | **Level** and the slider are synchronized. Level 0 is **All ranges**; increasing levels progressively restrict visibility down to **2 km or closer** at level 14. |

The full zoom map is:

| Level | Visibility | Level | Visibility |
| ---: | --- | ---: | --- |
| 0 | All ranges | 8 | 8 km or closer |
| 1 | 34 km or closer | 9 | 6 km or closer |
| 2 | 28 km or closer | 10 | 5 km or closer |
| 3 | 22 km or closer | 11 | 4 km or closer |
| 4 | 18 km or closer | 12 | 3 km or closer |
| 5 | 14 km or closer | 13 | 2.5 km or closer |
| 6 | 12 km or closer | 14 | 2 km or closer |
| 7 | 9.5 km or closer |  |  |

```mermaid
flowchart LR
    L[Selected label style] --> T[Text color]
    L --> H[Halo color and width]
    L --> F[Font and size]
    L --> Z[Zoom visibility]
    P[Night / Day] --> T
    P --> H
```

Valid edits autosave to the active airport's AVISO GeoJSON source. Changing the profile selected on the Profiles page does not redirect this editor.

## Safe exercise

1. Confirm the active ICAO and source path.
2. Check both Text and Halo in Night and Day.
3. Test the chosen font on the actual controller workstation.
4. Zoom through both sides of the configured threshold.
5. Confirm critical labels remain readable over every relevant surface.

## Related pages

- [[AVISO — Geometry|Control-Center-AVISO-Geometry]]
- [[Groups|Control-Center-Groups]]
- [[AVISO maps and groups|AVISO]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
