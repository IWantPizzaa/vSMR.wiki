# EuroScope commands

Enter these commands in EuroScope's command/message bar in lowercase as shown.

## Control Center and data

| Command | Effect |
| --- | --- |
| `.smr` | Open Control Center Settings; when no vSMR radar screen exists, open the legacy CPDLC dialog |
| `.smr editor` | Open the Control Center |
| `.smr vsmr` | Alias for `.smr editor` |
| `.smr config` | Open Control Center Settings |
| `.smr profile` | Open Control Center Profiles |
| `.smr reload` | Reload runtime data on all open vSMR screens |
| `.smr aviso reload` | Reload the active AVISO GeoJSON |
| `.smr aviso editor` | Open the AVISO editor |

## Native RDF

| Command | Effect |
| --- | --- |
| `.smr rdf` | Show whether native TrackAudio RDF is enabled |
| `.smr rdf status` | Show whether native TrackAudio RDF is enabled |
| `.smr rdf on` | Enable RDF and save the setting |
| `.smr rdf off` | Disable RDF and save the setting |

## CPDLC and PDC reminders

| Command | Effect |
| --- | --- |
| `.smr connect` | Connect or disconnect Hoppie CPDLC |
| `.smr poll` | Poll Hoppie messages immediately |
| `.smr cdm` | Run a manual PDC reminder scan for the active airport |
| `.smr cdm auto status` | Show automatic reminder state and delay |
| `.smr cdm auto on` | Start automatic reminders with the saved delay |
| `.smr cdm auto off` | Stop automatic reminders |
| `.smr cdm auto <minutes>` | Set the delay and start automatic reminders |
| `.smr cdm cooldown status` | Show resend cooldown |
| `.smr cdm cooldown <minutes>` | Set resend cooldown |

## RIMCAS

| Command | Effect |
| --- | --- |
| `.smr draw` | Toggle RIMCAS runway-area drawing |
| `.smr status` | Print current RIMCAS runway states |

## Logging and diagnostics

| Command | Effect |
| --- | --- |
| `.smr log` | Toggle normal logging |
| `.smr log normal` | Enable concise logging |
| `.smr log verbose` | Enable detailed logging |
| `.smr log off` | Disable logging |
| `.smr log status` | Show logging state and path |
| `.smr diagnostics` | Write a redacted diagnostics report |
| `.smr diag` | Alias for `.smr diagnostics` |

Use normal logging for routine troubleshooting. Enable verbose logging only while reproducing a difficult problem, then turn it off again.

See [[Troubleshooting]] for report locations and privacy guidance.
