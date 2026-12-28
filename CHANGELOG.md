# Changelog

All notable, user-facing changes to ShoulderSkating are recorded here.

## [0.5.4] - Current repository version

### Features
- Configurable over-the-shoulder third-person camera with adjustable offsets and shoulder swapping.
- Decoupled camera movement and Free Look.
- Camera collision, camera-aware object picking and configurable crosshair behavior.
- Perspective, player visibility, view-bobbing, FOV and held-map overlay settings.
- 93 settings and 19 key mappings in the current source package.

### Compatibility
- Targets Minecraft 26.3.
- Uses the exact Sunrise and Mixins revisions pinned in `smod/sunrise-mod.toml` and recorded in `compatibility.json`.

### Notes
- This is a native Sunrise port of Shoulder Surfing Reloaded, not a byte-for-byte copy.
- Known differences and unported integrations are documented in [smod/README.md](smod/README.md#differences-from-the-original).
- This entry describes the current repository package; it does not claim that every listed feature was newly introduced in version 0.5.4.
