vSMR's Datalink tools let you receive **Hoppie CPDLC requests**, reply to pilots, prepare and send **PDC clearances**, and optionally remind aircraft that have not yet requested their clearance.

Most day-to-day controls are available from the **Runtime Menu → CPDLC / PDC** popup and from the **Datalink menu** attached to an aircraft.

> [!NOTE]
> vSMR 2.0 uses the new Datalink interface described on this page. Older command-based CPDLC/PDC workflows are no longer supported.

---

## Before you start

To use Datalink, you will need:

- a valid **Hoppie logon code**;
- your controller login callsign;
- the correct four-letter airport selected in vSMR;
- current EuroScope flight-plan and controller data.

Some features also use **VACDM** data. Automatic PDC reminders additionally require a `.cdm` entry in your EuroScope alias file.

You can check the alias file currently used by vSMR under:

**Control Center → Settings → EuroScope alias**

A typical reminder alias looks like:

```text
.cdm .msg $aircraft YOUR REMINDER TEXT
````

vSMR automatically supplies the aircraft callsign when the reminder is sent.

> [!WARNING]
> Your Hoppie code is a private credential. Do not include it in screenshots, logs, diagnostics, or bug reports.

---

## Connecting to Hoppie

Open **Runtime Menu → CPDLC / PDC**.

<img src="assets/screenshots/runtime-menu-datalink.png"
  alt="CPDLC and PDC popup"
  width="260"
  align="left">

Enter your **Login** callsign and **Password** (your Hoppie logon code), then select **Connect**.

Once connected, vSMR can poll Hoppie and receive requests from pilots.

**Poll** performs a single manual request. You normally do not need to use it while connected.

Depending on the current state, the connection button changes to **Cancel** while connecting or **Disconnect** once connected.

<br clear="left">

The small status indicator in the popup shows the current Hoppie connection state.

Your login details are saved, but vSMR always starts **disconnected** when the plug-in is loaded.

> [!TIP]
> If **Connect** is unavailable, make sure both Login and Password have been entered.

---

## Receiving a Datalink request

When an aircraft sends a request through Hoppie, vSMR associates it with the corresponding EuroScope flight plan.

Open the aircraft's **Datalink menu** to handle the request.

<!-- Replace with the actual screenshot filename -->

<img src="https://github.com/user-attachments/assets/c2dfdcf6-7acf-48ae-af9b-4bbc57721c21"
  alt="Aircraft Datalink menu"
  width="100"
  align="left">

| Action      | What it does                                                        |
| ----------- | ------------------------------------------------------------------- |
| **Confirm** | Opens the PDC composer with available flight data already filled in |
| **Message** | Opens a general message composer                                    |
| **Standby** | Sends a STANDBY response                                            |
| **Voice**   | Tells the pilot to contact you by voice                             |
| **Reset**   | Resets the Datalink state for this aircraft                         |
| **Close**   | Closes the menu                                                     |

<br clear="left">

If the Datalink options are missing from EuroScope, add vSMR's **Datalink clearance** list item and **Datalink menu** function to the appropriate EuroScope list.

---

## Sending a PDC

Select **Confirm** from the aircraft Datalink menu to open the PDC composer.

<!-- Replace with the actual screenshot filename -->

<img src="https://github.com/user-attachments/assets/1b01cb32-f12d-46fa-a66b-1af3bd984adf"
  alt="PDC composer"
  width="420"
  align="left">

vSMR fills as much of the clearance as possible using the aircraft's flight plan, controller information, and VACDM data.

Before selecting **Send PDC**, check:

* callsign and aircraft type;
* origin and destination;
* runway and SID;
* initial climb;
* squawk;
* next frequency;
* TSAT and CTOT, when available;
* the pilot's request;
* any additional message you entered.

<br clear="left">

### Where does the information come from?

**Runway and SID** come from the EuroScope flight plan.

**TSAT and CTOT** come from current matching VACDM data when available.

For the **next frequency**, vSMR looks for a suitable staffed controller for the flight's origin, in this order:

**Delivery → Ramp → Ground → Tower → Approach/Departure → Center**

At LFPG, north/south runway affinity is also used when choosing between otherwise suitable local positions.

If no suitable origin controller is found, vSMR tries the coordinated next controller and finally your own primary frequency.

---

````markdown
## PDC reminders

vSMR can automatically remind eligible aircraft to request their PDC. Controls are available under **Runtime Menu → CPDLC / PDC**.

- **Delay** — how long an aircraft must remain eligible before a reminder.
- **Cooldown** — prevents repeated manual reminders too close together.
- **Run / Stop** — start or stop automatic checking.
- **Check now** — immediately check all eligible aircraft.

Default **Delay** is **5 min** and **Cooldown** is **60 min**. Both are saved, but automatic checking always starts **stopped** when vSMR loads.


### How it works

```text
Aircraft detected
       │
       ▼
  On the ground?
       │
      Yes
       ▼
 Current VACDM data?
 No TOBT submitted?
 Correct airport?
       │
      Yes
       ▼
 Eligible for Delay
       │
       ▼
 No previous clearance
    or reminder?
       │
      Yes
       ▼
  SEND REMINDER
````

vSMR also checks that the target is current and correlated, near the selected airport, has sufficiently low ground/vertical speed, and has not already started its flight.

If any required condition cannot be verified, **no reminder is sent**.

> [!WARNING]
> **Check now is not a preview.** It bypasses the configured Delay and may immediately queue reminders for eligible aircraft. Cooldown and all other safety checks still apply.

> [!NOTE]
> A callsign can only receive one reminder submission per plug-in session. A reminder sent through **Check now** also prevents a later automatic reminder.

### Hoppie is not required

PDC reminders are separate from Hoppie CPDLC. They are sent through EuroScope using your `.cdm` alias, so **no Hoppie connection is required**.

You must still be connected as a controller and have a valid `.cdm` alias configured.

```
```

