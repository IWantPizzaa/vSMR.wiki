**Control Center:** [Overview](Control-Center) · [Display](Control-Center-Display) · [AVISO](Control-Center-AVISO) · [Alerts](Control-Center-Alerts) · **Groups** · [Modes](Control-Center-Modes) · [Profiles](Control-Center-Profiles) · [Settings](Control-Center-Settings)

The **Groups** page combines AVISO text, line, and area content into named layers. Definitions and order belong to the active airport GeoJSON; the shown/hidden state selected in the [Runtime Menu](Runtime-Menu#groups) belongs only to the current radar session.

Select a group to edit it or drag rows to reorder the Runtime Menu list. **New** creates `Group N`. **Duplicate** copies the name, membership, and stored visibility/accent metadata. **Delete** confirms, removes that group ID from its members, and leaves the map features intact. **Name** is required; vSMR manages the internal ID.

Below the name, **Find text, line or area…** filters current members. **Clear** confirms before removing all membership. **Add/remove…** opens the content selector. A member-row **×** removes only that member.

| Control | Action |
| --- | --- |
| **Text** | Lists individual text features |
| **Lines** / **Areas** | Lists geometry styles, which can represent several features |
| **Find content…** | Filters the current tab |
| **Select All** | Adds every candidate matching the current tab and search |
| **Clear shown** | Removes every filtered candidate |
| Candidate row | Toggles membership; a partial mark means only some features in that style are members |
| **Close** or title **×** | Closes the selector |

There is no Apply or Cancel transaction. Candidate and bulk-selection actions update membership immediately and enter the normal save queue. Close the selector and confirm the current-member list before testing live visibility.

## Palette and map scope

Group definitions and geometry/text membership are shared across Dark, Light and Real palettes; switching palette changes colors, not group contents. The available groups depend on the selected GeoJSON. LFPG provides independent East Arrows and West Arrows groups. [Paris vSID selections](Paris-vSID-Configuration) are separate operational controls, not map groups.

