# Dynamic Trees (Unofficial Marrow Port)

![Dynamic Trees on standalone Marrow](docs/cover.webp)

> **Unofficial port.** This is a clean-room Blood port of [DynamicTreesTeam/DynamicTrees](https://github.com/DynamicTreesTeam/DynamicTrees) (`develop/26.1.2`, `1.8.0`, commit `e3953cfebcc3c8c4cdbc2393df8d961eb1f0e1d6`, MIT) for standalone [Marrow](https://marrowmc.com) on unmodified vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with DynamicTreesTeam, Ferreusveritas, MaxHyper, or Mojang Studios.

**Status: `v0.0.1` pre-release (100% functional parity: 48/48 applicable rows `done`, 3 `n/a`).** See [`PARITY.md`](PARITY.md) for the full parity matrix.

## Features

- **Full upstream `1.8.0` catalog:** 11 families, 22 species (including `pale_oak`, `cherry`, `azalea`, `mangrove`, `crimson`, `warped`, `apple_oak`, `cocoa`, `swamp_oak`, `tall_birch`, and 4 `mega_*` species), 16 `LeavesProperties`, 33 `SoilProperties` (30 `rooty_*` blocks + 3 substitutes), 98 blocks, 33 items, 2 entities, 11 sound events (29 `.ogg` files), 13 locales, and all 2,771 upstream `JoCode`s.
- **Natural worldgen & vanilla tree replacement:** Config-gated `marrow_worldgen` rules remove vanilla Overworld trees and fallen trees, Lush Caves rooted azalea trees, Nether huge fungi, and vanilla village tree pool entries, and swap nylium-sprouted fungi to dynamic saplings. A deterministic, chunk-boundary-consistent 2-round Luby MIS `PoissonDisc` sampler populates natural Dynamic Trees forests across all 22 biome rules. (Minecraft `26.4.1`'s `dappled_forest` poplar trees are excluded via `dynamictrees:feature_canceller_exclusions` because upstream `1.8.0` targets `26.1.2`.)
- **Connected-radius branches, 48x48 rings & stepped roots:** Chunk-baked `marrow:connected_radius` models render smooth `r=1..24` branches and 4-way stepped `NONE`/`LOW`/`MID`/`HIGH` surface roots with canonical `radius` + `waterlogged` states, paired with `48x48` `marrow:concentric_rings` thick-trunk log-top sprites and exact per-position multi-AABB `VoxelShape`s (including `trunk_shell` protrusions).
- **Biome & per-family tinting + ambient particles:** Multi-layer `MBTN` tints color all foliage-tinted leaves, saplings, water-sapling roots, all 20 potted saplings, and `rooty_grass_block` grass tops, while `Gpu.set_block_tint_layer_batch` tints each `rooty_*` block's root overlay with its exact family `woodRingColor` (or `woodBarkColor` on `rooty_water`). `MBAP` emits falling `cherry_leaves`, `pale_oak_leaves`, `tinted_leaves`, and rain-drip particles.
- **Progressive growth, canopy physics & Pale Oak Creaking Heart:** Zero-allocation `GrowSignal` (7 `GrowthLogicKit`s), 8 `CellKit`s, `LeafClusters`, `GenFeature`s, player-only dry branch climbing (`enableBranchClimbing`), `r <= 7` waterlog cap, plant support on `mangrove_roots[layer=covered]`, selective leaf pass-through (projectiles, items, `isLeavesPassable`), canopy crash (`BEV_FALL_ON`, `0.66x` fall distance per crushed layer), and `pale_oak_creaking_heart_branch` binding a live vanilla `Creaking` at night with `BEV_CREAKING_HURT` resin spread and daytime/break teardown.
- **Subtree pruning & animated 3D falling trees:** Breaking a side branch prunes only that subtree. Breaking a trunk base fells the tree as an animated, tilting, bouncing 3D `FallingTreeEntity` with `WORLD_ITEM_FLAG_MIN_LIGHT`, gap-free branch sleeves, creak/crash/water SFX, crush damage, radius-scaled remote-synced break speed, exact `NetVolume` log and stick drops (`4096` voxels/log, zero dupe, zero void, persisted retry queue and single-drop across mid-fall reload), and restores `rooty_*` soil.
- **Items, crafting & brewing:** 18 plantable, compostable, auto-planting seeds; `Dirt Bucket` (places dirt and returns an empty bucket in survival, fixing an upstream `26.1.2` dupe; self `craft_remainder` for crafting); 4 active tinted `DendroPotion`s (`Biochar`, `Depletion`, `Mega`, `Burgeoning`) in the 24-stack creative tab with `dragon_breath` and `effect` particles; `Woodland Staff` (copy/paste `JoCode`, 2-layer tint, clipboard sync, 512-block creative reach); `seed_conversion`, 2x2 `mega_seed`, and all 4 `DendroPotion` brewing recipes.
- **Commands & native ConfigScreen:** Full Brigadier `/dt` (alias `/dynamictrees`) with all 12 active subcommands and strict permission checks (`/dt clearorphaned` hardened to `perm_level 2`), plus a 4-tab native Minecraft `ConfigScreen` (`/dtconfig` and `OPEN_CONFIG`).

## Scope Notes

- Cacti and red/brown huge mushrooms belong to the separate `DynamicTreesPlus` addon, not base `DynamicTrees` `1.8.0`.
- Optional external-mod integrations (`Patchouli`, `SereneSeasons`, `Jade`) and upstream's commented-out `createtransformpotion`/`transform` commands are marked `n/a` in [`PARITY.md`](PARITY.md).

## License & Credits

MIT License. See [`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Credit to Ferreusveritas, MaxHyper, Harley O'Connor, Nyfaria, SizeableShrimp, and all DynamicTreesTeam contributors.
