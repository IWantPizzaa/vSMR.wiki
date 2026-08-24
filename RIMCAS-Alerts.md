# RIMCAS alerts

RIMCAS uses configured runway geometry, EuroScope runway activity, aircraft movement, and vSMR ground status to produce runway and movement alerts. Beta.4 consolidates its configuration on the single **Control Center → Alerts** page.

> [!WARNING]
> RIMCAS is an aid, not a replacement for controller observation or local procedures. Verify the active airport, runway geometry, activity, alert types, and timings before relying on it.

## What is always active

RIMCAS processing, label-only alert presentation where applicable, and red emergency-symbol behavior are always enabled. The old **Enabled**, **Label only**, and **Red emergency symbol** settings were removed.

Alert colors are not duplicated on the Alerts page. Edit aircraft stages and caution/warning label colors under **Display → Colors → RIMCAS**.

## Active alert types

Click an alert card to enable or disable that individual type. There are no All/None shortcuts.

| Label | Meaning |
| --- | --- |
| `NO PUSH` | Reverse movement without Push, Taxi, or Line Up authorization |
| `NO TAXI` | Forward movement without Taxi, Line Up, or Departure authorization |
| `NO TKOF` | High-speed runway movement without Departure authorization |
| `STAT RPA` | A stationary aircraft still in Departure status after the grace period |
| `RWY INC` | An aircraft on a runway without Line Up or Departure authorization |
| `RWY TYPE` | Movement on a runway direction configured for arrivals |
| `RWY CLSD` | Movement on a closed runway pair |
| `HIGH SPD` | Excessive off-runway ground speed outside Departure status |
| `EMERG` | Emergency squawk `7700` |

Disabled types are stored in the profile's inactive-alert list. Changes autosave and no longer jump back to the previous live selection.

## RIMCAS runways

Each row represents a reciprocal pair such as `09L / 27R` and contains:

- **ARR:** monitor the relevant direction for arrivals.
- **DEP:** monitor the relevant direction for departures.
- **Closed:** treat the pair as closed.

Use **All ARR**, **All DEP**, or **Open all** for bulk changes. The `+` button adds a reciprocal runway pair; `x` removes a row.

### EuroScope runway inheritance

EuroScope's **Active Airports/Runways** dialog remains authoritative for sector runway activity because the plug-in API exposes it read-only. vSMR does not change that dialog.

When a profile has no configured runway rows—or contains the empty runway list left by an older editor—the Alerts page inherits the current EuroScope runway choices instead of showing an empty table. Editing and autosaving the table stores explicit rows for that profile. Removing every row returns the profile to inherited EuroScope runway monitoring after reload.

After the EuroScope dialog is accepted with **OK**, vSMR immediately refreshes ARR/DEP activity for RIMCAS, conditional maps, weather, the main radar, and insets. If exactly one airport is active and the current vSMR airport is no longer active, vSMR can adopt that airport; choose the airport from each Runtime Menu when the selection is ambiguous.

## Visibility and conflict timing

Choose **Normal** or **Low visibility (LVP)**. Each visibility mode has a five-value countdown:

- Stage 1
- Stage 2
- Stage 3
- Stage 4
- Alert

The bundled fallbacks are `60, 45, 30, 15, 0` for Normal and `120, 90, 60, 30, 0` for LVP. Use locally validated values rather than assuming those defaults suit every airport.

The old Stage-two speed field was removed. The current movement thresholds are part of RIMCAS behavior, not an editable profile option.

## Ground-status effects

Ground status controls movement authorization:

- `LNUP` authorizes runway entry and taxi movement, suppressing `RWY INC` and `NO TAXI` for that situation.
- `LNUP` does not authorize takeoff, so `NO TKOF` can still activate.
- Change the aircraft to `DEPA` when takeoff is authorized.

When an aircraft newly enters `DEPA`, `STAT RPA` waits 25 seconds before a stationary aircraft can trigger it. This allows time for the pilot's readback and initial movement. Other RIMCAS alerts remain active during that grace period. Leaving and later re-entering `DEPA` starts a fresh grace period.

## Runtime checks

```text
.smr draw
```

Toggles the protected runway-area overlay. Use it to verify that the RIMCAS geometry matches the airport map.

```text
.smr status
```

Prints the current runway states (`ARR`, `DEP`, `BOTH`, or `CLSD`).

## Validation checklist

- The intended active airport is selected.
- Protected runway geometry aligns with the AVISO.
- Reciprocal runway identifiers are correct.
- ARR, DEP, and Closed flags match local operations.
- Normal and LVP visibility and countdowns are reviewed.
- Every required alert type is active.
- RIMCAS colors are legible against both AVISO palettes.
- Line Up and Departure behavior has been tested.

If behavior is unexpected, use `.smr draw`, `.smr status`, and `.smr diagnostics`, then see [[Troubleshooting]].
