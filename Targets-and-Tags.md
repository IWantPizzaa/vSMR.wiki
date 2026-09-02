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

For VACDM-driven fields and PDC indications, see [[Datalink]]. For target filtering by mode, see [[Profiles, Modes and Settings|Profiles-Modes-and-Settings]].
