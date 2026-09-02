# AVISO Groups

**Groups** is the fast visibility filter for the active airport's AVISO map. It hides or reveals related lines, areas, and text without changing the group definition or deleting its contents.

```mermaid
flowchart LR
    D["Control Center · Groups<br/>name · order · membership"] --> P["Runtime · Groups<br/>eye on / off"]
    P --> M["This radar's main AVISO<br/>+ AVISO inset"]
```

## Read the rail indicator

The layers-symbol button opens the popup. Its tooltip is **Groups: _visible_/_total_ visible**, so the rail can be checked without opening the list.

The count and rows come from the groups defined in the AVISO source selected for the active airport. Switching airport or AVISO file can therefore replace the complete list.

## Use the popup

| Visible part | Meaning or action |
| --- | --- |
| Header **Groups** | Identifies the popup |
| Header **x** | Closes it |
| Eye | This group is visible |
| Slashed eye | This group is hidden |
| Group-name row | Toggles that group immediately; the popup remains open |
| **Previous** / **Next** | Moves through a long list by five source entries; unavailable direction is non-clickable |
| **No AVISO groups.** | Exact empty state when the active AVISO has no group rows |

Rows retain the order defined in the AVISO file. The list is height-aware: paging appears only when all names do not fit in the radar area.

To prepare the view:

1. Open **Groups**.
2. Select a row to alternate between the eye and slashed-eye state.
3. Repeat while the popup remains open.
4. Select **x**, select **Groups** again, or select another EuroScope screen object to close it.

The main AVISO rendering and this radar's AVISO inset use the same live group visibility. A toggle therefore changes both views together.

## Understand its scope

> [!IMPORTANT]
> A Runtime Menu group toggle belongs to **this radar screen and this running session**. It is not written to the ASR or AVISO GeoJSON, is not broadcast to another radar screen, and does not redefine the group's default visibility.

The initial group name, ordering, contents, and default visibility come from the active airport's AVISO file. Reopening the Control Center for this radar receives the current live state for editing, but selecting an eye in the native popup alone is not a persistent file edit.

| What changes? | Where to do it | Persistence |
| --- | --- | --- |
| Show or hide one group now | Runtime **Groups** eye | This radar, current session |
| Rename, create, duplicate, remove, or reorder a group | [[Control Center — Groups|Control-Center-Groups]] | Active AVISO file |
| Add/remove line, area, or text membership | [[Control Center — Groups|Control-Center-Groups]] | Active AVISO file |
| Change line/area style | [[Control Center — AVISO Geometry|Control-Center-AVISO-Geometry]] | Active AVISO file |
| Change label/text style | [[Control Center — AVISO Text|Control-Center-AVISO-Text]] | Active AVISO file |
| Replace the active airport's AVISO source | [[Control Center — Settings|Control-Center-Settings]] | This radar screen / ASR source selection |

## Follow a group to the map

```mermaid
flowchart TB
    G["Group name + members<br/>saved in AVISO"] --> E{"Runtime eye?"}
    E -->|visible| B["Member geometry + text drawn<br/>with current Night/Day styles"]
    E -->|hidden| H["All group members omitted<br/>from main AVISO + AVISO inset"]
```

If the expected row is absent, first confirm the airport button, then check the selected AVISO source and group definitions. An empty popup is a data/context state, not a separate hide-all mode.

Continue with [[Airport, Profile, and Mode|Runtime-Airport-Profile-and-Mode]], [[Insets and presets|Runtime-Insets-and-Presets]], or [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]].
