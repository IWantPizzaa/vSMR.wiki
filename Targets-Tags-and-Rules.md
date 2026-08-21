# Targets, tags, and color rules

Open **Control Center → Display** to configure the active profile's target symbols, colors, tag layouts, typography, and conditional color rules.

## Target symbols

Open **Display → Icons** and choose:

- **NOVA:** a clean filled primary-return silhouette.
- **Icon:** an aircraft-type silhouette using the bundled aircraft database and PNG icon set.
- **Triangle:** a simple directional target symbol.

The preview shows each style at a comparable visual size.

### Symbol options

- **Show primary target:** show or hide the filled primary return. This also affects the NOVA preview.
- **Fixed pixel size:** keep the icon size more consistent on screen instead of scaling only from aircraft dimensions and map scale.
- **Scale:** adjust the fixed-size symbol from 0.25× to 2.00×.
- **Small icon boost:** increase the readability of small targets at wider zoom levels.
- **Factor:** control the strength of the small-icon boost.

Set the matching display resolution under **Settings → Display** (`1080p`, `2k`, or `4k`) before judging small-icon sizing.

If Icon silhouettes are missing, confirm `ICAO_Aircraft.json`, `aircraft_icons\`, and the active Icon style. Unknown types may use a fallback symbol.

## Colors

Open **Display → Colors**. The color tree groups configurable colors for tags, targets, RIMCAS, and SRW 1.

1. Search or select a color entry.
2. Use the saturation/brightness area and Hue, Red, Green, Blue, and Opacity sliders.
3. Use the HEX field under **Advanced** when an exact value is required.
4. Press the reset button to restore the selected entry's default draft value.
5. Press the global **Save** button when finished.

The adjacent swatch is a preview, not a separate system color picker. Opacity is significant for items that support transparency.

## Tag definitions

Open **Display → Tags**. Definitions are organized by target class and status, including departure, arrival, airborne, and uncorrelated targets.

Each definition can contain up to the visible lines for:

- a **Normal** tag
- a **Detailed** tag

Select a definition, place the cursor in a line, choose a token, and click **Insert token**. Tokens can also be typed and separated with spaces.

Enable **Detailed tag inherits normal** when the detailed layout should exactly follow the normal definition.

### Core tag tokens

| Token | Meaning |
| --- | --- |
| `callsign` | Aircraft callsign |
| `actype` | Aircraft type |
| `sctype` | Short aircraft type |
| `wake` | Wake turbulence category |
| `deprwy` | Departure runway |
| `gs` | Groundspeed |
| `flightlevel` | Altitude/flight level |
| `tendency` | Climb/descent tendency |
| `scratchpad` | EuroScope scratchpad |
| `remark` | Flight-strip annotation/remark |
| `asid` | Assigned SID |
| `uk_stand` | Stand field |
| `sqerror` | Squawk error state |
| `groundstatus` | Effective ground status |
| `systemid` | System identifier for uncorrelated traffic |

VACDM time/state values and datalink clearance state are also available to the rendering/rule system when their integrations are configured. See [[VACDM]] and [[CPDLC and PDC|CPDLC-and-PDC]].

### Formatting a token

Bundled profiles use the `b:` prefix for bold output, for example `b:callsign`. Keep a copy of a working profile before experimenting with manually typed token modifiers.

## Tag options

- **Rounded corners:** use rounded tag backgrounds.
- **Auto deconfliction:** allow vSMR to reposition tags to reduce overlap.
- **Speed-based gate:** use speed in gate/on-ground classification where applicable.
- **Departure / arrival colors:** use the separate departure and arrival color sets.
- **Leader line:** set the line length connecting a displaced tag to its target.
- **Label size:** select the active profile's label-size level.
- **Typeface:** choose from the fonts listed by the profile.
- **Weight:** Regular, Bold, or Italic.

Tag background padding is applied consistently in the main display, AVISO inset, and SRW 1.

## Status-specific configuration

Configure separate definitions and colors where needed for:

- No FPL
- Push
- Startup
- Taxi
- Line Up
- Departure
- airborne departure/arrival
- departure/arrival on runway

Line Up is independent inside vSMR even though it is published to EuroScope as `TAXI`. See [[Runtime menu and daily use|Runtime-Menu-and-Daily-Use]].

## Structured rules

Rules conditionally override target, tag-background, or text colors. They are evaluated in the order shown in the profile.

### Create a rule

1. Open **Display → Rules**.
2. Click **+** or duplicate a similar rule.
3. Give it a descriptive name.
4. Add one or more match conditions.
5. Select the target class, statuses, and Normal/Detailed scope.
6. Enable the color outputs to override.
7. Save and test the result with representative traffic.

### Match fields

Each condition contains a **source**, **token**, and **condition**. Available source families are:

- `vacdm`
- `runway`
- `aircraft`
- `flightplan`
- `tag`
- `aviso`

The exact token and condition must be meaningful for that source. Bundled VACDM examples use combinations such as `tobt` with `confirmed`/`confirmed_delay`, and `tsat` with `valid`, `future`, or `expired`.

Multiple conditions on one rule must describe the combined case you want to highlight.

### Applies-to scope

A rule can be limited to:

- any, departure, arrival, airborne, or uncorrelated tag class
- one or more statuses
- any, normal, or detailed tags

It can override any combination of:

- target color
- tag background color
- text color

Place more specific rules deliberately and test the profile order when several rules match the same aircraft.

## Save and test

All these fields modify the shared Control Center draft. Use Undo/Redo if needed, then press the global **Save** button. Check the main surface view and both radar insets because all use the same effective target/tag state but render within their own viewport.
