# Control Center

The vSMR Control Center is a modeless local WebView2 window for persistent configuration. Open it from the Runtime Menu sliders button or with `.smr`. It remains owned by EuroScope, stays synchronized with the active vSMR radar screen, and remembers its native window position.

The interface is local; no web server is used. The x86 Microsoft Edge WebView2 Evergreen Runtime is required.

## Pages

| Page | Configuration |
| --- | --- |
| **Display** | Profile colors, target symbols and trails, tag definitions/options, and structured rules |
| **AVISO** | Geometry styles, grouped text styles, zoom visibility, and Night/Day palette selection |
| **Alerts** | Active RIMCAS types, Normal/LVP timing, monitored runway pairs, and visibility mode |
| **Groups** | AVISO group names, membership, order, and default visibility |
| **Modes** | Display-mode requirements and visible ground statuses |
| **Profiles** | Profile creation, duplication, deletion, naming, and activation |
| **Settings** | Resolution/FPS, automatic-update controls, Profiles/AVISO sources, EuroScope alias path, and recovery actions |

CPDLC connection and PDC reminder controls are not a Control Center page in beta.4. Open the envelope button in the native Runtime Menu. See [[CPDLC and PDC|CPDLC-and-PDC]].

## Automatic saving

There is no Save button. Valid configuration changes are saved automatically after a short debounce, normally about 300 ms after the latest edit.

- The editor remains usable while the background write completes.
- A newer change made during a write is queued and saved afterwards.
- Profile and AVISO changes use validated transactional writes and rotate recovery data.
- The full-window “Saving data” overlay was removed; only operations that genuinely require exclusive work can block the window.
- If an active file changed externally while an edit was pending, vSMR refuses to overwrite it and asks for a reload.

The left rail provides:

- **Undo** — restore and persist the previous editor snapshot;
- **Redo** — reapply and persist the next snapshot;
- **Revert** — cancel queued writes and restore the last validated configuration from disk.

Changing the active profile/mode, toggling a runtime group or inset, loading a preset, connecting CPDLC, running a reminder scan, or scheduling an updater action is an immediate operational action rather than an ordinary editor field.

## List controls

Beta.4 uses a shared compact list style across profile colors, tag definitions, rules, AVISO styles, groups, modes, and profiles.

- A subtle top/bottom fade and arrow indicate additional off-screen content.
- New, Duplicate, and Delete controls sit below manager lists.
- Delete uses a trash-can icon.
- Selection changes update the detail panel immediately.
- Tag-definition and AVISO style lists support multiple selection where the editor can apply one value to several definitions.

## Precise color editing

Profile, AVISO geometry, and AVISO text colors use the same editor:

- saturation/brightness palette;
- hue slider;
- hexadecimal value;
- Red, Green, and Blue channels;
- opacity where supported.

Hex, Hue, Red, Green, Blue, and Opacity values can be typed directly for reliable copy/paste. The swatch is a preview, not a second system-color-dialog button.

When NOVA is selected, the profile color list exposes the single applicable **Target** entry. That generic NOVA target entry is hidden for Icon and Triangle, whose applicable target colors remain available. Switching the target style refreshes the list.

## Settings page

Settings is intentionally one compact page:

- **left:** Display and Automatic updates;
- **right:** Data files and recovery actions.

The Profiles and AVISO source boxes show the active paths. **Computer…** activates a supported local file in place. **GitHub…** downloads a validated supported file to a collision-safe local location and activates it. The EuroScope alias field is read-only and follows the alias source detected from EuroScope.

**Restore .bak** restores the validated profile backup. **Bundled defaults** restores the packaged defaults after confirmation.

Beta.4 itself is an unsigned manual-install release, so its updater controls cannot install beta.4 from beta.3 or establish trust for a later release. See [[Installation and updates|Installation-and-Updates]].

## Preloading and startup

After the ASR and active screen state are initialized, vSMR preloads the hidden WebView2 Control Center. The first visible open may still wait for WebView2 or slow disk/security scanning, but it should no longer perform the entire cold initialization after the button is clicked.

If the Control Center is blank, slow, or opens outside the visible desktop, see [[Troubleshooting]].
