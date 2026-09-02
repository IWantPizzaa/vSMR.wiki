# Control Center — Groups

**Control Center:** [Overview](Control-Center) · [Display](Control-Center-Display) · [AVISO](Control-Center-AVISO) · [Alerts](Control-Center-Alerts) · **Groups** · [Modes](Control-Center-Modes) · [Profiles](Control-Center-Profiles) · [Settings](Control-Center-Settings)

The **Groups** page combines AVISO text, line, and area content into named layers. Definitions and order belong to the active airport GeoJSON; the shown/hidden state selected in the [Runtime Menu](Runtime-Menu#groups) belongs only to the current radar session.

![Groups manager](assets/screenshots/control-center-groups.png)

Select a group to edit it or drag rows to reorder the Runtime Menu list. **New** creates `Group N`. **Duplicate** copies the name, membership, and stored visibility/accent metadata. **Delete** confirms, removes that group ID from its members, and leaves the map features intact. **Name** is required; vSMR manages the internal ID.

Below the name, **Find text, line or area…** filters current members. **Clear** confirms before removing all membership. **Add/remove…** opens the content selector. A member-row **×** removes only that member.

![Group content selector](assets/screenshots/details/groups-content-dialog.png)

| Control | Action |
| --- | --- |
| **Text** | Lists individual text features |
| **Lines** / **Areas** | Lists geometry styles, which can represent several features |
| **Find content…** | Filters the current tab |
| **Select shown** | Adds every filtered candidate |
| **Clear shown** | Removes every filtered candidate |
| Candidate row | Toggles membership; a partial mark means only some features in that style are members |
| **Close** or title **×** | Closes the selector |

There is no Apply or Cancel transaction. Candidate and bulk-selection actions update membership immediately and enter the normal save queue. Close the selector and confirm the current-member list before testing live visibility.

## Related pages

- [Runtime Menu — Groups](Runtime-Menu#groups) shows or hides these groups for the current session.
- [Control Center — AVISO](Control-Center-AVISO) edits the geometry and text placed in groups.
- [Control Center — Settings](Control-Center-Settings) selects the AVISO GeoJSON source.
