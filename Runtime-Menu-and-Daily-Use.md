# Runtime menu and daily use

The Runtime Menu is the compact native control rail on each vSMR radar screen. It is intended for operational changes during a session; use the Control Center to edit profiles, display modes, AVISO data, groups, alerts, and settings.

## Runtime Menu controls

The airport button appears at the top. The six buttons below it open:

- **Mode**
- **Groups**
- **Insets**
- **Profile**
- **CPDLC / PDC**
- **Control Center**

The menu position, minimized state, active airport, and inset state are stored with the EuroScope ASR.

### Move or collapse the menu

- Drag the striped top handle to move the menu.
- Right-click the handle to collapse the menu to the handle only.
- Right-click the collapsed handle to restore it.

## Active airport

Click the airport button and enter the airport ICAO in uppercase or lowercase. Changing it switches the radar to that airport's AVISO, weather, runway context, and airport-scoped inset state.

When EuroScope's **Active Airports/Runways** dialog is accepted, vSMR refreshes its runway activity. If exactly one airport is active and the current vSMR airport is no longer active, vSMR can adopt that unambiguous airport automatically. Select the required airport manually when several airports are active.

## Profiles and modes

The **Profile** and **Mode** popups show the active choice and apply a selection immediately. Profile and mode activation are shared by radar screens using the same profile file.

- A **profile** owns colors, symbols, trails, tags, rules, display modes, and RIMCAS configuration.
- A **mode** applies a set of traffic-visibility and operational requirements within that profile.

If the Control Center is still autosaving an edit, allow it to finish or use Revert before switching profiles. See [[Profiles and display modes|Profiles-and-Display-Modes]].

## AVISO groups

The **Groups** popup uses an eye indicator for every group. Clicking a row toggles that group's runtime visibility in the main AVISO and AVISO inset immediately.

This is a session view change. Edit the group definition or its default visibility on the Control Center **Groups** page. See [[AVISO maps and groups|AVISO-Maps-and-Groups]].

## Insets and presets

The **Insets** popup controls:

- AVISO
- SRW 1
- Weather/METAR
- Timer

Each inset has a visibility toggle and reset action. The same popup can load, capture, update, rename, duplicate, set as default, reload, or delete airport-specific inset presets. **Linked movement** makes compatible preset viewports move together.

Closing an inset with its title-bar `x` hides it without deleting its saved airport state. See [[Insets and presets|Insets-and-Presets]].

## CPDLC / PDC popup

The compact **CPDLC / PDC** popup contains the live datalink controls. Its title has a red or green connection indicator.

- **Login** edits the Hoppie logon callsign.
- **Password** opens the protected credentials dialog.
- **Poll** requests Hoppie messages while connected.
- **Connect**, **Cancel**, or **Disconnect** controls the current connection.
- The **Delay** and **Cooldown** rows can be adjusted with `-`/`+` or by clicking the value and typing minutes. They are locked while automatic reminders are running.
- **Check now** runs one PDC-reminder eligibility scan.
- **Run** starts automatic reminders; **Stop** stops them.

Login and password cannot be edited while a connection or connection attempt is active. Automatic reminders always start stopped when vSMR loads. See [[CPDLC and PDC|CPDLC-and-PDC]].

## Working with aircraft tags

vSMR draws the normal or detailed definition selected by the active profile. Tags can be dragged. With **Auto deconfliction** enabled, vSMR can reposition them to reduce overlap.

Supported tag cells invoke their EuroScope or vSMR action when clicked. These include callsign, communications, handoff, flight-plan data, runway/SID, clearance, scratchpad, ground status, and holding point. Right-clicking a tag in SRW 1 opens EuroScope's Assume/Handoff list.

### Change ground status

Open the vSMR ground-status menu by:

- left-clicking a callsign or ground-status cell, or
- right-clicking the ground-status cell.

Departures offer:

`No Status` → `Startup` → `Push` → `Taxi` → `Line Up` → `Departure`

Arrivals offer:

`No Status` → `Taxi In` → `Parked` → `Arrival`

Only statuses applicable to the aircraft at the active airport are offered.

### Line Up synchronization

EuroScope's standard scratchpad states do not include `LNUP`. vSMR therefore publishes EuroScope's standard `TAXI` state and keeps a session-local `LNUP` override shared by all open vSMR screens.

Within vSMR, Line Up can have independent mode visibility, target/tag colors, tag definitions, rule matching, and RIMCAS authorization. Selecting another status clears the override. It is also cleared when the flight plan disconnects or EuroScope reports a ground state other than `TAXI`; after a EuroScope restart the aircraft safely appears as Taxi.

A lined-up aircraft on a runway must pass both the mode's **Line Up** and **On runway** visibility filters.

### Edit a holding point

Add the `holdingpoint` token to a vSMR tag definition to show the synchronized holding point.

- In a normal tag, an empty holding point produces no text and cannot create an otherwise empty row.
- In a detailed tag, an empty field appears as the clickable `HP` placeholder.
- Left- or right-click the assigned value or `HP` placeholder to open the runway-aware selector.
- The selector uses the aircraft's assigned departure runway. Choose a listed holding point, or choose `[...]` first to type a value manually.
- Clearing the manual value removes only the holding point.

The value is normalized to uppercase, limited to eight letters, numbers, hyphens, or slashes, and synchronized through the `HP:<value>` field in EuroScope's controller scratchpad. Other scratchpad text is preserved and the internal marker is hidden from the ordinary `scratchpad` tag token. vSMR protects a known holding point from EuroScope's brief scratchpad clearing during the transition when an aircraft is assumed.

To expose the same editor in a EuroScope Departure, Arrival, Startup, or other aircraft list, configure a column with **vSMR / Holding Point** as both its Tag Item Type and its left/right button function. An unassigned list cell is visually blank but remains clickable.

## Control Center saving model

Beta.4 has no global Save button. Valid changes are saved automatically in the background after a short debounce (normally about 300 ms). The editor remains usable while a write is running, and a newer change is queued instead of being lost.

- **Undo** and **Redo** apply history snapshots and autosave the result.
- **Revert** cancels queued writes and reloads the last validated files from disk.
- If the current field is invalid or incomplete, Revert asks before discarding it.
- If a Profiles or AVISO file changes outside vSMR during editing, vSMR refuses to overwrite it and asks for a reload.

Because valid edits may already have autosaved, use **Undo** to reverse a recent saved edit. Revert means "return to the current validated files," not "return to the state from when EuroScope started."

Runtime actions—airport/profile/mode selection, group and inset toggles, preset loading, CPDLC connection actions, updater requests, and reminder Run/Stop—are explicit live operations rather than ordinary form edits.

## Suggested session workflow

1. Select the airport, profile, and mode.
2. Load the inset preset for the position.
3. Check AVISO group visibility.
4. Verify EuroScope and vSMR runway activity.
5. Check RIMCAS with `.smr status` if needed.
6. Confirm any RDF, VACDM, and CPDLC services required for the session.
7. Use the ground-status and holding-point menus as aircraft progress.
8. Stop automatic PDC reminders before changing their timing.
9. Use Undo promptly if an unintended configuration edit has already autosaved.
