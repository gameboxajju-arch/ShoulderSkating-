# ShoulderSkating 0.5.4

## Overview

ShoulderSkating is a client-side Sunrise mod that adds a configurable over-the-shoulder camera to Minecraft.

## Included

- Adjustable shoulder-camera position and left/right shoulder swapping.
- Decoupled camera movement and Free Look.
- Camera collision and camera-aware targeting.
- Configurable perspective, crosshair, player visibility, view-bobbing, FOV and held-map options.
- 93 settings and 19 key mappings in the current source package.

## Compatibility

- Minecraft: **26.3**
- Sunrise and Mixins: use the exact revisions pinned in `smod/sunrise-mod.toml` and listed in `compatibility.json`.

## Installation

1. Download `shoulderSkating.smod` from the release assets.
2. Import the package using a launcher that supports Sunrise mods.
3. Enable ShoulderSkating and launch a compatible game instance.

## Known differences

This is a native Sunrise port. Some upstream behavior and integrations are not available yet. Review [the detailed differences](smod/README.md#differences-from-the-original) before installing.

## Credits and license

Based on Shoulder Surfing Reloaded by Exopandora and contributors. Ported to Sunrise by arismoko and further modified by Azhar. MIT; see `LICENSE` and `NOTICE`.

> Maintainer checklist: attach the verified `shoulderSkating.smod` package, confirm the compatibility metadata, and test the package before publishing. This file is prepared release text; it does not mean a GitHub Release has been published.
