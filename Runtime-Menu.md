# Runtime Menu

The Runtime Menu is the compact control rail drawn by vSMR inside the EuroScope radar display. Use it for immediate operational choices; use the [Control Center](Control-Center) to define profiles, modes, map content, presentation, and alerts.

<table>
<tr>
<td width="50" valign="center">

<img src="assets/screenshots/runtime-menu.png" alt="Runtime Menu" width="140">

</td>
<td valign="top">

| Control | Immediate action |
| --- | --- |
| **Striped handle** | Left-drag to move; right-click to minimize or expand |
| **Airport ICAO** | Edit this radar screen's active airport |
| **Mode** | Select a display mode from the active profile |
| **Groups** | Show or hide AVISO groups for this screen and session |
| **Insets** | Operate AVISO, SRW 1, Weather, Timer, and their presets |
| **Profile** | Select the complete presentation and behavior definition |
| **CPDLC / PDC** | Operate Hoppie CPDLC and the separate PDC-reminder path |
| **Open Control Center** | Open or raise this screen's configuration window |

</td>
</tr>
</table>

Select a popup button again to close it, select another to switch popup, or use the header **x**. Moving the rail or selecting another EuroScope screen object also closes the popup. The rail position and minimized state are saved in this radar screen's ASR.

## Airport

Select the airport text and enter the exact four-letter ICAO. vSMR trims the entry and converts it to uppercase; a blank entry is ignored. The field itself does not reject every malformed value, so verify it rather than inferring the airport from the map.

Changing airport saves the outgoing live inset state, then loads the new airport's AVISO, groups, weather, runway/RIMCAS context, and airport-keyed inset state or default preset. It does not change the profile or mode. The airport belongs to this radar screen and is saved in its ASR.

> [!WARNING]
> Automatic PDC reminders require every open vSMR radar screen to agree on one valid four-letter airport. A different or invalid airport on one screen makes **Run** and **Check now** unavailable.

## Mode

<table>
<tr>
<td width="200" valign="top">

<img src="assets/screenshots/runtime-menu-modes.png"
     alt="Modes"
     width="240">

</td>
<td valign="top">

The <strong>Mode</strong> popup lists modes in the active profile. The active row is highlighted.

Selecting a row saves that profile's active mode, reloads every open radar using the same Profiles source, refreshes the Control Center, and closes the popup. A mode controls requirements, visible statuses, airborne limits, and whether structured rules apply; it does not change airport or insets.

See <a href="Profiles-Modes-and-Settings">Profiles, Modes and Settings</a>.

</td>
</tr>
</table>

## Groups

<table>
<tr>
<td width="200" valign="top">

<img src="assets/screenshots/runtime-menu-groups.png"
     alt="Groups"
     width="240">

</td>
<td valign="top">

The <strong>Groups</strong> popup lists the active airport's AVISO groups in their configured order.

One toggle affects both the main AVISO map and this radar's AVISO inset.

It is a <strong>per-radar, current-session</strong> choice: it is not saved to the ASR or AVISO file and is not sent to another radar screen.

Define names, order, and text/line/area membership through <a href="AVISO-and-Groups">AVISO and Groups</a>.

</td>
</tr>
</table>

## Insets and presets

<table>
<tr>
<td width="200" valign="top">

<img src="assets/screenshots/runtime-menu-insets.png"
     alt="Insets popup"
     width="240">

</td>
<td valign="top">

The <strong>Insets</strong> popup controls <strong>AVISO</strong>, <strong>SRW 1</strong>, <strong>Weather</strong>, and <strong>Timer</strong>.

Select the eye beside an inset to show or hide it. <strong>Reset</strong> restores that window's placement and view while preserving its visibility.

The four dots on the rail represent the four inset windows. A bright dot means that inset is visible.

Selecting a preset loads its saved arrangement immediately. Presets belong to the active airport and are shared through the selected Profiles source.

The selected preset and live inset layout belong to the current radar screen's ASR. A saved preset can retain that state, while **No preset** clears it.

See <a href="Insets">Insets</a> for moving, resizing, snapping, and using each window.

</td>
</tr>
</table>

> [!IMPORTANT]
> Timer **Reset**, hiding Timer, and **No preset** do not cancel a running countdown. Presets do not store countdown values. Operate or cancel a countdown inside the Timer window.

## Profile

<table>
<tr>
<td width="200" valign="top">

<img src="assets/screenshots/runtime-menu-profile.png"
     alt="Profile popup"
     width="240">

</td>
<td valign="top">

The <strong>Profile</strong> popup lists the available profiles. The active profile is highlighted.

Selecting one changes the complete presentation: colors, target symbols, trails, tags, rules, RIMCAS settings, and modes. It does not change the airport or the current inset layout.

Manage profiles through <a href="Profiles-Modes-and-Settings">Profiles, Modes and Settings</a>.

</td>
</tr>
</table>

> [!NOTE]
> A profile change reloads every open vSMR screen using the same Profiles file. Coordinate the change when several displays share it.

## CPDLC / PDC

<table>
<tr>
<td width="200" valign="top">

<img src="assets/screenshots/runtime-menu-datalink.png"
     alt="CPDLC and PDC popup"
     width="240">

</td>
<td valign="top">

The <strong>CPDLC / PDC</strong> popup connects vSMR to Hoppie and controls automatic PDC reminders.

The header dot is green while Hoppie is connected and red while disconnected or connecting.

Login details and reminder timing are saved. The connection and reminder runner always start stopped after the plug-in reloads.

See <a href="Datalink">Datalink</a> for the aircraft menu, PDC composer, VACDM requirements, and reminder eligibility.

</td>
</tr>
</table>

| Control | State and action |
| --- | --- |
| **Login** | Set or display the Hoppie login callsign |
| **Password** | Set or change the protected Hoppie code |
| **Poll** | Request messages once while connected |
| Connection | **Connect**, **Cancel** while connecting, or **Disconnect** when connected |

Login and Password cannot be edited while connecting or connected. The Hoppie code is protected with Windows DPAPI; never expose it in a screenshot or log.

### PDC reminders

Use **Delay** to choose how long an aircraft must remain eligible and **Cooldown** to limit repeated manual checks. **Run** starts automatic checks; **Stop** clears automatic tracking and reminders still queued by that mode.

> [!WARNING]
> **Check now is not a dry run.** It immediately scans and can queue messages for every eligible callsign. It bypasses Delay but still applies cooldown and the other safety checks.

PDC reminders require a controller connection, one agreed active airport, current VACDM data, and a valid `.cdm` alias. They post EuroScope `.msg` commands and do not require a Hoppie connection.

## Open Control Center

Open Control Center closes the current popup and opens or raises the configuration window on its last page.

Use the Control Center to edit reusable Display, AVISO, Alerts, Groups, Modes, Profiles, and data-source settings.

Operational inset presets and CPDLC controls remain in the Runtime Menu.

See <a href="Control-Center">Control Center</a>.
