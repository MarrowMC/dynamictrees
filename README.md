# Dynamic Trees (Unofficial Marrow Port)

> **Unofficial port.** This is a clean-room Blood port of [DynamicTreesTeam/DynamicTrees](https://github.com/DynamicTreesTeam/DynamicTrees) (`develop/26.1.2`, `1.8.0`, commit `e3953cfebcc3c8c4cdbc2393df8d961eb1f0e1d6`, MIT) for standalone [Marrow](https://marrowmc.com) on unmodified vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with DynamicTreesTeam, Ferreusveritas, MaxHyper, or Mojang Studios.

**Current status: `BLOCKED_ON_CORE` (untagged preview; not yet released as `v0.0.1`).** See [`PARITY.md`](PARITY.md) for the full 100% parity matrix and remaining Marrow core primitives.

## What Works Today

- **Full upstream `1.8.0` catalog:** 11 families, 22 species (including `pale_oak`, `cherry`, `azalea`, `mangrove`, `crimson`, `warped`, `apple_oak`, `cocoa`, and 4 `mega_*` species), 16 `LeavesProperties`, 33 `SoilProperties` (30 `rooty_*` blocks + 3 substitutes), 98 blocks, 33 items, 2 entities, 11 sound events (29 `.ogg` files), 13 locales, and all 2,771 upstream `JoCode`s.
- **Progressive growth & cellular-automata canopies:** Zero-allocation `GrowSignal`, 7 `GrowthLogicKit`s, 8 `CellKit`s (`BasicSolver` + `LeafClusters`), `sqrt(areaAccum) + tapering` branch thickening, soil fertility, bone meal, and `GenFeature`s (apples, cocoa pods, vines, weeping vines, pale hanging moss, shroomlights, conifer toppers, surface roots, podzol, flowering azalea, creaking heart).
- **Subtree pruning & animated falling trees:** Breaking a side branch prunes only that subtree. Breaking a trunk base fells the tree as an animated, tilting, bouncing 3D `FallingTreeEntity` with creak/crash/water SFX, entity damage, exact `NetVolume` log and stick drops (`4096` voxels/log, zero dupe, zero void, single-drop across mid-fall save/reload), and restores `rooty_*` soil back to its primitive block.
- **Items & crafting:** 18 plantable, compostable, auto-planting seeds; `Dirt Bucket` (places dirt and returns an empty bucket in survival; kept as remainder in `seed_conversion` crafting); 4 active tinted `DendroPotion`s (`Biochar`, `Depletion`, `Mega`, `Burgeoning`) in the creative tab; `Woodland Staff` (copy/paste `JoCode`, 2-layer tint, clipboard sync, 512-block creative reach); 2x2 `mega_seed` crafting; all 4 `DendroPotion` brewing recipes (`minecraft:brewing` + `marrow:custom_brewing`).
- **Commands & native ConfigScreen:** Full Brigadier `/dt` (alias `/dynamictrees`) with all 12 active subcommands and strict permission checks, plus a 4-tab native Minecraft `ConfigScreen` (`/dtconfig` and Mod Menu `OPEN_CONFIG`).
- **Deterministic worldgen engine:** Chunk-boundary-consistent 2-round Luby MIS `PoissonDisc` sampler and `BiomeDatabase` wired into `HOOK_CHUNK_GEN`.

## Remaining Core Blockers (Before `v0.0.1`)

- **Vanilla tree cancellation (`GAP-DT-01`):** Config-gated biome `PlacedFeature` removal, village tree jigsaw pool removal, and nylium fungi replacement in `marrow_worldgen`.
- **Neighbor-aware chunk-baked branch models (`GAP-DT-02`) & shapes (`GAP-MI-01`):** In-block 6-way neighbor-radius sleeves without extra `BlockState` booleans, stepped `SurfaceRootBlock` models, and `48x48` concentric-ring `SpriteSource`.
- **Block tinting (`GAP-MA-02`, `GAP-RFTB-02`, `GAP-DT-03`):** Multi-layer `BlockTintSource` for the 9 foliage-tinted `DynamicLeavesBlock`s, tinted saplings, `potted_sapling`, `rooty_grass_block` (`tintindex: 0`), and `rooty_*` root overlays (`tintindex: 1`). Untinted species (`cherry`, `azalea`, `pale_oak`, `crimson`, `warped`) already render in full color.
- **Leaf/branch physics & `Creaking` binding (`GAP-RFTB-01`, `GAP-DT-04`, `GAP-DT-05`, `GAP-DT-06`, `GAP-MA-07`, `GAP-JDT-07`):** Per-entity leaf pass-through, player-only dry branch climbing, `BEV_FALL_ON` canopy crash, `r <= 7` waterlog guard, `VegetationBlock` support on covered mangrove roots, `CreakingHeartBlockEntity` binding, and self `craft_remainder` for external recipes.

## License & Credits

MIT License. See [`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Credit to Ferreusveritas, MaxHyper, Harley O'Connor, Nyfaria, SizeableShrimp, and all DynamicTreesTeam contributors.