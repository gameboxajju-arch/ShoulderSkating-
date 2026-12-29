![ShoulderSkating](shoulderskating-banner-still.png)

# 🎮 ShoulderSkating

<p align="center">
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/releases/latest"><img src="https://img.shields.io/github/v/release/gameboxajju-arch/ShoulderSkating-" alt="Latest release"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/actions/workflows/validate-package.yml"><img src="https://img.shields.io/github/actions/workflow/status/gameboxajju-arch/ShoulderSkating-/validate-package.yml?label=package%20validation" alt="Package validation"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/stargazers"><img src="https://img.shields.io/github/stars/gameboxajju-arch/ShoulderSkating-" alt="GitHub stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
  <a href="https://github.com/gameboxajju-arch/ShoulderSkating-/commits/main"><img src="https://img.shields.io/github/last-commit/gameboxajju-arch/ShoulderSkating-" alt="Last commit"></a>
</p>

**A configurable over-the-shoulder camera for Minecraft on Sunrise.**

ShoulderSkating is a client-side, Rust-native port of [Shoulder Surfing Reloaded](https://github.com/Exopandora/ShoulderSurfing). It brings a customizable third-person shoulder camera, independent camera movement, shoulder swapping and camera-aware targeting to the Sunrise mod platform.

> **Compatibility notice:** the current package targets **Minecraft 26.3** and the exact Sunrise/Mixins revisions recorded in [compatibility.json](compatibility.json). Other versions are not guaranteed to work.

## ✨ Features

- 🎯 **Custom shoulder camera** — adjust horizontal, vertical and forward camera offsets, movement limits and transition speed.
- 🔄 **Left/right shoulder swap** — move the camera to either side of the player.
- 🕹️ **Independent camera movement** — use a decoupled camera and Free Look to look around without immediately turning the player.
- 👁️ **Perspective controls** — cycle or directly select enabled camera perspectives.
- 🧱 **Camera collision** — prevent the camera from passing through blocks.
- 🎯 **Camera-aware targeting** — configure object picking and crosshair behavior for the shoulder view.
- ➕ **Adaptive crosshair options** — choose static, dynamic or item-aware styles, with obstruction indicators.
- ⚙️ **Additional customization** — view-bobbing behavior, optional FOV override, player visibility rules and a held-map overlay.

The current source package exposes **93 settings** and **19 key mappings**. For the full settings reference and known differences from the upstream project, see [the detailed mod documentation](smod/README.md).

## 📸 Screenshots

The screenshots below show the shoulder-camera views and settings interface represented by this project.

### 🎥 Shoulder-camera views

![ShoulderSkating camera views](smod/page/shoulder-views.jpg)

### ⚙️ Settings

![ShoulderSkating settings](smod/page/settings-views.jpg)

*The camera concept and original project are credited to [Shoulder Surfing Reloaded](https://github.com/Exopandora/ShoulderSurfing) and its authors/contributors.*

## 📦 Installation

1. Download the `shoulderSkating.smod` package from the repository or a published [GitHub Release](https://github.com/gameboxajju-arch/ShoulderSkating-/releases).
2. Open a launcher that supports the Sunrise mod platform.
3. Use the launcher's mod installation/import screen to install the `.smod` file.
4. Enable the mod in the game instance and launch a compatible Minecraft version.

After launching, open **Options → Mods → Shoulder skating** to configure the mod. To assign or change controls, open **Options → Controls → Shoulder Surfing**. The **Enter Shoulder skating** binding can be assigned there if you want a dedicated key; it is unbound by default.

Only install mod packages from sources you trust. Check the compatibility information before use.

## 📚 Documentation

<p align="center">
  <img src="docs/settings-guide-glow.svg" alt="Want to know what every option does? Open the complete settings guide. All 93 in-game settings are explained with descriptions, default values, ranges and config keys." width="100%">
</p>

<p align="center">
  <a href="docs/SETTINGS.md"><strong>📖 OPEN THE COMPLETE SETTINGS GUIDE →</strong></a>
</p>

- [Controls reference](docs/CONTROLS.md)
- [Configuration guide](docs/CONFIGURATION.md)
- [Compatibility policy](docs/COMPATIBILITY.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Support](SUPPORT.md)
- [Security policy](SECURITY.md)
- [Contributor code of conduct](CODE_OF_CONDUCT.md)
- [Contributing guide](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)

## 🛠️ Build from source

The unpacked Rust project is in `smod/`. You need the compatible Rust toolchain and Sunrise mod CLI.

```sh
cd smod
cargo sunrise-mod check
cargo sunrise-mod build
CARGO_TARGET_DIR=target cargo test
cargo clippy --all-targets -- -D warnings
```

The Sunrise SDK and native compatibility revisions are pinned in `smod/sunrise-mod.toml`. These commands check, build, test and lint the source; they do not publish a release. GitHub Actions currently checks Rust formatting; the Sunrise SDK-dependent build and test commands remain documented for a compatible local environment.

## 📁 Repository structure

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/      # Bug report and feature request forms
│   ├── workflows/           # Metadata, formatting, checksum, package and source checks
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── release.yml          # Automated release-note categories
├── smod/
│   ├── src/                 # Rust mod implementation
│   ├── assets/              # Mod assets and language resources
│   ├── page/                # Project-page images
│   ├── Cargo.toml
│   ├── sunrise-mod.toml     # Mod identity and pinned SDK revisions
│   ├── page.toml            # Project listing metadata
│   ├── README.md            # Detailed feature and settings guide
│   ├── LICENSE
│   └── NOTICE
├── docs/                    # Controls, configuration, compatibility and troubleshooting
├── SECURITY.md              # Private vulnerability reporting guidance
├── SUPPORT.md               # User support guidance
├── CODE_OF_CONDUCT.md       # Community expectations
├── CHANGELOG.md             # Version history and compatibility notes
├── RELEASE_NOTES.md         # Prepared notes for the current package
├── compatibility.json       # Supported game/SDK revision metadata
├── horizon-registry.toml    # Registry metadata
├── icon.png
├── shoulderSkating.smod     # Distributable mod package
├── LICENSE
├── NOTICE
└── README.md
```

## 🤖 Automation

GitHub Actions provides four focused workflows:

- **Repository checks** validate the compatibility JSON, registry and mod TOML metadata, and confirm required project files are present.
- **Rust formatting** checks formatting of the Rust source with `cargo fmt --check`.
- **Package validation** checks that the distributable archive is readable and contains the required manifests, source entry point and legal files.
- **Source extraction** can unpack the checked-in `.smod` archive into `smod/` when the source directory is not already present.
- **Metadata validation** parses project and localization JSON/TOML files.
- **Package checksum** creates a SHA-256 checksum file as a downloadable Actions artifact when the package changes. Dependabot checks GitHub Actions dependencies weekly.

These workflows do not automatically compile the mod with the Sunrise SDK, publish a release, or upload a new mod package. Release publication remains a deliberate maintainer action.

## 🔍 Compatibility and known differences

ShoulderSkating is a **client-side** mod intended for single-player and multiplayer. The server remains authoritative for interaction-range checks. Exact supported revisions are listed in [compatibility.json](compatibility.json).

This is a native Sunrise port, not a byte-for-byte copy of the original mod. Some upstream behavior and integrations are not currently available. The detailed [differences section](smod/README.md#differences-from-the-original) documents the known gaps and implementation-specific behavior.

## 🙌 Credits and license

ShoulderSkating is based on [Shoulder Surfing Reloaded](https://github.com/Exopandora/ShoulderSurfing) by Exopandora and its contributors. The project was ported to Sunrise by arismoko and further modified by Azhar.

The upstream project and included original code/assets are attributed under the MIT license. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for the applicable terms and attribution.

## 🐛 Contributing and reporting issues

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a change. When reporting a bug, include your Minecraft version, Sunrise revision, mod version, steps to reproduce and relevant logs. Avoid posting private information or entire unfiltered log files.

---

<p align="center">
  <sub>ShoulderSkating · A shoulder camera for Sunrise</sub>
</p>
