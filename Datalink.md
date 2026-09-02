<html>
<body>
<!--StartFragment--><html><head></head><body><p>I’d make this page much more task-oriented: <strong>connect → use an aircraft request → review/send PDC → optionally configure reminders</strong>, with the technical details moved next to the feature they affect.</p><p>I’d also use cropped screenshots throughout rather than full EuroScope screenshots.</p><pre><code class="language-markdown"># Datalink

vSMR's Datalink tools let you receive **Hoppie CPDLC requests**, reply to pilots, prepare and send **PDC clearances**, and optionally remind aircraft that have not yet requested their clearance.

Most day-to-day controls are available from the **Runtime Menu → CPDLC / PDC** popup and from the **Datalink menu** attached to an aircraft.

&gt; [!NOTE]
&gt; vSMR 2.0 uses the new Datalink interface described on this page. Older command-based CPDLC/PDC workflows are no longer supported.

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
.cdm .msg $aircraft YOUR REMINDER TEXT</code></pre><p>vSMR automatically supplies the aircraft callsign when the reminder is sent.</p><blockquote><p>[!WARNING]<br>Your Hoppie code is a private credential. Do not include it in screenshots, logs, diagnostics, or bug reports.</p></blockquote><hr><h2>Connecting to Hoppie</h2><p>Open <strong>Runtime Menu → CPDLC / PDC</strong>.</p><p></p><p>Enter your <strong>Login</strong> callsign and <strong>Password</strong> (your Hoppie logon code), then select <strong>Connect</strong>.</p><p>Once connected, vSMR can poll Hoppie and receive requests from pilots.</p><p><strong>Poll</strong> performs a single manual request. You normally do not need to use it while connected.</p><p>Depending on the current state, the connection button changes to <strong>Cancel</strong> while connecting or <strong>Disconnect</strong> once connected.</p><p>The small status indicator in the popup shows the current Hoppie connection state.</p><p>Your login details are saved, but vSMR always starts <strong>disconnected</strong> when the plug-in is loaded.</p><blockquote><p>[!TIP]<br>If <strong>Connect</strong> is unavailable, make sure both Login and Password have been entered.</p></blockquote><hr><h2>Receiving a Datalink request</h2><p>When an aircraft sends a request through Hoppie, vSMR associates it with the corresponding EuroScope flight plan.</p><p>Open the aircraft's <strong>Datalink menu</strong> to handle the request.</p><p></p>
Action | What it does
-- | --
Confirm | Opens the PDC composer with available flight data already filled in
Message | Opens a general message composer
Standby | Sends a STANDBY response
Voice | Tells the pilot to contact you by voice
Reset | Resets the Datalink state for this aircraft
Close | Closes the menu

