# Configuration

> ⭐ **Looking for every setting explained individually?**
>
> **[📖 Open the Complete Settings Guide — all 93 settings](SETTINGS.md)**
>
> Includes descriptions, defaults, allowed ranges and configuration keys.

## In-game settings

Open **Options → Mods → Shoulder Surfing Reloaded**. The current source package exposes 93 settings grouped into:

- **Camera:** offsets, movement limits, transition speed, dynamic modifiers, view bobbing, camera coupling, and optional FOV override.
- **Perspective:** default view, remembered perspective, replacement behavior, and enabled perspectives.
- **Player:** visibility and rotation behavior during attacks, item use, interaction, and picking.
- **Object Picker:** camera ray distance and the origin used for block/entity targeting.
- **Crosshair:** static, dynamic, adaptive and first-person-style options, visibility by perspective, and obstruction indicators.
- **GUI:** held-map overlay visibility, placement, scale and insets.
- **Audio:** optional centering of nearby player sounds.

Every active setting is documented individually in the [complete 93-setting reference](SETTINGS.md). See the [full mod guide](../smod/README.md) for behavior and known port differences.

## Key mappings

Open **Options → Controls → Shoulder Surfing** to rebind the 19 mod controls. See [Controls](CONTROLS.md) for the complete list and explanations.

## List options

Some list-based options are stored in:

`config/shouldersurfing-client.toml`

These include:

- Camera offset presets.
- Blocks ignored by camera collision.
- Invisible entities that cannot be picked.
- Item, animation and component lists used by the adaptive crosshair.

Entries for items, blocks and entities are regular expressions matched against the full identifier. The file is hot-reloaded when edited, according to the current mod documentation.

## Safe editing

1. Close the game before making a backup or large configuration changes.
2. Keep a copy of the original file.
3. Change one option at a time.
4. Use valid TOML syntax and valid regular expressions.
5. If the mod stops loading the list configuration, restore the backup and check the game log.

Do not copy configuration values from another version without checking compatibility.
