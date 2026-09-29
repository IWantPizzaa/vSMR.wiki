# Paris vSID Configuration

These Runtime Menu controls use the loaded vSID provider through EuroScope Plugin Bridge. LFPG uses existing native rule/area commands. LFPO's explicit choices and the regional controls require the compatible companion build and configuration; regional controls use the companion's 1.3 schema. See [Integrations](Integrations).

Do not expect an unmodified vSID build to implement every control.

## Manual selections

| Airport | Controls |
| --- | --- |
| LFPG, LFPO | Linked / Unlinked |
| LFPG additionally | Minimum Taxiing / Ground Crossing (area commands, independent of Linked / Unlinked) |
| LFPN, LFPV, LFPT, LFOB | WL / EL / IPGW / IPOW |

Regional choices use LFPG's point of view:

| Label | Rule | Meaning |
| --- | --- | --- |
| WL | wlpg | West Lie |
| EL | elpg | East Lie |
| IPGW | wipg | West Inverse |
| IPOW | eipg | East Inverse |

Select the desired rule in the vSID CONFIG panel and verify the highlighted state published by vSID. Missing/conflicting state is not silently converted into a selection.

## LFPG: independent controls

Linked / Unlinked uses `.vsid rule LFPG opposing`. Clicking an already-published selection does nothing. Without published rule state, either button sends the native toggle and neither is highlighted.

Minimum Taxiing sends `.vsid area LFPG OFF`, then `.vsid area LFPG NORTH`, then `.vsid area LFPG SOUTH`, waiting for each command to complete. Ground Crossing sends `.vsid area LFPG OFF`. These commands do not change the link rule. NORTH and SOUTH are geographic areas, not alternate names for the two modes.

When vSID publishes `lfpg_taxi` (companion schema 1.4), the taxi-row highlight follows live area state, including changes made outside vSMR. Older providers use the last completed vSMR command sequence as a fallback; its tooltip explains the limitation and the remembered state resets on reload/disconnect. An ambiguous or failed command stops the sequence without retrying a toggle.

**Auto runways no longer exists.** These rules do not change automatically when EuroScope runway selections change, and this integration does not edit or lock those runway selections.

The **Auto mode button and status row are no longer in the vSMR popup**. vSID's own automatic SID assignment is unaffected. RIMCAS also remains separate: its ARR/DEP monitoring follows EuroScope.

## Persistence

Selections survive normal vSID airport reloads until manually changed. Restarting EuroScope restores defaults from the airport configuration files.

vSMR sends commands; it does not modify the installed vSID DLL or airport configuration files. Check provider compatibility with the vSID maintainer before enabling controls that your build does not publish.

These operational vSID controls are unrelated to the independent East Arrows / West Arrows visibility groups in the LFPG AVISO map.
