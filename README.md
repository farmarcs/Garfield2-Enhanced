![Garfield 2 Enhanced](assets/banner.png)

<p align="center">
  <a href="README.md"><strong>🇺🇸 English</strong></a> · <a href="README.pt-BR.md"><strong>🇧🇷 Português (Brasil)</strong></a>
</p>

# Garfield 2 Enhanced

![Patch version](https://img.shields.io/badge/patch-v0.1-F28C28?style=flat-square) ![Platform](https://img.shields.io/badge/platform-PS2-3055A5?style=flat-square) ![Emulator](https://img.shields.io/badge/emulator-PCSX2-2677C9?style=flat-square) ![Region](https://img.shields.io/badge/region-PAL%20Europe-555555?style=flat-square) ![Experimental](https://img.shields.io/badge/status-experimental-B58105?style=flat-square) ![CRC](https://img.shields.io/badge/CRC-627B8252-555555?style=flat-square)

![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

**Independent graphical enhancement project for Garfield 2 on PlayStation 2, designed for PCSX2. Includes an HD texture pack and the optional No Bloom patch.**

[**Download patch**](patches/SLES-54172_627B8252.pnach) · [Illustrated installation](docs/INSTALLATION.md#english) · [Technical notes](docs/TECHNICAL.md) · [Compatibility](docs/COMPATIBILITY.md) · [Changelog](CHANGELOG.md) · [Visual comparisons](#visual-comparisons)

## Enhanced & Reimagined — HD texture pack

**World Expansion VI — v1.0-beta.1** is now available as a public pre-release. The pack contains 370 verified replacement PNGs (411.8 MB), created using neural reconstruction and specialized restoration techniques to preserve the game's artistic identity.

[**Download HD texture pack**](https://github.com/farmarcs/Garfield2-Enhanced/releases/download/v1.0-beta.1/Garfield2-Enhanced-Reimagined-v1.0-beta.1-SLES-54172.zip) · [Release notes](https://github.com/farmarcs/Garfield2-Enhanced/releases/tag/v1.0-beta.1) · [SHA-256 checksum](https://github.com/farmarcs/Garfield2-Enhanced/releases/download/v1.0-beta.1/SHA256SUMS.txt) · [Installation guide and known limitations](docs/TEXTURE-PACK.md#english)

For the European PS2 edition (SLES-54172, CRC 627B8252). No Bloom is optional and distributed separately.

## No Bloom — Experimental v0.1

The No Bloom patch disables the targeted bloom effect, reducing distracting halos and apparent ghosting seen in the scenes tested by the project author. No gameplay issues were reported during those tests; other glow effects may be affected. This is an experimental patch, not an exhaustive compatibility guarantee.

| Compatibility | Value |
| --- | --- |
| Game | Garfield 2 (Europe) |
| Emulator | PCSX2, with per-game PNACH patch support |
| Serial | `SLES-54172` |
| CRC | `627B8252` |

## Download and installation

[Download the PNACH file](patches/SLES-54172_627B8252.pnach) (open the file and select Download raw file).

1. Check the game's serial and CRC in PCSX2 game properties.
2. Place the downloaded file in your configured PCSX2 `patches` directory. Keep the exact filename. If a local file with the same name already exists, back it up and merge only the missing No Bloom section instead of overwriting it.
3. Open the game's properties, select **Patches**, and enable **No Bloom - Experimental v0.1**.
4. Start the game from a fresh boot. To undo, disable the patch and restart the game.

**[Open the illustrated installation guide](docs/INSTALLATION.md#english)** — step-by-step screenshots, backup and troubleshooting instructions. No external tool is required.

## Visual comparisons

The six screenshots below were captured by the author during gameplay, toggling the targeted effect in the same session. The images are preserved without retouching. Click any screenshot to open it at full size.

### Castle staircase

| Original — Bloom ON | Patched — Bloom OFF |
| :---: | :---: |
| [![Castle staircase — Bloom ON](screenshots/01-staircase-bloom-on.png)](screenshots/01-staircase-bloom-on.png) | [![Castle staircase — Bloom OFF](screenshots/01-staircase-bloom-off.png)](screenshots/01-staircase-bloom-off.png) |

Notice the intense orange halo around Garfield in the original image. With No Bloom, the silhouette and fur are easier to distinguish.

### Armour hall

| Original — Bloom ON | Patched — Bloom OFF |
| :---: | :---: |
| [![Armour hall — Bloom ON](screenshots/02-armour-hall-bloom-on.png)](screenshots/02-armour-hall-bloom-on.png) | [![Armour hall — Bloom OFF](screenshots/02-armour-hall-bloom-off.png)](screenshots/02-armour-hall-bloom-off.png) |

The original bloom spreads across Garfield and the bright floor tiles. The patched image shows clearer tile boundaries while the green question mark and some luminous effects remain visible.

### Locked door

| Original — Bloom ON | Patched — Bloom OFF |
| :---: | :---: |
| [![Locked door — Bloom ON](screenshots/03-locked-door-bloom-on.png)](screenshots/03-locked-door-bloom-on.png) | [![Locked door — Bloom OFF](screenshots/03-locked-door-bloom-off.png)](screenshots/03-locked-door-bloom-off.png) |

The halos around Garfield, the padlock and the candlelight are reduced. The padlock and its surrounding particles remain visible.

*Note: animation poses and particles may differ between frames; these are gameplay comparisons, not pixel-perfect comparisons. The BLOOM OFF notice in the armour hall screenshot is the test tool's on-screen indicator. These results do not imply that all luminous effects are removed.*

## RetroAchievements

This project has not received official approval from RetroAchievements or PCSX2. Technical compatibility does not establish Hardcore eligibility. Do not use experimental patches for competitive achievement runs pending official guidance. See [compatibility notes](docs/COMPATIBILITY.md).

## Feedback and credits

Project maintainer: **farmarcs**. Original PNACH credit: **Garfield2 Lab (analise experimental)**. Report reproducible issues through GitHub Issues; include your PCSX2 version, renderer, serial/CRC, enabled patches and steps to reproduce.

Independent fan project. No game ISO, BIOS, original executable or unmodified texture dumps are distributed. Reconstructed game textures are subject to third-party rights.

## License

Original patch code and original written documentation are available under the [MIT License](LICENSE). See [license scope and third-party notices](NOTICE.md). Screenshots, banner, reconstructed game textures and third-party intellectual property are excluded from the MIT grant.
