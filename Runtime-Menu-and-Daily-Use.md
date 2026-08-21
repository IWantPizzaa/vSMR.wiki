# Runtime menu and daily use

The Runtime Menu is the compact control strip displayed on a vSMR radar screen. Use it for immediate operational changes; use the Control Center for permanent configuration.

## Runtime Menu controls

The menu provides quick access to:

- active airport
- active profile
- active display mode
- AVISO group visibility
- AVISO, SRW 1, METAR, and Timer insets
- inset reset actions
- airport-specific inset presets and defaults
- the Control Center

The menu position, minimized state, and radar-window state are stored with the EuroScope ASR.

### Move or collapse the menu

- Drag the striped handle at the top to reposition the Runtime Menu.
- Right-click the handle to collapse the menu to the handle only.
- Right-click the collapsed handle to restore the controls.

## Active airport

Enter a four-letter ICAO code. Changing the airport switches to that airport's map context, weather, and saved inset state.

Inset presets belong to the airport, not the profile. Changing profiles does not remove or replace the airport's presets.

## Profile and mode

Changing a profile or display mode from the Runtime Menu is immediate. It does not require the global Control Center Save action.

- Use a **profile** to change the overall visual and behavior configuration.
- Use a **mode** to change operational visibility and requirements without duplicating the profile.

See [[Profiles and display modes|Profiles-and-Display-Modes]].

## AVISO groups

Open Groups and toggle map content for the active airport. Group visibility is an operational action and takes effect immediately in the main display and AVISO inset.

The actual group definitions and default visibility are configured and saved in the Control Center. See [[AVISO maps and groups|AVISO-Maps-and-Groups]].

## Insets

Use the Insets control to show or hide AVISO, SRW 1, METAR, or Timer; reset their position; and work with saved layouts.

Closing an inset using its title-bar close button hides it without deleting its saved airport state. See [[Insets and presets|Insets-and-Presets]].

## Working with aircraft tags

vSMR draws a normal or detailed tag according to the active profile. Tags can be dragged into position. When auto-deconfliction is enabled, vSMR attempts to keep tags readable without losing manual interaction.

Tag item clicks pass through to the appropriate EuroScope functions where supported, such as callsign menus, communications, handoff, flight-plan dialog, assigned runway/SID, clearance flag, and scratchpad editing.

### Change ground status

Open vSMR's ground-status menu by:

- left-clicking a callsign or ground-status tag item, or
- right-clicking the ground-status item.

Departures offer:

`No Status` → `Startup` → `Push` → `Taxi` → `Line Up` → `Departure`

Arrivals offer:

`No Status` → `Taxi In` → `Parked` → `Arrival`

Only statuses applicable to the aircraft and active airport are offered.

### Line Up behavior

EuroScope's standard scratchpad states do not include `LNUP`. When **Line Up** is selected, vSMR publishes EuroScope's standard `TAXI` state for interoperability and keeps a session-local `LNUP` override shared by all open vSMR screens.

Within vSMR, Line Up can have its own:

- display-mode visibility
- target and tag colors
- tag definition
- structured-rule behavior
- RIMCAS authorization behavior

Selecting another vSMR status clears the override. It is also cleared when the flight plan disconnects, when EuroScope reports a state other than `TAXI`, or when EuroScope restarts. After a restart, the aircraft safely appears as Taxi.

A lined-up aircraft on a runway must pass both the mode's **Line Up** and **On runway** filters.

## Control Center editing model

The Control Center keeps one shared draft for profile, display, AVISO, alert, group, mode, CPDLC, and reminder fields.

- Edit fields directly; there is no per-section Apply button.
- Use Undo and Redo in the navigation rail for draft edits.
- Press the global **Save** button to validate, write, and apply the complete draft.
- Closing and reopening the Control Center keeps pending draft values.
- Reload warns before discarding unsaved or invalid work.

If a profile or AVISO file changes outside vSMR while you have pending edits, vSMR refuses to overwrite it and asks you to reload.

Immediate live actions—profile/mode changes, group/inset toggles, preset loading, CPDLC Connect/Poll, updater checks, and reminder Run/Stop—are not ordinary draft edits.

## Suggested session workflow

1. Select the airport, profile, and mode.
2. Load the inset preset for the position.
3. Check AVISO group visibility.
4. Verify EuroScope and vSMR runway activity.
5. Check RIMCAS state with `.smr status` if needed.
6. Confirm RDF, VACDM, and CPDLC services required for the session.
7. Use the ground-status menu as aircraft progress.
8. Stop automatic PDC reminders before changing their timing.
9. Save intentional configuration edits; leave temporary operational toggles as runtime state.
