# Control Center: AVISO — Geometry

The Geometry editor changes the active airport AVISO's background, line, and area colors. Its Night and Day values save to the AVISO GeoJSON source, not to the active profile.

![Beta 5 AVISO Geometry editor in the Night palette](assets/screenshots/control-center-aviso-geometry.png)

*Orientation view using compact sample map styles. Confirm the active airport and source before editing operational geometry.*

## Choose view and palette

![Geometry/Text tabs and Night/Day palette](assets/screenshots/details/aviso-geometry-header.png)

**Geometry** and **Text** select the AVISO editor. **Night** and **Day** select the color palette being edited, and that choice follows into the Text editor. The owner radar persists its palette in its own ASR; when the Control Center saves, Beta 5 also applies that palette live to open radar screens using the same Profiles source.

The first Geometry entry is **Background**. It is airport- and palette-specific and has no visibility control.

## Select and show styles

| Close-up | Control behavior |
| --- | --- |
| ![AVISO geometry style list](assets/screenshots/details/aviso-geometry-list.png) | Styles are grouped by AVISO layer. The eye button shows or hides every feature using that style. Select the style name/swatch to edit it. Background has a blank eye position because it cannot be hidden here. |
| ![Multiple AVISO geometry styles selected](assets/screenshots/details/aviso-geometry-multiselect-list.png) | Click for one style, Ctrl-click to add/remove, or Shift-click for a range. Ctrl+A selects every geometry style while the list has focus; Escape keeps the current one. |

Visibility is independent from color: hiding a style does not remove its features from the file or from a Group definition.

## Edit one style

| Night | Day |
| --- | --- |
| ![Night geometry color editor](assets/screenshots/details/aviso-geometry-editor-night.png) | ![Day geometry color editor](assets/screenshots/details/aviso-geometry-editor-day.png) |

The heading identifies **Background**, **Line**, or **Fill color** and the active palette. Use the saturation/brightness field, preview, **Hex**, **Hue** 0–360, **Red/Green/Blue** 0–255, and **Opacity** 0–100%. Background hides Opacity because it is stored as an opaque airport background.

Line styles write stroke color/opacity; areas write fill color/opacity. Night and Day are separate values, so switching the palette is part of the edit—not a preview-only action.

## Batch editing and Mixed values

![Mixed values for a multi-selection](assets/screenshots/details/aviso-geometry-mixed-editor.png)

When selected styles disagree, the editor shows a Mixed value. Only a property you deliberately change is propagated. For example, changing Opacity can preserve every selected style's existing color. This deterministic state capture uses the real Beta 5 multi-selection behavior.

```mermaid
flowchart LR
    A[Active airport AVISO] --> P{Palette}
    P --> N[Night paint]
    P --> D[Day paint]
    N --> V[Main map / AVISO inset / SRW]
    D --> V
    E[Per-style visibility eye] --> V
```

No runtime-result screenshot is implied here. Verify the visual result in a real, non-operational EuroScope session.

## Safe exercise

1. Confirm the active ICAO and AVISO path under [[Settings|Control-Center-Settings]].
2. Copy the AVISO file before broad changes.
3. Change one low-risk style in Night, then Day.
4. Check main view, AVISO inset, and SRW at useful zoom levels.
5. For batch edits, confirm each selected style before and after the change.

## Related pages

- [[AVISO — Text|Control-Center-AVISO-Text]]
- [[Groups|Control-Center-Groups]]
- [[Alerts|Control-Center-Alerts]]
- [[AVISO maps and groups|AVISO]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
