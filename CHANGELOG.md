# Changelog

## 2026-12-26 v0.0.1

### Highlights

Initial unofficial Marrow port of Dynamic Trees `1.8.0` (`DynamicTreesTeam/DynamicTrees`, MIT) for standalone Minecraft `26.4.1`, with full functional parity across all 11 families and 22 species.

### Trees, Models & Visuals

#### Improvements

- Added all 11 families, 22 species (including `pale_oak`, `cherry`, `azalea`, `mangrove`, `crimson`, `warped`, `apple_oak`, `cocoa`, `swamp_oak`, `tall_birch`, and 4 `mega_*` variants), 16 `LeavesProperties`, 33 `SoilProperties`, 98 blocks, 11 sound events (29 `.ogg` files), 13 locales, and 2,771 upstream `JoCode`s.
- Added chunk-baked `marrow:connected_radius` models for all 22 branches, `resin_pale_oak_branch`, `pale_oak_creaking_heart_branch` (with conditional and emissive awake overlays), and 3 stepped `surface_root` blocks, paired with 23 `48x48` `marrow:concentric_rings` thick-trunk sprites.
- Added multi-layer `MBTN` biome and constant tints for leaves, saplings, water-sapling roots, all 20 `potted_sapling` species, and `rooty_grass_block`, plus per-position family `woodRingColor`/`woodBarkColor` overlays on `rooty_*` blocks via `Gpu.set_block_tint_layer_batch`.
- Added declarative `MBAP` falling-leaf and rain-drip particles for `cherry_leaves`, `pale_oak_leaves`, and tinted leaves.
- Added `WORLD_ITEM_FLAG_MIN_LIGHT` and gap-free 6-way branch sleeves on animated 3D `FallingTreeEntity` renders.

### Worldgen, Growth & Gameplay

#### Improvements

- Added config-gated `marrow_worldgen` rules to remove vanilla Overworld trees and fallen trees, Lush Caves rooted azalea trees, Nether huge fungi, and vanilla village tree pool entries, and to swap nylium-sprouted fungi to dynamic saplings (excluding `26.4.1` `dappled_forest` poplar trees).
- Added deterministic 2-round Luby MIS `PoissonDisc` forest generation, progressive `GrowSignal` growth (7 `GrowthLogicKit`s), 8 `CellKit`s, `LeafClusters`, and `GenFeature`s (including stepped surface buttress roots).
- Added exact per-position multi-AABB `VoxelShape`s for branches, aerial roots, stepped surface roots, and `trunk_shell`s, plus radius-scaled remote-synced break speed.
- Added player-only dry branch climbing (`enableBranchClimbing`), `r <= 7` waterlog gating, plant support on `mangrove_roots[layer=covered]`, selective leaf pass-through (projectiles, dropped items, `isLeavesPassable`), and `BEV_FALL_ON` canopy crash (`0.66x` fall distance per crushed layer).
- Added `pale_oak_creaking_heart_branch` binding to a live vanilla `Creaking` at night via `WorldWrite.entity_bind_home`, `BEV_CREAKING_HURT` resin spreading, and automatic teardown at dawn or when the heart breaks.
- Added subtree pruning, animated 3D falling trees with creak/crash/water audio and crush damage, exact `NetVolume` log/stick drops, and `DTS1` v2 CRC32 persistence (including mid-fall single-drop recovery and retryable queued drops).

### Items, Recipes, Commands & UI

#### Improvements

- Added 18 plantable, compostable, auto-planting seeds, `Dirt Bucket` (with self `craft_remainder`), `Woodland Staff` (`JoCode` copy/paste, clipboard sync, 2-layer tint, 512-block creative reach), and 4 tinted `DendroPotion`s in a 24-stack creative tab.
- Added `dirt_bucket`, `cocoa_beans`, `seed_conversion`, 2x2 `mega_seed`, and all 4 `DendroPotion` brewing recipes, plus `dragon_breath` and `effect` potion particles.
- Added all 12 active `/dt` (`/dynamictrees`) Brigadier subcommands, `/dtconfig`, and a 4-tab native `ConfigScreen`.

#### Bug fixes

- Fixed `Dirt Bucket` placement in survival to return `minecraft:bucket`, avoiding the upstream `26.1.2` infinite-dirt regression.
- Hardened `/dt clearorphaned` to `perm_level 2` to prevent non-op chunk griefing.
- Hardened block breaks, item swaps, and drops against faulted host calls (cancelling failed cancellable breaks, persisting and retrying failed drops, rolling back failed slot writes, and rejecting `META_ID_INVALID`).
