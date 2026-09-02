# vSMR 2.0 user manual

vSMR 2.0 is a configurable airport surface-movement display that runs inside 32-bit EuroScope. It turns EuroScope target and flight-plan information into a working surface picture with airport maps, aircraft symbols and tags, runway alerts, inset windows, and optional controller integrations.

This manual is organized around the two interfaces used during a session: the **Runtime Menu** inside the radar screen and the **Control Center** used to define and maintain the display. It documents the current vSMR 2.0 Beta 5 interface without treating the manual as a release changelog.

![vSMR 2.0 Control Center showing the profile color editor](assets/screenshots/control-center-colors.png)

*An authentic render of the bundled vSMR 2.0 Beta 5 Control Center. The visible values are sanitized sample state.*

## Choose a starting point

| I want to... | Start with |
| --- | --- |
| Understand what vSMR 2.0 is | [[Introducing vSMR 2.0|Introducing-vSMR-2.0]] |
| Install it and prepare a first screen | [[Getting Started|Getting-Started]] |
| Operate the controls inside EuroScope | [[Runtime Menu and daily use|Runtime-Menu-and-Daily-Use]] |
| Understand which interface owns a setting | [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]] |
| Change the reusable presentation | [[Control Center|Control-Center]] |
| Diagnose or recover the installation | [[Troubleshooting and Diagnostics|Troubleshooting-and-Diagnostics]] |

## Two interfaces, one display

```mermaid
flowchart LR
    R[Runtime Menu<br/>select and operate] <--> S[(Live vSMR state)]
    C[Control Center<br/>define and configure] <--> S
    S --> E[EuroScope surface display]
```

The distinction is about purpose, not simply temporary versus saved. The Runtime Menu is the quickest place to choose the airport, profile, mode, groups, insets, and datalink actions. The Control Center defines profiles, modes, colors, icons, tags, rules, AVISO styling, alerts, groups, and data sources. Some Runtime Menu selections, notably the active profile and mode, are saved and shared with other screens using the same Profiles file.

## What you can do

- Build Night and Day AVISO presentations from airport GeoJSON data.
- Configure `NOVA`, aircraft-silhouette `Icon`, or `Triangle` targets and their trails.
- Design normal and detailed tags with conditional color rules.
- Create operational modes with requirements, status visibility, and airborne limits.
- Configure RIMCAS runway monitoring and warning presentation.
- Arrange AVISO, SRW 1, Weather, and Timer insets in airport-scoped presets.
- Use VACDM data, Hoppie CPDLC/PDC workflows, and native TrackAudio RDF when configured.

> [!WARNING]
> Validate profiles, airport data, runway geometry, alerts, and integrations away from live traffic before relying on them operationally. vSMR is an advisory EuroScope plug-in; it does not replace controller observation or local procedures.

## Reference

- [[Installation and Upgrades|Installation-and-Upgrades]]
- [[Command Reference|Command-Reference]]
- [[Data Files and Schemas|Data-Files-and-Schemas]]
- [[Backup and Rollback|Backup-and-Rollback]]
- [[Automatic Updates|Automatic-Updates]]
