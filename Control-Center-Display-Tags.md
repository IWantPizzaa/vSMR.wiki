# Control Center: Display — Tags

The Tags tab defines the active profile's normal and detailed tag contents, plus profile-wide tag behavior and typography. Valid edits autosave to the Profiles source.

![Beta 5 tag-definition editor](assets/screenshots/control-center-tags.png)

*Orientation view with compact sample definitions. The visible values are examples, not required operational layouts.*

## Select one or more definitions

| Close-up | Control behavior |
| --- | --- |
| ![Departure, arrival, and uncorrelated tag definitions](assets/screenshots/details/tags-list.png) | Definitions are grouped under **DEPARTURE**, **ARRIVAL**, and **UNCORRELATED**. Select a heading to collapse it. Click a row for one definition, Ctrl-click to add/remove a row, or Shift-click for a range. Ctrl+A selects all while this list has focus; Escape keeps only the current row. |
| ![Tag Copy and Paste buttons](assets/screenshots/details/tags-copy-paste.png) | **Copy** copies the current normal/detailed definition. **Paste** applies that structure to every selected definition, so review each scope after a batch paste. |

## Build normal and detailed layouts

| Close-up | Control behavior |
| --- | --- |
| ![Detailed tag inherits normal toggle](assets/screenshots/details/tags-inherit.png) | **Detailed tag inherits normal** makes Normal the shared definition and disables the Detailed fields. Clear it to maintain a separate detailed layout. |
| ![Normal and detailed tag line fields](assets/screenshots/details/tags-lines.png) | Each column displays at least three lines. Longer definitions create additional rows; three is not a maximum. Tokens are separated by whitespace or commas. |
| ![Tag token selector and Insert token button](assets/screenshots/details/tags-token.png) | Choose a token, place the caret in an enabled line, then select **Insert token**. It inserts at that caret in the last-focused tag field. |

The token list is:

| Token | Value |
| --- | --- |
| `callsign` | Callsign with communication and handoff/assumed-state markers |
| `actype` | Aircraft type |
| `sctype` | Aircraft type, replaced by squawk-error text when applicable |
| `wake` | Wake category |
| `deprwy` | Departure runway |
| `gs` | Reported ground speed |
| `flightlevel` | Flight level or pressure altitude |
| `tendency` | Climb/descent/level or unavailable tendency symbol |
| `scratchpad` | EuroScope scratchpad |
| `holdingpoint` | Synchronized holding-point value |
| `remark` | Ramp Agent Remark from flight-strip annotation 4 |
| `asid` | Assigned SID |
| `uk_stand` | Stand from flight-strip annotation 3 |
| `sqerror` | Squawk-error text, or empty |
| `groundstatus` | Current ground status |
| `systemid` | vSMR-formatted target system identifier |

Formatting modifiers already present in a definition, such as `b:callsign`, remain ordinary definition text; **Insert token** inserts the selected base token.

## Profile-wide tag options

| Close-up | Control behavior |
| --- | --- |
| ![Rounded corners and Auto deconfliction](assets/screenshots/details/tags-behaviour.png) | **Rounded corners** changes tag boxes. **Auto deconfliction** lets vSMR separate overlapping tag layouts. Both apply across the active profile, not just the selected row. |
| ![Typeface, weight, and label font size](assets/screenshots/details/tags-typography.png) | **Typeface** uses the fonts exposed by the active profile. **Weight** offers Regular, Bold, or Italic. **Label font size** accepts integer levels 1–5. These are also profile-wide. |

```mermaid
flowchart LR
    D[Selected tag definition] --> N[Normal layout]
    D --> X[Detailed layout]
    I[Detailed inherits normal] --> X
    O[Profile-wide behavior and typography] --> N
    O --> X
```

## Safe exercise

1. Copy the definition before editing it.
2. Test values that may be empty: runway, stand, holding point, scratchpad, and VACDM data.
3. Check normal and detailed state separately.
4. Test departures, arrivals, uncorrelated targets, and status-specific rows.
5. Verify auto deconfliction in a dense but non-operational scenario.

## Related pages

- [[Display — Colors|Control-Center-Display-Colors]]
- [[Display — Rules|Control-Center-Display-Rules]]
- [[Modes|Control-Center-Modes]]
- [[Targets, Tags, and Rules|Targets-Tags-and-Rules]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]

