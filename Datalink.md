# Datalink: VACDM, CPDLC, and PDC

Beta 5 integrates VACDM data with tags and rules, provides a Hoppie CPDLC connection, composes PDC clearances, and can run conservative automatic PDC reminders.

The supported operational interface is **CPDLC / PDC** in the native Runtime Menu plus the EuroScope **Datalink menu**. Older command-based CPDLC/PDC workflows were removed. Start with [[CPDLC and PDC|Runtime-CPDLC-and-PDC]] for the Runtime Menu controls; this page provides the operational and reference detail.

## Prerequisites

Before using the full CPDLC/PDC workflow:

- set one unambiguous four-letter active airport;
- obtain a valid Hoppie logon code;
- use a controller login callsign appropriate for the session;
- confirm the VACDM service is configured and current when its values are required;
- confirm EuroScope has found the alias file containing the <code>.cdm</code> reminder text;
- test away from live operations.

The CPDLC connection itself requires a EuroScope controller login plus the callsign and Hoppie code. The PDC composer separately uses EuroScope flight-plan/controller data and, when current, VACDM data. PDC reminders require a controller login, active airport, current VACDM snapshot, and <code>.cdm</code> alias; they post through EuroScope's command bar and do not require the Hoppie CPDLC connection.

The EuroScope alias path is displayed read-only in [[Control Center: Settings|Control-Center-Settings]] under **EuroScope alias**. A reminder entry can use the normal form <code>.cdm .msg $aircraft YOUR REMINDER TEXT</code>; Beta 5 removes the optional <code>.msg</code> and <code>$aircraft</code> prefixes and supplies the callsign when it posts the command.

## Configure and connect

Use [[CPDLC and PDC|Runtime-CPDLC-and-PDC]] for the exact Runtime Menu flow. Set the Login callsign and Hoppie password, use **Poll** only for a one-off request, and choose **Connect** for normal connected operation. **Cancel** stops a pending connection attempt; **Disconnect** ends an established connection.

The saved Hoppie credential is protected with Windows DPAPI. Do not include it in screenshots, diagnostics attachments, issue text, or copied configuration.

The panel may show **Polling...** while a request is in progress.

## Datalink workflow

~~~mermaid
sequenceDiagram
    participant Pilot
    participant H as Hoppie
    participant V as vSMR
    participant E as EuroScope
    Pilot->>H: CPDLC request/message
    V->>H: Poll while connected
    H-->>V: Request or message
    V-->>E: Datalink tag/list state
    E->>V: Open Datalink menu
    V-->>E: PDC or message composer
    E->>V: Review and send
    V->>H: Controller response
~~~

vSMR registers the EuroScope list item **Datalink clearance** and its **Datalink menu** function. Add them to the relevant EuroScope list/tag setup if your local configuration does not already expose them.

## Use the Datalink menu

Open **Datalink menu** for the aircraft. Its exact actions are:

| Action | Use |
| --- | --- |
| **Confirm** | Open the PDC composer with available flight-plan, frequency, and VACDM data prefilled |
| **Message** | Open a general message composer |
| **Standby** | Send a STANDBY response |
| **Voice** | Send the unable/call-on-frequency response |
| **Reset** | Clear that callsign's request, standby/message/WILCO display flags, pending message, and clearance-sent marker |
| **Close** | Close the menu |

Review every prefilled field. Availability does not guarantee operational correctness.

**Reset** does not cancel a queued reminder, clear its cooldown/submission history, or clear a PDC composer already in flight.

## Compose a PDC

The PDC dialog groups:

| Group | Fields |
| --- | --- |
| **Flight** | **Callsign**, **Aircraft**, **ADEP**, **ADES** |
| **Clearance** | **RWY**, **SID**, **Initial climb**, **Squawk**, **TSAT**, **CTOT**, **Next frequency** |
| Request/message | **Pilot request**, **Additional message** |
| Actions | **Cancel**, **Send PDC** |

Use this review sequence:

1. Match Callsign, Aircraft, ADEP, and ADES to the EuroScope flight plan.
2. Verify RWY and SID against the active airport and current clearance.
3. Verify Initial climb, Squawk, and Next frequency.
4. Treat TSAT and CTOT as data to validate, not authority to send.
5. Read the Pilot request.
6. Add only necessary text under Additional message.
7. Select **Send PDC** only after the whole clearance is correct.

### How Next frequency is selected

For the flight-plan origin, Beta 5 looks for the lowest staffed departure-chain position with a valid primary frequency in this order: Delivery, Ramp, Ground, Tower, Approach/Departure, then Center. At LFPG, north/south runway affinity breaks otherwise suitable local-position ties. If no matching origin position is found, the coordinated next controller is the first fallback, followed by your own primary frequency.

