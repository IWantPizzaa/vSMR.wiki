# Introducing vSMR 2.0

vSMR 2.0 is a configurable surface-movement radar display for 32-bit EuroScope. It uses EuroScope aircraft, flight-plan, runway, and controller information to build an airport surface picture with targets, trails, tags, map geometry, alerts, and secondary views. It is a plug-in rather than a standalone radar client: EuroScope remains the source of the live operational context.

## A familiar purpose

The vSMR lineage begins with the [pierr3/vSMR project](https://github.com/pierr3/vSMR). The version familiar to many French controllers through Alexis Balzano is the maintained [AlexisBalzano/vSMR fork](https://github.com/AlexisBalzano/vSMR) of that project. The current [vSMR 2.0 project](https://github.com/IWantPizzaa/vSMR) continues this family and credits its contributors; it should not be described as an unrelated product or as a project originally authored by Alexis Balzano.

If you know the AlexisBalzano-maintained build, the radar's purpose will feel familiar. Aircraft returns and trails, configurable tags, RIMCAS, secondary radar views, and Hoppie datalink remain recognizable concepts. The largest change for the user is the working model: immediate operational controls and persistent configuration now have clear, coordinated homes.

### What changes for a classic-vSMR user

| Familiar concept | vSMR 2.0 working model |
| --- | --- |
| Controls close to the radar display | A native Runtime Menu keeps the current airport, profile, mode, groups, insets, and datalink actions on the EuroScope canvas |
| Configuration maintained outside the live picture | A dedicated Control Center exposes structured, validated editors that update the live model and save automatically |
| One apparent collection of settings | State is deliberately scoped: some choices belong to one radar screen, some to the shared Profiles source, some to the active airport's AVISO, and some only to the running session |
| Reusable display configuration | Profiles now coordinate colors, symbols, tags, rules, modes, and RIMCAS, while named AVISO groups and airport-keyed inset presets connect configuration to daily use |
| Optional controller data and services | VACDM data, PDC composition/reminders, and native TrackAudio RDF are integrated into the same documented workflow when configured |

This is a practical orientation, not a claim that every familiar capability was invented in 2.0. The important difference is how the current interface brings those capabilities together and makes their ownership visible.

## The two-interface model

```mermaid
flowchart LR
    R[Runtime Menu<br/>operate the current session] <--> L[(Shared live model)]
    C[Control Center<br/>define the presentation] <--> L
    L --> M[Main surface view]
    L --> I[AVISO and SRW 1]
    L --> A[RIMCAS and RDF overlays]
```

The native **Runtime Menu** is drawn inside the vSMR radar screen. Use it to set that screen's active airport, choose a profile or mode, change AVISO group visibility, operate insets and presets, and access CPDLC/PDC. It is designed for actions that must remain close to the live display.

The **Control Center** is the structured editor for profiles, modes, colors, target icons, tag definitions, rules, AVISO geometry and text, RIMCAS settings, groups, and data sources. Valid edits update the live model and save automatically; there is no routine Save button. **Revert to saved configuration** restores the last validated files when an edit must be abandoned.

The boundary is purpose, not simply “temporary” versus “saved.” Selecting a profile or mode in the Runtime Menu persists that choice in the shared Profiles source and reloads every open vSMR screen using it. By contrast, an airport, palette, inset layout, or active preset belongs to one radar screen, while AVISO group visibility is session-only for that screen.

## What 2.0 brings together

vSMR 2.0 organizes its main capabilities as one connected display system:

- airport-specific AVISO GeoJSON maps with Night and Day styling, text, backgrounds, and groups;
- reusable profiles containing symbols, trails, tag layouts, colors, rules, RIMCAS settings, and named display modes;
- AVISO, SRW 1, Weather, and Timer inset windows with airport-scoped layout presets;
- VACDM values for tags, rules, modes, PDC composition, and conservative reminder eligibility;
- Hoppie CPDLC/PDC workflows and native TrackAudio RDF when their external services are configured.

The active airport ties much of this together. It selects the airport map and presets and provides context for weather, RIMCAS, and automatic PDC reminders. Confirm it before changing airport-specific data or beginning an operational session.

## Continue

Read [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]] to learn where each choice is stored. Then follow [[Getting Started|Getting-Started]] for a first session or open the [[Runtime Menu guide|Runtime-Menu-and-Daily-Use]] for the operational controls.
