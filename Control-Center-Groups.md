# Control Center: Groups

Groups combine AVISO text, line, and area content into named layers for the native Runtime Menu. This page edits the active airport's AVISO source; runtime visibility itself remains a per-radar session choice.

![Beta 5 Groups page](assets/screenshots/control-center-groups.png)

*Orientation view showing the selected group and current members. The actual Add/remove dialog is shown separately below.*

## Select and manage groups

| Close-up | Control behavior |
| --- | --- |
| ![AVISO group list](assets/screenshots/details/groups-list.png) | Select a row to edit it. Drag a row above or below another to reorder the group definitions; that order is reflected when the Runtime Menu builds its Groups list. |
| ![New, Duplicate, and Delete group actions](assets/screenshots/details/groups-actions.png) | **New** creates `Group N`. **Duplicate** copies the selected group's name, membership, and stored visibility/accent metadata. **Delete** asks for confirmation and removes group membership from its features; it does not delete those features. |
| ![Required group Name](assets/screenshots/details/groups-name.png) | **Name** is required. The stable internal group ID is managed by vSMR and is not an editable field. |

## Review current contents

| Close-up | Control behavior |
| --- | --- |
| ![Member search, Clear, and Add/remove controls](assets/screenshots/details/groups-tools.png) | **Find text, line or area…** filters the current member list. **Clear** confirms before removing every member. **Add/remove…** opens the content selector. |
| ![Current group-member list](assets/screenshots/details/groups-members.png) | Each row is a current member. Its **×** removes that member immediately and does not delete the underlying AVISO object or style. |

## Add or remove content

![Authentic Beta 5 Group content dialog](assets/screenshots/details/groups-content-dialog.png)

The content dialog is cropped from a deterministic genuine Beta 5 state capture.

| Control | Behavior |
| --- | --- |
| **Text** | Lists individual AVISO text features |
| **Lines** | Lists line-style groups |
| **Areas** | Lists area-style groups |
| **Find content…** | Filters the current content type |
| **Select shown** | Adds every currently filtered candidate |
| **Clear shown** | Removes every currently filtered candidate |
| Candidate row | Toggles that candidate; a partial mark means only some features in the style are members |
| Top **×** or bottom **Close** | Closes the dialog |

There is no Apply or Cancel transaction. Candidate, Select shown, and Clear shown actions update the group immediately and enter the normal autosave queue.

```mermaid
flowchart LR
    F[AVISO text / lines / areas] --> G[Named group definition]
    G --> O[Group order]
    O --> R[Native Runtime Menu Groups list]
    R --> V[Per-radar session visibility]
```

No Runtime Menu screenshot is implied by this scheme. See [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]] for the actual scope relationship.

Names, order, and membership autosave to the active airport's AVISO GeoJSON source. The Runtime Menu's shown/hidden group state remains per radar session.

## Safe exercise

1. Duplicate a group before broad membership changes.
2. Use one content type and a narrow search at a time.
3. Close the dialog and check the current-member list.
4. Verify the group in the native Runtime Menu and on a real map away from live traffic.
5. Confirm hiding the group affects only its intended features.

## Related pages

- [[AVISO — Geometry|Control-Center-AVISO-Geometry]]
- [[AVISO — Text|Control-Center-AVISO-Text]]
- [[AVISO maps and groups|AVISO]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