<p>Both can be set between <strong>0 and 1440 minutes</strong> and are saved between sessions.</p><p>Automatic reminder checking itself is <strong>not</strong> saved. It always starts stopped when vSMR is loaded.</p><blockquote><p>[!WARNING]</p><h3>Check now can send messages</h3><p><strong>Check now is not a preview or dry run.</strong></p><p>It immediately checks all eligible aircraft and may queue reminder messages. It ignores the normal Delay, but still applies the other safety checks and Cooldown.</p></blockquote><h3>When is a reminder sent?</h3><p>vSMR deliberately requires several conditions before an automatic reminder can be sent.</p><p>Among other checks, the aircraft must:</p><ul><li><p>belong to the currently selected airport;</p></li><li><p>have a current, correlated target near that airport;</p></li><li><p>still be on the ground and not have started its flight;</p></li><li><p>have sufficiently low ground and vertical speed;</p></li><li><p>have current VACDM data;</p></li><li><p>have no submitted TOBT;</p></li><li><p>remain eligible for the configured Delay;</p></li><li><p>not already have a clearance or reminder recorded.</p></li></ul><p>You must also be connected as a controller and have a valid <code inline="">.cdm</code> alias available.</p><p>If vSMR cannot confidently verify these conditions, <strong>it does not send the reminder</strong>.</p><blockquote><p>[!NOTE]<br>Automatic reminders are limited to one submission per callsign during the current plug-in session.</p><p>Using <strong>Check now</strong> for an aircraft also prevents the automatic system from later submitting another reminder for that callsign.</p></blockquote><h3>Hoppie is not required for reminders</h3><p>PDC reminders and Hoppie CPDLC are separate systems.</p><p>Reminders are sent through EuroScope using your <code inline="">.cdm</code> alias and therefore <strong>do not require a Hoppie connection</strong>.</p><hr><h2>VACDM data</h2><p>VACDM provides several departure timestamps used throughout vSMR:</p><p><strong>TOBT, TSAT, TTOT, ASAT, AOBT, ATOT, ASRT, AORT, and CTOT.</strong></p><p>These values can appear in tags, affect structured color rules and modes, prefill parts of a PDC, and determine whether an aircraft is eligible for an automatic reminder.</p><p>The VACDM service is configured in the selected Profiles document.</p><p>Beta 5 normally checks for new VACDM data every <strong>15 seconds</strong>. For reminder safety, data older than <strong>60 seconds</strong> is treated as unavailable.</p><blockquote><p>[!IMPORTANT]<br>If VACDM data is missing or outdated, vSMR does not guess.</p><p>VACDM-dependent tag values may be empty, rules may not match, modes may filter the aircraft, and automatic PDC reminders remain unavailable.</p></blockquote><hr><h2>Troubleshooting</h2><h3>Connect is unavailable</h3><p>Make sure both your <strong>Login</strong> and <strong>Password</strong> are entered.</p><h3>PDC reminder controls are unavailable</h3><p>Check:</p><ol><li><p>your EuroScope controller connection;</p></li><li><p>the active airport;</p></li><li><p>VACDM data;</p></li><li><p>the EuroScope alias path.</p></li></ol><h3>I cannot see the pilot's request</h3><p>Make sure the Hoppie connection is active and vSMR has received a current request for that aircraft.</p><h3>The runway, SID, or frequency is wrong</h3><p>Check the EuroScope flight plan and currently staffed controller positions.</p><p>The PDC composer is there so you can <strong>review and correct the clearance before sending it</strong>.</p><h3>An aircraft did not receive another automatic reminder</h3><p>Beta 5 allows only <strong>one automatic reminder submission per callsign per plug-in session</strong>.</p><hr><h2>Related pages</h2><ul><li><p><a href="https://chatgpt.com/c/Runtime-Menu">Runtime Menu</a> — Runtime popup and CPDLC / PDC controls</p></li><li><p><a href="https://chatgpt.com/c/Targets-and-Tags">Targets and Tags</a> — VACDM values in tags and structured rules</p></li><li><p><a href="https://chatgpt.com/c/Settings">Settings</a> — EuroScope alias and data-source configuration</p></li></ul><pre><code>
### Screenshots I'd use

For this page, I wouldn't fill it with full-screen EuroScope captures. I'd make **four tight screenshots**:

1. `runtime-menu-datalink.png` — just the CPDLC/PDC Runtime popup.
2. `datalink-aircraft-menu.png` — just the aircraft's Datalink context menu.
3. `pdc-composer.png` — the PDC composer itself, large enough that its fields are readable.
4. `pdc-reminders.png` — a very tight crop around **Delay / Cooldown / Check now / Run**.

That makes each screenshot answer *"where is the thing you're talking about?"* instead of just decorating the page.</code></pre></body></html><!--EndFragment-->
</body>
</html>I’d make this page much more task-oriented: **connect → use an aircraft request → review/send PDC → optionally configure reminders**, with the technical details moved next to the feature they affect.

I’d also use cropped screenshots throughout rather than full EuroScope screenshots.

````markdown
# Datalink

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

<img src="assets/screenshots/datalink-aircraft-menu.png"
  alt="Aircraft Datalink menu"
  width="300"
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

> [!NOTE]
> **Reset** clears the aircraft's current request and Datalink display state. It does not cancel an already queued PDC reminder or a PDC composer that is currently open.

---

## Sending a PDC

Select **Confirm** from the aircraft Datalink menu to open the PDC composer.

<!-- Replace with the actual screenshot filename -->

<img src="assets/screenshots/pdc-composer.png"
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

> [!IMPORTANT]
> Automatically filled does **not** mean automatically correct.
>
> Always review the clearance before sending it.

### Where does the information come from?

**Runway and SID** come from the EuroScope flight plan.

**TSAT and CTOT** come from current matching VACDM data when available.

For the **next frequency**, vSMR looks for a suitable staffed controller for the flight's origin, in this order:

**Delivery → Ramp → Ground → Tower → Approach/Departure → Center**

At LFPG, north/south runway affinity is also used when choosing between otherwise suitable local positions.

If no suitable origin controller is found, vSMR tries the coordinated next controller and finally your own primary frequency.

---

## PDC reminders

vSMR can remind eligible aircraft to request their PDC.

The reminder controls are available in **Runtime Menu → CPDLC / PDC**.

