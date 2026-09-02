# Command reference

Enter vSMR commands in EuroScope's command/message bar. Commands are case-insensitive; the examples below use lowercase. Beta 5 intentionally keeps a small command surface; routine airport, profile, mode, AVISO, RIMCAS, inset, CPDLC, and PDC actions are available through the Runtime Menu or Control Center.

## Control Center and data

| Command | Effect |
| --- | --- |
| `.smr` | Open the Control Center on **Settings** for the first active SMR radar screen |
| `.smr editor` | Open the Control Center on **Display** for the first active SMR radar screen |
| `.smr reload` | Reload runtime data on the open vSMR radar screens |

`.smr` and `.smr editor` need an active **SMR radar display**. If none exists, vSMR reports that it cannot open the window.

`.smr reload` reloads configuration/data; it does not install a release, replace the top-level loader, or bypass validation. Use it after fixing a valid local Profiles or AVISO file outside the Control Center.

## Diagnostics and logging

| Command | Effect |
| --- | --- |
| `.smr diagnostics` | Write a redacted support report and display its path |
| `.smr diag` | Alias for `.smr diagnostics` |
| `.smr log` | Toggle normal logging on or off |
| `.smr log status` | Show whether logging is enabled, its level, and its path |
| `.smr log normal` | Enable concise operational logging |
| `.smr log verbose` | Enable detailed trace logging for a short reproduction |
| `.smr log off` | Disable logging |

The handler also accepts `on`, `enable`, `1`, and `n` as aliases for `normal`; `v` for `verbose`; and `disable` and `0` for `off`. Use the full canonical forms above in procedures and support reports.

`vsmr.log` is written beside the loaded `vSMR.dll` and rotates to `vsmr.log.1` at approximately 4 MiB. Review reports and logs before sharing because callsigns and local paths may remain. See [[Troubleshooting and diagnostics|Troubleshooting-and-Diagnostics]].

## Native RDF

| Command | Effect |
| --- | --- |
| `.smr rdf on` | Enable the native RDF overlay and remember the setting |
| `.smr rdf off` | Disable the native RDF overlay and remember the setting |

Beta 5 does not provide `.smr rdf status`. Native RDF listens for TrackAudio at `ws://127.0.0.1:49080/ws`; see [[Native RDF|Native-RDF]].

## Commands removed in Beta 5

The following older command families are not part of the Beta 5 command handler:

- `.smr vsmr`, `.smr config`, and `.smr profile` aliases;
- `.smr aviso editor` and `.smr aviso reload`;
- `.smr connect`, `.smr poll`, and `.smr cdm ...`;
- `.smr draw` and `.smr status` RIMCAS debug commands;
- `.smr rdf` and `.smr rdf status`.

Use these supported interfaces instead:

| Task | Beta 5 interface |
| --- | --- |
| Choose airport/profile/mode or manage insets | Runtime Menu |
| Configure profiles, modes, tags, rules, AVISO, groups, and RIMCAS | Control Center |
| Connect CPDLC, poll, compose PDC, or run reminders | Runtime Menu → **CPDLC / PDC** |
| Queue a verified official AVISO refresh | Control Center → Settings → **Reload AVISOs** |
| Reload a valid local configuration file | `.smr reload` |

The Settings **Reload AVISOs** action queues an authenticated release-data operation for the next startup; it is not equivalent to the removed `.smr aviso reload` command. See [[Automatic updates|Automatic-Updates]].
