# Profiles and display

A profile is the reusable presentation and behavior definition for a vSMR screen. A mode is a smaller operational filter stored inside that profile.

~~~mermaid
flowchart LR
    P[Active profile] --> C[Colors]
    P --> I[Icons and trails]
    P --> T[Tags and rules]
    P --> R[RIMCAS configuration]
    P --> M[Available modes]
    M --> Q[Requirements]
    M --> S[Visible statuses]
    M --> L[Airborne altitude and speed limits]
~~~

Choose the active profile or mode quickly in the native Runtime Menu. Activation is persisted in the Profiles source and immediately reloads every open vSMR screen using that file; it is not a private choice for one radar screen. Use [[Airport, Profile, and Mode|Runtime-Airport-Profile-and-Mode]] for live selection and the Control Center to change the definitions.

## Manage profiles

![Beta 5 Profiles page showing the selected profile name](assets/screenshots/control-center-profiles.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area. The single visible profile is compact offline-preview/sample state, not the packaged five-profile default.*

For a control-by-control tour, see [[Control Center: Profiles|Control-Center-Profiles]]. Operationally, select or create the record, give it an unambiguous name, and use **Set active** when it is ready to test.

Duplicate first when building a materially different local presentation. A profile name must remain distinct enough that controllers can recognize it in the compact Runtime Menu.

Beta 5 ships five profile records:

- <code>Default</code>
- <code>Custom 2</code>
- <code>Custom LFPG</code>
- <code>Custom LFMN</code>
- <code>Custom 1</code>

The Beta 2-style profile is again named <code>Default</code>. The former bundled default is now <code>Custom LFPG</code>. Review the active profile after upgrading; do not infer its contents from its name.

## Create an operational mode

![Beta 5 Modes page showing requirements, airborne limits, and visible statuses](assets/screenshots/control-center-modes.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area. The shown modes and values are offline-preview/sample state, not a recommendation or packaged operational defaults.*

The Modes page edits the active profile. Use [[Control Center: Modes|Control-Center-Modes]] for its controls; create or duplicate a clearly named mode, set its requirements, airborne limits, and visible statuses, then activate and verify it with representative ground and airborne targets.

### Requirements

| Control | Effect |
| --- | --- |
| **Assigned squawk** | Uses assigned-squawk correlation and hides the tag when the assignment is missing or mismatched; the target symbol can remain |
| **Accept pilot squawk** | Allows a valid pilot-correlated flight plan to count as correlated; when **Assigned squawk** is also enabled, it does not make a missing/mismatched assigned-squawk tag visible |
| **Clearance** | Requires the vSMR clearance state |
| **Valid TSAT** | Requires a current valid VACDM TSAT state |
| **Active TOBT** | Requires a current active VACDM TOBT state |
| **Tower filter** | Applies the tower-oriented target-role filter |
| **Structured rules** | Enables the profile's structured target/tag/text color rules in this mode |

Only enable a VACDM-dependent requirement after verifying that VACDM data is current. Otherwise a mode can correctly filter every target for which the required state is absent.

### Airborne limits

Beta 5 adds:

- **Max altitude (ft)**: accepted range 0 to 60,000
- **Max speed (kt)**: accepted range 0 to 1,000

A value of <code>0</code> disables that limit. The limits apply only when the reported ground speed is above 50 kt. A target above either configured maximum is omitted from the main AVISO presentation and radar insets.

> [!IMPORTANT]
> These two presentation limits do **not** remove the target from RIMCAS processing.

### Visible statuses

Use **All** or **None**, then refine the individual statuses:

**No Status**, **Push**, **Startup**, **Taxi**, **Line Up**, **Departure**, **On Runway**, **Airborne**, **Arrivals**, **No FPL**, and **Uncorrelated**.

Always test both correlated and uncorrelated targets when creating a restrictive mode.

## Configure profile colors

![Beta 5 Colors tab showing a selected tag background and the Copy and Paste actions](assets/screenshots/control-center-colors.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area using offline-preview/sample values.*

The color tree is grouped into **Tags**, **Targets**, **RIMCAS**, and **SRW 1** families. [[Control Center: Display — Colors|Control-Center-Display-Colors]] explains selection and the Hex, Hue, RGB, and Opacity controls.

Use **Copy** to copy the selected profile color. **Paste** accepts either six-digit RGB or eight-digit RGBA hex, so opacity can be transferred with the color. Recheck translucent tag backgrounds against both Night and Day AVISO palettes.

## Choose target icons and trails

![Beta 5 Icons tab showing Icon style, symbol size, and moving-aircraft trail controls](assets/screenshots/control-center-icons.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area using offline-preview/sample values.*

Use [[Control Center: Display — Icons|Control-Center-Display-Icons]] for the editor controls. A profile can use **NOVA**, **Icon**, or **Triangle**, a symbol scale from 0.5x to 1.5x, and independent ground and airborne trail lengths from 0 to 16 points.

Check each icon style, symbol scale, and trail length at the actual EuroScope resolution, together with the detailed tag layout. The Control Center preview is not an operational-range test.

## Verify a profile before use

- [ ] Name clearly identifies the intended use.
- [ ] Colors remain legible in both AVISO palettes.
- [ ] Symbol style and scale suit the radar resolution.
- [ ] Ground and airborne trail lengths are deliberate.
- [ ] Every mode has the intended requirements and statuses.
- [ ] Altitude and speed limits do not hide required traffic.
- [ ] RIMCAS remains configured for the active airport and runway state.
- [ ] Normal, detailed, arrival, departure, and uncorrelated tags were checked.

Continue with [[Targets, Tags, and Rules|Targets-Tags-and-Rules]] for tag content and conditional coloring.
