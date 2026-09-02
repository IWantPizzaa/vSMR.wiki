# Display configuration

The **Display** page changes the active profile. Its tabs follow the same order as the interface: **Colors**, **Icons**, **Tags**, then **Rules**.

![Display tabs](assets/screenshots/details/display-tabs.png)

## Colors

![Profile color families](assets/screenshots/details/colors-list.png)

The left list groups profile colors under **Tags**, **Targets**, **RIMCAS**, and **SRW 1**. Select a heading to collapse it and a color row to edit it. Target rows depend on **Icon style**: NOVA exposes one general target color, while Icon and Triangle expose departure and arrival colors.

The editor contains a saturation/brightness field, preview, **Hex**, **Hue** (0–360), **Red**, **Green**, and **Blue** (0–255), and **Opacity** (0–100%). Hex commits only when a complete six-digit RGB value is valid. All controls represent the same value and update one another. The saturation/brightness field also accepts Arrow keys for 1% movement or Shift+Arrow for 5%.

![Color picker and channel controls](assets/screenshots/details/colors-editor.png)

**Copy** writes `#RRGGBBAA` to the clipboard. **Paste** accepts six-digit RGB or eight-digit RGBA, with or without `#`; RGB becomes fully opaque. Structured rules can later override Target, Tag, or Text colors when their mode gate is enabled.

## Icons and trails

![Target icon and trail controls](assets/screenshots/details/icons-overview.png)

**Icon style** offers **NOVA**, **Icon**, and **Triangle**. **Symbol size** ranges from 0.50× to 1.50× in 0.05 steps, and the preview updates immediately.

**Show moving-aircraft trail** controls recorded position points. When it is clear, **Ground points** and **Airborne points** are disabled. Each point slider accepts 0–16. The preview is representative; check the chosen symbol and trail density at the actual EuroScope resolution.

## Tags

![Tag definitions and layout](assets/screenshots/details/tags-layout.png)

Definitions are grouped under **DEPARTURE**, **ARRIVAL**, and **UNCORRELATED**. Select one row, Ctrl-click several rows, or Shift-click a range. Ctrl+A selects every definition while the list is focused; Escape keeps only the current row. **Copy** copies the current normal/detailed structure; **Paste** applies that structure to every selected definition.

**Detailed tag inherits normal** disables the Detailed column and uses Normal as the shared definition. Otherwise the two layouts are independent. The editor shows at least three lines and creates more rows when a definition is longer—three is not a maximum. Tokens may be separated by spaces or commas.

Choose a token, place the caret in an enabled line, and select **Insert token**. Available tokens cover identity and movement (`callsign`, `actype`, `sctype`, `wake`, `gs`, `flightlevel`, `tendency`), operational values (`deprwy`, `scratchpad`, `holdingpoint`, `remark`, `asid`, `uk_stand`, `groundstatus`), and diagnostics (`sqerror`, `systemid`). Existing modifiers such as `b:callsign` remain ordinary definition text.

![Tag behavior and typography](assets/screenshots/details/tags-options.png)

**Rounded corners** and **Auto deconfliction** apply profile-wide. **Typeface**, **Weight** (Regular, Bold, or Italic), and **Label font size** (1–5) also apply to the whole profile, not only the selected definition.

## Rules

Rules conditionally replace Target, Tag, or Text colors. They run in list order; later matching rules refine only the color channels they enable. **New** appends a starter VACDM TSAT rule, **Duplicate** inserts a copy after the selection, and **Delete** confirms first. **Name** is optional; unnamed rows display as Rule 1, Rule 2, and so on. There is no reorder control.

![Rule match controls](assets/screenshots/details/rules-match.png)

Each Match row contains **Source**, **Token**, **Condition**, an optional values field, and **×**. **+ condition** adds another row; every row in the rule must match. Sources and tokens are:

| Source | Tokens and conditions |
| --- | --- |
| **VACDM** | `tobt`, `tsat`, `ttot`, `asat`, `aobt`, `atot`, `asrt`, `aort`, `ctot`; the condition menu changes with the token |
| **Runway** | `deprwy`, `seprwy`, `arvrwy`, `srvrwy`; `any`, `set`, `missing`, `in`, `not in` |
| **SID / custom** | `asid`, `ssid`; the same list operators as Runway |

For `in` and `not in`, enter a comma-separated list. Deleting the final condition leaves one blank row.

VACDM choices are token-specific. TOBT includes inactive, unconfirmed, confirmed, delayed, and expired states. TSAT includes inactive, future, valid, expired, and CTOT-aware future/valid/expired states. The remaining VACDM time tokens use any, set, missing, future, or past. Choose from the menu instead of copying an operator from another token.

![Rule scope and expanded Status menu](assets/screenshots/details/rules-status-menu.png)

Under **Applies to**, **Tag** chooses any, departure, arrival, airborne, or uncorrelated; **Detail** chooses any, normal, or detailed. **Status** is a multi-select list covering Default, No FPL, Push, Startup, Taxi, Line Up, Departure, and the airborne/on-runway departure and arrival states. An empty status selection is normalized to all.

Finally, enable only the required **Target**, **Tag**, or **Text** channel and set its six-digit color. The swatch opens the platform picker. There is no opacity control here: RGB edits preserve existing alpha, and a newly enabled channel begins opaque. Rules affect presentation only while **Structured rules** is enabled in the active [mode](Profiles-Modes-and-Settings#modes).
