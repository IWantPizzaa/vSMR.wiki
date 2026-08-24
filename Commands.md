# EuroScope commands

Enter these commands in EuroScope's command/message bar in lowercase as shown.

## Control Center and data

| Command | Effect |
| --- | --- |
| `.smr` | Open the Control Center Settings page; if no vSMR radar screen exists, open the legacy CPDLC credentials dialog |
| `.smr editor` | Open the Control Center |
| `.smr vsmr` | Alias for `.smr editor` |
| `.smr config` | Open the Control Center Settings page |
| `.smr profile` | Open the Control Center Profiles page |
| `.smr reload` | Reload vSMR runtime data on all open vSMR radar screens |
| `.smr aviso reload` | Force-reload the active AVISO GeoJSON |
| `.smr aviso editor` | Open the Control Center AVISO editor |

The Control Center autosaves valid edits; no Save command is required.

## Native RDF

| Command | Effect |
| --- | --- |
| `.smr rdf` | Show RDF state, TrackAudio connection state, and active-transmission count |
| `.smr rdf status` | Show the same status |
| `.smr rdf on` | Enable native RDF and save the setting |
| `.smr rdf off` | Disable native RDF and save the setting |

## CPDLC and PDC reminders

| Command | Effect |
| --- | --- |
| `.smr connect` | Connect to Hoppie, or disconnect/cancel when already connected or connecting |
| `.smr poll` | Poll Hoppie messages immediately |
| `.smr cdm` | Run one PDC-reminder eligibility scan for the active airport |
| `.smr cdm auto status` | Show automatic-reminder state and delay |
| `.smr cdm auto on` | Start automatic reminders with the saved delay |
| `.smr cdm auto off` | Stop automatic reminders |
| `.smr cdm auto <minutes>` | Set a non-negative delay and start automatic reminders |
| `.smr cdm cooldown status` | Show the resend cooldown |
| `.smr cdm cooldown <minutes>` | Set a non-negative resend cooldown |

`.smr cdm auto` without an argument also reports status. `.smr cdm cooldown` without an argument reports the cooldown. A delay of `0` is immediate; a cooldown of `0` prevents a repeat while the aircraft remains in the same eligibility period.

The same live controls are available from the Runtime Menu's **CPDLC / PDC** popup.

## RIMCAS

| Command | Effect |
| --- | --- |
| `.smr draw` | Toggle protected runway-area drawing on the active radar screen |
| `.smr status` | Print the active radar screen's runway states |

## Logging and diagnostics

| Command | Effect |
| --- | --- |
| `.smr log` | Toggle normal logging |
| `.smr log normal` | Enable concise normal logging |
| `.smr log verbose` | Enable detailed logging |
| `.smr log off` | Disable logging |
| `.smr log status` | Show logging state, mode, and path |
| `.smr diagnostics` | Write a redacted diagnostics report and display its path |
| `.smr diag` | Alias for `.smr diagnostics` |

Use normal logging for routine troubleshooting. Enable verbose logging only while reproducing a difficult issue, then turn it off. Diagnostics and logs remain local unless you choose to share them.

See [[Troubleshooting]] for locations, collection guidance, and privacy notes.
