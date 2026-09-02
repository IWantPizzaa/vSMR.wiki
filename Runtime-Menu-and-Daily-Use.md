# Runtime Menu and daily use

The Runtime Menu is vSMR's compact operational control inside the EuroScope radar display. Use it to establish the current airport and presentation, choose the map content and inset arrangement needed now, and operate datalink. Use the [[Control Center|Control-Center]] when a reusable definition must change.

> [!IMPORTANT]
> No genuine native Beta 5 Runtime Menu screenshot is currently included in this draft. The bundled browser preview is hidden in operational host mode, omits current controls, and is **not** the menu drawn in EuroScope. It is intentionally not used as a screenshot or substitute illustration here.

## Open the section

| I want to... | Go to... |
| --- | --- |
| Identify every rail button, move or minimize the rail, or open the Control Center | [[Runtime Menu overview|Runtime-Menu-Overview]] |
| Set the airport, profile, or mode | [[Airport, Profile, and Mode|Runtime-Airport-Profile-and-Mode]] |
| Show or hide AVISO map groups | [[AVISO Groups|Runtime-AVISO-Groups]] |
| Show, reset, save, recall, or remove an inset arrangement | [[Insets and presets|Runtime-Insets-and-Presets]] |
| Connect CPDLC, poll Hoppie, or operate PDC reminders | [[CPDLC and PDC|Runtime-CPDLC-and-PDC]] |
| Follow a Control Center edit to its Runtime Menu or radar result | [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]] |

## Start the session

Work down the rail so that later choices use the intended airport and profile context:

1. Select the airport button and enter the exact four-letter ICAO.
2. Open **Profile** and choose the required presentation.
3. Open **Mode** and choose the position or traffic-state filter.
4. Open **Groups** and leave only the required AVISO layers visible.
5. Open **Insets** and load a preset, or arrange the four inset windows manually.
6. If needed locally, open **CPDLC / PDC**, check the credentials and connection, then verify reminder readiness.
7. Select **Open Control Center** only when a persistent definition or data source needs attention.

> [!WARNING]
> The airport button is operational context, not a caption. It chooses the AVISO, groups, weather, runway/RIMCAS context, and airport-keyed preset state for that radar screen. Automatic PDC reminders become unready if open vSMR radar screens do not agree on one valid four-letter airport.

## Daily check

- [ ] The airport button shows the intended four-letter ICAO on every open vSMR screen.
- [ ] **Profile** and **Mode** show the intended selections; colleagues know if several screens share the same Profiles source.
- [ ] The mode's requirements, airborne limits, and status visibility suit the position.
- [ ] Required **Groups** are visible on both the main AVISO view and AVISO inset.
- [ ] The intended inset preset is active, or **No preset** has deliberately cleared the inset layout.
- [ ] RIMCAS runway and visibility configuration is current.
- [ ] CPDLC and PDC reminder automation are deliberately connected/running or deliberately off.
- [ ] No save, validation, or connection error is present in EuroScope or the Control Center.

## Remember the scope

| Choice | Where it applies |
| --- | --- |
| Airport, menu placement/minimized state, live insets, active preset | This radar screen / ASR |
| AVISO group visibility | This radar screen, current session |
| Active profile and that profile's active mode | Every open screen using the same Profiles source |
| Preset definitions and airport default | Screens using the same Profiles source and airport |
| CPDLC connection and PDC reminder runner | The loaded plug-in session |

For the complete ownership map and every Control Center relationship, continue with [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]].
