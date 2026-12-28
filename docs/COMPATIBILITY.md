# Compatibility

ShoulderSkating is a client-side native Sunrise mod. It does not require server-side installation, but the client must use the compatible game and Sunrise API revisions.

## Current target

The authoritative version pins are in:

- [compatibility.json](../compatibility.json)
- [horizon-registry.toml](../horizon-registry.toml)
- [smod/sunrise-mod.toml](../smod/sunrise-mod.toml)

The current package targets Minecraft **26.3** and the exact Sunrise and Mixins revisions recorded in those files. Check those files before installing; do not assume that a different game, Sunrise, or Mixins version is supported.

## Multiplayer

The mod runs on the client. Server-side interaction checks remain authoritative, including vanilla interaction-range limits. A client-side camera or crosshair display does not grant additional reach.

## Reporting compatibility problems

When reporting a problem, include:

- ShoulderSkating version.
- Minecraft version.
- Sunrise revision.
- Other installed client mods that may affect camera, rendering, controls, or targeting.
- Steps to reproduce and relevant logs.

Compatibility can change between builds. A successful launch on one setup is not a guarantee for every mod combination.
