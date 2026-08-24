# Profiles and display modes

Profiles define vSMR's appearance and behavior. Display modes are lightweight operational filters inside a profile.

## Profiles versus modes

| Profiles own | Modes choose |
| --- | --- |
| Target style, size, trails, and colors | Which traffic statuses are visible |
| Tag definitions and typography | Whether an assigned squawk is required |
| Structured color rules | Whether the pilot's current squawk is accepted |
| RIMCAS runways, alerts, timing, and colors | Clearance, TSAT, or TOBT requirements |
| SRW 1 styling | Tower filtering and structured-rule use |

The old profile altitude, speed, and radar-range filters are not part of beta.4. Blocked-squawk lists were also removed from display modes. Old keys for those controls are removed when supported profile data is normalized.

## Activate a profile

For an operational change, choose a profile from the Runtime Menu. In the Control Center, open **Profiles**, select a profile, and click **Set active**.

Activation is immediate and shared by radar screens using the same profile file. The currently active profile has an indicator in the list.

## Create, duplicate, rename, or delete a profile

Open **Control Center → Profiles**. The large buttons below the list create, duplicate, or delete profiles.

1. Select a profile to manage.
2. Click **New** to create one, or **Duplicate** to copy the selected profile.
3. Edit its name in **Profile properties**.
4. Configure its Display, Modes, and Alerts pages.
5. Wait for the background autosave to complete.

Select a profile and use the trash-can button to delete it. vSMR must retain a valid profile to activate. Use Undo if the wrong profile was changed or removed.

The Profiles page intentionally contains only profile identity and activation. Schema version, advanced JSON, color counts, and the obsolete radar filters are not exposed.

## Configure a display mode

1. Activate the profile that should own the mode.
2. Open **Control Center → Modes**.
3. Use the buttons below the list to create, duplicate, or delete a mode.
4. Give it a unique name.
5. Select its requirements and visible statuses.
6. Wait for autosave, then click **Set active** or select it from the Runtime Menu.

The active mode has an indicator in the list. Changing the active mode can immediately hide or reveal traffic.

### Visible statuses

A mode can independently show or hide:

- No status
- Push
- Startup
- Taxi
- Line Up
- Departure
- On runway
- Airborne
- Arrivals
- No FPL
- Uncorrelated

The **All** and **None** actions change all status checkboxes at once. Filters combine: for example, a Line Up aircraft physically on a runway must pass both **Line Up** and **On runway**.

### Requirements

- **Assigned squawk:** require an assigned transponder code.
- **Accept pilot squawk:** allow the pilot's current squawk to satisfy the squawk check where applicable.
- **Clearance:** require the applicable clearance flag.
- **Valid TSAT:** require a current valid VACDM TSAT.
- **Active TOBT:** require an active VACDM TOBT.
- **Tower filter:** enable the tower-specific filtering behavior.
- **Structured rules:** evaluate the profile's structured color rules in this mode.

There is no blocked-squawk editor in beta.4.

## Display configuration owned by a profile

The **Display** page contains four tabs:

- **Colors:** tag, target, RIMCAS, and SRW 1 color families.
- **Icons:** NOVA, Icon, or Triangle symbol, proportional size, and position trails.
- **Tags:** multi-select normal/detailed definitions, behavior, and typography.
- **Rules:** ordered conditional target, tag-background, and text-color overrides.

RIMCAS colors are on **Display → Colors**; its runway, alert, visibility, and timing controls are on the single **Alerts** page. See [[Targets, tags, and rules|Targets-Tags-and-Rules]] and [[RIMCAS alerts|RIMCAS-Alerts]].

## Autosave and safe switching

Valid profile and mode edits autosave in the background. There is no Save button. Undo and Redo also persist their results; Revert reloads the last validated files.

Before using a new profile/mode combination operationally:

1. Wait for any current autosave to finish.
2. Test it with every status visible.
3. Check No FPL and uncorrelated traffic.
4. Check Line Up together with On runway.
5. Verify squawk, clearance, TSAT, and TOBT requirements.
6. Confirm VACDM-dependent modes remain appropriate if the backend is unavailable.
7. Verify target colors, tag definitions, structured rules, and RIMCAS presentation.

Inset presets are airport-scoped and remain available when profiles change.
