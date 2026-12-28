![ShoulderSkating icon](icon.png)

# ShoulderSkating

<p align="center">
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/releases/latest"><img src="https://img.shields.io/github/v/release/gameboxajju-arch/ShoulderSkating-" alt="Latest release"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/actions/workflows/extract-smod-source.yml"><img src="https://github.com/gameboxajju-arch/ShoulderSkating-/actions/workflows/extract-smod-source.yml/badge.svg" alt="Source extraction workflow"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/stargazers"><img src="https://img.shields.io/github/stars/gameboxajju-arch/ShoulderSkating-" alt="GitHub stars"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/commits/main"><img src="https://img.shields.io/github/last-commit/gameboxajju-arch/ShoulderSkating-" alt="Last commit"></a>
</p>

ShoulderSkating is a **Minecraft third-person camera mod written in Rust**. It brings an over-the-shoulder view to the Sunrise-native mod environment.

The project is based on the Shoulder Surfing camera concept. This repository keeps the original distributable package and is being organized into a source-first Rust project, following the layout style of [LetMeAFK](https://github.com/skyeslav/letmeafk).

## Features

- Over-the-shoulder third-person camera
- Smooth head movement
- Free Look
- Left/right shoulder swapping
- Adjustable camera positioning
- Camera collision with walls
- Third-person crosshair

## Install

### Ready-to-use mod

Download the `shoulderSkating.smod` package from this repository or check the [GitHub Releases](https://github.com/gameboxajju-arch/ShoulderSkating-/releases) page for published builds.

Install the `.smod` with a compatible Sunrise-based launcher using its local mod installation option. Make sure the game and loader versions match the mod's manifest.

## Build from source

The Rust project is in `smod/`. The repository includes a GitHub Actions workflow that extracts the original source files from `shoulderSkating.smod` into that folder.

After the source has been extracted, build it with the Sunrise mod toolchain:

```sh
cd smod
cargo sunrise-mod build
```

The exact Rust toolchain and game/SDK compatibility are defined by the package manifests in `smod/`.

## Repository layout

```text
.
├── .github/
│   └── workflows/
│       └── extract-smod-source.yml
├── smod/                 # Extracted Rust crate, assets, pages and manifests
├── icon.png              # Project icon
├── shoulderSkating.smod  # Original distributable mod package
├── .gitignore
└── README.md
```

## Source extraction

The `Extract packaged Rust source` workflow runs automatically when the README or distributable package changes on `main`. It can also be started manually from **Actions** in GitHub. It extracts the source archive into `smod/` and commits the result, while leaving the original `.smod` package intact.

## Credits and license

Modified by Azhar. Based on the Shoulder Surfing Reloaded project by [Exopandora](https://github.com/Exopandora/ShoulderSurfing) and contributors, ported by arismoko.

See the license and attribution files included with the source package in `smod/`.
