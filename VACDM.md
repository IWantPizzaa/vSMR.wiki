# VACDM

vSMR can retrieve VACDM data and use it in tags, display-mode filters, structured color rules, and PDC workflows.

## Available values

- TOBT — Target Off-Block Time
- TSAT — Target Start-up Approval Time
- TTOT — Target Take-Off Time
- ASAT — Actual Start-up Approval Time
- AOBT — Actual Off-Block Time
- ATOT — Actual Take-Off Time
- ASRT — Actual Start-up Request Time
- AORT — Actual Off-Block Request Time
- CTOT — Calculated Take-Off Time
- event-booking state

When the backend has no TOBT, vSMR can fall back to the flight plan's EOBT.

## Configure the server

In 2.0.0-beta.3, the VACDM backend URL is stored in the metadata object at the end of `vSMR_Data\vSMR_Profiles.json`.

1. Close EuroScope or make sure there are no pending Control Center edits.
2. Back up `vSMR_Profiles.json`.
3. Open the file in a JSON-aware text editor.
4. Find the final `_vsmr` metadata object and set:

   ```json
   {
     "_vsmr": {
       "schema_version": 1,
       "vacdm": {
         "server_url": "https://your-vacdm-server.example"
       }
     }
   }
   ```

5. Keep the complete existing metadata object; change only the `server_url` value.
6. Save valid JSON.
7. Start/reload vSMR with `.smr reload`.

vSMR removes a trailing slash and requests:

```text
<server_url>/api/v1/pilots
```

Leave the URL empty to disable polling.

The bundled profile database uses `https://cdm.vatsim.fr` as its example/default service URL.

## Add VACDM data to tags

Open **Control Center → Display → Tags**, select the appropriate departure/status definition, and add the required VACDM token to a normal or detailed line. Save the profile and test it against an aircraft whose callsign exists in the backend snapshot.

Typical values include `tobt`, `tsat`, `ttot`, `asat`, `aobt`, `atot`, `asrt`, `aort`, and `ctot`.

## Use VACDM in a display mode

Open **Control Center → Modes** and enable:

- **Valid TSAT** to require a current valid TSAT.
- **Active TOBT** to require an active TOBT.

These are visibility requirements. If VACDM is unavailable or stale, a restrictive mode can hide aircraft. Keep a fallback mode that does not depend on VACDM.

## Use VACDM color rules

Open **Control Center → Display → Rules** and create a rule with source `vacdm`.

Useful combinations found in bundled examples include:

| Token | Condition | Example use |
| --- | --- | --- |
| `tobt` | `unconfirmed` | Highlight an unconfirmed TOBT |
| `tobt` | `confirmed` | Show a confirmed TOBT state |
| `tobt` | `confirmed_delay` | Highlight a confirmed delay |
| `tsat` | `valid` | Show a usable TSAT |
| `tsat` | `future` | Show a future TSAT |
| `tsat` | `expired` | Warn that TSAT expired |

Limit the rule to the relevant departure/status and choose whether it changes target, tag, or text color. Rules are evaluated in profile order.

## PDC integration

When the current VACDM snapshot contains TSAT or CTOT, the PDC composer pre-fills them. It places TSAT before the optional CTOT in the window and outgoing clearance.

Automatic PDC reminders also require a current successful VACDM snapshot. See [[CPDLC and PDC|CPDLC-and-PDC]].

## Troubleshooting

If values are empty:

1. Confirm `_vsmr.vacdm.server_url` is correct and valid JSON.
2. Confirm the URL is reachable and implements `/api/v1/pilots`.
3. Confirm the aircraft callsign matches the backend record.
4. Confirm the backend actually provides the expected fields.
5. Check whether the display mode hides aircraft without valid VACDM data.
6. Run `.smr diagnostics` and use temporary verbose logging if needed.
