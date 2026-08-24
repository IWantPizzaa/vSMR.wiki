# VACDM

vSMR 2.0.0-beta.4 retrieves vACDM pilot data for tags, display-mode requirements, structured color rules, PDC time prefill, and automatic PDC reminders.

## Available data

| Token | Meaning |
| --- | --- |
| `tobt` | Target Off-Block Time |
| `tsat` | Target Start-up Approval Time |
| `ttot` | Target Take-Off Time |
| `asat` | Actual Start-up Approval Time |
| `aobt` | Actual Off-Block Time |
| `atot` | Actual Take-Off Time |
| `asrt` | Actual Start-up Request Time |
| `aort` | Actual Off-Block Request Time |
| `ctot` | Calculated Take-Off Time |
| `event_booking` | Event-booking flag, displayed as `B` when present |

Times are displayed as four-digit UTC `HHMM` values. When the backend has no TOBT, the `tobt` tag can fall back to the flight plan's EOBT. That display fallback does not count as a current successful vACDM snapshot for reminders.

## Configure the backend

Beta.4 does not expose the server URL as a Control Center field. It remains in the `_vsmr` metadata entry at the end of the active `vSMR_Profiles.json` array.

1. Check the active Profiles path under **Control Center > Settings > Data files**.
2. Close EuroScope, or make certain no Control Center edit is pending.
3. Back up that Profiles file.
4. Open it in a JSON-aware editor.
5. In the final `_vsmr` object, set the base URL:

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

6. Preserve the rest of the existing `_vsmr` metadata and the surrounding JSON array.
7. Save valid JSON and restart EuroScope, or use `.smr reload`.

Enter the HTTPS service base only. vSMR trims a trailing slash and requests:

```text
<server_url>/api/v1/pilots
```

URLs containing credentials, a query string, a numeric/local host, or no public domain are rejected. If `server_url` is missing, empty, or invalid, vACDM polling is disabled for that Profiles source.

The bundled beta.4 Profiles file uses `https://cdm.vatsim.fr`. vSMR polls in the background; a snapshot that has not been refreshed successfully for about one minute is treated as stale for PDC reminders.

## Add vACDM values to tags

1. Open **Control Center > Display > Tags**.
2. Select the required departure, arrival, airborne, or status definition.
3. Add the vACDM token to a normal or detailed line.
4. Wait for automatic background saving.
5. Test with an aircraft whose callsign exists in the service response.

The tag preview uses sample values. An empty live value normally means that the callsign or field is absent from the current backend snapshot.

## Filter a display mode

Open **Control Center > Modes**. The vACDM-related requirements are:

- **Valid TSAT**: show only targets whose TSAT is currently valid, including a valid TSAT linked to a CTOT.
- **Active TOBT**: show only targets with an active confirmed or unconfirmed TOBT state, with or without a startup delay.

These are visibility requirements. If vACDM is unavailable, stale, or missing the aircraft, a restrictive mode can hide that target. Keep an operational fallback mode without vACDM requirements.

## Use structured color rules

Open **Control Center > Display > Rules**, create a rule, and choose **VACDM** as its source. Beta.4 presents the source, token, and supported condition as lists rather than requiring free-form matching text.

Available rule tokens are `tobt`, `tsat`, `ttot`, `asat`, `aobt`, `atot`, `asrt`, `aort`, and `ctot`.

### TOBT conditions

| Condition | Meaning |
| --- | --- |
| `any` | Always match this criterion |
| `set` / `missing` | Value is present or absent |
| `inactive` | No active TSAT exists, or ASAT has been set |
| `unconfirmed` / `confirmed` | TOBT state without a startup delay |
| `unconfirmed_delay` / `confirmed_delay` | TSAT is at least five minutes after TOBT |
| `expired` | The TOBT/TSAT timing is no longer operationally current |

### TSAT conditions

| Condition | Meaning |
| --- | --- |
| `any`, `set`, `missing`, `inactive` | General availability/activity tests |
| `future`, `valid`, `expired` | TSAT relative to the current UTC time |
| `future_ctot`, `valid_ctot`, `expired_ctot` | The same timing states when CTOT is also present |

The valid band is approximately five minutes before to five minutes after TSAT. Other time tokens provide `any`, `set`, `missing`, `future`, and `past` conditions.

A rule can contain several criteria and can be limited by tag type, status, and normal/detailed context. It can override target, tag-background, or tag-text color. Rules are evaluated in profile order.

## PDC integration

When a current snapshot contains TSAT or CTOT, the PDC composer pre-fills them and puts TSAT before CTOT in the window and outgoing clearance.

Automatic reminders require a configured server and a current successful snapshot. The complete eligibility, Delay, Cooldown, and session-reset behavior is documented in [[CPDLC and PDC|CPDLC-and-PDC]].

## Troubleshooting

If values are empty or stale:

1. Verify the active Profiles path and `_vsmr.vacdm.server_url`.
2. Confirm that the file remains valid JSON and the URL is an HTTPS base URL.
3. Confirm that `<server_url>/api/v1/pilots` is reachable.
4. Confirm that the aircraft callsign and expected fields exist in the response.
5. Check whether the active display mode requires a valid TSAT or TOBT.
6. Use `.smr diagnostics` for a redacted runtime report.
7. Enable verbose logging only while reproducing a problem, then disable it.

If the Control Center reports that the Profiles file changed externally, reload it rather than allowing one editor to overwrite the other.
