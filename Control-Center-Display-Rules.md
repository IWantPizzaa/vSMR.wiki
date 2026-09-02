# Control Center: Display — Rules

Rules apply conditional Target, Tag, or Text color overrides inside the active profile. They are evaluated in list order, and they affect presentation only when the active [[Mode|Control-Center-Modes]] has **Structured rules** enabled.

![Beta 5 structured color-rule editor](assets/screenshots/control-center-rules.png)

*Orientation view. The TSAT example was created through the genuine Beta 5 **New rule** action; it is not an operational recommendation.*

## Manage rules

| Close-up | Control behavior |
| --- | --- |
| ![Rule list](assets/screenshots/details/rules-list.png) | Select a row to edit it. An empty Name is displayed as **Rule 1**, **Rule 2**, and so on. Later matching rules override earlier ones only for the color channels they set. |
| ![New, Duplicate, and Delete rule actions](assets/screenshots/details/rules-actions.png) | **New** appends a starter rule: VACDM `tsat` / `valid`, Departure, all statuses, Normal, Text `#FFFFFF`. **Duplicate** inserts a copy after the selection. **Delete** asks for confirmation. |
| ![Optional rule name](assets/screenshots/details/rules-name.png) | **Name** is optional. Give operational rules short, distinct names so their precedence remains auditable. |

There is no drag or move control on this page. If precedence matters, plan the order before creating or duplicating a rule; use a reviewed data-file workflow for reordering existing records.

## Match criteria

![Rule source, token, operator, values, and condition actions](assets/screenshots/details/rules-match.png)

Each row has **Source**, **Token**, **Condition**, an optional values field, and **× / Delete condition**. **+ condition** adds another row. Every row in one rule must match. Deleting the last row leaves one empty criterion ready for continued editing.

| Source | Tokens | Conditions |
| --- | --- | --- |
| **VACDM** | `tobt`, `tsat`, `ttot`, `asat`, `aobt`, `atot`, `asrt`, `aort`, `ctot` | Depends on the selected token; see below |
| **Runway** | `deprwy`, `seprwy`, `arvrwy`, `srvrwy` | `any`, `set`, `missing`, `in`, `not in` |
| **SID / custom** | `asid`, `ssid` | `any`, `set`, `missing`, `in`, `not in` |

For Runway and SID/custom, the values field is enabled only for `in` and `not in`. Enter a comma-separated list such as `09L, 27R` or `SID1X, SID2A`.

VACDM conditions are exact token states:

| Token | Available conditions |
| --- | --- |
| `tobt` | `any`, `set`, `missing`, `inactive`, `unconfirmed`, `confirmed`, `unconfirmed_delay`, `confirmed_delay`, `expired` |
| `tsat` | `any`, `set`, `missing`, `inactive`, `future`, `valid`, `expired`, `future_ctot`, `valid_ctot`, `expired_ctot` |
| Other VACDM tokens | `any`, `set`, `missing`, `future`, `past` |

Use the dropdown state offered for that token. A name that sounds similar is not interchangeable—for example, `valid_ctot` carries different information from `valid`.

## Scope the result

| Close-up | Control behavior |
| --- | --- |
| ![Tag, Status, and Detail rule scope](assets/screenshots/details/rules-applies.png) | **Tag** offers `any`, `departure`, `arrival`, `airborne`, or `uncorrelated`. **Detail** offers `any`, `normal`, or `detailed`. **Status** opens a multi-select checklist. |
| ![Expanded rule Status checklist](assets/screenshots/details/rules-status-menu.png) | Status choices are **Default**, **No FPL**, **Push**, **Startup**, **Taxi**, **Line Up**, **Departure**, **Airborne departure**, **Departure on runway**, **Airborne arrival**, and **Arrival on runway**. **All statuses** selects the complete set; an empty selection is normalized back to all. |

The expanded checklist close-up is cropped from an authentic deterministic Beta 5 state capture.

## Choose override channels

![Target, Tag, and Text color override controls](assets/screenshots/details/rules-colors.png)

Each **Target**, **Tag**, or **Text** checkbox independently enables its six-digit Hex field and color swatch; select the swatch to open the platform color picker. A disabled channel leaves the earlier rule or base profile color unchanged. There is no opacity control on this page: changing RGB preserves an existing stored alpha value, while a newly enabled channel starts opaque. This is why later rules can refine one channel without erasing the others.

```mermaid
flowchart LR
    C[All Match rows true] --> S[Tag + Status + Detail scope]
    S --> M{Structured rules enabled in active mode?}
    M -- No --> B[Use base profile colors]
    M -- Yes --> O[Apply enabled Target / Tag / Text channels]
    O --> L[Later matching rules refine enabled channels]
```

Valid changes autosave in list order to the active Profiles source.

## Safe exercise

1. Duplicate a close rule or create one in a test profile.
2. Start with one Match row and one enabled color channel.
3. Exercise both matching and non-matching aircraft data.
4. Add criteria one at a time and verify the AND behavior.
5. Test with **Structured rules** both enabled and disabled.

## Related pages

- [[Display — Colors|Control-Center-Display-Colors]]
- [[Display — Tags|Control-Center-Display-Tags]]
- [[Modes|Control-Center-Modes]]
- [[Targets, Tags, and Rules|Targets-Tags-and-Rules]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
