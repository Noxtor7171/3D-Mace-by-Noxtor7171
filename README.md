# 3D Mace! — Fixed Edition
<img align="right" src="https://raw.githubusercontent.com/Noxtor7171/3D-Mace-Fixed/main/logo.png" alt="3D Mace! Fixed Edition" title="3D Mace! Fixed Edition" height="72" />

> **Unofficial fork.** Based on
> [3D Mace!](https://modrinth.com/resourcepack/3d-mace) by NS986
> (MIT). Not endorsed by the original author.

A resource pack that turns the vanilla mace into a proper 3D model. This fork
fixes the broken purple-and-black icon on modern Minecraft versions.

## How this fork differs from 3D Mace!

This is **not a reupload** — the model is fixed for current Minecraft:

- **Fixed the purple / black "missing texture" icon** — four faces in the
  original `mace.json` used `#missing`; they now reference real textures.
- **Updated for modern Minecraft** — `pack_format` raised to 97 with a
  `min_format` of 46, so the pack works on 26.3 / 26.4 (and older 1.21.4+).
- **Removed a stray `desktop.ini`** file shipped in the original pack.

The 3D mace model itself, its textures and the artwork remain the original
author's work.

## Compatibility

Minecraft 26.3 / 26.4 (pack format 97). Works with other resource packs — put
this pack on top.

The original [3D Mace!](https://modrinth.com/resourcepack/3d-mace) by NS986
remains available; this fork is a separate, fixed project.
