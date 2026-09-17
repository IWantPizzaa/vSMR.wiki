# Paris vSID Configuration

These Runtime Menu controls require the **companion vSID build** and airport-configuration migration described in the [repository instructions](https://github.com/IWantPizzaa/vSMR/blob/dev/docs/integrations/vsid-paris.md). The bridge must also be loaded; the regional controls require the companion's 1.3 schema.

Do not expect an unmodified vSID build to implement every control.

## Manual selections

| Airport | Controls |
| --- | --- |
| LFPG, LFPO | Linked / Unlinked |
| LFPG additionally | Minimum Taxiing (linked rules) / Ground Crossing (unlinked rules) |
| LFPN, LFPV, LFPT, LFOB | WL / EL / IPGW / IPOW |

Regional choices use LFPG's point of view:

| Label | Rule | Meaning |
| --- | --- | --- |
| WL | wlpg | West Lie |
| EL | elpg | East Lie |
| IPGW | wipg | West Inverse |
| IPOW | eipg | East Inverse |

Select the desired rule in the vSID CONFIG panel and verify the highlighted state published by vSID. Missing/conflicting state is not silently converted into a selection.

**Auto runways no longer exists.** These rules do not change automatically when EuroScope runway selections change, and this integration does not edit or lock those runway selections.

vSID's separate **Auto mode** still controls automatic SID assignment using the selected rules. RIMCAS also remains separate: its ARR/DEP monitoring follows EuroScope.

## Persistence and migration

Selections survive normal vSID airport reloads until manually changed. Restarting EuroScope restores defaults from the airport configuration files.

Back up vSID before applying the companion patches or migration. Follow the repository's pinned companion revision, patch order, Win32 build instructions and migration procedure. The migration backs up modified files, removes obsolete automatic-rule metadata and preserves procedure data.

These operational vSID controls are unrelated to AVISO map visibility groups. The current LFPG GeoJSON lacks the former East/West arrow groups; that does not remove the vSID controls above.
