# Profiles and display modes

Profiles define how vSMR looks and behaves. Display modes are quick filters within a profile for different operational roles or traffic conditions.

## Profiles versus modes

| Profiles control | Modes control |
| --- | --- |
| Colors and target symbols | Which statuses are visible |
| Tag definitions and typography | Squawk requirements and blocked codes |
| Structured color rules | Clearance requirement |
| Maximum altitude, speed, and range | Valid TSAT or active TOBT requirements |
| RIMCAS appearance and timing | Tower filtering |
| SRW 1 styling | Whether structured rules are active |

Choose a profile when you want a complete configuration. Choose a mode when you want an operational variation without copying the whole profile.

## Activate a profile

For an immediate operational change, select the profile from the Runtime Menu or the Control Center's profile selector.

To manage profiles, open **Control Center → Profiles**.

## Create or duplicate a profile

1. Open **Profiles**.
2. Select an existing profile if you want to use it as a starting point.
3. Click **+** for a new profile or the duplicate button to copy the selected profile.
4. Enter a unique name.
5. Configure its filters and then use the Display, Modes, and Alerts pages for the remaining settings.
6. Press the global **Save** button.

Duplicating a known working profile is usually the safest way to create an airport- or position-specific variant.

## Rename or delete a profile

- Select a profile and edit its **Name** to rename it.
- Select it and use the **−** button to delete it.
- Make sure another valid profile will remain and can be activated.
- Press **Save** to persist the operation.

## Profile filters

The Profiles page exposes:

- **Max alt (ft):** hides aircraft above the configured altitude.
- **Max speed:** limits displayed aircraft by groundspeed.
- **Range (NM):** limits the radar range used by the profile.

Use values suitable for a surface display. An overly restrictive filter can make a valid aircraft appear to be missing.

## Configure a display mode

1. Activate the profile that will contain the mode.
2. Open **Control Center → Modes**.
3. Click **+** or duplicate an existing mode.
4. Give the mode a unique name.
5. Choose the statuses and operational requirements.
6. Press **Save**.
7. Select the mode from the Runtime Menu to test it.

### Status visibility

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
- Uncorrelated targets

Filters combine. For example, a Line Up aircraft physically on a runway must pass both **Line Up** and **On runway**.

### Operational requirements

- **Assigned squawk:** require an assigned transponder code.
- **Accept pilot squawk:** allow the pilot's current squawk to satisfy the mode where applicable.
- **Clearance:** require the applicable clearance state.
- **Valid TSAT:** require a current valid VACDM TSAT.
- **Active TOBT:** require an active VACDM TOBT.
- **Tower filter:** apply the tower-specific filter behavior.
- **Structured rules:** enable the profile's structured rule processing in this mode.

### Blocked squawks

Add four-digit squawk codes that must not be used for automatic correlation in this mode. The bundled modes commonly block codes such as `2000`, `2200`, `1200`, and `7000`.

Enter a code and click **Add**. Review the chips shown in the field and remove any code that should not apply locally.

## Display configuration owned by a profile

The **Display** page has four tabs:

- **Colors:** target, tag, RIMCAS, and SRW 1 color families.
- **Icons:** NOVA, Icon, or Triangle symbol and size behavior.
- **Tags:** normal/detailed definitions, behavior, and typography.
- **Rules:** conditional target/tag/text color overrides.

See [[Targets, tags, and rules|Targets-Tags-and-Rules]] for the detailed workflow.

## Switching safely

Profile and mode activation is immediate and can change which traffic is visible. Before using a new combination operationally:

1. Test it with all status filters enabled.
2. Confirm maximum altitude, speed, and range.
3. Check no-FPL and uncorrelated targets.
4. Check Line Up plus On-runway behavior.
5. Confirm VACDM-dependent modes still behave sensibly when the backend is unavailable.
6. Verify RIMCAS appearance and the intended AVISO/SRW display.

Inset presets are airport-scoped and remain available when profiles change.
