# Targets and tags

vSMR draws aircraft targets, trails, labels, and status information directly on the EuroScope SMR display. Their appearance comes from the active profile; the information itself comes from the current target and flight plan. Configure symbols, trails, layouts, tokens, and conditional colors in [[Control Center - Display|Control-Center-Display]]. Configure mode filters in [[Control Center - Modes|Control-Center-Modes]]

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/target1.png" alt="Target example 1" width="220">
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/target2.png" alt="Target example 2" width="220">
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/target3.png" alt="Target example 3" width="220">
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/screenshots/target4.png" alt="Target example 4" width="220">
    </td>
    <td align="center">
      <img src="assets/screenshots/target5.png" alt="Target example 5" width="220">
    </td>
    <td align="center">
      <img src="assets/screenshots/target6.png" alt="Target example 6" width="220">
    </td>
  </tr>
</table>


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