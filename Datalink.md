# Datalink

Beta 5 combines Hoppie CPDLC, PDC composition, VACDM data, and optional PDC reminders. Use **CPDLC / PDC** in the native Runtime Menu and the EuroScope **Datalink menu**; older command-based CPDLC/PDC workflows are no longer supported.

## Before connecting

You need:

- one unambiguous four-letter active airport;
- a valid Hoppie logon code and controller login callsign;
- current EuroScope flight-plan and controller data;
- current VACDM data when its fields or reminders are required;
- a `.cdm` entry in EuroScope's alias file for reminders.

The alias path is shown read-only under **Control Center -> Settings -> EuroScope alias**. A normal reminder alias can use:

~~~text
.cdm .msg $aircraft YOUR REMINDER TEXT
~~~

vSMR supplies the callsign when it posts the command. The Hoppie credential is protected with Windows DPAPI; never include it in screenshots, logs, diagnostics, or issue text.

## Connect to Hoppie

Open **Runtime Menu -> CPDLC / PDC**.

1. Enter the login callsign and Hoppie code.
2. Use **Poll** only for a one-off request.
3. Choose **Connect** for normal connected operation.
4. Use **Cancel** for a pending connection or **Disconnect** for an established one.

The saved credentials persist, while connection and request state belong to the current plug-in session. The panel may show **Polling...** during a request.

> [!NOTE]
> This is native EuroScope UI. The bundled browser preview is not used as a screenshot because it omits current native actions.

~~~mermaid
sequenceDiagram
    participant P as Pilot
    participant H as Hoppie
    participant V as vSMR
    participant E as EuroScope
    P->>H: CPDLC request
    V->>H: Poll while connected
    H-->>V: Request or message
    V-->>E: Datalink indication
    E->>V: Open Datalink menu
    V->>H: Reviewed response or PDC
~~~

## Use the aircraft Datalink menu

Add vSMR's **Datalink clearance** list item and **Datalink menu** function to the relevant EuroScope list if they are not already present. Open the menu for an aircraft and choose:

| Action | Result |
| --- | --- |
| **Confirm** | Open the PDC composer with available data prefilled |
| **Message** | Open a general message composer |
| **Standby** | Send a STANDBY response |
| **Voice** | Send the unable/contact-by-voice response |
| **Reset** | Clear that callsign's request, display flags, pending message, and clearance-sent marker |
| **Close** | Close the menu |

**Reset** does not cancel a queued reminder, clear reminder cooldown/history, or close a PDC composer already in progress.

## Review and send a PDC

The composer contains flight details, runway, SID, initial climb, squawk, TSAT, CTOT, next frequency, the pilot request, and an additional message field.

Before selecting **Send PDC**:

1. Match callsign, aircraft type, origin, and destination to the flight plan.
2. Verify runway and SID against the current clearance.
3. Verify initial climb, squawk, and next frequency.
4. Treat TSAT and CTOT as data to validate, not authority to send.
5. Read the pilot request and add only necessary text.

For the flight-plan origin, Beta 5 chooses the lowest staffed departure-chain position with a valid primary frequency in this order: Delivery, Ramp, Ground, Tower, Approach/Departure, Center. At LFPG, north/south runway affinity resolves otherwise suitable local ties. If no suitable origin position is found, the coordinated next controller is tried, then your own primary frequency.

Runway and SID come from the flight plan. Current matching VACDM data supplies TSAT and CTOT. The `.cdm` alias does not prefill PDC fields. Review every value even when it was filled automatically.

## PDC reminders

The Runtime Menu provides **Delay**, **Cooldown**, **Check now**, and **Run/Stop**.

- Delay defaults to 5 minutes.
- Cooldown defaults to 60 minutes.
- Both accept 0–1440 minutes and persist in EuroScope plug-in settings.
- **Run/Stop** is session-only and reloads stopped.
- **Stop** clears the recurring tracker and reminders queued by automatic mode.

> [!WARNING]
> **Check now is not a dry run.** It immediately scans and may queue messages for every eligible callsign, bypassing Delay while still applying the other safety gates and cooldown.

An automatic reminder requires a matching active airport, a fresh correlated target near that airport, a non-simulated flight plan that has not started, very low ground and vertical speed, controller connection, current VACDM, a valid alias context, no submitted TOBT, continuous eligibility for the chosen Delay, and no clearance/reminder already submitted for that callsign.

The automation fails closed when these requirements are uncertain. It is one-shot per callsign for the plug-in session. A submission started by **Check now** also prevents a later automatic submission for that callsign; cooldown still controls later manual checks.

## VACDM data

VACDM provides TOBT, TSAT, TTOT, ASAT, AOBT, ATOT, ASRT, AORT, and CTOT to tags and structured color rules. Modes can require **Valid TSAT** or **Active TOBT**. Current matching values can also prefill a PDC.

The VACDM service is configured once in the selected Profiles document. Beta 5 normally polls every 15 seconds and treats a snapshot older than 60 seconds as unavailable for reminder safety checks.

When VACDM is missing or stale, related tag values can be empty, rules need not match, a VACDM-dependent mode can filter the target, and automatic reminders remain unavailable.

## Troubleshooting

- **Connect** unavailable: enter both login and password.
- Reminder controls unavailable: check controller connection, airport, VACDM, and alias path.
- Pilot request missing: ensure polling/connection is active and a current request exists.
- Wrong runway, SID, or frequency: inspect the flight plan and controller staffing, then correct the composer.
- Another automatic reminder expected: Beta 5 allows only one automatic submission per callsign per session.

For Runtime popup navigation, see [[Runtime Menu|Runtime-Menu]]. For VACDM-driven tag rules, see [[Targets and Tags|Targets-and-Tags]].
