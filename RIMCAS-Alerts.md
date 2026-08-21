# RIMCAS alerts

RIMCAS uses configured runway geometry and aircraft movement/status to produce runway and movement alerts. Configure it under **Control Center → Alerts**.

> [!WARNING]
> RIMCAS configuration is operationally significant. Verify runway geometry, monitored directions, alert types, timing, and colors for the active airport before relying on it.

## Enable RIMCAS and alert types

Open **Alerts → Active alerts**.

- **Enabled:** turns vSMR RIMCAS processing on or off.
- **Label only:** limits the visual alert treatment to the label when appropriate.
- **Red emergency symbol:** uses the emergency target treatment configured by the profile.
- **All / None:** quickly enable or disable every alert type before refining the selection.

Available alert labels are:

| Label | Meaning |
| --- | --- |
| `NO PUSH` | Pushback not authorized |
| `NO TAXI` | Taxi movement not authorized |
| `NO TKOF` | Takeoff not authorized |
| `STAT RPA` | Stationary runway protected-area alert |
| `RWY INC` | Runway incursion |
| `RWY TYPE` | Runway use or aircraft-type mismatch |
| `RWY CLSD` | Movement on a closed runway |
| `HIGH SPD` | High-speed movement |
| `EMERG` | Emergency squawk or emergency state |

Disable only alerts that local procedures explicitly do not require.

## Configure runway monitoring

Open **Alerts → RIMCAS runways**.

1. Select **Normal** or **Low visibility (LVP)** visibility configuration.
2. Add the reciprocal runway pair if it is missing.
3. Enable **ARR** for directions monitored for arrivals.
4. Enable **DEP** for directions monitored for departures.
5. Mark the runway **Closed** when movement must raise the closed-runway alert.
6. Press the global **Save** button.

The toolbar can select all arrivals, all departures, or open all configured runway pairs. An intentionally empty list remains empty after reload.

These choices configure vSMR monitoring only. They do not modify EuroScope's separate **Active Airports/Runways** dialog, because the EuroScope plug-in API exposes that state read-only.

After that EuroScope dialog is accepted with OK, vSMR reloads ARR/DEP activity for conditional sector maps, weather components, the main view, and insets.

## Configure timing

Open **Alerts → Timing**.

- Set the conflict-countdown stages for normal conditions.
- Set the separate LVP countdown stages.
- Set the stage-two speed threshold in knots.

The profile data supports a five-step sequence, commonly ending at zero. Use local validated values rather than assuming the bundled example is correct for every airport.

## Configure appearance

Open **Alerts → Appearance** and set:

- aircraft stage-one color
- aircraft stage-two color
- caution-label text and background colors
- warning-label text and background colors

Test contrast on the actual map and monitor. RIMCAS colors are part of the active profile.

## Ground-status effects

The selected vSMR ground status affects authorization alerts:

- `LNUP` authorizes runway entry and taxi movement, suppressing `RWY INC` and `NO TAXI` for that situation.
- `LNUP` does **not** authorize takeoff, so `NO TKOF` remains possible.
- Change the aircraft to `DEPA` when takeoff is authorized.

When an aircraft newly enters `DEPA`, `STAT RPA` has a 25-second grace period before a stationary aircraft can trigger it. Other RIMCAS alerts remain active during that interval. Leaving and later re-entering `DEPA` starts a new grace period.

## Runtime commands

```text
.smr draw
```

Toggles RIMCAS runway-area drawing. Use this to verify that the configured protected areas match the airport map.

```text
.smr status
```

Prints the current RIMCAS runway states.

## Validation checklist

- The correct active airport is selected.
- All reciprocal runway identifiers are correct.
- ARR, DEP, and Closed flags match the intended configuration.
- Normal and LVP visibility are both reviewed.
- Runway-area drawing aligns with the surface map.
- Alert types and countdowns match local procedures.
- Stage-one/stage-two colors are legible.
- Line Up and Departure status behavior has been tested.

If alerts are unexpected, use `.smr draw`, `.smr status`, and `.smr diagnostics`, then check [[Troubleshooting]].
