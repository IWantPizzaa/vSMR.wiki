# Targets, tags, and rules

This page covers the information attached to aircraft targets: target presentation, normal and detailed tag layouts, structured color rules, ground status, and synchronized holding points.

## Edit a tag definition

![Beta 5 Tags tab showing normal and detailed rows, token insertion, and Copy and Paste](assets/screenshots/control-center-tags.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area. The definitions shown are compact offline-preview/sample state, not packaged operational defaults.*

Use [[Control Center: Display — Tags|Control-Center-Display-Tags]] for the complete editor tour. Select a **DEPARTURE**, **ARRIVAL**, or **UNCORRELATED** definition, decide whether the detailed layout inherits the normal layout, and edit the visible rows. The editor shows a minimum of three **Normal** and **Detailed** rows and expands when the selected definition contains more. Insert tokens and set the presentation options, then check both normal and detailed states in the live radar screen.

When **Detailed tag inherits normal** is enabled, maintain the normal definition as the shared source rather than expecting independent detailed rows.

## Token reference

The Control Center's token picker exposes:

| Token | Rendered value |
| --- | --- |
| <code>callsign</code> | Callsign with communication-type and handoff/assumed-state markers |
| <code>actype</code> | Aircraft type |
| <code>sctype</code> | Aircraft type, replaced by the squawk-error text when applicable |
| <code>wake</code> | Wake turbulence category |
| <code>deprwy</code> | Departure runway |
| <code>gs</code> | Reported ground speed |
| <code>flightlevel</code> | Flight level or pressure altitude |
| <code>tendency</code> | Climb, descent, level, or unavailable tendency symbol |
| <code>scratchpad</code> | EuroScope scratchpad |
| <code>holdingpoint</code> | Synchronized holding-point value |
| <code>remark</code> | Ramp Agent Remark from EuroScope flight-strip annotation 4 |
| <code>asid</code> | Assigned SID |
| <code>uk_stand</code> | Stand stored in EuroScope flight-strip annotation 3 |
| <code>sqerror</code> | Squawk-error text, or empty |
| <code>groundstatus</code> | Current ground status |
| <code>systemid</code> | vSMR-formatted target system identifier |

Keep literal separators and labels short. A value can be empty, so test the layout with missing flight plan, runway, stand, holding point, and VACDM data.

## Copy and paste definitions

Beta 5 adds **Copy** and **Paste** to the tag editor.

- **Copy** copies the complete selected tag definition, including normal and detailed layouts.
- **Paste** can target multiple selected definitions.
- Paste preserves the normal/detailed structure instead of flattening it.

After a multi-selection paste, review each tag scope. A definition suitable for departures can still be syntactically valid but operationally poor for arrivals or uncorrelated targets.

## Build a structured color rule

![Beta 5 Rules tab showing a VACDM TSAT condition, scope selectors, and text-color override](assets/screenshots/control-center-rules.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area. The visible TSAT rule is offline-preview/sample state, not a packaged default or operational recommendation.*

Use [[Control Center: Display — Rules|Control-Center-Display-Rules]] for the complete editor tour. Create or duplicate a rule, build its **Match** criteria, select its Tag, Status, and Detail scope, and enable only the desired **Target**, **Tag**, and **Text** overrides. Every criterion in one rule must match; exercise both matching and non-matching targets in the live display.

The three sources are:

| Source | Tokens |
| --- | --- |
| **VACDM** | <code>tobt</code>, <code>tsat</code>, <code>ttot</code>, <code>asat</code>, <code>aobt</code>, <code>atot</code>, <code>asrt</code>, <code>aort</code>, <code>ctot</code> |
| **Runway** | <code>deprwy</code>, <code>seprwy</code>, <code>arvrwy</code>, <code>srvrwy</code> |
| **SID / custom** | <code>asid</code>, <code>ssid</code> |

Runway and SID/custom conditions provide **any**, **set**, **missing**, **in**, and **not in**. For **in** and **not in**, enter a comma-separated list such as <code>09L, 27R</code>.

VACDM operators depend on the selected token. For example, TSAT includes timing states such as valid/future/expired and CTOT-aware variants, while TOBT includes confirmed, unconfirmed, delayed, and expired states. Use the choices displayed for that token instead of copying an operator from another row.

Rule scope can target **Any**, **Departure**, **Arrival**, **Airborne**, or **Uncorrelated** tags; status can cover all or selected statuses; detail can be **Any**, **Normal**, or **Detailed**. If several rules match, later matching rules override earlier ones only for the color channels they set; unset channels retain the earlier override or base color.

## Change ground status from a tag

Left-click the callsign or ground-status element to open **vSMR ground status**.

| Context | Choices |
| --- | --- |
| Common | **No Status** |
| Departure | **Startup**, **Push**, **Taxi**, **Line Up**, **Departure** |
| Arrival | **Taxi In**, **Parked**, **Arrival** |
| Menu | **Close** |

**Line Up** is a vSMR session-local distinction layered over EuroScope's `TAXI` ground status. It is cleared on plug-in unload and when EuroScope reports a different state; do not expect it to survive a restart.

Other tag interactions include:

- right-click callsign: EuroScope handoff;
- middle-click callsign: communication popup;
- right-click flight-plan box: flight-plan dialog;
- right-click a runway or SID element: open the corresponding selector;
- right-click a scratchpad or gate element: edit that value;
- left- or right-click a clearance element: toggle clearance;
- either mouse button on holding point: open the holding-point selector;
- left/right-click the target symbol: rotate the tag anchor by 22.5 degrees.

## Configure holding points

vSMR registers the EuroScope list item **Holding Point** and a matching function. The selector offers:

- **[...]** for a manual value;
- **None** to clear;
- packaged runway-specific choices from <code>airports_hp.json</code>.

Assignments are synchronized through a stable <code>VSMRHP/&lt;value&gt;</code> marker in flight-plan remarks. Beta 5 rewrites and deduplicates current and legacy markers when a holding point is set or cleared. For an assignment vSMR has observed in the current session, it automatically removes the marker when the flight plan is tracked by you and the correlated target's reported ground speed exceeds 50 kt.

An empty holding point is omitted from a normal tag. A detailed tag can show the clickable <code>HP</code> placeholder so a value can still be assigned.

## Arrival presentation in Beta 5

An arrival at 40 kt or below uses the arrived presentation, including while it remains on a runway. Test arrival color and tag rules at both sides of that threshold when migrating an older profile.

## Related pages

- [[Profiles and Display|Profiles-and-Display]]
- [[Control Center: Display — Tags|Control-Center-Display-Tags]]
- [[Control Center: Display — Rules|Control-Center-Display-Rules]]
- [[Datalink]]
- [[Data Files and Schemas|Data-Files-and-Schemas]]
