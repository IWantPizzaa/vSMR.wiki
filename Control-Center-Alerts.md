# Control Center: Alerts

Alerts configures the active profile's RIMCAS alert types, arrival-countdown timing, visibility regime, and monitored runway pairs.

> [!WARNING]
> vSMR RIMCAS is advisory. Validate airport geometry, runway state, alert types, and timing away from live traffic; this page does not replace local procedures or controller observation.

![Beta 5 Alerts page](assets/screenshots/control-center-alerts.png)

*Orientation view. The enabled alerts, runway pairs, and timing values are sample state, not an operational recommendation.*

## Active alert types

![The nine RIMCAS alert-type toggles](assets/screenshots/details/alerts-types.png)

A checked card is active; clearing it adds that type to the profile's inactive-alert list.

| Toggle | Alert family |
| --- | --- |
| **NO PUSH** | Unauthorized reversing movement condition |
| **NO TAXI** | Unauthorized forward movement condition |
| **NO TKOF** | High-speed runway movement without Departure authorization |
| **STAT RPA** | Departure-authorized aircraft stationary beyond its grace period |
| **RWY INC** | Runway occupancy without Departure or Line Up authorization |
| **RWY TYPE** | Movement on an arrival-only runway context |
| **RWY CLSD** | Movement on a runway pair reported closed by EuroScope |
| **HIGH SPD** | Excessive non-departure ground movement |
| **EMERG** | Emergency squawk presentation |

See [[RIMCAS]] for exact trigger prerequisites, evaluation order, and caution/warning presentation.

## Conflict timing

![Normal and LVP arrival-countdown timing](assets/screenshots/details/alerts-timing.png)

**Normal** and **LVP** each contain non-negative integer values named **Stage 1**, **Stage 2**, **Stage 3**, **Stage 4**, and **Alert**.

Despite those labels, these five values are not five alert-severity stages. The runtime sorts them from highest to lowest and uses them as predicted runway-entry countdown bins. Actual conflict highlighting separately has no alert, Stage One, and Stage Two states.

```mermaid
flowchart LR
    V[Normal or LVP values] --> S[Sort five seconds values]
    S --> B[Select predicted-entry countdown bin]
    C[Runway conflict logic] --> H[No alert / Stage One / Stage Two]
    B -. separate from .-> H
```

## Visibility and runway pairs

| Close-up | Control behavior |
| --- | --- |
| ![Visibility and bulk runway actions](assets/screenshots/details/alerts-runway-tools.png) | **Visibility** offers **Normal** or **Low visibility (LVP)**. **All ARR** checks ARR on every row; **All DEP** checks DEP on every row; neither button toggles rows off. **Open all** clears every CLOSED box. **+** adds a pair. |
| ![Runway-pair table](assets/screenshots/details/alerts-runway-table.png) | The runway-pair name is editable. **ARR**, **DEP**, and **CLOSED** are independent per row. **×** removes the row immediately, without a second confirmation. |

The Add action asks for a pair such as `09L / 27R`, uppercases it, normalizes slash spacing, and rejects invalid or duplicate values. A new row begins with ARR and DEP checked and CLOSED clear.

These profile runway flags configure conflict prediction and presentation. **RWY TYPE** and **RWY CLSD** movement alerts use EuroScope's current per-end runway activity; do not treat the profile checkboxes as a replacement for that live state.

If the profile has no explicitly configured runway rows, Beta 5 follows EuroScope's current runway activity for compatibility.

## Scope and saving

Every change on this page updates the active profile and the current RIMCAS runtime state, then autosaves to the Profiles source. Changing the row selected on the Profiles page is not enough; activate the intended profile first.

## Safe exercise

1. Confirm active airport, profile, and AVISO runway geometry.
2. Add or review every intended pair and direction.
3. Set Normal/LVP deliberately; do not copy sample seconds blindly.
4. Exercise each required alert with representative correlated targets.
5. Check combined conditions as well as isolated triggers.

## Related pages

- [[RIMCAS]]
- [[AVISO — Geometry|Control-Center-AVISO-Geometry]]
- [[Modes|Control-Center-Modes]]
- [[Profiles|Control-Center-Profiles]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]

