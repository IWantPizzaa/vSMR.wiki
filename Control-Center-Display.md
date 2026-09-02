# Control Center — Display

**Control Center:** [Overview](Control-Center) · **Display** · [AVISO](Control-Center-AVISO) · [Alerts](Control-Center-Alerts) · [Groups](Control-Center-Groups) · [Modes](Control-Center-Modes) · [Profiles](Control-Center-Profiles) · [Settings](Control-Center-Settings)

The **Display** page changes the active profile's colors, target symbols, trails, tag definitions, and conditional rules. Its tabs are **Colors**, **Icons**, **Tags**, and **Rules**.

![Display tabs](assets/screenshots/details/display-tabs.png)

Runtime connection: changing the [active profile](Runtime-Menu#profile) loads a different Display configuration; changing [mode](Runtime-Menu#mode) can enable structured rules and filter visible targets.

## Colors

![Profile color families](assets/screenshots/details/colors-list.png)

The left list groups colors under **Tags**, **Targets**, **RIMCAS**, and **SRW 1**. Select a heading to collapse it and a row to edit it. Target rows depend on **Icon style**: NOVA exposes one target color, while Icon and Triangle expose departure and arrival colors.

The editor provides a saturation/brightness field, preview, **Hex**, **Hue** (0–360), **Red**, **Green**, and **Blue** (0–255), and **Opacity** (0–100%). Hex commits only when a complete six-digit RGB value is valid. Arrow keys move the saturation/brightness selection by 1%; Shift+Arrow moves it by 5%.

![Color picker and channel controls](assets/screenshots/details/colors-editor.png)

**Copy** writes `#RRGGBBAA`. **Paste** accepts six-digit RGB or eight-digit RGBA, with or without `#`; RGB becomes fully opaque. Rules can override Target, Tag, or Text colors when **Structured rules** is enabled in the active mode.

## Icons and trails

![Target icon and trail controls](assets/screenshots/details/icons-overview.png)

**Icon style** offers **NOVA**, **Icon**, and **Triangle**. **Symbol size** ranges from 0.50× to 1.50× in 0.05 steps.

**Show moving-aircraft trail** controls recorded position points. When cleared, **Ground points** and **Airborne points** are disabled. Each slider accepts 0–16. Verify the result at the actual EuroScope resolution.

## Tags

![Tag definitions and layout](assets/screenshots/details/tags-layout.png)

Definitions are grouped under **DEPARTURE**, **ARRIVAL**, and **UNCORRELATED**. Ctrl-click selects several definitions and Shift-click selects a range. Ctrl+A selects all while the list is focused; Escape keeps only the current row. **Copy** copies the current normal/detailed structure; **Paste** applies it to every selected definition.

**Detailed tag inherits normal** uses Normal as the shared definition. Otherwise Normal and Detailed are independent. The editor begins with three lines and adds rows when needed. Tokens may be separated by spaces or commas.

Choose a token, place the caret in an enabled line, and select **Insert token**. Tokens cover identity, movement, operational values, and diagnostics. Existing modifiers such as `b:callsign` remain ordinary definition text.

![Tag behavior and typography](assets/screenshots/details/tags-options.png)

**Rounded corners**, **Auto deconfliction**, **Typeface**, **Weight**, and **Label font size** apply to the whole profile, not only the selected definition.

## Rules

Rules conditionally replace Target, Tag, or Text colors. They run in list order; later matching rules refine only the channels they enable. **New** appends a starter VACDM TSAT rule, **Duplicate** inserts a copy after the selection, and **Delete** confirms first. There is no reorder control.

![Rule match controls](assets/screenshots/details/rules-match.png)

Every Match row contains **Source**, **Token**, **Condition**, an optional values field, and **×**. **+ condition** adds a row; all rows must match. VACDM supplies time-state conditions. Runway and SID/custom sources support `any`, `set`, `missing`, `in`, and `not in`; list values are comma-separated.

![Rule scope and expanded Status menu](assets/screenshots/details/rules-status-menu.png)

Under **Applies to**, narrow the tag kind, detail level, and statuses. Then enable only the required **Target**, **Tag**, or **Text** channel and set its six-digit color. Rules affect presentation only while **Structured rules** is enabled on [Control Center — Modes](Control-Center-Modes).

## Related pages

- [Targets and Tags](Targets-and-Tags) explains the live result and tag interactions.
- [Control Center — Modes](Control-Center-Modes) controls structured rules and target filtering.
- [Control Center — Alerts](Control-Center-Alerts) uses the RIMCAS color family configured here.
