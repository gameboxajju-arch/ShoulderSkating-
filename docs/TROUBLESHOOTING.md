# Troubleshooting

## The mod does not appear in the launcher

- Confirm the launcher supports Sunrise `.smod` packages.
- Import the `shoulderSkating.smod` file through the launcher's mod installation interface.
- Confirm the mod is enabled for the game instance you are launching.
- Check that the game and Sunrise revisions match [the compatibility target](COMPATIBILITY.md).

## The mod is installed but the camera does not change

- Open **Options → Mods → Shoulder Surfing Reloaded** and check the default perspective and enabled perspectives.
- Open **Options → Controls → Shoulder Surfing** and assign **Enter Shoulder Surfing** or another perspective control.
- Check for conflicting key bindings.
- Try the perspective controls before changing advanced camera settings.

## A key does not work

- Confirm that it is bound in **Options → Controls → Shoulder Surfing**.
- Check whether another game control or mod uses the same key.
- Some perspective bindings are unbound by default.
- The six camera adjustment controls are hold actions; Free Look is also held while active.

## Camera position or collision looks wrong

- Temporarily restore the camera offsets and movement limits to sensible defaults.
- Check dynamic offset modifiers and situation-specific settings.
- Test in an open area to distinguish camera collision from a configuration issue.
- Check whether another camera or rendering mod changes the view.

## Targeting or crosshair differs from expectation

- Review the Object Picker and Crosshair sections in the in-game settings.
- Check whether the selected crosshair mode is static, dynamic, adaptive, or a first-person-style variant.
- Remember that server interaction range remains authoritative.

## Configuration changes cause problems

- Back up `config/shouldersurfing-client.toml` before editing.
- Check TOML syntax and regular-expression entries.
- Restore the backup if the list configuration stops working.

## Still stuck?

Open a [bug report](https://github.com/gameboxajju-arch/ShoulderSkating-/issues/new?template=bug_report.yml) and include versions, reproduction steps, expected and actual behavior, and relevant logs. Remove tokens, account details, and private server information first.
