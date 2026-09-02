# Targets and tags

vSMR draws aircraft targets, trails, labels, and status information directly on the EuroScope SMR display. Their appearance comes from the active profile; the information itself comes from the current target and flight plan.

![vSMR surface display with the main map and inset windows](assets/screenshots/overview.png)

## Presentation

Departure, arrival, airborne, and uncorrelated aircraft can use different colors and tag layouts. A normal and a detailed tag may be defined separately, or the detailed tag may inherit the normal layout. A mode can also filter target statuses, altitude, speed, and VACDM-dependent states.

Configure symbols, trails, layouts, tokens, and conditional colors in [[Display Configuration|Display-Configuration]]. Configure mode filters in [[Profiles, Modes and Settings|Profiles-Modes-and-Settings]]. Always check the result in EuroScope with representative correlated, uncorrelated, ground, and airborne targets; a Control Center preview cannot demonstrate every live state.

## Use tag interactions

The exact clickable areas depend on the configured layout. The standard functions are:

| Interaction | Result |
| --- | --- |
| Left-click callsign or ground status | Open **vSMR ground status** |
| Right-click callsign | Open EuroScope handoff |
| Middle-click callsign | Open the communication popup |
| Right-click flight-plan item | Open the flight-plan dialog |
| Right-click runway or SID | Open its selector |
| Right-click scratchpad or stand | Edit the value |
| Click holding point | Open the holding-point selector |
| Click clearance item | Toggle clearance |
| Click target symbol | Rotate the tag anchor by 22.5 degrees |

The ground-status menu offers **No Status** plus the applicable departure choices (**Startup**, **Push**, **Taxi**, **Line Up**, **Departure**) or arrival choices (**Taxi In**, **Parked**, **Arrival**).

**Line Up** is a vSMR session-only distinction layered over EuroScope's `TAXI` state. It is cleared when the plug-in unloads or EuroScope reports a different ground state.

## Assign a holding point

The holding-point selector offers:

- a manual value through **[...]**;
- **None** to clear the assignment;
- airport/runway-specific choices supplied with vSMR.

vSMR synchronizes the value through a `VSMRHP/<value>` marker in the flight-plan remarks and removes duplicate legacy markers when updating it. For an assignment observed during the current session, vSMR automatically removes the marker when you track the flight plan and the correlated target exceeds 50 kt.

An empty value is omitted from a normal tag. A detailed layout can display the clickable `HP` placeholder so that a holding point can still be assigned.

## Arrival presentation

An arrival at 40 kt or below uses the arrived presentation, including while it remains on a runway. When migrating an older profile, check its target and tag colors on both sides of this threshold.

For VACDM-driven fields and PDC indications, see [[Datalink]]. For target filtering by mode, see [[Profiles, Modes and Settings|Profiles-Modes-and-Settings]].
