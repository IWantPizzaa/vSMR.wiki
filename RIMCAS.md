# RIMCAS alerts

RIMCAS provides runway-conflict prediction and movement-state alerts using the active airport, AVISO runway geometry, profile configuration, target state, and EuroScope runway context.

> [!WARNING]
> vSMR RIMCAS is advisory. It does not replace controller observation, local procedures, or validated operational safety systems. Validate every runway area, direction, alert type, and timing away from live traffic.

![Beta 5 Alerts page showing active alert types, Normal/LVP timing, and runway-pair configuration](assets/screenshots/control-center-alerts.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area. The shown runway pairs, enabled alerts, and timing values are offline-preview/sample state, not packaged operational defaults or operational recommendations.*

## Configure an airport

Select the correct airport and profile as described in [[Airport, Profile, and Mode|Runtime-Airport-Profile-and-Mode]], then configure the profile in [[Control Center: Alerts|Control-Center-Alerts]]. Check the active alert types, both **NORMAL** and **LVP** timing sets, the deliberate **Visibility** choice, and every runway pair's **ARR**, **DEP**, and **CLOSED** state. Exercise representative movements and conflict geometries in a safe session.

The runway controls include **All ARR**, **All DEP**, **Open all**, **Add runway pair**, and per-row delete.

If a profile has no explicitly configured runway rows, Beta 5 follows EuroScope's current runway activity for compatibility. Explicit rows are easier to audit; in either case, confirm the effective runway state after sector or airport changes.

## Arrival countdown timing

The **Conflict timing** editor shows five values for Normal and five for LVP, with these UI labels:

- **Stage 1**
- **Stage 2**
- **Stage 3**
- **Stage 4**
- **Alert**

These values are seconds used to build predicted runway-entry countdown bins for the runway arrival list. Despite the labels, they are **not five sequential alert-severity stages**. The runtime sorts the five numbers from highest to lowest and places a qualifying approaching arrival in the matching countdown row.

~~~mermaid
flowchart TD
    T[Predicted runway-entry time] --> V[Choose Normal or LVP values]
    V --> B[Sort values and select matching countdown bin]
    B --> L[Show callsign in runway arrival countdown list]
    C[Runway occupancy and approach-conflict logic] --> A{Conflict color state}
    A --> N[No alert]
    A --> S1[Stage One]
    A --> S2[Stage Two]
    S1 --> H[Color target and matching countdown row if present]
    S2 --> H
~~~

Actual runway-conflict highlighting has three states: no alert, Stage One, and Stage Two. That conflict logic can color a target and its countdown row; it is separate from the five configurable countdown-bin values. Movement alerts such as **NO TAXI** and **RWY CLSD** are another separate layer.

Do not copy sample countdown values blindly. Tune and validate them against the airport geometry and local operating method.

## Movement-alert reference

| Alert | Beta 5 trigger summary | Presentation class |
| --- | --- | --- |
| **NO PUSH** | Reversing movement above 2 kt without Push/Taxi/Line Up authorization; requires a reliable track/heading comparison | Caution |
| **NO TAXI** | Forward movement above 5 kt without Taxi/Departure/Line Up authorization; requires reliable track | Caution |
| **NO TKOF** | More than 35 kt on a runway without Departure authorization | Warning |
| **STAT RPA** | Departure-authorized aircraft remains stationary after the 25-second clearance/readback grace period | Warning |
| **RWY INC** | Aircraft is on a runway without Departure or Line Up authorization | Warning |
| **RWY TYPE** | Movement above 3 kt on a runway where EuroScope reports either end as arrival-only | Caution |
| **RWY CLSD** | Movement above 3 kt where EuroScope reports both ends of the runway pair closed | Warning |
| **HIGH SPD** | Non-departure movement off runway above 35 kt in Normal or 25 kt in LVP | Caution |
| **EMERG** | Reported squawk <code>7700</code> | Warning |

The table summarizes implementation behavior, not clearance authority. Every movement alert first requires a correlated flight plan and a valid target position. Ground-state accuracy matters: an incorrect status can suppress an expected alert or produce one that is operationally inappropriate.

**RWY TYPE** and **RWY CLSD** use EuroScope's current per-end runway activity, not the profile row's ARR or CLOSED checkboxes. The profile runway flags separately configure conflict prediction and presentation. When several movement conditions are true, Beta 5 retains only the first match in its fixed evaluation order: RWY CLSD, RWY TYPE, RWY INC, STAT RPA, NO PUSH, HIGH SPD, NO TKOF, NO TAXI, then EMERG. Therefore a higher row can mask a lower one, including EMERG; validate combined cases as well as isolated triggers.

## Color and label behavior

RIMCAS profile colors are edited under **Display** -> **Colors** -> **RIMCAS**; see [[Control Center: Display — Colors|Control-Center-Display-Colors]]. The profile stores Stage One/Stage Two colors plus caution/warning text and background colors for movement-alert bands. An **EMERG** target uses the fixed red emergency target presentation and the warning-class alert band.

Keep warning text and target presentation legible against:

- both AVISO Night and Day backgrounds;
- normal and detailed tags;
- main and SRW views;
- selected and deconflicted tag positions.

## Display modes do not disable safety processing

Beta 5 modes can omit an airborne target from the main AVISO display and radar insets when it exceeds **Max altitude (ft)** or **Max speed (kt)**.

RIMCAS continues processing that target. Do not diagnose an alert as stale solely because the target is hidden by a presentation mode.

## Pre-session verification

- [ ] Active ICAO is correct.
- [ ] AVISO runway areas align with the airport.
- [ ] Active profile is correct.
- [ ] Every intended runway pair exists.
- [ ] ARR, DEP, and CLOSED flags match the current operation.
- [ ] **Visibility** is set to Normal or LVP deliberately.
- [ ] Normal and LVP timing values were validated locally.
- [ ] Required alert types are active.
- [ ] RIMCAS colors are legible in Night and Day.
- [ ] Test movements produce and clear expected alerts.

## If an alert looks wrong

Check in this order:

1. Active airport and AVISO file.
2. Runway-pair spelling and geometry.
3. ARR/DEP/CLOSED flags and Normal/LVP selection.
4. Aircraft correlation, position freshness, reported speed, and ground status.
5. Active profile's alert types, timing, and colors.
6. A <code>.smr diagnostics</code> report if the configuration still appears correct.

## Related pages

- [[Control Center: Alerts|Control-Center-Alerts]]
- [[AVISO]]
- [[Profiles and Display|Profiles-and-Display]]
- [[Targets, Tags, and Rules|Targets-Tags-and-Rules]]
