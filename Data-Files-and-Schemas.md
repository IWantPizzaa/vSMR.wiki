# Data files and schemas

Most users should select and edit data through the Control Center. This page explains the on-disk layout for validation, version control, airport-data work, and recovery.

![Beta 5 Settings page showing the Profiles, AVISO GeoJSON, and EuroScope alias sources](assets/screenshots/control-center-settings.png)

*A genuine Beta 5 Control Center bundle render in its 728 x 500 host area. The paths and values are sanitized offline-preview/sample state, not packaged operational defaults.*

## Keep the package matched

An abridged core installation layout is:

~~~text
EuroScope/Plugins/
  vSMR.dll
  vSMR_Data/
    Runtime/vSMR.Runtime.dll
    vSMR_Profiles.json
    ICAO_Aircraft.json
    airports_hp.json
    AVISO-UPDATE-POLICY.json
    AVISO/
      <ICAO>.geojson
    aircraft_icons/
    Audio/
    CrashReporter/
    Licenses/
    Tools/
    vSMR_webUI/
~~~

Never combine <code>vSMR.dll</code>, the runtime DLL, web UI, or data files from different releases. The Beta 5 installer validates the complete package.

## File inventory

| Path | Purpose | Normal editing route |
| --- | --- | --- |
| <code>vSMR_Data/vSMR_Profiles.json</code> | Profiles, modes, colors, icons, tags, rules, RIMCAS, presets metadata, last active profile, VACDM URL | Control Center; reviewed JSON edit for metadata not exposed there |
| <code>vSMR_Data/AVISO/&lt;ICAO&gt;.geojson</code> | One airport's AVISO geometry, text, styles, groups, metadata, and palettes | Control Center or reviewed GeoJSON workflow |
| <code>vSMR_Data/ICAO_Aircraft.json</code> | ICAO aircraft type -> length and wingspan | Package/maintainer data |
| <code>vSMR_Data/airports_hp.json</code> | Airport -> runway -> official holding-point choices | Package/maintainer data |
| <code>vSMR_Data/aircraft_icons/</code> | Aircraft silhouette bitmap assets used by **Icon** style | Package assets |
| <code>vSMR_Data/Audio/Alarm.wav</code> | Timer expiry sound | Package asset |
| <code>vSMR_Data/Audio/Ding.wav</code> | Datalink request sound | Package asset |
| <code>vSMR_Data/AVISO-UPDATE-POLICY.json</code> | Release AVISO refresh/protection policy | Updater-managed |
| <code>vSMR_Data/Runtime/</code> | Verified plug-in runtime | Installer/updater-managed |

The EuroScope alias file is outside <code>vSMR_Data</code>. Its detected path is shown read-only in Settings and supplies the <code>.cdm</code> text used by PDC reminders; it does not prefill the PDC clearance dialog.

## Select a profile file

1. Open Control Center -> **Settings**.
2. Under **Profiles**, select **Computer…** or **GitHub…**.
3. For GitHub, provide a normal GitHub file URL or a <code>raw.githubusercontent.com</code> URL.
4. Wait for validation and apply.
5. Verify the active profile, mode, tags, colors, rules, RIMCAS, and presets.

The loaded document must be a JSON array containing profile records and no more than one <code>_vsmr</code> metadata record. Beta 5 rejects unsupported future schema versions and invalid structures while keeping the currently validated runtime data active.

## Profile-document shape

Each profile currently uses profile schema version 2. Major sections include:

~~~json
{
  "name": "Example",
  "schema_version": 2,
  "approach_insets": {},
  "filters": {},
  "font": {},
  "labels": {},
  "rimcas": {},
  "rules": {
    "version": 1,
    "items": []
  },
  "sid_text_colors": [],
  "targets": {}
}
~~~

One metadata-style record is separate from the profiles:

~~~json
{
  "_vsmr": {
    "schema_version": 1,
    "last_active_profile": "Default",
    "vacdm": {
      "server_url": "https://cdm.vatsim.fr"
    },
    "aviso_presets": {
      "airports": {}
    }
  }
}
~~~

