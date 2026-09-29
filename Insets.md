vSMR provides four native inset windows: **AVISO**, **SRW 1**, **Weather**, and **Timer**. Insets provide secondary information and controls without leaving the EuroScope radar display.

Open, hide, reset, and manage their layouts from [Runtime Menu → Insets](Runtime-Menu#insets-and-presets).


Retained inset screenshots are illustrative examples from an earlier build; colors and tag layouts depend on the current profile and theme.

## AVISO

<img src="assets/screenshots/Inset-AVISO.png"
     alt="AVISO inset showing the airport map and aircraft"
     width="360"
     align="left">

**AVISO** is a second viewport of the active airport map. It shares the main display's Dark/Light/Real palette, where available and the [Runtime Menu's group visibility](Runtime-Menu#groups).

When a preset contains **Linked movement**, AVISO follows the main geographic center and scale. Otherwise, it keeps an independent view.

The Runtime popup has no Linked movement switch. Load a preset that already contains the required state or select **No preset** to clear it.

Map geometry, text, colors, and zoom visibility are configured on [Control Center - AVISO](Control-Center-AVISO). Group names and membership are configured on [Control Center - Groups](Control-Center-Groups).

Map-label visibility adapts to the drawable inset size using the inset-to-host diagonal ratio, capped at 1. Smaller insets hide close-range labels sooner to reduce clutter. **Font and halo sizes do not shrink automatically.** This applies to AVISO insets on both native vSMR and CoFrance; aircraft tags and main-view labels are unchanged.

<br clear="left">

## SRW 1

<img src="assets/screenshots/Inset-SRW.png"
     alt="SRW 1 inset showing runway geometry"
     width="320"
     align="left">

**SRW 1** is a focused surface-radar view. It uses the same captured target scene, profile colors, tag definitions, RIMCAS state, and AVISO palette as the main display.

When the window is floating, select **F** in its title bar to choose the altitude filter. Values run from `500` to `9500`, plus `UNL` and the current EuroScope transition altitude.

If traffic is missing, check this filter and the active [mode's altitude and speed limits](Control-Center-Modes#limits-and-visible-statuses).

Right-clicking an SRW tag background opens EuroScope's Assume/Handoff interaction.

Configure target presentation on [Control Center - Display](Control-Center-Display) and runway alerts on [Control Center - Alerts](Control-Center-Alerts).

<br clear="left">

## Weather

<img src="assets/screenshots/Inset-Metar.png"
     alt="Metar weather inset"
     width="300"
     align="left">

The Runtime Menu calls this inset **Weather**; its window title is **Metar**.

It displays the current report with wind direction and speed, QNH, variation, runway headwind/crosswind, and highlighted raw METAR groups.

QNH has a dedicated high-contrast strip with larger digits, including a pressure-first compact layout. The wind rose uses a shaded face, cardinal markers and a tapered gradient from the wind-from bearing toward the center. Calm/variable wind and variation arcs remain supported.

Headwind and crosswind depend on the active airport and runway context. Treat missing or stale weather as unavailable.

Change the active airport from the [Runtime Menu](Runtime-Menu#airport).

<br clear="left">

## Timer

<img src="assets/screenshots/Inset-Timer.png"
     alt="Timer inset with one to four minute controls"
     width="150"
     align="left">

**Timer** provides four independent countdowns: **1M**, **2M**, **3M**, and **4M**.

The entire Timer follows the Settings Night/Day theme, including running, hover and expired states, without resetting countdowns. Timer and CPDLC audio have embedded fallbacks if their external WAV files are missing or cannot be played; Windows volume/mute and the selected output device still apply.

Unlike the other insets, Timer has a fixed compact size. It can be positioned against an edge or corner but does not use the resizable map-style layout.

<br clear="left">

     

| Interaction | Result |
| --- | --- |
| Left-click a cell | Start its countdown |
| Right-click a cell | Reset that countdown |
| Countdown expires | Show `0:00` and play the configured alarm |


> [!IMPORTANT]
> Runtime Menu **Reset**, hiding Timer, and selecting **No preset** do not cancel a running countdown. A hidden timer continues and may still sound.
>
> Right-click its cell when the countdown must be cleared.

## Presets

Inset presets save complete window arrangements so a working layout can be restored without repositioning each inset manually.

After arranging the insets, select **Save current** from [Runtime Menu → Insets](Runtime-Menu#insets-and-presets). vSMR creates and activates a unique preset name. Rename it, then load it once to verify the layout.

## Aircraft presentation

AVISO and SRW share the active profile's icons and normal/detailed tags, including interactive detailed hover fields and optional per-line backgrounds. AVISO uses automatic tag deconfliction and draws target symbols beneath tags.

Resolution presets scale map/aircraft rendering inside these views. They do not resize inset title bars, borders/buttons, Weather or Timer. UI theme colors are independent of the map palette. Ground-aircraft RDF indications are suppressed in SRW; see [Native RDF](Native-RDF).
