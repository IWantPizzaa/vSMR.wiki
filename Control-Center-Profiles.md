# Control Center: Profiles

Profiles contain vSMR presentation and behavior definitions: colors, icons, tags, rules, modes, and RIMCAS configuration. This page separates the profile selected for management from the profile currently active in the runtime.

![Beta 5 Profiles page](assets/screenshots/control-center-profiles.png)

*Orientation view with compact sample data. A production Profiles source can contain additional records.*

## Selected is not active

| Close-up | Control behavior |
| --- | --- |
| ![Profile list](assets/screenshots/details/profiles-list.png) | Clicking a row selects it for Name, Duplicate, Delete, or Set active. The dot—not the blue selection alone—identifies the active profile. |
| ![A different profile selected from the active one](assets/screenshots/details/profiles-selection-state.png) | This authentic state close-up shows why selection and activation must be read separately. Display, Modes, and Alerts continue to edit the dotted active profile until **Set active** succeeds. |

## Create, copy, and delete

![New, Duplicate, and Delete profile actions](assets/screenshots/details/profiles-actions.png)

| Action | Behavior |
| --- | --- |
| **New** | Clones the active profile and names the new record `New profile`; it does not create a blank definition |
| **Duplicate** | Copies the selected profile, inserts it after the source, and appends ` copy` |
| **Delete** | Confirms first and cannot remove the final profile; deleting the active record makes a remaining record both active and selected for management after the save/reload completes |

## Name and activation

| Active | Selected but inactive |
| --- | --- |
| ![Active profile detail](assets/screenshots/details/profiles-detail-active.png) | ![Profile detail with Set active](assets/screenshots/details/profiles-detail-set-active.png) |

**Name** is used in the manager and native Runtime Menu; an empty value becomes `Profile`. **Set active** is available for an inactive selection. Activation is refused while dirty or unapplied input remains, so let autosave finish or use Revert first. vSMR then asks the host to switch and shows **Active** only after confirmation.

Successful activation refreshes Colors, Icons, Tags, Rules, Modes, Alerts, and the native Runtime Menu. It is persisted in the shared Profiles source and reloads every open vSMR screen using that file.

Creating, duplicating, renaming, and deleting also use the normal autosave path. Selection by itself writes nothing and changes no runtime profile.

```mermaid
flowchart LR
    S[Selected profile] --> E[Rename / Duplicate / Delete]
    S --> A[Set active]
    A --> C[Confirmed active profile]
    C --> D[Display + Modes + Alerts editors]
    C --> R[Runtime Menu Profile and Mode]
```

## Safe exercise

1. Select the known operational profile and choose **Duplicate**.
2. Rename the copy before activation.
3. Make and save the intended edits.
4. Select **Set active**, then verify all open vSMR screens using the same Profiles source.
5. Keep the original profile until the copy has been fully tested.

## Related pages

- [[Control Center|Control-Center]]
- [[Modes|Control-Center-Modes]]
- [[Display — Colors|Control-Center-Display-Colors]]
- [[Profiles and Display|Profiles-and-Display]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