This is a structural reference, not a replacement for the Control Center. The runtime normalizes older supported fields and supplies defaults; round-tripping through an arbitrary formatter or hand-generating a partial profile can produce a valid-looking but operationally incomplete configuration.

The profile document accepts at most 256 profiles and one metadata entry.

## Select an AVISO file

1. Set the intended active airport.
2. Open Control Center -> **Settings**.
3. Under **AVISO GeoJSON**, select **Computer…** or **GitHub…**.
4. Validate the airport identifier and map after apply.
5. Inspect **AVISO** -> **Geometry** and **Text** in Night and Day.
6. Test runtime groups and RIMCAS runway areas.

The file should conventionally be named <code>&lt;ICAO&gt;.geojson</code>. A custom filename can be selected, but the embedded airport metadata and active airport still need to agree.

## AVISO GeoJSON shape

Bundled Beta 5 airport files are GeoJSON <code>FeatureCollection</code> documents using AVISO schema version 2:

~~~json
{
  "type": "FeatureCollection",
  "name": "airport data",
  "bbox": [],
  "metadata": {
    "airport": "LFPG",
    "schema": "vSMR AVISO",
    "schema_version": 2,
    "coordinate_order": "longitude, latitude",
    "coordinate_reference_system": "WGS84",
    "default_color_palette": "night",
    "background_colors": {
      "night": "#434A4F",
      "day": "#6F6F6F"
    },
    "color_palettes": ["night", "day"]
  },
  "styles": {},
  "vsmr_groups": [],
  "features": []
}
~~~

Features use GeoJSON **Point**, **LineString**, or **Polygon** geometry. Common feature properties include:

- <code>airport</code>
- <code>category</code>
- <code>geometry_role</code>
- <code>layer</code>
- <code>name</code>
- <code>object_type</code>
- <code>style_id</code>
- <code>vsmr_group_ids</code>

Coordinates are WGS84 in **longitude, latitude** order. Reversing them can place geometry far from the airport.

Styles contain the Night/Day paint values edited on the AVISO page. <code>background_colors</code> supplies the airport-specific Beta 5 background. <code>vsmr_groups</code> links named runtime groups to feature IDs/content.

## Supporting-data shapes

<code>ICAO_Aircraft.json</code> maps an uppercase ICAO type designator to dimensions in metres:

~~~json
{
  "A320": {
    "length": 37.57,
    "wingspan": 35.8
  }
}
~~~

<code>airports_hp.json</code> maps airport, runway, and allowed holding-point labels:

~~~json
{
  "LFPG": {
    "08L": ["T1", "T2", "T3"],
    "27R": ["Z7", "Z8"]
  }
}
~~~

These choices populate the holding-point selector. Controllers can still choose **[...]** for a manual value or **None** to clear it.

## Update protection and recovery

**Protect locally edited AVISOs** is enabled by default. During an optional AVISO refresh, edited maps remain active and verified release copies can be kept separately. Required schema migration can replace files only after a complete backup.

**Bundled defaults** asks to load bundled profiles and, when available, the AVISO default for the active airport. Valid changes then save automatically. Treat this as a broad recovery action and review both data sets afterward.

**Restore legacy .bak** is shown only when an old profile backup is available. Beta 5 does not update that file during normal saves, so its displayed date and age matter.

For installation-level recovery, use [[Backup and Rollback|Backup-and-Rollback]] rather than manually mixing individual release files.

## Safe external-edit workflow

1. Close or stop editing in the Control Center.
2. Copy the exact source file to a dated working backup.
3. Make the smallest change in version control.
4. Validate JSON syntax and GeoJSON coordinate order.
5. Select the reviewed file through **Computer…** or **GitHub…**.
6. Confirm that the Control Center accepts it without an error banner.
7. Re-run the relevant operational checks.
8. Create a <code>.smr diagnostics</code> report showing the intended data sources.

Do not remove schema fields merely because the Control Center does not currently display them.

## Related pages

- [[Control Center|Control-Center]]
- [[AVISO]]
- [[Profiles and Display|Profiles-and-Display]]
- [[Backup and Rollback|Backup-and-Rollback]]
