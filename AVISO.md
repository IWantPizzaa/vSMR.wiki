# AVISO maps and groups

AVISO supplies the airport surface geometry and labels used by the main view, AVISO inset, and SRW. Beta 5 adds an airport-specific Night/Day background alongside the existing geometry and text palettes.

> [!WARNING]
> An AVISO file is operational data. Verify its airport, coordinate order, runway geometry, groups, labels, and both palettes away from live traffic before use. A visually plausible map is not proof that its RIMCAS runway areas are correct.

## Select the airport and source

Set the four-letter ICAO as described in [[Airport, Profile, and Mode|Runtime-Airport-Profile-and-Mode]], then verify the current **AVISO GeoJSON** path in [[Control Center: Settings|Control-Center-Settings]]. **Computer…** accepts a trusted local file and **GitHub…** a trusted GitHub file URL. Wait for validation and confirm that the active map still matches the airport.

The conventional bundled path is <code>vSMR_Data/AVISO/&lt;ICAO&gt;.geojson</code>. The active airport also selects its palette background, runtime groups, inset state, and related operational context.

## Edit geometry colors

![Beta 5 AVISO Geometry editor in the Night palette with Taxiways selected](assets/screenshots/control-center-aviso-geometry.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area. The visible Night airport styles and values are compact offline-preview/sample state, not packaged operational defaults.*

![Beta 5 AVISO Geometry editor in the Day palette with Taxiways selected](assets/screenshots/control-center-aviso-geometry-day.png)

*The same genuine Beta 5 Control Center bundle render in its 728 x 500 host area, switched to the offline-preview/sample Day palette to show its independent fill color.*

Use [[Control Center: AVISO — Geometry|Control-Center-AVISO-Geometry]] for the editor controls. Select **Night** or **Day**, choose one or more styles, change only the intended color properties, then inspect the main view, AVISO inset, and SRW in both palettes.

The first geometry entry under **AVISO** is **Background**. Its value is stored per airport and per palette. The selected background is used consistently behind the main AVISO view, the AVISO inset, and SRW.

Selecting multiple geometry styles applies only the properties changed in the editor. Use this for deliberate batch changes, then inspect each affected layer.

## Edit text and halos

![Beta 5 AVISO Text editor showing Text and Halo controls, font, size, halo width, and zoom visibility](assets/screenshots/control-center-aviso-text.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area using compact offline-preview/sample text styles and values.*

Use [[Control Center: AVISO — Text|Control-Center-AVISO-Text]] for the editor controls. For each label style, check its **Text** and **Halo** colors in both palettes together with font, size, halo width, and zoom visibility.

Text size accepts 6 through 32; halo width accepts 0 through 6. Zoom choices run from **All ranges** through the labeled distance thresholds down to **2 km or closer**. A restrictive threshold intentionally removes that label when the view is farther out.

For a multi-selection, only properties deliberately changed are propagated. This makes it possible to standardize a font or visibility level without replacing every selected label's color.

## Build and operate groups

![Beta 5 Groups page showing the Ground layout arrows group and its member summary](assets/screenshots/control-center-groups.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area. It shows the selected group and member summary; the Add/remove content dialog is not open. The single group is compact offline-preview/sample state, not the full packaged map configuration.*

Groups turn AVISO objects into named runtime layers.

Use [[Control Center: Groups|Control-Center-Groups]] to define and populate named layers. The content dialog can search and select **Text**, **Lines**, and **Areas**. Then use [[AVISO Groups|Runtime-AVISO-Groups]] to test each layer's live visibility.

Typical conceptual groups include runway details, ground-layout arrows, holding positions, stands and gates, and VFR points. The actual groups come from the selected AVISO data and may differ by airport.

Deleting a group removes the grouping definition, not necessarily the underlying GeoJSON features. Confirm the resulting map before saving broad group changes.

## Night and Day workflow

~~~mermaid
flowchart LR
    F[Airport GeoJSON] --> G[Geometry and text styles]
    G --> N[Night palette]
    G --> D[Day palette]
    N --> B1[Airport Night background]
    D --> B2[Airport Day background]
    B1 --> V1[Main view / AVISO / SRW]
    B2 --> V2[Main view / AVISO / SRW]
    H[Runtime group visibility] --> V1
    H --> V2
~~~

Palette selection changes colors; group visibility controls content. Treat these as separate checks.

## Protect local edits during updates

In [[Control Center: Settings|Control-Center-Settings]], keep **Protect locally edited AVISOs** enabled when local maps must survive a bundled AVISO refresh. **Reload AVISOs** schedules a refresh from the installed GitHub release for the next EuroScope startup; with protection enabled, modified maps remain active and verified release copies are retained separately.

Required schema migrations can still replace data after a complete backup. Review the update report and revalidate the airport after any migration.

## Validation checklist

- [ ] Metadata airport equals the active four-letter ICAO.
- [ ] Coordinates use the expected longitude/latitude order and WGS84.
- [ ] Runways, taxiways, stands, holding points, and labels align.
- [ ] **Background** and every critical style are legible in Night and Day.
- [ ] Text halos and zoom thresholds work at operational scales.
- [ ] Runtime groups hide and restore only their intended content.
- [ ] Main view, AVISO inset, and SRW use the same palette.
- [ ] RIMCAS runway areas and monitored pairs were checked separately.

See [[Data Files and Schemas|Data-Files-and-Schemas]] for the GeoJSON structure, [[RIMCAS]] for safety configuration, and [[AVISO Groups|Runtime-AVISO-Groups]] for daily layer visibility.
