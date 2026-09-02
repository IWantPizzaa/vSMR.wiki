<html>
<body>
<!--StartFragment--><html><head></head><body><p>I’d make it more task-oriented: <strong>connect → handle a request → send a PDC → optionally enable reminders</strong>. Some of the implementation detail can be condensed without losing anything a controller actually needs.</p><pre><code class="language-markdown"># Datalink

vSMR's Datalink tools let you receive **Hoppie CPDLC requests**, reply to pilots, prepare and send **PDC clearances**, and optionally remind aircraft that have not yet requested their clearance.

Most controls are available from **Runtime Menu → CPDLC / PDC** and from the **Datalink menu** attached to an aircraft.

&gt; [!NOTE]
&gt; vSMR 2.0 uses the Datalink interface described here. Older command-based CPDLC/PDC workflows are no longer supported.

---

## Before you start

For Hoppie CPDLC, you need:

- a valid **Hoppie logon code**;
- your controller login callsign;
- the correct four-letter airport selected in vSMR;
- current EuroScope flight-plan and controller data.

PDC features can also use **VACDM** data. Automatic PDC reminders require a `.cdm` entry in your EuroScope alias file.

Check the alias file used by vSMR under **Control Center → Settings → EuroScope alias**.

A typical reminder alias is:

```text
.cdm .msg $aircraft YOUR REMINDER TEXT</code></pre><p>vSMR supplies the aircraft callsign automatically.</p><blockquote><p>[!WARNING]<br>Your Hoppie logon code is a private credential. Never include it in screenshots, logs, diagnostics, or bug reports.</p></blockquote><hr><h2>Connect to Hoppie</h2><p></p><p>Open <strong>Runtime Menu → CPDLC / PDC</strong>.</p><p>Enter your <strong>Login</strong> callsign and <strong>Password</strong> (your Hoppie logon code), then select <strong>Connect</strong>.</p><p>Once connected, vSMR automatically receives requests from pilots. <strong>Poll</strong> performs a single manual request and is normally not needed.</p><p>The connection button changes with its state:</p><ul><li><p><strong>Connect</strong> — start the connection;</p></li><li><p><strong>Cancel</strong> — cancel an attempt in progress;</p></li><li><p><strong>Disconnect</strong> — close the current connection.</p></li></ul><p>The indicator in the popup shows the current connection state.</p><p>Your credentials are saved, but vSMR always starts <strong>disconnected</strong> after the plug-in is loaded.</p><blockquote><p>[!TIP]<br>If <strong>Connect</strong> is unavailable, check that both Login and Password have been entered.</p></blockquote><hr><h2>Handle a Datalink request</h2><p>When an aircraft sends a Hoppie request, vSMR associates it with the corresponding EuroScope flight plan.</p><p>Open that aircraft's <strong>Datalink menu</strong> to respond.</p><p></p>
Action | What it does
-- | --
Confirm | Open the PDC composer with available flight data filled in
Message | Open a general message composer
Standby | Send a STANDBY response
Voice | Ask the pilot to contact you by voice
Reset | Reset this aircraft's Datalink state
Close | Close the menu

<p>Both values can be set from <strong>0 to 1440 minutes</strong> and are saved between sessions. Automatic checking itself is not saved and always starts <strong>stopped</strong>.</p><blockquote><p>[!WARNING]</p><h3>Check now can send messages</h3><p><strong>Check now is not a preview.</strong> It immediately checks eligible aircraft and may queue reminder messages.</p><p>It bypasses <strong>Delay</strong>, but still applies Cooldown and the other safety checks.</p></blockquote><h3>Who can receive a reminder?</h3><p>vSMR only sends a reminder when it can confidently determine that the aircraft is eligible.</p><p>Among other checks, the aircraft must:</p><ul><li><p>belong to the selected airport;</p></li><li><p>have a current correlated target near that airport;</p></li><li><p>still be on the ground and not have started its flight;</p></li><li><p>have sufficiently low ground and vertical speed;</p></li><li><p>have current VACDM data and no submitted TOBT;</p></li><li><p>satisfy the configured Delay;</p></li><li><p>have no clearance or previous reminder recorded.</p></li></ul><p>You must also be connected as a controller, and a valid <code inline="">.cdm</code> alias must be available.</p><p><strong>If vSMR cannot verify the required conditions, it does not send the reminder.</strong></p><blockquote><p>[!NOTE]<br>Automatic reminders are limited to one submission per callsign during the current plug-in session. Using <strong>Check now</strong> for an aircraft also prevents the automatic system from later sending another reminder for that callsign.</p></blockquote><h3>Hoppie is not required for reminders</h3><p>Hoppie CPDLC and PDC reminders are separate systems.</p><p>PDC reminders are sent through EuroScope using your <code inline="">.cdm</code> alias, so <strong>automatic reminders do not require a Hoppie connection</strong>.</p><hr><h2>VACDM data</h2><p>VACDM provides departure timestamps used by Datalink and elsewhere in vSMR, including:</p><p><code inline="">TOBT</code> · <code inline="">TSAT</code> · <code inline="">TTOT</code> · <code inline="">ASAT</code> · <code inline="">AOBT</code> · <code inline="">ATOT</code> · <code inline="">ASRT</code> · <code inline="">AORT</code> · <code inline="">CTOT</code></p><p>These values can appear in tags, affect rules and modes, prefill PDC information, and determine whether an aircraft is eligible for a reminder.</p><p>VACDM is configured in the selected Profiles document. Beta 5 normally checks for new data every <strong>15 seconds</strong>; for reminder safety, data older than <strong>60 seconds</strong> is considered unavailable.</p><blockquote><p>[!IMPORTANT]<br>If VACDM data is missing or outdated, vSMR does not guess. VACDM-dependent values may be empty, rules or modes may behave differently, and automatic PDC reminders remain unavailable.</p></blockquote><pre><code>
I especially like making **“Hoppie is not required for reminders”** its own small section. That's the kind of distinction users are very likely to misunderstand if it's buried in a paragraph.</code></pre></body></html><!--EndFragment-->
</body>
</html>