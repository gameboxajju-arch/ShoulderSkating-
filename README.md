![ShoulderSkating banner](banner.svg)

# ShoulderSkating

<p align="center">
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/releases/latest"><img src="https://img.shields.io/github/v/release/gameboxajju-arch/ShoulderSkating-" alt="Latest release"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/actions/workflows/extract-smod-source.yml"><img src="https://github.com/gameboxajju-arch/ShoulderSkating-/actions/workflows/extract-smod-source.yml/badge.svg" alt="Source extraction"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/stargazers"><img src="https://img.shields.io/github/stars/gameboxajju-arch/ShoulderSkating-" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-see%20LICENSE-blue" alt="License"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/commits/main"><img src="https://img.shields.io/github/last-commit/gameboxajju-arch/ShoulderSkating-" alt="Last commit"></a>
</p>

ShoulderSkating is a **Rust-based, client-side Minecraft third-person camera mod** for the Sunrise/Starling ecosystem. It ports the core Shoulder Surfing Reloaded experience to Sunrise's native Rust mod API.

The project is organized as a source-first repository, inspired by the layout and documentation style of [LetMeAFK](https://github.com/skyeslav/letmeafk). The original distributable `.smod` is kept alongside the unpacked Rust project.

> **Compatibility:** the packaged source currently targets Minecraft 26.3 and the Sunrise revision pinned in `smod/sunrise-mod.toml`. Check the compatibility metadata before installing it on a different game or loader version.

## Quick start

- **Toggle shoulder-surfing view:** open **Options → Controls → Shoulder Surfing** and bind **Enter Shoulder Surfing**. It is unbound by default. You can also use the perspective-cycle key (normally **F5**) to move through enabled camera views.
- **F3 three times:** this shortcut is not implemented in the current source yet, so pressing F3 three times will not toggle ShoulderSkating in this version.

## Features

- **Shoulder-surfing perspective** with first-person and third-person perspective cycling.
- **Adjustable camera offsets** on the X, Y and Z axes, with smooth transitions, limits and presets.
- **Decoupled camera** and Free Look, so the camera can turn independently of the player's body.
- **Left/right shoulder swapping** and configurable key mappings.
- **Camera collision handling** to keep the view from passing through blocks.
- **Dynamic crosshair and object picking**, including camera-based targeting and obstruction indicators.
- **View-bobbing controls**, optional FOV override, player hiding rules and held-map overlay.
- **93 in-game settings** and 19 key mappings in the current source package.

See [smod/README.md](smod/README.md) for the detailed feature list, known differences from the original mod, configuration notes and build commands.

## Screenshots

These reference images show the original [Shoulder Surfing Reloaded project on Modrinth](https://modrinth.com/mod/shoulder-surfing-reloaded). They are included to illustrate the upstream shoulder-camera view and settings that inspired this port; they are **not claimed as original ShoulderSkating screenshots**.

### Shoulder / third-person POV

![Shoulder Surfing Reloaded — three shoulder-camera reference views](smod/page/shoulder-views.jpg)

### Original settings menu

![Shoulder Surfing Reloaded — camera and key-binding settings](smod/page/settings-views.jpg)

*Screenshot credit: Shoulder Surfing Reloaded and its original authors/contributors. Source: [Modrinth project page](https://modrinth.com/mod/shoulder-surfing-reloaded). The upstream project is licensed under MIT; see [its Modrinth page](https://modrinth.com/mod/shoulder-surfing-reloaded) and [source repository](https://github.com/Exopandora/ShoulderSurfing).*

## Install

1. Download `shoulderSkating.smod` from this repository or from [GitHub Releases](https://github.com/gameboxajju-arch/ShoulderSkating-/releases).
2. Open a compatible Sunrise-based launcher.
3. Install the local `.smod` file using the launcher's mod installation screen.
4. Enable the mod in the launcher and start a compatible game instance.

The package is a native mod. Only install it if you trust the source, and make sure your Minecraft, Sunrise and mod versions match. The checked-in `.smod` is the original distributable and has been preserved; the updated ShoulderSkating display name is in the source manifest. A newly built `.smod` is needed for that manifest change to appear in the installed package.

## Build from source

The unpacked Rust crate is in `smod/`.

```sh
cd smod
cargo sunrise-mod check
cargo sunrise-mod build
CARGO_TARGET_DIR=target cargo test
cargo clippy --all-targets -- -D warnings
```

The Sunrise SDK revision is pinned in `smod/sunrise-mod.toml`. The Sunrise mod toolchain fetches the SDK required by the manifest.

## Repository layout

```text
.
├── .github/
│   └── workflows/
│       ├── extract-smod-source.yml
│       └── validate-package.yml
├── smod/
│   ├── assets/             # Mod textures and language resources
│   ├── page/               # Store-page screenshots
│   ├── src/                # Rust implementation
│   ├── Cargo.toml
│   ├── Cargo.lock
│   ├── sunrise-mod.toml    # Native mod identity and pinned SDK
│   ├── page.toml           # Mod page metadata
│   ├── LICENSE
│   └── NOTICE
├── compatibility.json
├── horizon-registry.toml
├── icon.png
├── shoulderSkating.smod   # Original distributable package
├── LICENSE
├── NOTICE
└── README.md
```

## Automation

- **Extract packaged Rust source** unpacks the original `.smod` archive into `smod/` when the package or README changes, and can also be run manually from the Actions tab.
- **Validate distributable package** checks that the archive is readable and contains the required Rust source and mod manifests.

Both workflows preserve the original `.smod` file. They do not compile a new package or publish a release automatically.

## Compatibility

See [compatibility.json](compatibility.json) and [smod/sunrise-mod.toml](smod/sunrise-mod.toml) for the exact game and Sunrise revisions. Compatibility with other versions is not guaranteed.

## Credits and licensing

ShoulderSkating is based on the camera concept and upstream work of [Shoulder Surfing Reloaded](https://modrinth.com/mod/shoulder-surfing-reloaded), created by its original authors and contributors (including the upstream [GitHub project](https://github.com/Exopandora/ShoulderSurfing)). The Sunrise port was made by arismoko and further modified by Azhar. The Modrinth page is credited as the source for the reference screenshots above.

The original project code and assets retain their MIT licensing. The terms for Azhar's modifications are stated at the top of [LICENSE](LICENSE). See [NOTICE](NOTICE) for attribution details.

---

Inspired by the source-first repository organization of [LetMeAFK](https://github.com/skyeslav/letmeafk). This project is not affiliated with LetMeAFK or its authors.
