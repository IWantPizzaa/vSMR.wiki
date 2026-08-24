# Targets, tags, and color rules

Open **Control Center → Display** to edit the active profile. The four tabs are **Colors**, **Icons**, **Tags**, and **Rules**. Valid changes autosave in the background.

## Target symbols

Open **Display → Icons** and choose:

- **NOVA:** the original vSMR-style irregular primary return with a white diamond/cross secondary return.
- **Icon:** an aircraft-type silhouette from the bundled aircraft database and icon set.
- **Triangle:** a directional symbol whose map size follows the current zoom.

The **Symbol size** control ranges from `0.50×` to `1.50×`. `1.00×` is the normal size; for **Icon**, this represents the aircraft's real-world length and wingspan at the current map scale. The other values proportionally enlarge or shrink the chosen symbol without disabling normal zoom scaling.

The old **Show primary target**, fixed-pixel sizing, and small-icon boost controls were removed. NOVA's primary return is intrinsic to NOVA and is always drawn.

If aircraft silhouettes are missing, verify `ICAO_Aircraft.json` and `aircraft_icons\`; unknown types use a wake-category fallback where possible.

## Position trails

Enable **Show moving-aircraft trail**, then choose the number of **Ground points** and **Airborne points** from 0 to 16. vSMR uses the airborne count above 50 kt and the ground count otherwise. Trails are drawn only for moving aircraft above 5 kt.

The appearance follows the selected target style:

- **NOVA:** three cyan primary-return afterglows plus compact white history dots.
- **Icon:** small filled bubbles that become greyer, smaller, and more transparent with age.
- **Triangle:** hollow circles that become smaller and fainter with age.

## Target colors

Open **Display → Colors**. The list is ordered by Tags, Targets, RIMCAS, and SRW 1 families.

For the **NOVA** style, the Targets family shows only **Target**, the general primary-return color. With **Icon** or **Triangle**, that general target entry is hidden and the departure/arrival status colors are shown instead.

Select an entry and edit it with the saturation/brightness field, Hue, Red, Green, Blue, Opacity, or Hex controls. All six numeric/text values can be typed directly for precise copy and paste. The swatch is a preview; it does not open a second system color picker.

## Tag definitions

Open **Display → Tags**. Definitions are grouped as Departure, Arrival, Uncorrelated, and Airborne, with status-specific definitions beneath them.

Every definition can contain a **Normal** and **Detailed** layout. Each non-empty editor row becomes one rendered tag row. Enable **Detailed tag inherits normal** to keep both layouts identical.

Select a line, choose a token from the list, and click **Insert token**. You can also type space-separated tokens directly. Prefix a token with `b:` for bold text, for example `b:callsign`.

### Edit several definitions at once

The tag list supports multiple selection:

- Click to select one definition.
- `Ctrl`+click toggles individual definitions.
- `Shift`+click selects a continuous range.
- `Ctrl`+`Shift`+click adds a continuous range.
- `Ctrl`+`A` selects every definition.
- `Esc` returns to only the current definition.

The editor initially shows the current definition. Changing its Normal/Detailed content applies that complete layout to every selected definition. Use multi-selection only when those definitions are meant to share the same content, and use Undo immediately if the selection was broader than intended.

### Available tag tokens

| Token | Meaning |
| --- | --- |
| `callsign` | Aircraft callsign, including communication and controller-state markers |
| `actype` | Aircraft type, shortened to four characters |
| `sctype` | Aircraft type, replaced by the assigned squawk when there is a squawk mismatch |
| `sqerror` | Assigned squawk prefixed with `A` when the observed squawk does not match |
| `deprwy` | Departure runway |
| `seprwy` | Departure runway at low speed; groundspeed above 25 kt |
| `arvrwy` | Arrival runway |
| `srvrwy` | Groundspeed until below 25 kt; arrival runway at low speed |
| `gate` | Gate/stand read from the EuroScope scratchpad |
| `sate` | Gate/stand at low speed; groundspeed above 25 kt |
| `flightlevel` | Altitude/flight level |
| `gs` | Groundspeed |
| `tobt` | VACDM target off-block time (`HHMM`) |
| `tsat` | VACDM target startup approval time (`HHMM`) |
| `ttot` | VACDM target takeoff time (`HHMM`) |
| `asat` | VACDM actual startup approval time (`HHMM`) |
| `aobt` | VACDM actual off-block time (`HHMM`) |
| `atot` | VACDM actual takeoff time (`HHMM`) |
| `asrt` | VACDM actual startup request time (`HHMM`) |
| `aort` | VACDM actual off-block request time (`HHMM`) |
| `ctot` | Calculated takeoff time (`HHMM`) |
| `event_booking` | `B` when a VACDM event booking is present; blank otherwise |
| `tendency` | Climb/descent tendency |
| `wake` | Wake turbulence category |
| `ssr` | Observed SSR/squawk code |
| `asid` | Assigned SID |
| `ssid` | Short form of the assigned SID |
| `origin` | Origin aerodrome |
| `dest` | Destination aerodrome |
| `groundstatus` | Effective vSMR ground status, including the lineup override |
| `clearance` | Clickable startup/departure clearance flag: `[ ]` or `[x]` |
| `systemid` | Generated system identifier for uncorrelated traffic |
| `uk_stand` | Stand field |
| `remark` | Flight-strip annotation/remark |
| `scratchpad` | EuroScope scratchpad, excluding the internal holding-point field |
| `holdingpoint` | Synchronized runway holding point |

These are the complete beta.4 tag-definition tokens. Structured color rules deliberately expose a smaller, source-specific subset described below.

### Holding-point token

An empty `holdingpoint` is omitted from a normal tag, including its row if the row contains nothing else. In a detailed tag it becomes a clickable `HP` placeholder. Left- or right-click the placeholder or assigned value to choose a holding point for the aircraft's assigned runway; `[...]` opens manual entry.

The assignment is stored as an `HP:<value>` field in EuroScope's synchronized controller scratchpad, so other controllers receive it without another server. Other scratchpad content is preserved. Values are uppercased and limited to eight letters, numbers, hyphens, or slashes.

For EuroScope aircraft lists, configure **vSMR / Holding Point** as the column's Tag Item Type and its left/right button function. Empty list cells remain clickable without displaying `HP`.

## Tag options

Beta.4 exposes only:

- **Rounded corners**
- **Auto deconfliction**
- **Typeface**
- **Weight** (`Regular`, `Bold`, or `Italic`)
- **Label font size** (`1` to `5`)

Speed-based gate classification, departure/arrival color toggles, leader-line length, and the old label-size slider are obsolete and are removed from normalized profile data.

## Structured rules

Rules are evaluated in list order and can override target, tag-background, and/or text colors.

### Create a rule

1. Open **Display → Rules**.
2. Use the buttons below the list to create or duplicate a rule.
3. Give it an optional descriptive name.
4. Add one or more Match conditions.
5. Choose its tag class, statuses, and Normal/Detailed scope.
6. Enable the color outputs it should override.
7. Let the change autosave and test it with representative traffic.

The trash-can button deletes the selected rule.

### Match lists

Source, token, and condition are selected from lists; beta.4 no longer relies on free-form token or condition entry.

| Source | Tokens | Conditions |
| --- | --- | --- |
| **VACDM** | `tobt`, `tsat`, `ttot`, `asat`, `aobt`, `atot`, `asrt`, `aort`, `ctot` | Token-specific time/state choices |
| **Runway** | `deprwy`, `seprwy`, `arvrwy`, `srvrwy` | `any`, `set`, `missing` |
| **SID / custom** | `asid`, `ssid` | `any`, `set`, `missing`, plus supported `in:` / `not_in:` values |

TOBT choices include `inactive`, `unconfirmed`, `confirmed`, delayed variants, and `expired`. TSAT choices include `future`, `valid`, `expired`, and their CTOT variants. Other VACDM times use `future` and `past` in addition to `any`, `set`, and `missing`. Supported values already present in an imported profile remain available in the relevant list.

All Match rows on a rule must match. Use **+ condition** to add another row and `x` to remove one.

### Applies-to scope

A rule can be limited to:

- any, departure, arrival, airborne, or uncorrelated tag class
- one or more ground/aircraft statuses
- any, normal, or detailed tags

It can override any combination of:

- target color
- tag background color
- text color

Use the status dropdown to choose several statuses or all statuses. Keep the order intentional when multiple rules can match the same aircraft.

## Autosave, Undo, and Revert

There is no Save button. A valid edit is staged and saved after the short autosave debounce. Undo and Redo persist their restored snapshots. Revert cancels pending writes and reloads the last validated profile/AVISO files; if the unwanted edit already autosaved, use Undo instead.

Check the main AVISO, AVISO inset, and SRW 1 after editing because all consume the same target and tag state within their own viewport.
