# Control Center: Display — Icons

The Icons tab controls the active profile's target symbol, scale, and position trail. Every valid change autosaves to the Profiles source.

![Beta 5 target icons and position trail page](assets/screenshots/control-center-icons.png)

*Orientation view. The embedded preview demonstrates the selected control state; it is not a live traffic or operational-range test.*

## Symbol

| Close-up | Control behavior |
| --- | --- |
| ![Target icon preview](assets/screenshots/details/icons-preview.png) | The preview updates as style, size, or trail state changes. It uses a representative symbol rather than an aircraft from the live radar screen. |
| ![Icon style and symbol-size controls](assets/screenshots/details/icons-style-size.png) | **Icon style** offers **NOVA**, **Icon**, and **Triangle**. **Symbol size** runs from 0.50× to 1.50× in 0.05 steps; the value appears beside the slider. |

Changing **Icon style** also changes which Target color rows appear under [[Display — Colors|Control-Center-Display-Colors]]: NOVA uses its generic target color; Icon and Triangle use role/status color families.

## Position trail

| Close-up | Control behavior |
| --- | --- |
| ![Show moving-aircraft trail toggle](assets/screenshots/details/icons-trail-toggle.png) | **Show moving-aircraft trail** enables or disables recorded position points. Turning it off also disables both point-count sliders. |
| ![Ground and airborne trail-point sliders](assets/screenshots/details/icons-trail-points.png) | **Ground points** and **Airborne points** independently accept 0–16. The number beside each slider is the stored count. |

```mermaid
flowchart LR
    S[Icon style] --> P[Target symbol]
    Z[Symbol size] --> P
    E[Trail enabled] --> Q{Enabled?}
    Q -- Yes --> G[Ground points]
    Q -- Yes --> A[Airborne points]
    Q -- No --> N[Point controls disabled]
```

## Resolution note

The **Settings → Resolution** choice stores the small-target icon-boost resolution preset across every profile in the active Profiles source. It does not resize the Control Center. See [[Settings|Control-Center-Settings]] for the honest Beta 5 behavior boundary.

## Safe exercise

1. Use a duplicate profile.
2. Try each style at the intended EuroScope resolution.
3. Check stationary, moving-ground, and airborne examples.
4. Test the shortest and longest trails away from live traffic.
5. Confirm that dense traffic remains readable with tags enabled.

## Related pages

- [[Display — Colors|Control-Center-Display-Colors]]
- [[Display — Tags|Control-Center-Display-Tags]]
- [[Profiles|Control-Center-Profiles]]
- [[Settings|Control-Center-Settings]]
- [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]]
