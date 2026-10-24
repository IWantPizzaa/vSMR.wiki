# AVISO and groups

- [AVISO](Control-Center-AVISO): shared airport geometry/text, Dark/Light/Real palettes, Copy/Paste and zoom visibility.
- [Groups](Control-Center-Groups): names, order and text/line/area membership.
- [Runtime Menu](Runtime-Menu): active airport and session-only group visibility.
- [Runway-Driven Group Visibility](Runway-Driven-Group-Visibility): automatic rules, cross-airport runway matching and manual overrides.
- [Insets](Insets): AVISO and SRW operation.

The current source bundles 161 GeoJSON files, including `LFPO_Work.geojson` as a selectable alternative to the standard LFPO map. New AVISO views use Light by default, except LFMN, LFML and LFPO, which use Real; a saved palette choice still takes precedence. Palette and group availability depend on the selected GeoJSON. Real is supplied for LFBO, LFLL, LFML, LFMN, LFPG, LFPO and LFSB. LFPG has independent East Arrows and West Arrows groups, following active 08/09 or 26/27 by default. A manual toggle remains until its source runways or rule change.
