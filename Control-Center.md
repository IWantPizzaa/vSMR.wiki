The Control Center edits vSMR's reusable presentation, airport map, alert configuration, profiles, and data sources. Open it from **Open Control Center** in the native Runtime Menu. The command `.smr` opens **Settings**; `.smr editor` opens **Display**.

![Control Center Settings page](assets/screenshots/control-center-settings.png)

## Open and navigate

Drag the striped title bar to move the window. The title-bar **×** closes it. The vertical rail changes page; its blue button is the current page.

The **Control Center** page rail provides quick access to all configuration sections. Click an icon to open the corresponding page.

![Control Center page rail](assets/screenshots/details/common-page-rail.png)

| Icon | Rail button | Configuration |
| :---: | --- | --- |
|<img width="37" height="37" alt="Screenshot 2026-09-02 231413" src="https://github.com/user-attachments/assets/ae3c42e3-db73-45de-9020-0fa710b6047a" />
tion | **Display** | [Colors, icons, trails, tags, and rules](Control-Center-Display) |
| <img width="37" height="38" alt="Screenshot 2026-09-02 231419" src="https://github.com/user-attachments/assets/c70037fe-e7e1-4791-a216-93e4e1f92e66" /> | **AVISO** | [Airport geometry and text styles](Control-Center-AVISO) |
| <img width="35" height="36" alt="Screenshot 2026-09-02 231424" src="https://github.com/user-attachments/assets/87ac73bf-85b4-4faa-af8e-c8220b8c2a4b" /> | **Alerts** | [RIMCAS types, countdown bins, visibility, and runway pairs](Control-Center-Alerts) |
| <img width="35" height="35" alt="Screenshot 2026-09-02 231428" src="https://github.com/user-attachments/assets/9e19cb4b-d9ad-4c2f-a0e7-24ff6a9ff975" /> | **Groups** | [Named AVISO content layers](Control-Center-Groups) |
| <img width="35" height="34" alt="Screenshot 2026-09-02 231434" src="https://github.com/user-attachments/assets/e3e073ed-026e-4834-a451-1d07e79d05c9" /> | **Modes** | [Requirements, limits, and visible target states](Control-Center-Modes) |
| <img width="35" height="35" alt="Screenshot 2026-09-02 231444" src="https://github.com/user-attachments/assets/ecc2698e-5cbb-4482-a1c8-835724dfe60c" /> | **Profiles** | [Profile creation, selection, and activation](Control-Center-Profiles) |
| <img width="35" height="35" alt="Screenshot 2026-09-02 231452" src="https://github.com/user-attachments/assets/1eb1edd7-1283-43f8-b120-c84415fb27e3" /> | **Settings** | [Display options, sources, updates, and recovery](Control-Center-Settings) |
| <img width="35" height="35" alt="Screenshot 2026-09-02 231649" src="https://github.com/user-attachments/assets/ee0db9e9-e127-401c-af5a-3cf39366819c" /> | **Revert to saved configuration** | Reloads the last validated Profiles and AVISO files from disk |

Display has **Colors**, **Icons**, **Tags**, and **Rules** tabs. AVISO has **Geometry** and **Text** tabs. Left/Right or Home/End moves through a focused tab bar.

Each rail page has its own guide. The navigation row at the top of every guide moves directly between all seven Control Center pages.

## Runtime controls and configura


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







