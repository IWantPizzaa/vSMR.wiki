The Control Center edits vSMR's reusable presentation, airport map, alert configuration, profiles, and data sources. Open it from **Open Control Center** in the native Runtime Menu. The command `.smr` opens **Settings**; `.smr editor` opens **Display**.

![Control Center Settings page](assets/screenshots/control-center-settings.png)

## Open and navigate

Drag the striped title bar to move the window. The title-bar **×** closes it. The vertical rail changes page; its blue button is the current page.

<table>
<tr>
<td width="100" valign="top">

<img src="assets/screenshots/details/common-page-rail.png" alt="Control Center page rail">

</td>
<td valign="top">

| Rail button | Configuration |
| --- | --- |
| **Display** | [Colors, icons, trails, tags, and rules](Control-Center-Display) |
| **AVISO** | [Airport geometry and text styles](Control-Center-AVISO) |
| **Alerts** | [RIMCAS types, countdown bins, visibility, and runway pairs](Control-Center-Alerts) |
| **Groups** | [Named AVISO content layers](Control-Center-Groups) |
| **Modes** | [Requirements, limits, and visible target states](Control-Center-Modes) |
| **Profiles** | [Profile creation, selection, and activation](Control-Center-Profiles) |
| **Settings** | [Display options, sources, updates, and recovery](Control-Center-Settings) |
| **Revert to saved configuration** | Reloads the last validated Profiles and AVISO files from disk |

</td>
</tr>
</table>

Display has **Colors**, **Icons**, **Tags**, and **Rules** tabs. AVISO has **Geometry** and **Text** tabs. Left/Right or Home/End moves through a focused tab bar.

Each rail page has its own guide. The navigation row at the top of every guide moves directly between all seven Control Center pages.

## Runtime controls and configuration

| Runtime Menu control | Related configuration |
| --- | --- |
| **Airport** | [AVISO geometry and text](Control-Center-AVISO), [Groups](Control-Center-Groups), and the [AVISO source](Control-Center-Settings#data-sources) |
| **Mode** | [Mode requirements, limits, statuses, and structured rules](Control-Center-Modes) |
| **Groups** | [Group names, order, and AVISO membership](Control-Center-Groups) |
| **Insets** | Operated and saved from the Runtime Menu; see [Insets](Insets) |
| **Profile** | [Profile creation, selection, and activation](Control-Center-Profiles) |
| **CPDLC / PDC** | Operated from the Runtime Menu; see [Datalink](Datalink) |
| **Open Control Center** | Opens or raises the editor described on this page |

Return to the [Runtime Menu](Runtime-Menu) for operational controls.

## Know what you are editing

Display, Modes, and Alerts always edit the **active** profile. On the Profiles page, a blue row is merely selected for management; the dot marks the active profile. Selecting another row does not redirect those editors. Use **Set active** when the intended profile is ready.

Profile and mode activation are shared through the Profiles source. Every open vSMR screen using that file reloads the confirmed choice. AVISO Geometry, Text, and Groups instead edit the active airport's validated GeoJSON source.

Some settings remain local to one radar screen. **Show FPS**, the selected Profiles and AVISO paths, and the persisted Night/Day palette belong to its ASR. A palette saved through the Control Center is also applied live to other open radars using the same Profiles source, but those screens keep their own persisted ASR choice. Updater preferences belong to the current Windows user.

