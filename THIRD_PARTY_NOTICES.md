# Third-Party Notices

This repository is an **unofficial Marrow port** of **Dynamic Trees**. It is not made by, endorsed by, or affiliated with DynamicTreesTeam, Ferreusveritas, MaxHyper, or Mojang Studios.

## Upstream Project

- **Name:** Dynamic Trees
- **Repository:** https://github.com/DynamicTreesTeam/DynamicTrees
- **Pinned branch / version:** `develop/26.1.2` (`mod_version=1.8.0`, targeting Minecraft `26.1.2`)
- **Pinned commit SHA:** `e3953cfebcc3c8c4cdbc2393df8d961eb1f0e1d6`
- **License:** MIT License (`Copyright (c) 2025 DynamicTreesTeam`, verbatim copy in `LICENSE-UPSTREAM`)
- **Upstream `LICENSE` git blob SHA:** `b83c0837885981563fc5af4fe31f67cfa8554605`
- **Upstream authors & credits:** Ferreusveritas (original author), MaxHyper (current developer, including the 29 falling-tree `.ogg` sound effects), Harley O'Connor (treepacks and version ports), Nyfaria and SizeableShrimp (version ports), and all DynamicTreesTeam contributors and translators.

## Asset & License Audit Summary

- All 1,292 files at `e3953cfebcc3c8c4cdbc2393df8d961eb1f0e1d6` were scanned for nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, `README*`, `SPDX`, and non-permissive license markers. None exist outside the root MIT `LICENSE` (and the unused Apache-2.0 Gradle wrapper scripts, which are not copied).
- All 29 `.ogg` audio files under `assets/dynamictrees/sounds/falling_tree/` were verified with `ffprobe` (Vorbis metadata contains only `encoder=Lavc60.31.102 libvorbis`) and upstream commit history (authored and committed directly by MaxHyper under the repository MIT license).
- Zero Mojang/Minecraft textures are bundled; branch, leaf, sapling, pod, and soil models reference vanilla `minecraft:block/*` sprites at runtime.
- **Included upstream assets (MIT):**
  - Block and item textures under `assets/dynamictrees/textures/block/` and `textures/item/` (excluding items listed below).
  - `assets/dynamictrees/icon.png`: 64x64 nearest-neighbor upscale of upstream `assets/dynamictrees/textures/item/oak_seed.png`.
  - `assets/dynamictrees/sounds.json` and all 29 `.ogg` files under `assets/dynamictrees/sounds/falling_tree/`.
  - `assets/dynamictrees/lang/*.json` (`en_us` plus 12 upstream translations: `de_de`, `es_es`, `es_mx`, `fr_fr`, `it_it`, `ko_kr`, `nl_nl`, `pl_pl`, `ru_ru`, `sv_se`, `uk_ua`, `zh_cn`), extended in `en_us.json` with missing block/config keys and normalized to replace any em dashes.
  - Block/item models (fruit, pod, roots, saplings, smartmodels, item models), migrated to vanilla Minecraft `26.4.1` format (NeoForge-only `render_type` removed, missing `#` texture-slot prefixes fixed in `roots.json`).
  - Upstream `trees/dynamictrees/jo_codes/*.txt` tree-shape codes (22 species), embedded verbatim in `jocodes_data.blood`.
  - Upstream tags, `damage_type/falling_tree.json`, and vanilla-codec recipes/loot tables (migrated to `26.4.1`).
- **Excluded upstream files:**
  - All Java source, Gradle build scripts, `gradlew`/`gradlew.bat`, and loader metadata (all `.blood` code is written clean-room).
  - `assets/dynamictrees/textures/patchouli/**`, `assets/dynamictrees/patchouli_books/**`, `data/dynamictrees/patchouli_books/**`, `textures/item/manual.png`, and `models/item/manual.json` (optional Patchouli mod integration; excluded to avoid bundling unused/GUI-derived book assets).
  - `assets/dynamictrees/textures/block/test.png`, `logo.png` (512x96 banner), and `header.png`.
  - `data/dynamictrees/structures/village/plains/town_centers/plains_meeting_point_3.nbt` and `data/minecraft/worldgen/**` (modified vanilla village NBT and loader-specific worldgen codecs; replaced by clean-room declarative `data/dynamictrees/marrow_worldgen/*.json` removal and swap rules).
  - `assets/dynamictrees/shaders/**` (unused loader shader).
  - Note: `assets/minecraft/atlases/blocks.json` is authored in Marrow's `marrow:concentric_rings` format (mirroring upstream's 23 unique `*_log_top`/`*_stem_top`/`creaking_heart_top` entries at `scale: 3`), and `assets/dynamictrees/marrow_models/*.json` uses Marrow's `marrow:connected_radius` format.
