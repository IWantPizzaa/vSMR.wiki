# Control Center — Profiles

**Control Center:** [Overview](Control-Center) · [Display](Control-Center-Display) · [AVISO](Control-Center-AVISO) · [Alerts](Control-Center-Alerts) · [Groups](Control-Center-Groups) · [Modes](Control-Center-Modes) · **Profiles** · [Settings](Control-Center-Settings)

Profiles contain Display definitions, modes, and RIMCAS settings. Profile activation is shared by every open vSMR screen using the same Profiles source. The [Runtime Menu Profile popup](Runtime-Menu#profile) activates the same profiles without opening the editor.

![Active and selected profiles](assets/screenshots/details/profiles-selection-state.png)

The dot identifies the active profile; blue identifies the row selected for management. Selecting a row alone does not redirect the Display, Modes, or Alerts editors—they always edit the active profile.

**New** clones the active profile as `New profile`. **Duplicate** copies the selected row and appends ` copy`. **Delete** confirms and cannot remove the final profile. If the active profile is deleted, a remaining profile becomes active and selected after save/reload completes.

**Name** identifies the profile here and in the Runtime Menu; an empty value becomes `Profile`. An inactive selection shows **Set active**. Activation is refused while dirty or unapplied input remains. Wait for autosave or use Revert first. After confirmation, all screens using the same Profiles source reload the profile.

## What a profile controls

- [Display](Control-Center-Display): colors, icons, trails, tags, and rules.
- [Modes](Control-Center-Modes): requirements, visible statuses, limits, and structured-rule gating.
- [Alerts](Control-Center-Alerts): RIMCAS alert types, timings, visibility, and runway pairs.

Profiles do not select the active airport or store the current inset layout.

## Related pages

- [Runtime Menu — Profile](Runtime-Menu#profile) changes the active profile operationally.
- [Control Center — Settings](Control-Center-Settings) selects or replaces the Profiles source.
- [Control Center overview](Control-Center) explains autosave, Revert, and active-versus-selected state.
