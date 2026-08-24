# vSMR 2.0.0-beta.4 release notes

vSMR **2.0.0-beta.4** was released on 24 August 2026. It is a major beta update to the display, AVISO data, Control Center, RIMCAS configuration, target presentation, and ground-controller workflow.

> Beta.4 is distributed as an unsigned manual-install release. Close EuroScope and install the complete archive. Do not try to update by copying only `vSMR.Runtime.dll` or only `vSMR_Data`.

## Upgrade requirement

Beta.4 raises the bootstrap loader requirement from `1.0.0` to `1.1.0`. A beta.3 installation cannot replace its already loaded bootstrap DLL automatically.

1. Download `vSMR-2.0.0-beta.4.zip` from [GitHub Releases](https://github.com/IWantPizzaa/vSMR/releases/tag/2.0.0-beta.4).
2. Close EuroScope completely.
3. Extract the complete archive.
4. Run the packaged installer against the EuroScope plug-in directory.
5. Start EuroScope and verify the active airport, profile, AVISO palette, RIMCAS runways, groups, and inset preset.

See [[Installation and updates|Installation-and-Updates]] for the exact command and rollback procedure.

## Main additions

### Night and Day AVISO palettes

Bundled airport maps now hold both palettes in one GeoJSON document. The AVISO editor toolbar switches Night and Day for the main view and AVISO inset together. Geometry and text color edits apply to the selected palette while zoom, visibility, typography, width, and opacity remain shared.

Beta.4 performs a mandatory all-airport AVISO migration so the bundled files receive the new palette schema. It also removes the obsolete `LFMM.geojson` and `LFPG_Dyna_fixed.geojson` files. LFPG now uses the normal `LFPG.geojson`; dynamic controller-ownership rendering was removed.

### Holding points shared through EuroScope

The `holdingpoint` tag token and the `vSMR / Holding Point` EuroScope list item store values such as `A3` in EuroScope's synchronized scratchpad. No additional server is required.

Clicking the item in a normal or detailed vSMR tag opens a runway-aware holding-point list. `[...]` permits manual entry. An empty normal tag has no holding-point row; an empty detailed tag shows the clickable `HP` placeholder. The bundled catalogue covers the available French vSID airport/runway intersection data.

### Target symbols and trails

- NOVA restores the original vSMR-style primary return, cyan afterglow, white history dots, and Mode C diamond/cross.
- Icon uses aircraft dimensions and filled trail bubbles that grey and fade with age.
- Triangle uses shrinking hollow trail circles.
- Icon and Triangle scale correctly with radar zoom.
- The symbol-size control applies a proportional `0.50×` to `1.50×` adjustment around the real/default size.

### EuroScope rotation synchronization

AVISO geometry, targets, tags, trails, RIMCAS overlays, hit-testing, panning, and zoom now follow EuroScope's native **Rotate screen** setting. The removed vSMR-specific rotation field is no longer exposed as a competing user setting.

## Control Center changes

- Configuration changes save automatically after a short debounce without blocking the editor.
- Undo, Redo, and Revert operate on the automatically saved configuration history.
- The hidden Control Center is preloaded after ASR initialization to reduce first-open delay.
- Display, AVISO, Alerts, Groups, Modes, Profiles, Settings, and the native CPDLC/PDC popup were reorganized into compact layouts.
- Geometry and Text use group/style lists and the same precise color editor as profile colors.
- Multiple tag definitions can be selected and edited together.
- Structured-rule sources, tokens, and conditions use supported-value lists rather than free-form match text.
- Obsolete editors, captions, filters, and unused profile options were removed.

See [[Profiles and display modes|Profiles-and-Display-Modes]], [[Targets, tags, and rules|Targets-Tags-and-Rules]], and [[AVISO maps and groups|AVISO-Maps-and-Groups]].

## Insets, weather, and interaction

- AVISO and SRW use EuroScope's **Sector / Inactive Sector Background** color and a thin black outer border.
- The fallback inactive-sector background is `#434A4F`.
- AVISO/SRW tag corner style follows the active rounded-corner setting.
- Right-clicking an SRW tag opens EuroScope's Assume/Handoff list.
- The METAR inset has responsive layouts, a larger highlighted raw METAR, corrected wind direction display, QNH, variation, and runway wind components.
- AVISO movement no longer produces the transient one-pixel cross seam at the viewport centre.
- The original timer alarm sound is restored.

## RIMCAS and datalink corrections

- RIMCAS configuration is consolidated into one Alerts page.
- Alert-type selections persist correctly through autosave.
- An empty profile runway list again inherits EuroScope's selected runways.
- `STAT RPA` waits 25 seconds after an aircraft enters Departure status, avoiding a normal takeoff-clearance readback alert.
- CPDLC connection and PDC reminder controls now use a compact native Runtime Menu popup.
- Login callsign and password are edited separately; reminder delay and cooldown use minute steppers.
- Next Frequency selects the lowest staffed departure position responsible for clearance delivery.
- TSAT remains the primary optional PDC time; CTOT is secondary.

## Reliability fixes

- Rotated AVISO views retain their last valid raster during panning instead of intermittently disappearing.
- Synchronized holding-point/scratchpad redraws are coalesced onto EuroScope's normal UI timer, avoiding recursive full-frame refresh bursts.
- Day/Night selection is synchronized across open vSMR screens, and fallback raster previews cannot display the previous palette while a replacement is built.
- Main-view zoom no longer causes AVISO or SRW inset fills to inherit the active-sector background.
- Automatic reminders always observe the complete monotonic delay and are reset safely when the session, airport, controller, VACDM freshness, TOBT, delay, or Run state changes.
- Zero reminder cooldown means at most one reminder for an eligibility period; composer/transmission activity and bounded retries prevent duplicates and floods.
- Automatic command submission preserves EuroScope's existing command-bar text, selection, and focus.
- Group creation, duplication, and deletion refresh the Groups list immediately.
- Crash handling no longer treats handled first-chance exceptions as fatal reports, and dump creation runs through the external WER callback rather than unstable in-process DbgHelp work.

## After upgrading

Before controlling, verify:

- the diagnostics report identifies `v2.0.0-beta.4` and `RELEASE-METADATA.json` identifies loader `1.1.0`;
- the intended airport map and Night/Day palette are active;
- locally customized AVISO data was migrated as expected;
- RIMCAS runway pairs and alert types are correct;
- target symbol scale, trails, tag definitions, and rules are suitable;
- holding-point entries appear in the desired EuroScope lists;
- each airport's inset preset still matches the screen layout.

Use [[Troubleshooting]] and [[Diagnostics and crash reports|Diagnostics-and-Crash-Reports]] if the result differs from the expected configuration.
