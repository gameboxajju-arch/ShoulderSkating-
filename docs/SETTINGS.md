# ⚙️ ShoulderSkating — Complete Settings Reference

This guide documents all **93 settings currently registered by the ShoulderSkating source** in **Options → Mods → Shoulder Surfing Reloaded**. Names follow the English in-game labels. The type, allowed range, step size and default are taken from the current setting definitions in `smod/src/config.rs`.

Settings are grouped in the same seven sections as the in-game menu. Some list-based options are not part of these 93 in-game controls; they are documented separately under [List-based configuration](#list-based-configuration).

## 📷 Camera

### 1. x-offset

Third person camera x-offset.

- **Control:** Number · -20.0 to 20.0 · step 0.025 · default -0.75
- **Config key:** `camera.offset.offset_x`

### 2. y-offset

Third person camera y-offset.

- **Control:** Number · -10.0 to 10.0 · step 0.025 · default 0.0
- **Config key:** `camera.offset.offset_y`

### 3. z-offset

Third person camera z-offset.

- **Control:** Number · -20.0 to 20.0 · step 0.025 · default 4.0
- **Config key:** `camera.offset.offset_z`

### 4. Minimum x-offset

When x-offset is limited this is the minimum amount.

- **Control:** Number · -30.0 to 30.0 · step 0.05 · default -3.0
- **Config key:** `camera.offset.min.min_offset_x`

### 5. Minimum y-offset

When y-offset is limited this is the minimum amount.

- **Control:** Number · -30.0 to 30.0 · step 0.05 · default -1.0
- **Config key:** `camera.offset.min.min_offset_y`

### 6. Minimum z-offset

When z-offset is limited this is the minimum amount.

- **Control:** Number · -30.0 to 30.0 · step 0.05 · default -3.0
- **Config key:** `camera.offset.min.min_offset_z`

### 7. Maximum x-offset

When x-offset is limited this is the maximum amount.

- **Control:** Number · -30.0 to 30.0 · step 0.05 · default 3.0
- **Config key:** `camera.offset.max.max_offset_x`

### 8. Maximum y-offset

When y-offset is limited this is the maximum amount.

- **Control:** Number · -30.0 to 30.0 · step 0.05 · default 1.5
- **Config key:** `camera.offset.max.max_offset_y`

### 9. Maximum z-offset

When z-offset is limited this is the maximum amount.

- **Control:** Number · -30.0 to 30.0 · step 0.05 · default 5.0
- **Config key:** `camera.offset.max.max_offset_z`

### 10. Unlimited x-offset

Whether x-offset adjustment has limits.

- **Control:** Toggle · default false
- **Config key:** `camera.offset.limits.unlimited_offset_x`

### 11. Unlimited y-offset

Whether y-offset adjustment has limits.

- **Control:** Toggle · default false
- **Config key:** `camera.offset.limits.unlimited_offset_y`

### 12. Unlimited z-offset

Whether z-offset adjustment has limits.

- **Control:** Toggle · default false
- **Config key:** `camera.offset.limits.unlimited_offset_z`

### 13. Passenger x-offset multiplier

x-offset multiplier for when the player is a passenger.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.passenger.multiplier_offset_x`

### 14. Passenger y-offset multiplier

y-offset multiplier for when the player is a passenger.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.passenger.multiplier_offset_y`

### 15. Passenger z-offset multiplier

z-offset multiplier for when the player is a passenger.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.passenger.multiplier_offset_z`

### 16. Sprinting x-offset multiplier

x-offset multiplier for when the player is sprinting.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.sprint.multiplier_offset_x`

### 17. Sprinting y-offset multiplier

y-offset multiplier for when the player is sprinting.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.sprint.multiplier_offset_y`

### 18. Sprinting z-offset multiplier

z-offset multiplier for when the player is sprinting.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.sprint.multiplier_offset_z`

### 19. Aiming x-offset multiplier

x-offset multiplier for when the player is aiming.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.aiming.multiplier_offset_x`

### 20. Aiming y-offset multiplier

y-offset multiplier for when the player is aiming.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.aiming.multiplier_offset_y`

### 21. Aiming z-offset multiplier

z-offset multiplier for when the player is aiming.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.aiming.multiplier_offset_z`

### 22. Elytra x-offset multiplier

x-offset multiplier for when using Elytra.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.fall_flying.multiplier_offset_x`

### 23. Elytra y-offset multiplier

y-offset multiplier for when using Elytra.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.fall_flying.multiplier_offset_y`

### 24. Elytra z-offset multiplier

z-offset multiplier for when using Elytra.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.fall_flying.multiplier_offset_z`

### 25. Climbing x-offset multiplier

x-offset multiplier for when the player is climbing.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.multiplier.climbing.multiplier_offset_x`

### 26. Climbing y-offset multiplier

y-offset multiplier for when the player is climbing.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.climbing.multiplier_offset_y`

### 27. Climbing z-offset multiplier

z-offset multiplier for when the player is climbing.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 1.0
- **Config key:** `camera.offset.multiplier.climbing.multiplier_offset_z`

### 28. Passenger x-offset modifier

x-offset modifier for when the player is a passenger.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.passenger.modifier_offset_x`

### 29. Passenger y-offset modifier

y-offset modifier for when the player is a passenger.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.passenger.modifier_offset_y`

### 30. Passenger z-offset modifier

z-offset modifier for when the player is a passenger.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.passenger.modifier_offset_z`

### 31. Sprinting x-offset modifier

x-offset modifier for when the player is sprinting.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.sprint.modifier_offset_x`

### 32. Sprinting y-offset modifier

y-offset modifier for when the player is sprinting.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.sprint.modifier_offset_y`

### 33. Sprinting z-offset modifier

z-offset modifier for when the player is sprinting.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.sprint.modifier_offset_z`

### 34. Aiming x-offset modifier

x-offset modifier for when the player is aiming.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.aiming.modifier_offset_x`

### 35. Aiming y-offset modifier

y-offset modifier for when the player is aiming.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.aiming.modifier_offset_y`

### 36. Aiming z-offset modifier

z-offset modifier for when the player is aiming.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.aiming.modifier_offset_z`

### 37. Elytra x-offset modifier

x-offset modifier for when using Elytra.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.fall_flying.modifier_offset_x`

### 38. Elytra y-offset modifier

y-offset modifier for when using Elytra.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.fall_flying.modifier_offset_y`

### 39. Elytra z-offset modifier

z-offset modifier for when using Elytra.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.fall_flying.modifier_offset_z`

### 40. Climbing x-offset modifier

x-offset modifier for when the player is climbing.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.climbing.modifier_offset_x`

### 41. Climbing y-offset modifier

y-offset modifier for when the player is climbing.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.climbing.modifier_offset_y`

### 42. Climbing z-offset modifier

z-offset modifier for when the player is climbing.

- **Control:** Number · -10.0 to 10.0 · step 0.05 · default 0.0
- **Config key:** `camera.offset.modifier.climbing.modifier_offset_z`

### 43. Dynamic offsets

Whether to dynamically adjust camera offsets depending on space constraints.

- **Control:** Toggle · default true
- **Config key:** `camera.offset.dynamic_offsets`

### 44. Offset step size

Size of the offset adjustment per step.

- **Control:** Number · 0.001 to 1.0 · step 0.001 · default 0.025
- **Config key:** `camera.offset.step_size`

### 45. Keep camera out of head distance multiplier

The distance multiplier on whether to hide the player model if the camera gets too close to it. Set to 0 to disable.

- **Control:** Number · 0.0 to 5.0 · step 0.05 · default 0.75
- **Config key:** `camera.keep_camera_out_of_head_distance_multiplier`

### 46. Camera transition speed multiplier

The speed multiplier at which the camera transitions between positions.

- **Control:** Number · 0.05 to 1.0 · step 0.05 · default 0.25
- **Config key:** `camera.camera_transition_speed_multiplier`

### 47. Center camera when looking down angle

The angle at which the camera will be centered when looking down. Set to 0 to disable.

- **Control:** Number · 0.0 to 90.0 · step 1.0 · default 1.0
- **Config key:** `camera.center_camera_when_looking_down_angle`

### 48. View bobbing

Whether to apply view bobbing in shoulder surfing perspective. Set to INHERIT to inherit vanilla setting.

- **Control:** Choice · inherit, on, off · default inherit
- **Config key:** `camera.view_bobbing_mode`

### 49. Camera distance attribute mode

Defines how to handle the camera distance attribute.

- **Control:** Choice · relative, absolute, ignore · default relative
- **Config key:** `camera.camera_distance_attribute_mode`

### 50. Decoupled camera

Whether to decouple the camera rotation from the player rotation.

- **Control:** Toggle · default true
- **Config key:** `camera.decoupled_camera`

### 51. FOV override enabled

Whether to apply the FOV override when in shoulder surfing perspective.

- **Control:** Toggle · default false
- **Config key:** `camera.fov.fov_override_enabled`

### 52. FOV override

The camera FOV when in shoulder surfing perspective. Depends on config option 'FOV override enabled'.

- **Control:** Number · 30.0 to 110.0 · step 1.0 · default 70.0
- **Config key:** `camera.fov.fov_override`

## 👁️ Perspective

### 53. Default perspective

The default perspective when you load the game.

- **Control:** Choice · first_person, third_person_back, third_person_front, shoulder_surfing · default shoulder_surfing
- **Config key:** `perspective.default_perspective`

### 54. Remember last perspective

Whether to remember the last perspective used.

- **Control:** Toggle · default true
- **Config key:** `perspective.remember_last_perspective`

### 55. Replace default perspective

Whether to replace the default third person perspective.

- **Control:** Toggle · default false
- **Config key:** `perspective.replace_default_perspective`

### 56. First person enabled

Whether the first person perspective is enabled.

- **Control:** Toggle · default true
- **Config key:** `perspective.first_person_enabled`

### 57. Third person front enabled

Whether the third person front perspective is enabled.

- **Control:** Toggle · default true
- **Config key:** `perspective.third_person_front_enabled`

### 58. Third person back enabled

Whether the third person back perspective is enabled.

- **Control:** Toggle · default true
- **Config key:** `perspective.third_person_back_enabled`

## 🧍 Player

### 59. Hide player when looking up angle

The angle at which the player will no longer be rendered when looking up. Set to 0 to disable.

- **Control:** Number · 0.0 to 90.0 · step 1.0 · default 0.0
- **Config key:** `player.hide_player_when_looking_up_angle`

### 60. Adjust player transparency

Whether to adjust the player model transparency when view is obstructed. Changing this value may require a game restart to take full effect.

- **Control:** Toggle · default true
- **Config key:** `player.transparency.adjust_transparency`

### 61. Turn player transparent when aiming

Whether to turn the player model transparent when aiming. This config option only applies when adjust player transparency is enabled.

- **Control:** Toggle · default false
- **Config key:** `player.transparency.when_aiming`

### 62. Turn player transparent when climbing

Whether to turn the player model transparent when climbing. This config option only applies when adjust player transparency is enabled.

- **Control:** Toggle · default false
- **Config key:** `player.transparency.when_climbing`

### 63. Turn player when using an item

Whether to turn the player when using an item. This config option only applies when camera is decoupled.

- **Control:** Choice
- **Config key:** `player.turning.when_using_item`

### 64. Turn player when attacking

Whether to turn the player when attacking. This config option only applies when camera is decoupled.

- **Control:** Choice
- **Config key:** `player.turning.when_attacking`

### 65. Turn player when interacting with blocks

Whether to turn the player when interacting with blocks. This config option only applies when camera is decoupled.

- **Control:** Choice
- **Config key:** `player.turning.when_interacting`

### 66. Turn player when picking

Whether to turn the player when picking blocks or entities. This config option only applies when camera is decoupled.

- **Control:** Choice
- **Config key:** `player.turning.when_picking`

### 67. Turning lock time (ticks)

The time in ticks the player will remain turned after the interaction has ended. Set to 0 to disable. This config option only applies when camera is decoupled.

- **Control:** Whole number · 0 to 100 · default 4
- **Config key:** `player.turning.turning_lock_time`

### 68. Turning speed multiplier

The speed multiplier at which the player rotation converges to the movement direction of the player.

- **Control:** Number · 0.05 to 1.0 · step 0.05 · default 0.25
- **Config key:** `player.turning.turning_speed_multiplier`

### 69. Turn player x-rot with camera

Whether the x-rot of the player turns with the camera. This config option only applies when camera is decoupled.

- **Control:** Toggle · default true
- **Config key:** `player.turning.turn_player_x_rot_with_camera`

### 70. Turn player x-rot to camera

Whether the x-rot of the player turns such that it is always facing the camera. This config option only applies when camera is decoupled and player x-rot turning with camera is enabled.

- **Control:** Toggle · default false
- **Config key:** `player.turning.turn_player_x_rot_to_camera`

### 71. Turn player y-rot with camera

Whether the y-rot of the player turns with the camera. This config option only applies when camera is decoupled.

- **Control:** Toggle · default true
- **Config key:** `player.turning.turn_player_y_rot_with_camera`

## 🎯 Object Picker

### 72. Custom raytrace distance

The raytrace distance used for the dynamic crosshair.

- **Control:** Number · 0.0 to 1000.0 · step 1.0 · default 400.0
- **Config key:** `object_picker.custom_raytrace_distance`

### 73. Use custom raytrace distance

Whether to use the custom raytrace distance used for the dynamic crosshair.

- **Control:** Toggle · default true
- **Config key:** `object_picker.use_custom_raytrace_distance`

### 74. Entity pick origin (static crosshair)

The origin where the entity pick starts when using the static crosshair.

- **Control:** Choice
- **Config key:** `object_picker.pick_origin.entity_pick_origin`

### 75. Block pick origin (static crosshair)

The origin where the block pick starts when using the static crosshair.

- **Control:** Choice
- **Config key:** `object_picker.pick_origin.block_pick_origin`

### 76. Pick vector (dynamic crosshair)

The vector direction of the raytrace when picking objects. This config option only applies when using the dynamic crosshair.

- **Control:** Choice
- **Config key:** `object_picker.pick_vector.pick_vector`

## ➕ Crosshair

### 77. Crosshair type

Crosshair type to use for shoulder surfing.

- **Control:** Choice · adaptive, dynamic, static, static_with_1pp, dynamic_with_1pp · default static
- **Config key:** `crosshair.crosshair_type`

### 78. Show obstruction indicator

When the crosshair type is static, shows an additional indicator on obstacles that stand between you and your target.

- **Control:** Toggle · default true
- **Config key:** `crosshair.obstruction.obstruction_indicator`

### 79. Only when aiming

Only show the obstruction indicator when using items that would trigger the adaptive crosshair.

- **Control:** Toggle · default true
- **Config key:** `crosshair.obstruction.only_when_aiming`

### 80. Min distance to crosshair

Hide the obstruction indicator when it is too close to the main crosshair. Distance measured in scaled pixels.

- **Control:** Whole number · 0 to 500 · default 8
- **Config key:** `crosshair.obstruction.min_distance_to_crosshair`

### 81. Max distance to obstruction

Ignore obstructions that are too far away from the player. Distance measured in blocks. Set to 0 to disable.

- **Control:** Number · 0.0 to 500.0 · step 1.0 · default 20.0
- **Config key:** `crosshair.obstruction.max_distance_to_obstruction`

### 82. First person crosshair visibility

Crosshair visibility for first person.

- **Control:** Choice
- **Config key:** `crosshair.visibility.first_person`

### 83. Third person back crosshair visibility

Crosshair visibility for third person back.

- **Control:** Choice
- **Config key:** `crosshair.visibility.third_person_back`

### 84. Third person crosshair visibility

Crosshair visibility for third person.

- **Control:** Choice
- **Config key:** `crosshair.visibility.third_person_front`

### 85. Shoulder surfing crosshair visibility

Crosshair visibility for shoulder surfing.

- **Control:** Choice
- **Config key:** `crosshair.visibility.shoulder_surfing`

## 🗺️ GUI

### 86. Map item overlay enabled

Whether to render map previews in the hud when a map item is held.

- **Control:** Toggle · default true
- **Config key:** `gui.maps.map_item_overlay_enabled`

### 87. Map item overlay anchor

The directional anchor to use for map item overlay rendering.

- **Control:** Choice · top, bottom · default bottom
- **Config key:** `gui.maps.map_item_overlay_anchor`

### 88. Map item overlay scale

The scale to use for map item overlay rendering.

- **Control:** Whole number · 5 to 100 · default 40
- **Config key:** `gui.maps.map_item_overlay_scale`

### 89. Top inset

The inset in scaled pixels from the top of the screen.

- **Control:** Whole number · 0 to 500 · default 1
- **Config key:** `gui.maps.map_item_overlay.insets.top`

### 90. Right inset

The inset in scaled pixels from the right of the screen.

- **Control:** Whole number · 0 to 500 · default 1
- **Config key:** `gui.maps.map_item_overlay.insets.right`

### 91. Bottom inset

The insets in scaled pixels from the bottom of the screen.

- **Control:** Whole number · 0 to 500 · default 1
- **Config key:** `gui.maps.map_item_overlay.insets.bottom`

### 92. Left inset

The inset in scaled pixels from the left of the screen.

- **Control:** Whole number · 0 to 500 · default 1
- **Config key:** `gui.maps.map_item_overlay.insets.left`

## 🔊 Audio

### 93. Center player sounds

Whether to center sounds made by the player.

- **Control:** Toggle · default false
- **Config key:** `audio.center_player_sounds`

## 🧾 List-based configuration

The following lists are edited in `config/shouldersurfing-client.toml`, rather than as ordinary controls on the in-game settings page:

- **X/Y/Z offset presets** — preset values cycled by the corresponding Toggle X/Y/Z-Offset Presets keybinds.
- **Non-collidable blocks** — block identifiers ignored by camera collision.
- **Unpickable invisible entities** — invisible entity identifiers excluded from picking.
- **Adaptive crosshair item lists** — held/used items, item-use animations and item components that trigger the dynamic crosshair in adaptive mode.

Item, block and entity patterns support regular expressions against full identifiers. The configuration file is hot-reloaded when edited. Avoid duplicate entries in offset preset lists because they can produce undefined behavior.

## ⌨️ Key mappings

The mod also registers **19 key mappings** under **Options → Controls → Shoulder Surfing**. They are separate from the 93 settings above. See the [Controls reference](CONTROLS.md) for the key mapping guide.

## ℹ️ Notes

- A setting's default is the default defined by the current source package; changing it in-game does not change the shipped default.
- Choice labels in-game may be presented in a more readable form than the internal option values listed here.
- This guide describes the settings registered in the repository's current source. It does not imply that every feature from the original Shoulder Surfing Reloaded project is available in this Sunrise port.
- The settings list is generated from the active source definitions and English localization, not inferred from the short gameplay video.

