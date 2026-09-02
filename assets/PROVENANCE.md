# Visual provenance

No image in this draft was created or edited with an AI image generator.

## Authentic Control Center captures

The twelve `control-center-*.png` files at the root of `assets/screenshots/` are browser captures of the Control Center shipped at repository tag `2.0.0-beta.5` (`597a24c`). Microsoft Edge `152.0.4191.53` rendered the bundle locally in host-mode layout at the production client size of 728 × 500 pixels.

The rendered `app-bundle.js`, `data.js`, and `styles.css` match their packaged `Release/vSMR_Data/vSMR_webUI` copies byte for byte. After line-ending normalization, the capture `index.html` matches the packaged file except for one appended deterministic capture-helper script. That helper disables animation and caret rendering, opens the requested real page, and uses the application's own controls to expose a documented state. It does not replace or redraw the interface.

Seven additional 728 × 500 captures under `assets/screenshots/states/` expose states not visible in the original set. The helper produced them through the real UI actions:

- opening the Rules **Status** checklist;
- opening Groups **Add/remove…**;
- opening the Profiles **GitHub…** dialog;
- using **Duplicate profile** to expose **Set active**;
- selecting the inactive `Tower` mode;
- adding a second AVISO geometry selection with the real multi-selection event;
- selecting the AVISO text **Halo** color target.

The visible records and values are the bundle's compact offline-preview/sample state. They are not packaged operational defaults or recommended settings. No credentials, live callsigns, network response, or personal configuration file was loaded.

## Deterministic close-up crops

Every PNG under `assets/screenshots/details/` is an unscaled rectangular crop of one of the authentic captures above. No pixels were painted, replaced, retouched, or generatively filled. `assets/screenshots/CROP_MANIFEST.tsv` records the source file and exact `x`, `y`, `width`, and `height` for every crop. `assets/screenshots/SHA256SUMS.txt` records every PNG hash.

The close-ups intentionally retain a small amount of surrounding UI so the control remains recognizable while avoiding an unrelated full-window image.

## Runtime Menu boundary

The browser-only Runtime Menu preview is deliberately excluded. Beta 5's operational Runtime Menu is drawn natively inside EuroScope, while the browser preview is hidden in host mode and omits or changes current actions. Presenting it as an operational screenshot would be misleading.

No sanitized native Beta 5 Runtime Menu capture is present in this working copy. Until a maintainer performs an offline EuroScope capture session, Runtime Menu pages use editable, source-accurate Mermaid schemes and control/state tables instead of fabricated imagery.

## Schemes

Concept, ownership, and workflow schemes are editable Mermaid source embedded in the Markdown pages. They are factual diagrams derived from the Beta 5 interface and code paths; they are not generated raster artwork.
