# RIMCAS

RIMCAS provides advisory runway-conflict prediction and movement-state alerts using the active airport, AVISO runway geometry, target state, and EuroScope runway context.

> [!WARNING]
> vSMR RIMCAS does not replace controller observation, local procedures, or a validated operational safety system. Test every airport configuration away from live traffic.

![Alerts editor showing alert types, timing, visibility, and runway pairs](assets/screenshots/control-center-alerts.png)

## Configure an airport

Open [Control Center — Alerts](Control-Center-Alerts), then:

1. Select the intended alert types.
2. Review both **NORMAL** and **LVP** timing values.
3. Set **Visibility** deliberately.
4. Add each runway pair and check its **ARR**, **DEP**, and **CLOSED** state.
5. Test representative movements and conflicts.

The runway tools include **All ARR**, **All DEP**, **Open all**, **Add runway pair**, and per-row deletion. If no runway rows are explicitly configured, Beta 5 follows EuroScope's current runway activity for compatibility. Explicit rows are easier to audit.

Runway geometry comes from the active AVISO document. If a conflict appears in the wrong place, verify the airport and geometry before changing timing values.

## Understand the five timing values

The timing editor labels its five values **Stage 1**, **Stage 2**, **Stage 3**, **Stage 4**, and **Alert**. They are countdown-bin thresholds for the runway arrival list—not five severity stages.

~~~mermaid
flowchart LR
    T[Predicted runway-entry time] --> V[Normal or LVP values]
    V --> B[Sort five thresholds]
    B --> L[Place callsign in countdown row]
    C[Conflict prediction] --> A[No alert / Stage One / Stage Two]
~~~

The actual conflict highlight has three states: no alert, Stage One, and Stage Two. It may color both the target and its countdown row. Movement alerts such as **NO TAXI** and **RWY CLSD** are a separate layer.

Do not copy sample timing values blindly. Validate them against the airport geometry and local operating method.

## Movement alerts

| Alert | Trigger summary | Class |
| --- | --- | --- |
| **NO PUSH** | Reversing above 2 kt without Push, Taxi, or Line Up status | Caution |
| **NO TAXI** | Forward movement above 5 kt without Taxi, Departure, or Line Up status | Caution |
| **NO TKOF** | Above 35 kt on a runway without Departure status | Warning |
| **STAT RPA** | Departure-authorized aircraft remains stationary after the 25-second grace period | Warning |
| **RWY INC** | Aircraft is on a runway without Departure or Line Up status | Warning |
| **RWY TYPE** | Movement above 3 kt on a runway whose ends are reported arrival-only | Caution |
| **RWY CLSD** | Movement above 3 kt where both runway ends are reported closed | Warning |
| **HIGH SPD** | Non-departure movement off runway above 35 kt, or 25 kt in LVP | Caution |
| **EMERG** | Squawk `7700` | Warning |

These are implementation summaries, not clearance authority. A movement alert requires a correlated flight plan and a valid target position. Incorrect ground status can suppress an expected alert or create an inappropriate one.

**RWY TYPE** and **RWY CLSD** use EuroScope's live per-end runway activity. The profile's ARR/DEP/CLOSED rows separately configure conflict prediction and presentation.

When several movement conditions are true, Beta 5 keeps the first match in this order: RWY CLSD, RWY TYPE, RWY INC, STAT RPA, NO PUSH, HIGH SPD, NO TKOF, NO TAXI, EMERG. A higher item can therefore mask a lower one.

## Colors and display modes

Edit Stage One, Stage Two, caution, and warning colors under **Control Center -> Display -> Colors -> RIMCAS**. Check their legibility against both AVISO palettes, normal and detailed tags, and main/SRW views. An EMERG target uses the fixed red emergency presentation and warning-class band.

A mode can hide an airborne target from the main display or insets because of altitude or speed limits. RIMCAS still processes that target; a hidden target does not prove that an alert is stale.

## If an alert looks wrong

Check, in order:

1. Active airport and AVISO document.
2. Runway-pair spelling and geometry.
3. ARR/DEP/CLOSED flags and Normal/LVP selection.
4. Aircraft correlation, position freshness, speed, and ground status.
5. Active profile's alert types, timing, and colors.
6. A `.smr diagnostics` report if the configuration still appears correct.

See [[Control Center — AVISO|Control-Center-AVISO]] for map geometry, [[Control Center — Alerts|Control-Center-Alerts]] for alert configuration, and [[Control Center — Profiles|Control-Center-Profiles]] for profile activation.