Runway and SID come from the flight plan; TSAT and CTOT come from a current matching VACDM record. The <code>.cdm</code> alias has no role in PDC field prefilling. Always review the chosen frequency and every other value before sending.

## Run automatic PDC reminders

The **PDC REMINDERS** section provides:

- **Delay** with minus/plus minute steppers;
- **Cooldown** with minus/plus minute steppers;
- **Check now**;
- **Run** or **Stop**.

The initial Delay is 5 minutes and the initial Cooldown is 60 minutes. Both accept 0 to 1440 minutes and are stored in EuroScope's plug-in settings. **Run/Stop is session-only and always reloads stopped.** Selecting **Stop** clears the recurring tracker and reminders queued by automatic mode.

> [!WARNING]
> **Check now is not a dry run.** It immediately scans and queues reminders for every currently eligible callsign, bypassing Delay. It still applies the safety gates and cooldown. Test it only where sending the resulting EuroScope <code>.msg</code> commands is safe.

Beta 5 reminders fail closed. An automatic reminder requires:

1. one unambiguous active airport that matches the flight-plan origin;
2. a valid, correlated target with a position no more than 15 seconds old;
3. a non-simulated flight plan that has not started and has no ground status;
4. reported ground speed from 0 to 5 kt and absolute vertical speed no greater than 300 ft/min;
5. a target within 5 NM of the active airport;
6. controller connection plus current VACDM and a valid <code>.cdm</code> alias context;
7. no submitted TOBT in the VACDM snapshot;
8. continuous eligibility for the configured **Delay**;
9. no clearance already sent or in flight, and no earlier reminder command submission for that callsign in this plug-in session when automatic mode is evaluating it.

When eligible, the reminder is bound to that airport and queued for EuroScope. A current global VACDM snapshot is required, but the absence of a matching per-aircraft VACDM record does not by itself suppress a reminder; a present submitted TOBT does. vSMR waits until EuroScope's command bar consumes the posted <code>.msg</code> before marking the action complete.

vSMR fails closed whenever the airport or eligibility gates fail. Before <kbd>Enter</kbd> is posted, it makes at most 20 command-line injection attempts, spaced five seconds apart. Once <kbd>Enter</kbd> is posted, ambiguous command consumption is not retried, avoiding a duplicate message. An aircraft that later becomes newly eligible must complete a fresh **Delay**.

Automatic mode is one-shot per callsign for the plug-in session. A command submission started by **Check now** also blocks a later automatic submission for that callsign; cooldown still governs whether a later manual **Check now** can queue it again.

## VACDM in tags, modes, and rules

VACDM exposes TOBT, TSAT, TTOT, ASAT, AOBT, ATOT, ASRT, AORT, and CTOT to structured rules. Modes can require **Valid TSAT** or **Active TOBT**.

The selected Profiles document configures VACDM once in its shared <code>_vsmr</code> metadata record. Set <code>vacdm.server_url</code> to a valid public HTTPS base URL, such as the packaged Beta 5 value <code>https://cdm.vatsim.fr</code>; the runtime appends <code>/api/v1/pilots</code>. A missing or invalid value disables VACDM polling. Beta 5 normally polls every 15 seconds and treats a snapshot older than 60 seconds as unavailable for reminder safety gates.

~~~mermaid
flowchart LR
    V[VACDM pilot data] --> T[Tag values]
    V --> R[Structured color rules]
    V --> M[Mode requirements]
    V --> P[PDC prefilling and reminder readiness]
~~~

If VACDM is unavailable or stale:

- VACDM tag values can be empty;
- dependent rules need not match;
- a mode with a VACDM requirement can filter the target;
- automatic PDC reminders remain unavailable.

## Troubleshooting

- **Connect** unavailable: set both Login and Password.
- Reminder controls not ready: verify controller connection, active airport, VACDM, and EuroScope alias.
- Pilot request absent: poll/connection may be unavailable or no current request exists.
- Wrong PDC runway/SID/frequency: check the flight plan and connected-controller staffing, then manually review the composer; the alias file does not supply these fields.
- Repeated automatic reminder expected: Beta 5 permits at most one automatic submission per callsign per plug-in session, and an earlier **Check now** submission also suppresses the automatic one.
- Ambiguous consumption after <kbd>Enter</kbd> was posted: vSMR suppresses automatic retry to avoid a duplicate.

Never place a Hoppie code in a log excerpt or wiki screenshot.

## Related pages

- [[CPDLC and PDC|Runtime-CPDLC-and-PDC]]
- [[Runtime Menu and Daily Use|Runtime-Menu-and-Daily-Use]]
- [[Control Center: Settings|Control-Center-Settings]]
- [[Targets, Tags, and Rules|Targets-Tags-and-Rules]]
- [[Data Files and Schemas|Data-Files-and-Schemas]]