<!-- A tight crop showing only Delay / Cooldown / Check now / Run is ideal here -->

<img src="assets/screenshots/pdc-reminders.png"
  alt="PDC reminder controls"
  width="300"
  align="left">

**Delay** controls how long an aircraft must remain eligible before an automatic reminder is sent.

**Cooldown** prevents repeated manual checks from sending reminders too frequently.

**Run** starts automatic reminder checks.

**Stop** stops automatic checks and clears reminders that were queued by automatic mode.

**Check now** immediately performs a manual check.

<br clear="left">

The defaults are:

| Setting      |    Default |
| ------------ | ---------: |
| **Delay**    |  5 minutes |
| **Cooldown** | 60 minutes |

Both can be set between **0 and 1440 minutes** and are saved between sessions.

Automatic reminder checking itself is **not** saved. It always starts stopped when vSMR is loaded.

> [!WARNING]
>
> ### Check now can send messages
>
> **Check now is not a preview or dry run.**
>
> It immediately checks all eligible aircraft and may queue reminder messages. It ignores the normal Delay, but still applies the other safety checks and Cooldown.

### When is a reminder sent?

vSMR deliberately requires several conditions before an automatic reminder can be sent.

Among other checks, the aircraft must:

* belong to the currently selected airport;
* have a current, correlated target near that airport;
* still be on the ground and not have started its flight;
* have sufficiently low ground and vertical speed;
* have current VACDM data;
* have no submitted TOBT;
* remain eligible for the configured Delay;
* not already have a clearance or reminder recorded.

You must also be connected as a controller and have a valid `.cdm` alias available.

If vSMR cannot confidently verify these conditions, **it does not send the reminder**.

> [!NOTE]
> Automatic reminders are limited to one submission per callsign during the current plug-in session.
>
> Using **Check now** for an aircraft also prevents the automatic system from later submitting another reminder for that callsign.

### Hoppie is not required for reminders

PDC reminders and Hoppie CPDLC are separate systems.

Reminders are sent through EuroScope using your `.cdm` alias and therefore **do not require a Hoppie connection**.

---

## VACDM data

VACDM provides several departure timestamps used throughout vSMR:

**TOBT, TSAT, TTOT, ASAT, AOBT, ATOT, ASRT, AORT, and CTOT.**

These values can appear in tags, affect structured color rules and modes, prefill parts of a PDC, and determine whether an aircraft is eligible for an automatic reminder.

The VACDM service is configured in the selected Profiles document.

Beta 5 normally checks for new VACDM data every **15 seconds**. For reminder safety, data older than **60 seconds** is treated as unavailable.

> [!IMPORTANT]
> If VACDM data is missing or outdated, vSMR does not guess.
>
> VACDM-dependent tag values may be empty, rules may not match, modes may filter the aircraft, and automatic PDC reminders remain unavailable.

---

## Troubleshooting

### Connect is unavailable

Make sure both your **Login** and **Password** are entered.

### PDC reminder controls are unavailable

Check:

1. your EuroScope controller connection;
2. the active airport;
3. VACDM data;
4. the EuroScope alias path.

### I cannot see the pilot's request

Make sure the Hoppie connection is active and vSMR has received a current request for that aircraft.

### The runway, SID, or frequency is wrong

Check the EuroScope flight plan and currently staffed controller positions.

The PDC composer is there so you can **review and correct the clearance before sending it**.

### An aircraft did not receive another automatic reminder

Beta 5 allows only **one automatic reminder submission per callsign per plug-in session**.

---

## Related pages

* [[Runtime Menu](https://chatgpt.com/c/Runtime-Menu)](Runtime-Menu) — Runtime popup and CPDLC / PDC controls
* [[Targets and Tags](https://chatgpt.com/c/Targets-and-Tags)](Targets-and-Tags) — VACDM values in tags and structured rules
* [[Settings](https://chatgpt.com/c/Settings)](Settings) — EuroScope alias and data-source configuration

```

### Screenshots I'd use

For this page, I wouldn't fill it with full-screen EuroScope captures. I'd make **four tight screenshots**:

1. `runtime-menu-datalink.png` — just the CPDLC/PDC Runtime popup.
2. `datalink-aircraft-menu.png` — just the aircraft's Datalink context menu.
3. `pdc-composer.png` — the PDC composer itself, large enough that its fields are readable.
4. `pdc-reminders.png` — a very tight crop around **Delay / Cooldown / Check now / Run**.

That makes each screenshot answer *"where is the thing you're talking about?"* instead of just decorating the page.
```