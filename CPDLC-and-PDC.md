# CPDLC and PDC

vSMR integrates Hoppie CPDLC messaging, PDC composition, datalink tag state, and optional automatic PDC reminders.

## Prerequisites

- EuroScope is connected and you are logged on as a controller.
- You have a valid Hoppie logon code.
- The active airport is correct.
- EuroScope resolves a valid local `.cdm` alias template.
- VACDM is current if you use automatic reminders or time prefill.
- Internet access to Hoppie and the VACDM backend is available.

The resolved alias path is shown under **Control Center → Settings → Data files → EuroScope alias**.

## Configure the Hoppie connection

1. Open **Control Center → Settings → CPDLC connection**.
2. Enter the controller/logon callsign, up to eight characters.
3. Enter the Hoppie code.
4. Enable **Sound on clearance request** if desired.
5. Press the global **Save** button.
6. Click **Connect**.

Connect can persist settings needed for the live action first, but using the global Save action makes the pending state clear.

The Hoppie code is encrypted with Windows DPAPI for the current Windows user. It is stored separately from profile JSON and is excluded from editor history, diagnostics, and logs. vSMR does not deliberately save it as plaintext.

The optional notification sound is `vSMR_Data\Audio\Ding.wav`. A missing sound file does not disable datalink.

Use **Poll** to request messages immediately. Received messages open in the compact vSMR message window.

## Use PDC from a tag

vSMR registers:

- the **Datalink clearance** tag item, which displays clearance state
- the **Datalink menu** tag function, which opens the datalink/PDC workflow

Add the tag item/function to the EuroScope tag configuration you use, then invoke the Datalink menu for the selected departure.

## PDC composer

The PDC window shows flight data and clearance fields including:

- Callsign and aircraft type
- ADEP and ADES
- RWY, SID, initial climb, and squawk
- optional TSAT and CTOT
- next frequency
- the pilot's request
- an additional message

Most flight-plan/clearance fields are pre-filled and read-only. Review every value before pressing **Send PDC**.

TSAT is placed before CTOT. When current VACDM data exists, vSMR pre-fills both. Each optional time must be empty or a valid four-digit UTC `HHMM` value.

Opening the composer suppresses any queued automatic reminder for that callsign. Cancelling or a failed transmission releases the suppression. A successful clearance retains it and updates the datalink-clearance state.

## Automatic PDC reminders

Open **Settings → PDC reminders**.

- **Delay:** minutes an eligible departure must remain eligible before the first reminder.
- **Resend cooldown:** minimum minutes before a repeat reminder.
- **Check now:** perform one manual eligibility scan.
- **Run / Stop:** enable or stop automation for the current session.

Automatic reminders always start **stopped** when vSMR loads. Their Run state is session-only.

### Eligibility and timing

Run requires:

- a connected controller
- an active airport
- a valid `.cdm` alias
- a current successful VACDM snapshot

The full delay starts when an eligible no-status departure is first observed without a submitted TOBT. An old or expired placeholder does not skip the delay.

- Submitting a TOBT cancels the pending reminder.
- Removing the TOBT starts a fresh full delay.
- A cooldown of `0` means one reminder per eligibility period, not continuous repeats.
- Stop reminders before changing delay or cooldown.
- Startup, stale data, missing controller/airport state, delay changes, and Stop reset or re-arm the scheduler safely.

vSMR preserves the contents, selection, and focus of EuroScope's command/message bar when it sends the generated reminder.

## Commands

| Command | Effect |
| --- | --- |
| `.smr connect` | Connect or disconnect Hoppie CPDLC |
| `.smr poll` | Poll Hoppie immediately |
| `.smr cdm` | Run a manual PDC reminder scan |
| `.smr cdm auto status` | Show automatic reminder state and delay |
| `.smr cdm auto on` | Start with the saved delay |
| `.smr cdm auto off` | Stop reminders |
| `.smr cdm auto <minutes>` | Set the session delay and start reminders |
| `.smr cdm cooldown status` | Show resend cooldown |
| `.smr cdm cooldown <minutes>` | Set resend cooldown |

Enter commands in lowercase as shown.

## Security and support

Never share your Hoppie code, raw CPDLC messages, or an unreviewed crash dump. Diagnostics redact known credentials, but local paths and operational callsigns can still appear.

If CPDLC cannot connect, check the callsign/code, EuroScope connectivity, Hoppie availability, and sanitized log output. If reminders are unavailable, check the airport, controller connection, VACDM freshness, and resolved `.cdm` alias.
