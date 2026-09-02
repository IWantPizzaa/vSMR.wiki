# Control Center — AVISO

**Control Center:** [Overview](Control-Center) · [Display](Control-Center-Display) · **AVISO** · [Alerts](Control-Center-Alerts) · [Groups](Control-Center-Groups) · [Modes](Control-Center-Modes) · [Profiles](Control-Center-Profiles) · [Settings](Control-Center-Settings)

The **AVISO** page edits the active airport's validated GeoJSON source. Its tabs are **Geometry** and **Text**. Confirm the airport in the [Runtime Menu](Runtime-Menu#airport) and the source on [Settings](Control-Center-Settings) before editing.

> [!WARNING]
> AVISO runway geometry feeds RIMCAS. A plausible-looking map is not proof that its runway areas or alert configuration are safe.

## Geometry

![AVISO Geometry editor](assets/screenshots/control-center-aviso-geometry.png)

Select **Night** or **Day**. The palette choice carries into Text. The owner radar persists it in its ASR; a Control Center save also applies that palette live to open radars using the same Profiles source.

The list groups styles by AVISO layer. **Background** cannot be hidden here. Every other row has an eye button that shows or hides all features using that style. This stored visibility is independent from the Runtime Menu's session-only [group visibility](Runtime-Menu#groups).

Select a name or swatch to edit one style, Ctrl-click to add or remove styles, or Shift-click a range. Ctrl+A selects all and Escape keeps only the current row.

![Geometry selection and editor](assets/screenshots/details/aviso-geometry-editor-night.png)

The editor controls **Background**, **Line**, or **Fill color** with Hex, HSB/RGB channels, and Opacity. Background is always opaque. Night and Day are separate stored values.

![Mixed geometry values](assets/screenshots/details/aviso-geometry-mixed-editor.png)

With several styles selected, disagreements appear as **Mixed**. Only a property deliberately changed is propagated, so changing Opacity can preserve each style's color.

## Text

![AVISO Text editor](assets/screenshots/control-center-aviso-text.png)

The Text list uses the same eye and multi-selection behavior. **Text** edits glyph color; **Halo** edits outline color. Neither has an opacity slider.

![Halo color editor](assets/screenshots/details/aviso-text-halo-editor.png)

**Font** suggests installed faces. **Size** accepts 6–32 and **Halo width** accepts 0–6 in 0.5 steps. **Level** sets zoom visibility: 0 means all ranges; levels 1–14 progressively restrict text to closer ranges. In multi-selection, untouched values remain independent.

## Check the result

Inspect the main view, [AVISO and SRW insets](Insets), and both Night and Day palettes. Check zoom thresholds on both sides of their cutoff. Keep **Protect locally edited AVISOs** enabled on [Settings](Control-Center-Settings) when local maps must survive an optional bundled-data refresh.

## Related pages

- [Control Center — Groups](Control-Center-Groups) assigns AVISO content to Runtime Menu layers.
- [Control Center — Alerts](Control-Center-Alerts) uses runway geometry for RIMCAS.
- [Runtime Menu — Airport](Runtime-Menu#airport) selects the airport whose AVISO is being edited.
