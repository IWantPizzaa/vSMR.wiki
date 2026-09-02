# CPDLC and PDC

The envelope-symbol **CPDLC / PDC** popup contains two related but independent operational lanes:

```mermaid
flowchart LR
    H["Hoppie CPDLC<br/>Login · Password · Connect · Poll"] --> C["Messages and clearance workflow"]
    V["PDC reminders<br/>Airport · VACDM · .cdm alias"] --> E["EuroScope .msg commands"]
```

A Hoppie connection is **not** required for automatic PDC reminders. The reminder path posts through EuroScope.

## Read the header

The popup header is **CPDLC / PDC** and has an **x** close action. Its status dot is:

| Dot | Connection state |
| --- | --- |
| Green | Connected to Hoppie |
| Red | Disconnected **or connecting** |

The popup does not print the backend status sentence or a PDC-readiness reason. Disabled controls and EuroScope user messages carry that feedback.

## Set Login and Password

| Row | Button text | Action | Disabled when... |
| --- | --- | --- | --- |
| **Login** | **Set...** when blank; otherwise the saved callsign | Opens an inline EuroScope editor | CPDLC is connecting or connected |
| **Password** | **Set...** when absent; **Change...** when saved | Opens the native **CPDLC Password** dialog | CPDLC is connecting or connected |

The login is trimmed and normalized to uppercase. It must contain 1–16 letters, numbers, underscores, or hyphens. Invalid input reports exactly:

> **Enter a login callsign of 1 to 16 letters, numbers, underscores or hyphens.**

The Hoppie code is protected with Windows DPAPI and saved in EuroScope's plug-in settings. The popup never displays it.

> [!WARNING]
> Never place a Hoppie code in a screenshot, log, issue, or copied configuration. Close the password dialog before capturing any documentation image.

## Connect and poll

The two buttons below the credentials change with connection state:

| State | Dot | Credentials | Poll button | Connection button |
| --- | --- | --- | --- | --- |
| Disconnected, prerequisites missing | Red | Editable | **Poll** disabled | **Connect** disabled |
| Disconnected, ready | Red | Editable | **Poll** disabled | **Connect** enabled, primary/accent |
| Connecting | Red | Disabled | **Poll** disabled | **Cancel** enabled |
| Connected | Green | Disabled | **Poll** enabled | **Disconnect** enabled, danger styling |
| Poll in progress | Green | Disabled | **Polling...** disabled | **Disconnect** enabled |

**Connect** becomes ready only when all three are true:

- EuroScope is connected as a controller;
- **Login** is not blank;
- a protected **Password** is saved.

Select **Cancel** to stop a pending connection, **Disconnect** to end a live one, or **Poll** to request Hoppie messages immediately while connected. Polling leaves the popup open.

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting: Connect
    Connecting --> Disconnected: Cancel / failed
    Connecting --> Connected: connected
    Connected --> Connected: Poll → Polling... → Poll
    Connected --> Disconnected: Disconnect
```

Connection and polling state are plug-in-wide: every radar menu observes the same state. Login, protected password, **Delay**, and **Cooldown** persist in EuroScope's plug-in settings; the live connection does not survive a plug-in restart.

## Set PDC REMINDERS timing

The exact section heading is **PDC REMINDERS**. It contains two minute rows:

| Row | Initial value | Meaning |
| --- | --- | --- |
| **Delay** | 5 min | Continuous eligibility time before automatic mode queues a first reminder |
| **Cooldown** | 60 min | Minimum manual resend interval after a reminder submission |

Each row is laid out as its label, **-**, a numeric value, **+**, and **min**.

- Select **-** or **+** to change one minute at a time.
- Select the numeric value to enter a whole number directly.
- Valid values are 0–1440 minutes. Invalid text reports **Enter a whole number from 0 to 1440 minutes.**
- At 0, **-** is disabled. At 1440, **+** is disabled.
- While automatic reminders are running, both steppers and both numeric-value buttons are disabled. Stop first; an attempted edit reports **Stop automatic PDC reminders before changing their timing.**

There is no timing slider. The numbers and steppers are the complete native timing interface.

## Read reminder readiness

At the bottom are **Check now** and either **Run** or **Stop**.

```mermaid
flowchart LR
    C["EuroScope controller connected"] --> R{"Ready?"}
    A["All live vSMR radars agree<br/>on one valid 4-letter airport"] --> R
    V["VACDM configured<br/>and snapshot current"] --> R
    L["Valid .cdm alias"] --> R
    R -->|yes| B["Check now + Run enabled"]
    R -->|no| D["Check now + Run disabled"]
```

The active-airport condition is plug-in-wide. It is not enough for only the popup's radar to display a valid ICAO. The `.cdm` alias path is shown read-only in [[Control Center — Settings|Control-Center-Settings]]. VACDM's server is stored in shared Profiles metadata; it has no dedicated Runtime Menu field.

The popup shows no text explaining which readiness gate failed. If **Run** and **Check now** are disabled, check controller connection, every open radar's airport button, VACDM freshness/configuration, and the alias path.

## Use Check now, Run, and Stop

| Button | Enabled when... | Action |
| --- | --- | --- |
| **Check now** | Reminder context is ready | Immediately scans and queues reminders for currently eligible callsigns |
| **Run** | Reminder context is ready and automation is stopped | Starts recurring automatic evaluation |
| **Stop** | Automation is running, even if readiness has since been lost | Stops the runner and clears recurring tracking plus queued automatic reminders |

**Check now** remains available while automation runs if readiness remains valid; it is still an immediate sending action.

> [!WARNING]
> **Check now is not a dry run.** It bypasses **Delay** and can queue real EuroScope `.msg` commands immediately. It still applies aircraft safety gates and **Cooldown**. Use it only where sending the resulting messages is safe.

**Run / Stop** is plug-in-wide and session-only. It always reloads stopped. A green CPDLC dot is not one of its prerequisites, and disconnecting Hoppie does not by itself stop reminder readiness.

The readiness gates above only enable the controls. Every aircraft must still pass the conservative movement, position, flight-plan, VACDM, clearance, and duplicate-suppression gates described in [[Datalink]]. Results and failures appear as EuroScope user messages titled **CPDLC / PDC**.

## Know what the Control Center changes

There is no CPDLC/PDC page in the Beta 5 Control Center. The one direct visible relationship is:

```mermaid
flowchart LR
    S["Control Center · Settings<br/>EuroScope alias path"] --> A["Valid .cdm alias?"]
    A --> R["Runtime Check now / Run<br/>can become enabled"]
```

Changing the Profiles source in [[Control Center — Settings|Control-Center-Settings]] can also change the hidden VACDM metadata used for readiness. Use the native popup for credentials, CPDLC state, timing, and reminder actions.

For the aircraft menu, PDC composer, VACDM fields, reminder eligibility, queue safety, and troubleshooting, continue with [[Datalink]]. See [[Airport, Profile, and Mode|Runtime-Airport-Profile-and-Mode]] for the multi-screen airport rule and [[Runtime Menu and Control Center|Runtime-Menu-and-Control-Center]] for the complete interface map.
