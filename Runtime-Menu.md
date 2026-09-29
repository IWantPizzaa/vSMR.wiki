# Runtime Menu

The native Runtime Menu is the compact control rail inside the EuroScope radar display. Use it for immediate choices; use the [Control Center](Control-Center) for reusable configuration.

| Control | Purpose |
| --- | --- |
| Airport ICAO | Set this radar screen's active airport; right-click for recent airports |
| Mode | Select a display mode in the active profile |
| Groups | Show/hide the active airport's AVISO groups for this screen's session |
| Insets | Operate AVISO, SRW 1, Weather, Timer and airport presets |
| Profile | Select this radar screen's active profile |
| vSID / CPDLC | Open the separate vSID and CPDLC panels together |
| Open Control Center | Open or raise the configuration window |

Select the same rail button again to close its popup, or another button to switch. **Runtime popups no longer have header close buttons.** Moving the rail or selecting another EuroScope screen object also closes the popup. Rail placement and minimized state are saved in the ASR.

Resolution presets do not resize this menu.

## Airport

Select the ICAO text and enter the intended four-letter airport. Right-click the field for up to **five recently opened airports**, kept for this screen's current session.

Changing airport saves the outgoing live inset state and loads the new airport's map, groups, weather, runway/RIMCAS context and airport-keyed inset arrangement. It does not select another profile. The active airport belongs to this screen and is saved with its ASR.

## Mode

The Mode popup lists the active profile's modes. A choice changes presentation requirements, visible statuses, airborne limits and whether structured color rules apply.

Mode definitions and their active-mode choice are stored in the shared profile configuration. Reloading that source preserves each ASR's own active-profile selection; do not confuse independent profile selection with independent copies of profile definitions.

See [Modes](Control-Center-Modes).

## Groups

Groups appear in their configured order. A toggle affects both the main AVISO and this screen's AVISO inset.

This visibility choice is per-radar and session-only; it does not rewrite the GeoJSON or another screen's visibility. Names and membership are configured under [Groups](Control-Center-Groups). Only groups actually present in the selected map are offered.

## Insets and presets

Use the eye controls to show/hide AVISO, SRW 1, Weather and Timer. The rail dots indicate visible insets. Reset restores an inset's placement/view while preserving its visibility.

Presets belong to the active airport and are stored in the Profiles source. Save current records an arrangement; load it to verify the result. The selected preset and live inset state belong to the radar screen's ASR. **No preset** clears the active preset/linked-view state and hides the insets.

Linked movement is a saved preset property. The native popup has no separate Linked movement switch.

> Hiding Timer, resetting its window, or selecting No preset does not cancel a countdown. Right-click the timer cell to clear it.

See [Insets](Insets).

## Profile

A profile supplies symbols, trails, tags, colors, rules, modes and alert settings. Selecting it does not change the airport or live inset arrangement.

**Only this radar screen changes its active profile.** Other ASRs retain their choices. Save the ASR to preserve the selection. Editing a shared profile definition can still affect other screens using that definition.

See [Profiles](Control-Center-Profiles).

## vSID / CPDLC

One rail button opens two separate panels, each with its own connection state in the title.

The vSID panel provides supported configuration, status, synchronization and reload actions. The Auto mode button and status row have been removed; vSID's underlying automatic SID assignment is unaffected. State comes from the provider; an older provider without the required snapshot can show Unknown. Paris selections are manual and are explained in [Paris vSID Configuration](Paris-vSID-Configuration).

The CPDLC panel provides Login, Password, Poll and Connect/Cancel/Disconnect. Credentials are saved, but the Hoppie connection starts disconnected when the plug-in loads. Login and Password are not editable while connecting/connected. The code is protected with Windows DPAPI; do not include it in screenshots or reports.

**There are no Delay, Cooldown, Run/Stop or Check now reminder controls.** See [Datalink](Datalink) for manual aircraft messages and PDC composition.

## Open Control Center

This closes the popup and opens or raises the configuration window. Operational inset presets and integration connection controls remain in the Runtime Menu.
