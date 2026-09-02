# Control Center: Modes

A mode is an operational presentation/filter definition inside the active profile. The Modes page edits that active profile; selecting an inactive profile row on the Profiles page does not redirect it.

![Beta 5 Modes page](assets/screenshots/control-center-modes.png)

*Orientation view with sample modes and values. Treat them as interface examples, not operational recommendations.*

## Select, create, and activate

| Close-up | Control behavior |
| --- | --- |
| ![Mode list with active dot](assets/screenshots/details/modes-list.png) | Select a row to edit it. The dot identifies the active mode. Selecting a row alone does not activate it. |
| ![New, Duplicate, and Delete mode actions](assets/screenshots/details/modes-actions.png) | **New** creates `New mode` with all statuses visible, Accept pilot squawk and Structured rules enabled, other requirements clear, and 5500 ft / 250 kt limits. **Duplicate** inserts a copy after the selection. **Delete** confirms and cannot remove the final mode. |
| ![Mode header showing Set active](assets/screenshots/details/modes-header-set-active.png) | **Set active** sends the mode choice to the runtime. It becomes **Active** after confirmation. vSMR requires current edits to finish autosaving or be reverted before activation. |
| ![Mode Name field](assets/screenshots/details/modes-name.png) | **Name** identifies the definition in this list and the native Runtime Menu. An empty value becomes `Mode`; renaming the active mode updates its active reference. |

Mode activation is saved in the shared Profiles source and reloads every open vSMR screen using that source.

All other valid mode edits autosave to the active Profiles source. They do not become the runtime selection merely because their row is selected.

## Requirements

![Mode requirement toggles](assets/screenshots/details/modes-requirements.png)

| Toggle | Effect |
| --- | --- |
| **Assigned squawk** | Uses assigned-squawk correlation and hides the tag when the assignment is missing or mismatched; the target symbol can remain |
| **Accept pilot squawk** | Allows a valid pilot-correlated flight plan to count as correlated; it does not override a later Assigned-squawk tag hide |
| **Clearance** | Requires vSMR clearance state |
| **Valid TSAT** | Requires a current valid VACDM TSAT state |
| **Active TOBT** | Requires a current active VACDM TOBT state |
| **Tower filter** | Enables the tower-oriented target-role filter |
| **Structured rules** | Enables [[Display — Rules|Control-Center-Display-Rules]] for this mode |

VACDM-dependent requirements correctly filter targets whose required data is absent or stale. Enable them only after validating the VACDM source.

## Airborne limits

![Maximum airborne altitude and speed](assets/screenshots/details/modes-limits.png)

- **Max altitude (ft)** accepts 0–60,000 in 100 ft steps.
- **Max speed (kt)** accepts 0–1,000 in 10 kt steps.
- `0` disables that limit.
- The limits apply to main AVISO presentation and radar insets when reported ground speed is above 50 kt.
- They do not remove the target from RIMCAS processing.

## Visible statuses

![Mode visible-status controls](assets/screenshots/details/modes-statuses.png)

**All** checks every status; **None** clears every status. Refine with **No Status**, **Push**, **Startup**, **Taxi**, **Line Up**, **Departure**, **On Runway**, **Airborne**, **Arrivals**, **No FPL**, and **Uncorrelated**.

```mermaid
flowchart LR
    M[Active mode] --> Q[Requirements]
    M --> L[Airborne limits]
    M --> S[Visible statuses]
    M --> R[Structured-rule gate]
    Q --> P[Target/tag presentation]
    L --> P
    S --> P
```

## Safe exercise

1. Create or duplicate a mode in a test profile.
2. Change one requirement or status at a time.
3. Wait for autosave, then select **Set active**.
4. Test correlated, uncorrelated, ground, airborne, and missing-data cases.
5. Restore a known mode before returning to operational use.

## Related pages

- [[Profiles|Control-Center-Profiles]]
- [[Display — Rules|Control-Center-Display-Rules]]
- [[Alerts|Control-Center-Alerts]]
- [[Profiles and Display|Profiles-and-Display]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
