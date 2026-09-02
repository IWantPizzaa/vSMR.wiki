# AVISO and groups

AVISO supplies the active airport's surface geometry and labels. **Geometry**, **Text**, and **Groups** edit its validated GeoJSON source; changing the profile selected on the Profiles page does not redirect them. Confirm the four-letter airport and the **AVISO GeoJSON** path in [Settings](Profiles-Modes-and-Settings#settings) before changing a map.

> [!WARNING]
> AVISO runway geometry feeds RIMCAS. A plausible-looking map is not proof that its runway areas or alert configuration are safe.

## Geometry

![AVISO Geometry editor](assets/screenshots/control-center-aviso-geometry.png)

Select **Geometry**, then **Night** or **Day**. The palette choice carries into Text. The owner radar persists it in its ASR; a Control Center save also applies that palette live to open radars using the same Profiles source.

The left list groups styles by AVISO layer. **Background** is the first entry and cannot be hidden here. Every other row has an eye button that shows or hides all features using that style; this stored feature visibility is independent from color and from the Runtime Menu's session-only group visibility. Select the name/swatch to edit one style, Ctrl-click to add/remove styles, or Shift-click a range. Ctrl+A selects all and Escape keeps only the current row.

![Geometry selection and editor](assets/screenshots/details/aviso-geometry-editor-night.png)

The heading identifies **Background**, **Line**, or **Fill color** and the active palette. Controls are the saturation/brightness field, preview, **Hex**, **Hue** (0–360), **Red**, **Green**, and **Blue** (0–255), and **Opacity** (0–100%). Background is always opaque, so its opacity control is hidden. Night and Day are separate stored values, not preview modes.

![Mixed geometry values](assets/screenshots/details/aviso-geometry-mixed-editor.png)

With several styles selected, disagreements appear as **Mixed**. Only a property you deliberately touch is propagated: for example, changing Opacity can preserve each style's color. Line rows write stroke paint; area rows write fill paint.

## Text

![AVISO Text editor](assets/screenshots/control-center-aviso-text.png)

The Text style list uses the same eye and multi-selection behavior. **Text** edits the glyph color; **Halo** switches the same Hex, Hue, Red, Green, and Blue controls to the outline. Text and halo paint have no opacity slider.

![Halo color editor](assets/screenshots/details/aviso-text-halo-editor.png)

**Font** is editable and suggests common installed faces. **Size** accepts 6–32. **Halo width** accepts 0–6 in 0.5 steps. **Level** and its slider set zoom visibility: level 0 is **All ranges**; levels 1–14 correspond to 34, 28, 22, 18, 14, 12, 9.5, 8, 6, 5, 4, 3, 2.5, and 2 km or closer. In a multi-selection, untouched font, size, halo, zoom, and color values remain independent.

## Groups

Groups combine AVISO text, line, and area content into named layers shown in the native Runtime Menu. Definitions and their order belong to the active airport GeoJSON; live shown/hidden state belongs only to the current radar session.

![Groups manager](assets/screenshots/control-center-groups.png)

Select a group to edit it, or drag rows to reorder the Runtime Menu list. **New** creates `Group N`. **Duplicate** copies the selected name, membership, and stored visibility/accent metadata. **Delete** confirms, removes that group ID from its members, and leaves the underlying map features intact. **Name** is required; the internal ID is managed by vSMR.

Below the name, **Find text, line or area…** filters current members. **Clear** confirms before removing all membership. **Add/remove…** opens the content selector. Each member-row **×** removes only that member, without deleting its feature or style.

![Group content selector](assets/screenshots/details/groups-content-dialog.png)

Inside the selector:

| Control | Action |
| --- | --- |
| **Text** | Lists individual text features |
| **Lines** / **Areas** | List geometry styles, which may represent several features |
| **Find content…** | Filters the current tab |
| **Select shown** | Adds every filtered candidate |
| **Clear shown** | Removes every filtered candidate |
| Candidate row | Toggles membership; a partial mark means only some features in that style are members |
| **Close** or title **×** | Closes the selector |

There is no Apply or Cancel transaction: candidate, Select shown, and Clear shown actions update membership immediately and enter the normal save queue.

## Check the result

After a map edit, inspect the main view, AVISO inset, and SRW in Night and Day. Check zoom thresholds on both sides of their cutoff, and toggle each group in the native Runtime Menu. Keep **Protect locally edited AVISOs** enabled when local maps must survive an optional bundled-data refresh; required schema migrations can still replace data after making a complete backup.

For a broad palette change, switch Night and Day deliberately and review the selected-style count before touching a field. For a group change, close the content selector and confirm the current-member list before testing live visibility. These two checks catch accidental batch edits without adding another save step.
