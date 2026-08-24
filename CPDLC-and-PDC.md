# CPDLC and PDC

vSMR integrates Hoppie CPDLC messaging, PDC composition, datalink tag state, and optional PDC reminders.

In 2.0.0-beta.4, connection and reminder controls are no longer on a Control Center page. They are in the compact native **CPDLC / PDC** popup in the Runtime Menu.

## Prerequisites

- EuroScope is connected and logged on as a controller.
- The active vSMR airport is correct.
- You have a valid Hoppie logon code.
- EuroScope can resolve a local alias file containing a valid `.cdm` template.
- A current vACDM snapshot is available for PDC time prefill and reminders.
- Hoppie and the configured vACDM service are reachable.

The resolved alias path is shown under **Control Center > Settings > Data files > EuroScope alias**. See [[VACDM]] for backend configuration.

## Open the runtime popup

Click **CPDLC / PDC** in the Runtime Menu. A colored dot before the popup title shows the current connection state: green when connected and red when disconnected.

The popup contains:

- **Login**: the Hoppie/controller logon callsign
- **Password**: the protected Hoppie logon code
- **Poll** and **Connect/Disconnect**
- PDC reminder Delay and Cooldown minute steppers
- **Check now** and **Run/Stop** reminder actions

### Configure credentials

1. Click the value beside **Login** and enter 1 to 16 letters, numbers, underscores, or hyphens.
2. Click **Set...** or **Change...** beside **Password** and enter the Hoppie logon code.
3. Click **Connect**.

Credential buttons are disabled while connected or connecting. Changing credentials disconnects an active session so that the new values cannot be mixed with the old login.

The Hoppie code is protected with Windows DPAPI for the current Windows user before it is saved in EuroScope's plug-in settings. It is excluded from profile JSON, Control Center history, diagnostics, and logs. Existing plaintext credentials are migrated when possible; vSMR does not deliberately fall back to storing plaintext if protection fails.

There is no sound preference in beta.4. Every incoming clearance request attempts to play `vSMR_Data\Audio\Ding.wav`; a missing audio file does not disable datalink.

Use **Poll** to request Hoppie messages immediately. Received messages open in the compact vSMR message window.

## Add PDC actions to EuroScope tags

vSMR registers two EuroScope tag items:

- **vSMR / Datalink clearance** displays the current clearance state.
- **vSMR / Datalink menu** opens the CPDLC/PDC workflow for the selected aircraft.

Add them to the EuroScope tag or list definition you use. Select a departure and invoke the Datalink menu to confirm, place it on standby, request voice contact, or open the PDC composer as appropriate to its state.

## PDC composer

The PDC window pre-fills available operational data, including:

- callsign and aircraft type
- `ADEP`, `ADES`, and `RWY`
- SID, initial climb, and squawk
- optional TSAT and CTOT
- Next Frequency
- the pilot request and an additional message

Review every value before sending the clearance.

TSAT is displayed and transmitted before CTOT because it is the usual operational value. When the current vACDM snapshot contains those values, both are pre-filled. Either optional field must be empty or a valid four-digit UTC `HHMM` time.

Opening the composer immediately suppresses a queued automatic reminder for that callsign. Cancelling or a failed transmission releases the suppression. A successful transmission keeps the aircraft suppressed and updates its datalink-clearance state.

## How Next Frequency is selected

Beta.4 does not blindly use EuroScope's coordinated next controller, because that can skip the position currently issuing the clearance. It searches connected controllers at the departure airport and selects the lowest staffed position in this order:

1. Delivery
2. Ramp/RMP
3. Ground
4. Tower
5. Approach or Departure
6. Center

For example, if Tower is connected while Delivery, Ramp, and Ground are not, the PDC uses Tower rather than Approach.

At LFPG, north/south positions of the same facility are matched to the departure runway complex: 08/26 prefers North and 09/27 prefers South. If no valid staffed origin position is found, vSMR falls back to the coordinated controller and then the controller's own primary frequency.

## Automatic PDC reminders

The reminder controls are in the lower half of the runtime popup.

- **Delay** is the complete time an eligible aircraft must remain eligible before its first automatic reminder.
- **Cooldown** is the minimum time before another reminder can be sent during the same eligibility period.
- **Check now** performs an immediate one-off eligibility scan; it does not wait for the configured automatic Delay.
- **Run** starts automatic processing for this EuroScope session.
- **Stop** ends the session and clears queued automatic work.

Delay and Cooldown accept whole minutes from 0 to 1440. Stop reminders before editing either value.

Automatic reminders always start **stopped** when vSMR loads, even if they were running before EuroScope closed. Only Delay and Cooldown are persisted; Run/Stop state is session-only.

### Required runtime state

Run and Check now require:

- a connected EuroScope controller
- an active airport
- a configured and current vACDM snapshot
- a readable alias file with a valid `.cdm` reminder template

CPDLC does not have to be connected for the reminder scan itself because reminders are submitted through EuroScope's command/message bar.

### Eligibility and timing

An automatic candidate is a correlated, slow/ground departure whose origin is the active airport, whose EuroScope ground status is empty, and which has no submitted TOBT or completed/in-progress PDC.

The full monotonic Delay begins when that candidate is first observed. A flight-plan/guess placeholder TOBT does not bypass the delay.

- Submitting a real TOBT suppresses and cancels the pending reminder.
- Removing that TOBT starts a new complete delay.
- Changing airport, losing controller state, stale/unavailable vACDM, changing the delay, or pressing Stop clears or safely re-arms tracking.
- Cooldown `0` means one reminder for the entire eligibility period; it does not create continuous repeats.
- Automatic command-injection retries are spaced and bounded. An exhausted retry batch is not retried forever.
- Opening or transmitting a PDC suppresses duplicate reminders.

vSMR preserves the text, selection, and focus of EuroScope's command/message bar while submitting the generated private-message command.

## The `.cdm` alias

The configured EuroScope alias file must contain a usable `.cdm` entry. vSMR accepts the reminder text following `.cdm` and also handles templates beginning with `.msg` and `$aircraft`.

If **Run** or **Check now** is disabled, inspect the **EuroScope alias** path in Settings and verify that the file exists and contains a non-empty `.cdm` definition.

## Commands

Enter commands in lowercase as shown.

| Command | Effect |
| --- | --- |
| `.smr connect` | Connect, disconnect, or cancel a Hoppie connection attempt |
| `.smr poll` | Poll Hoppie immediately |
| `.smr cdm` | Run the immediate PDC reminder scan |
| `.smr cdm auto status` | Show automatic reminder state and Delay |
| `.smr cdm auto on` | Start automation with the saved Delay |
| `.smr cdm auto off` | Stop automatic reminders |
| `.smr cdm auto <minutes>` | Set Delay and start automatic reminders |
| `.smr cdm cooldown status` | Show the reminder Cooldown |
| `.smr cdm cooldown <minutes>` | Set the reminder Cooldown |

## Troubleshooting and security

If Connect is unavailable, verify that EuroScope is connected as a controller and both Login and Password are set. If the connection fails, check Hoppie availability, firewall/proxy access, and the credentials.

If reminder buttons are unavailable, check the active airport, current vACDM state, and resolved `.cdm` alias. A restrictive vACDM/display mode can affect what you see, but reminder eligibility is evaluated directly from the flight plan, ground state, and current vACDM snapshot.

Never share the Hoppie code, raw CPDLC messages, or an unreviewed crash dump. Diagnostic output redacts known credentials, but operational callsigns and local paths can still appear.
