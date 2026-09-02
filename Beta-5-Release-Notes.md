# What’s new in Beta 5

vSMR `2.0.0-beta.5` was released on 1 September 2026. This page focuses on changes that affect installation, configuration, or daily use. The [GitHub release](https://github.com/IWantPizzaa/vSMR/releases/tag/2.0.0-beta.5) and [project changelog](https://github.com/IWantPizzaa/vSMR/blob/main/CHANGELOG.md) remain authoritative for the complete engineering change list.

> [!IMPORTANT]
> Install Beta 5 manually with the complete ZIP and packaged installer; do not keep an older loader or copy only the runtime DLL. The currently published Beta 5 package is itself unsigned and internally marked non-publishable, with no detached update signature on the release. Its loader cannot authenticate a later remote update, so the first future package with a trusted signed loader must also be installed manually.

## New controls

| Change | Where | Operational effect |
| --- | --- | --- |
| **No preset** | Runtime Menu → Insets | Clears the active preset and linked movement, hides all four insets, and returns to the main AVISO-only layout |
| Maximum airborne altitude | Control Center → Modes | Omits targets above the limit from main AVISO and radar insets |
| Maximum ground speed | Control Center → Modes | Omits targets above the limit from those presentation views |
| AVISO Background | Control Center → AVISO → Geometry | Sets an airport-specific Night/Day background for main, AVISO inset, and SRW views |
| Tag Copy/Paste | Control Center → Display → Tags | Copies a complete normal/detailed tag definition; paste supports multiple selected definitions |
| Profile-color Copy/Paste | Control Center → Display → Colors | Accepts six-digit RGB and eight-digit RGBA hex clipboard values |

RIMCAS safety processing remains active for a target filtered by a display mode’s new altitude or speed limits.

## Changed workflows

### Saving and recovery

- Undo and Redo were removed from the Control Center.
- **Revert** remains and restores the last validated files.
- Normal profile and AVISO saves no longer create `.bak` files.
- Atomic replacement and failed-transaction rollback remain.
- An existing profile `.bak` is clearly labeled **legacy**, with its modification date and age shown before restoration.

### PDC reminders

Automatic reminders now fail closed. A queued message:

1. is bound to one unambiguous active airport;
2. requires a fresh target that is nearly stationary and within 5 NM of that airport;
3. can be submitted at most once for that callsign during the plug-in session;
4. waits for EuroScope’s command bar to consume the posted `.msg`;
5. is not automatically retried when the result is ambiguous.

### Holding points

Assignments now use the stable `VSMRHP/<value>` marker in flight-plan remarks. Beta 5 cleans duplicated legacy markers. For an assignment observed during the current plug-in session, it removes the marker when the local controller tracks the valid flight plan and its valid correlated target exceeds 50 kt.

### Rules

Runway and SID/custom matches now use an operator plus an editable value list. Both support `in` and `not in`, allowing one condition to express a controlled set of values.

### Arrival tag classification

An arrival at 40 kt or below uses the arrived presentation, including while still on a runway.

### Commands

Beta 5 removes the former CPDLC/PDC, RIMCAS debug, AVISO editor/reload, profile, configuration, and alias command families. Use their supported Runtime Menu or Control Center interfaces. The maintained command set is in [[Command Reference|Command-Reference]].

## Updated bundled data and hardening

- The package now contains the supplied five-profile configuration.
- The former bundled `Default` is named `Custom LFPG`; `Default` is restored from the Beta 2 profile set.
- Beta 5’s AVISO refresh protects locally edited maps by default.
- Profile and AVISO JSON inputs have strict size, depth, and item limits.
- Windows paths are Unicode-safe across installation and resource selection.
- Control Center navigation, content, and bridge messages are restricted and bounded.
- Updater timeouts, redirects, size checks, stream handling, process launch, signer verification, and rollback validation were hardened.

## Upgrade checklist

- [ ] Install the complete Beta 5 package manually.
- [ ] Confirm `2.0.0-beta.5` with `.smr diagnostics`.
- [ ] Review the restored `Default` and `Custom LFPG` profiles.
- [ ] Check mode altitude/speed limits.
- [ ] Check AVISO Background in both palettes.
- [ ] Review locally edited AVISOs and the update report.
- [ ] Revalidate RIMCAS runway pairs and timing.
- [ ] Re-enable PDC reminders only after reviewing the new eligibility rules.
- [ ] Stop using removed command aliases.
