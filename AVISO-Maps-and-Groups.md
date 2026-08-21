# AVISO maps and groups

AVISO is vSMR's airport-map system. It reads GeoJSON `FeatureCollection` documents containing airport geometry, reusable styles, labels, layers, and visibility groups.

The active map is used by the main surface display and the AVISO inset.

## Select the airport map

The normal default path is:

```text
vSMR_Data\AVISO\<ICAO>.geojson
```

For example, LFPG normally loads `vSMR_Data\AVISO\LFPG.geojson`. When present, LFPG prefers `LFPG_Dyna_fixed.geojson` because it also contains reviewed dynamic frequency-ownership data.

To select another source:

1. Open **Control Center → Settings → Data files**.
2. Under **AVISO GeoJSON**, choose **Computer…** for a local file or **GitHub…** for a supported GitHub URL.
3. Confirm the displayed active path.
4. Save configuration changes when requested.

A local computer file remains in its original location. A GitHub file is validated, downloaded to a collision-safe path under `vSMR_Data\AVISO\`, and activated there.

To refresh the active file, use the Control Center reload action or:

```text
.smr aviso reload
```

If you have unsaved AVISO edits, Reload asks before discarding them.

## Edit geometry

Open **Control Center → AVISO → Geometry**.

1. Search for a surface, line, or style.
2. Select one item, Ctrl-click to toggle additional items, or Shift-click to select a range.
3. Enable or disable visibility.
4. Edit the fill and/or line color, opacity, and line/outline width offered for that geometry.
5. Optionally add the selection to a group.
6. Press the global **Save** button.

Supported line/outline width is 0.25–8. Invalid hexadecimal colors are rejected.

A style from the document's shared style catalog supplies the default appearance for every feature that references it. A value stored directly on one feature is an object-specific override and takes precedence.

## Edit labels

Open **Control Center → AVISO → Text**.

1. Choose a text style and search for the label.
2. Select one or multiple labels.
3. Edit the text, visibility, font, size, color, halo, or zoom visibility.
4. Choose the editing scope:
   - **Selected label** creates/changes an object-specific override.
   - **Current text group** changes the shared style used by the group.
   - **All AVISO text** changes the applicable shared styles across the document.
5. Press **Save**.

Supported ranges are:

- text size: 6–32
- halo width: 0–6
- zoom level: 0–14, with a readable distance description shown in the editor

Use the narrowest editing scope that matches your intention. Editing a shared style can affect many labels at once.

## Create and manage groups

Groups allow controllers to toggle related map content from the Runtime Menu.

### Create a group

1. Open **Control Center → Groups**.
2. Click **+**.
3. Enter a clear name.
4. Click **Add/remove…**.
5. Switch between **Text**, **Lines**, and **Areas**.
6. Search, select individual content, use **Select shown**, or clear filtered content.
7. Close the chooser.
8. Press **Save**.

Use the duplicate button to create a variation or **−** to delete a group. **Clear** removes all members without deleting the group.

Groups can also be populated from the Geometry editor using **Add selection to group**.

### Toggle a group during a session

Open the Runtime Menu's Groups control and toggle the group. This is immediate and updates the main display and AVISO inset together.

Bundled group concepts include runway details, ground-layout arrows, holding positions, stands and gates, and VFR points. Actual groups depend on the selected AVISO document.

## LFPG dynamic frequency ownership

In beta.3, `LFPG_Dyna_fixed.geojson` can dynamically show ground-frequency territory from EuroScope's connected-controller state.

- Territory inherited by your connected position appears blue and does not show its own frequency label.
- Territory owned by another connected position keeps its service color and shows a frequency label.
- Territory with no connected owner in its takeover chain is hidden.
- DEL frequency points are ignored until dedicated polygons are available.
- RMP works as one service: any reviewed RMP position activates all six RMP polygons.
- When you are the RMP controller, you own all six and see no RMP labels.
- When another RMP controller is connected, six area-specific configured labels are shown.

Controller connection, position, and primary-frequency changes update the main display and AVISO inset. This dynamic behavior is enabled only for LFPG in 2.0.0-beta.3.

## Main view and AVISO inset

Both viewports use the same active document and group visibility. The AVISO inset has independent pan and cursor-anchored wheel zoom. Its position and view can be stored in an airport preset.

See [[Insets and presets|Insets-and-Presets]].

## Recover from a bad edit

- Use Control Center Undo before saving.
- Use Reload to discard the current draft after accepting its warning.
- Use **Settings → Restore .bak** for a validated profile backup where applicable.
- Use **Settings → Bundled defaults** to restore packaged recovery defaults.
- Restore a complete installer backup for a full installation rollback.

vSMR performs validated, transactional saves and refuses to overwrite a source that changed externally while edits were pending.
