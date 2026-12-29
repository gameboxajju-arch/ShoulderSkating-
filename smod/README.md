# ShoulderSkating

ShoulderSkating is a Sunrise 26.3 client-only Rust port of [Shoulder Surfing Reloaded](https://github.com/Exopandora/ShoulderSurfing) (5.3.1) by Exopandora and contributors (MIT).

## What it does

- **Shoulder-surfing perspective**: F5 cycles first person, third person back, third person front and shoulder surfing (or replaces the back view with shoulder surfing), skipping the perspectives you disable; keys can also toggle or enter a perspective directly, and the last perspective can be remembered as the default.
- **Offset camera**: the camera sits over the player's shoulder at a configurable x, y and z offset that eases in and out, with limits, per-situation multipliers and modifiers (sprinting, aiming, fall flying, climbing, riding), centring when looking down, the entity-scale and camera-distance attribute, and a collision trace so it never goes through blocks. Keys adjust the offset, swap the shoulder and cycle presets.
- **Decoupled camera**: the camera turns on its own, the player walks relative to it and turns to face the way it walks; holding **Free Look** looks around without turning the player. The player turns with the camera while attacking, using or interacting, as configured.
- **View bobbing**: inherit, on or off while shoulder surfing, set for the session only without touching `options.txt`.
- **Crosshair**: static, dynamic, adaptive (dynamic while a bow, trident, crossbow or thrown item is held or used) and 1PP variants, per-perspective visibility, the vanilla attack-strength indicator, and an obstruction indicator and obstructed crosshair when something stands between you and the target.
- **Object picker**: what you hit is found with the camera's ray and limited to your reach, ignoring blocks matching the non-collidable list and invisible entities matching the unpickable list.
- **Hiding the player** when the camera is inside the head or looks up, an optional **FOV override**, and a held-map overlay.
- **Options**: 93 settings in **Options → Mods → Shoulder Surfing Reloaded**, grouped under Camera, Perspective, Player, Object Picker, Crosshair, Gui and Audio headings, 19 key mappings under **Shoulder Surfing** in **Controls**, and list options in `config/shouldersurfing-client.toml`.

Client-side only: works in single player and on any multiplayer server. Server checks stay vanilla's: what you hit is limited to the interaction range.

## Differences from the original

- The player is not drawn semi-transparent as the camera closes in; it is hidden once the original's transparency would have reached its 15% floor, when the camera is inside the head, when looking up past the hide angle and while aiming if enabled (gap: sunrise-org/sunrise#5333).
- Camera sway and camera drag (which roll or lag the camera) are not ported: the camera roll angle is available and the roll other mods set is kept, but the port has no sway or drag option.
- The crosshair is redrawn by the mod in third person with the vanilla crosshair sprite.
- The map overlay shows the held map as an item icon at the original's position and size, not as the full map with the checkerboard backdrop and decorations, and it does not move down for status effect icons (gap: sunrise-org/sunrise#5692).
- Center Player Sounds cannot tell which entity emitted a sound (`play_sound` carries no source entity), so every non-relative sound within a 2.0-block radius of the player is treated as the player's own and moved to the player's position shifted along the camera's left vector; a nearby mob, block or other player can be moved too. The radius is an approximation with no value in the original.
- Buckets and brushes are aimed by turning the player towards the camera's target with `set_local_rotation` while the use key is held, which really turns the player and the look sent to the server; the original only changes the ray the item uses.
- Settings use Sunrise's Options → Mods page, which has no tabs or list editor; the list options (offset presets, non-collidable blocks, invisible entities that cannot be picked and the adaptive crosshair item lists) are edited in `config/shouldersurfing-client.toml`.
- Not ported yet (possible on the mod API): temporary first person in constrained spaces, turning the camera with the player, ignoring block pillars, orienting the camera on teleport, the minecart and boat camera rules, and the F3 `Camera:` line.
- The original's plugin API and its Create, Curios, Cobblemon and Jade integrations do not apply to a native Sunrise mod.
- The perspective is kept as a camera type plus the mod's own shoulder-surfing flag, so the shoulder view is shown as the third-person-back view by anything else that reads the camera type.

## Settings

For a setting-by-setting explanation of all 93 controls, including defaults and allowed ranges, see the repository's [complete settings reference](../docs/SETTINGS.md).


Open **Options → Mods → Shoulder Surfing Reloaded** to configure the mod. The current build exposes **93 settings** grouped into the sections below. Open **Options → Controls → Shoulder Surfing** to rebind its 19 key mappings.

- **Camera** — set the shoulder camera's X/Y/Z position, movement limits, adjustment step size and transition speed. Dynamic offsets and per-situation multipliers/modifiers adapt the view while sprinting, aiming, fall-flying, climbing or riding. You can also enable the decoupled camera, choose view-bobbing behavior, control how the camera-distance attribute is applied, and optionally override FOV.
- **Perspective** — choose the default view (first person, third-person back/front or shoulder surfing), remember the last view, replace the normal third-person-back view with shoulder surfing, and enable or disable individual perspectives.
- **Player** — control when the player is hidden or made transparent, including while looking up, aiming or climbing. Choose when the player's body turns to follow item use, attacks, interactions or picking, and tune turning speed, lock time and camera-to-player rotation.
- **Object Picker** — set the custom camera ray distance, choose whether entity and block targeting originate from the player or camera, and choose which ray determines the picked target.
- **Crosshair** — choose adaptive, dynamic or static crosshair styles (including first-person-style variants), set visibility separately for each perspective, and configure the obstruction indicator and its distance limits.
- **GUI** — enable or disable the held-map item overlay, choose its top/bottom anchor, adjust its scale and set its edge insets.
- **Audio** — optionally center nearby player sounds around the player's position when shoulder surfing.

### Key mappings

The six **Adjust Camera** bindings move the camera left/right, up/down and in/out while held. **Swap Shoulder** mirrors the horizontal offset; **Free Look** temporarily moves the camera independently; the perspective toggle/enter bindings switch directly between first person, third-person front/back and shoulder surfing. Some perspective bindings are unbound by default, so assign them in **Options → Controls**.

### List configuration

Offset presets and matching lists are stored in `config/shouldersurfing-client.toml`, not in the in-game settings page. This includes offset presets, blocks ignored by camera collision, invisible entities that cannot be picked, and item/animation/component lists used by the adaptive crosshair. Item, block and entity entries are regular expressions matched against the full identifier. The file is hot-reloaded when edited.

## Configuration

- In-game settings: **Options → Mods → Shoulder Surfing Reloaded**; key mappings in **Options → Controls**
- List options (`camera.offset.presets`, `lists`): `config/shouldersurfing-client.toml` (hot-reloaded when edited). Item, block and entity entries are regular expressions matched against the whole id.

## Building

```sh
cargo sunrise-mod check
cargo sunrise-mod build
CARGO_TARGET_DIR=target cargo test
cargo clippy --all-targets -- -D warnings
```

## Licence

MIT, matching the original project. See `LICENSE` and `NOTICE`.


Modified by Azhar. Azhar's own changes are covered by the terms at the top of LICENSE.
