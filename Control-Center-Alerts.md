# Control Center — Alerts

**Control Center:** [Overview](Control-Center) · [Display](Control-Center-Display) · [AVISO](Control-Center-AVISO) · **Alerts** · [Groups](Control-Center-Groups) · [Modes](Control-Center-Modes) · [Profiles](Control-Center-Profiles) · [Settings](Control-Center-Settings)

The **Alerts** page configures RIMCAS for the active profile: enabled alert types, Normal and LVP timing bins, visibility, and runway pairs. For operational behavior and alert meanings, see [RIMCAS](RIMCAS).

![Alerts editor showing alert types, timing, visibility, and runway pairs](assets/screenshots/control-center-alerts.png)

> [!WARNING]
> RIMCAS does not replace controller observation, local procedures, or a validated operational safety system. Test every airport configuration away from live traffic.

## Configure an airport

1. Select the intended alert types.
2. Review both **NORMAL** and **LVP** timing values.
3. Set **Visibility** deliberately.
4. Add each runway pair and check its **ARR**, **DEP**, and **CLOSED** state.
5. Test representative movements and conflicts.

The runway tools include **All ARR**, **All DEP**, **Open all**, **Add runway pair**, and per-row deletion. If no rows are explicitly configured, Beta 5 follows EuroScope's current runway activity for compatibility. Explicit rows are easier to audit.

Runway geometry comes from the active [AVISO document](Control-Center-AVISO). If a conflict appears in the wrong place, verify the Runtime Menu airport and geometry before changing timing values.

## Timing values

The five values labelled **Stage 1**, **Stage 2**, **Stage 3**, **Stage 4**, and **Alert** are countdown-bin thresholds for the runway arrival list—not five alert severities.

The conflict highlight has three states: no alert, Stage One, and Stage Two. Movement alerts such as **NO TAXI** and **RWY CLSD** are separate. Do not copy sample timing values blindly; validate them against airport geometry and local procedures.

## Presentation and scope

Edit Stage One, Stage Two, caution, and warning colors under [Display → Colors](Control-Center-Display#colors). Check their legibility against both AVISO palettes, normal and detailed tags, and main/SRW views.

The Alerts page always edits the active profile, even when another row is merely selected on [Profiles](Control-Center-Profiles). A mode can filter a target from the main display or insets, but RIMCAS continues processing it.

## Related pages

- [RIMCAS](RIMCAS) lists movement alerts and troubleshooting checks.
- [Control Center — AVISO](Control-Center-AVISO) supplies runway geometry.
- [Control Center — Display](Control-Center-Display#colors) controls alert colors.
- [Control Center — Profiles](Control-Center-Profiles) explains active versus selected profiles.
