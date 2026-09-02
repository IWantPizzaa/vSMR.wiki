# Control Center: Display — Colors

The Colors tab edits the active profile's tag, target, RIMCAS, and SRW 1 colors. Changes autosave to the Profiles source; they do not change the AVISO Night/Day palette.

![Beta 5 profile color editor](assets/screenshots/control-center-colors.png)

*Orientation view using compact sample values. Always judge operational colors in EuroScope, not from the editor swatch alone.*

## Choose a color

| Close-up | Control behavior |
| --- | --- |
| ![Profile color families and rows](assets/screenshots/details/colors-list.png) | **Profile colors** is grouped into **Tags**, **Targets**, **RIMCAS**, and **SRW 1**. Select a row to edit it; its square is the current color. Select a section heading to collapse or expand it. |
| ![Color Copy and Paste buttons](assets/screenshots/details/colors-copy-paste.png) | **Copy** places the selected value on the clipboard as `#RRGGBBAA`. **Paste** accepts RGB or RGBA hex, with or without `#`; an RGB value becomes fully opaque. |

Tag families are further divided into Departure, Arrival, Uncorrelated, and General colors. The Target list responds to **Icon style**: **NOVA** exposes its generic target color, while **Icon** and **Triangle** expose departure/arrival target colors.

## Edit the selected value

| Close-up | Control behavior |
| --- | --- |
| ![Saturation and brightness field with preview swatch](assets/screenshots/details/colors-picker.png) | Drag in the large field to choose saturation horizontally and brightness vertically. The checkerboard preview shows both color and transparency. Arrow keys move by 1%; Shift+Arrow moves by 5%. |
| ![Hex color field](assets/screenshots/details/colors-hex.png) | **Hex** accepts a six-digit RGB value. The editor waits for a complete valid value before committing it. |
| ![Hue, RGB, and opacity channel controls](assets/screenshots/details/colors-channels.png) | **Hue** is 0–360. **Red**, **Green**, and **Blue** are 0–255. **Opacity** is 0–100%. Use either each slider or its value field. |

All controls describe the same selected color. Moving a channel updates Hex, the saturation/brightness cursor, and the preview immediately.

## Runtime relationship

```mermaid
flowchart LR
    C[Active-profile color] --> U{Where used?}
    U --> T[Target or tag presentation]
    U --> R[RIMCAS conflict / alert colors]
    U --> S[SRW 1 lines and runway]
    P[AVISO Night / Day palette] -. separate .-> B[Airport map colors]
```

Structured rule colors can override a base Target, Tag, or Text color only when the active [[Mode|Control-Center-Modes]] has **Structured rules** enabled.

## Safe exercise

1. Duplicate and activate a test profile.
2. Copy the original color so it can be restored exactly.
3. Change one channel and wait for autosave.
4. Check normal/detailed tags and both AVISO palettes in a safe EuroScope session.
5. Paste the saved value back when finished.

## Related pages

- [[Display — Icons|Control-Center-Display-Icons]]
- [[Display — Tags|Control-Center-Display-Tags]]
- [[Display — Rules|Control-Center-Display-Rules]]
- [[Profiles|Control-Center-Profiles]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]

