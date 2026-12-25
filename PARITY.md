# Dynamic Trees Parity Manifest (`PARITY.md`)

- **Upstream:** `DynamicTreesTeam/DynamicTrees` (https://github.com/DynamicTreesTeam/DynamicTrees)
- **Pinned branch / version:** `develop/26.1.2` (`mod_version=1.8.0`, Minecraft `26.1.2`, JDK 25)
- **Pinned commit SHA:** `e3953cfebcc3c8c4cdbc2393df8d961eb1f0e1d6`
- **License:** MIT (`LICENSE` blob SHA `b83c0837885981563fc5af4fe31f67cfa8554605`)
- **Target:** Standalone Marrow (`marrow 0.3.9`, `snap-2cb6c4d9`, `SDK_SCHEMA_HASH = 0xAA5B8362BF05B0E1`), unmodified vanilla Minecraft `26.4.1`
- **Status:** **`SHIPPED` (`v0.0.1` pre-release; 48/48 applicable rows `done`, 3 `n/a`, 0 `blocked`, 0 `todo`)**
- **Scope note:** Cacti and huge mushrooms (red/brown) are in the separate addon `DynamicTreesPlus`, not base `DynamicTrees` `1.8.0`. Minecraft `26.4.1`'s new `dappled_forest` poplar trees (`minecraft:trees_dappled_forest`, `minecraft:fallen_poplar_tree`) are listed in `dynamictrees:feature_canceller_exclusions` because upstream `1.8.0` targets `26.1.2` and has no poplar species.

## Summary

| Status | Count |
|---|---|
| `done` | 48 |
| `blocked` | 0 |
| `n/a` (optional external-mod compat / commented-out upstream / separate addon) | 3 |
| `todo` | 0 |
| **Total** | **51** |

## 1. Registries (Families, Species, Leaves, Soils, Fruits, Pods)

| ID | Surface | Upstream Count | Ported | Status | Notes |
|---|---|---|---|---|---|
| `REG-01` | Families (`acacia`, `birch`, `cherry`, `crimson`, `dark_oak`, `jungle`, `mangrove`, `oak`, `pale_oak`, `spruce`, `warped`) | 11 | 11 | `done` | Exact `max_branch_radius` (8 or 24), `primary`/`secondary` thickness (3/4 for fungi), `max_signal_depth` (64 for jungle), `bark_rgb`, and `ring_rgb`. |
| `REG-02` | Species (incl. `apple_oak`, `azalea`, `cocoa`, `jungle_undergrowth`, `oak_undergrowth`, `mega_{crimson,jungle,spruce,warped}`, `pale_oak`, `swamp_oak`, `tall_birch`) | 22 | 22 | `done` | Exact JSON parameters, `common_override`, `mega_species`, `force_soil`, `acceptable_soils`, `world_gen_acceptable_soils`. |
| `REG-03` | `LeavesProperties` (15 blocks + `bare`) | 16 | 16 | `done` | Exact `cell_kit`, `smother`, `light_requirement`, `scruffy`, `wart`, `can_grow_on_ground`, and falling-leaf particle chances. |
| `REG-04` | `SoilProperties` (30 `rooty_*` + 3 substitutes: `farmland`, `powder_snow`, `snow_block` -> `dirt`) | 33 | 33 | `done` | Exact `SoilHelper` bitmasks, `spreadable` `dirt` and `netherrack`. |
| `REG-05` | Fruits (`apple`) & Pods (`cocoa`) | 2 | 2 | `done` | `apple` `age=0..3`, `cocoa` `age=0..2` (scoped `dynamictrees:pod/age`) x 4 facings x `radius_offset=4..8`. |
| `REG-06` | Upstream `JoCode` tables (`jo_codes/*.txt`) | 22 files (2,771 lines) | 2,631 canopy + 140 mangrove root | `done` | Embedded verbatim in `jocodes_data.blood`. |

## 2. Blocks (98 / 98 Registered)

| ID | Block Group | Count | Status | Notes |
|---|---|---|---|---|
| `BLK-01` | `*_branch` (11) & `stripped_*_branch` (11) (`r=1..8` basic, `r=1..24` thick) | 22 | `done` | Canonical `radius` + `waterlogged` states (scoped `dynamictrees:thick/radius` for `1..24`), neighbor-aware `marrow:connected_radius` chunk-baked models, `MBLX_DYNAMIC_SHAPE` + `WorldWrite.set_block_shape` exact `min(r, neighbor_r)` multi-AABB shapes, `MBLX_CLIMBABLE_PLAYER_DRY`, `MBLX_NO_WATERLOG_FULL_CUBE` (`r <= 7`), axe stripping, and remote-synced `WorldWrite.player_set_break_speed_mult`. |
| `BLK-02` | `pale_oak_creaking_heart_branch`, `resin_pale_oak_branch` | 2 | `done` | `marrow:connected_radius` with conditional/emissive (`15`) heart overlays and `resin_clump` overlay, `MBLX_HI_CREAKING_HEART`, `uprooted`/`dormant`/`awake` day/night/thunder transitions, `spawn_entity_nbt` + `WorldWrite.entity_bind_home` vanilla `Creaking` binding and day/break teardown, `BEV_CREAKING_HURT` BFS depth-2 resin spread (1 branch per hit tick), axe-strip reveal, and Silk Touch/resin drops. |
| `BLK-03` | `mangrove_roots`, `mossy_mangrove_roots` (`layer=exposed\|filled\|covered`) | 2 | `done` | All 3 layers (`exposed`, `filled`, full-cube `covered` mud) plus moss cap, `RootsJoCode` builder, `MBLX_DYNAMIC_SHAPE` + `WorldWrite.set_block_shape` exact neighbor-radius shapes, `MBLX_NO_WATERLOG_FULL_CUBE`, and `MBLX_SUSTAIN_PLANT_WHEN_FULL` for `VegetationBlock` placement on `layer=covered`. (Keeps 3-layer multipart blockstate so `layer=covered` renders a full mud cube and `mossy` keeps its raised moss cap.) |
| `BLK-04` | `SurfaceRootBlock` (`dark_oak_root`, `jungle_root`, `pale_oak_root`) | 3 | `done` | Canonical `radius=1..8` + `waterlogged` states, `marrow:connected_radius` (`mode: "surface_root"`) 4-way `NONE`/`LOW`/`MID`/`HIGH` stepped-slope models (including `trunk_shell` connection), and matching `WorldWrite.set_block_shape` multi-AABB shapes with vertical risers. |
| `BLK-05` | `DynamicLeavesBlock` (13) & `*_wart` (2) (`distance=1..7`, `persistent`, `waterlogged`) | 15 | `done` | `MBTN` biome foliage tints (6), constant `birch` (`0xFF80A755`), `spruce` (`0xFF619961`), `mangrove` (`0xFF92C648`), and `azalea` particle tint (`0xFF70922D`); `MBAP` `animateTick` falling-leaf and rain-drip particles (`cherry_leaves` `0.1`, `pale_oak_leaves` `0.02`, `tinted_leaves` `0.01`, `spruce` `0`); `MSH2` `[2,0,2]..[14,8,14]` collision (plus `vanillaLeavesCollision` override); `set_collision_policy` for projectiles, dropped items, and `isLeavesPassable`; `MBLX_FALL_ON_EVENT` + `BEV_FALL_ON` canopy crash (`fallDistance *= 0.66` per layer, `BEV_REPLY_CANCEL \| BEV_REPLY_SET_FALL_DIST`). |
| `BLK-06` | `DynamicSaplingBlock` (`*_sapling`) | 20 | `done` | Exact shapes, upstream `smartmodel`s, `MBTN` layer-0 foliage/birch/spruce/mangrove tints (untinted cherry/azalea/pale_oak/fungi) and layer-1 water-sapling root bark tint (`swamp_oak`, `mangrove`), planting, random-tick/bonemeal transition, neighbor break, and seed drop. |
| `BLK-07` | `SoilBlock` (`rooty_*`, incl. `rooty_water`, `rooty_mangrove_aerial_roots`) | 30 | `done` | `fertility=0..15`, `is_variant`, `DTS1` v2 species persistence, spread, decay to primitive soil, bonemeal/potion support, `BLOCK_TINT_GRASS_BLOCK` layer 0 on `rooty_grass_block`, and `MBTN` default + per-position `Gpu.set_block_tint_layer_batch` layer 1 (`woodRingColor`, or `woodBarkColor` on `rooty_water`) synced via `PKT_S2C_ROOT_TINT`. |
| `BLK-08` | `apple` (`FruitBlock`, `age=0..3`) | 1 | `done` | Exact 4 upstream models, `MSH2` shapes, random tick, `canBoneMealFruit`, RMB harvest at `age=3`, neighbor/support drop, loot table. |
| `BLK-09` | `cocoa` (`OffsetablePodBlock`, `age=0..2`, `facing`, `radius_offset=4..8`) | 1 | `done` | Exact 15 upstream models, 60 `MSH2` shapes, random tick, `canBoneMealPods`, RMB harvest at `age=2`, auto-adjusts `radius_offset` on trunk growth, loot table. |
| `BLK-10` | `potted_sapling` (`PottedSaplingBlock`, 20 species) | 1 | `done` | Pot/unpot with `Seed`, break drops pot + seed, 20 `potted_saplings/*.json` models with 4-layer `MBTN` tinting (`0` biome foliage, `1` birch, `2` spruce, `3` mangrove; untinted cherry/azalea/pale_oak/fungi). |
| `BLK-11` | `trunk_shell` (`TrunkShellBlock`, `core_dir`, `waterlogged`) | 1 | `done` | Canonical `core_dir` + `waterlogged` states (no extra `core_radius` prop), invisible model, exact `r=9..24` protrusion `VoxelShape` and core-log pick-block via `MBLX_DYNAMIC_SHAPE` + `WorldWrite.set_block_shape`, delegates break/strip/bonemeal/potion/find-root to core `ThickBranchBlock`. |

## 3. Items (33 / 33 Registered) & Creative Tab

| ID | Item Group | Count | Status | Notes |
|---|---|---|---|---|
| `ITM-01` | `*_seed` (18 species seeds) | 18 | `done` | Plantable on valid soil (and water for `mangrove`/swamp `oak`), pottable, compostable (`30%`), `MCP1` `code`/`force_plant`/`lifespan` tooltips, auto-planting dropped `ItemEntity`. |
| `ITM-02` | `dirt_bucket` | 1 | `done` | Places `minecraft:dirt` and returns `minecraft:bucket` in survival (fixes upstream `26.1.2` missing bucket return; zero dupe). Self-referencing `ItemExtras.craft_remainder = "dynamictrees:dirt_bucket"` for external recipes, and preserved as remainder in `seed_conversion`. |
| `ITM-03` | `dendro_potion` (5 enum types: 4 active `biochar`, `depletion`, `mega`, `burgeoning`; 1 inactive `harvest`) | 1 (4 active variants) | `done` | Canonical `MCP1` `dynamictrees:potion_index` + vanilla `minecraft:custom_model_data` tint, dynamic name/description tooltip, `dragon_breath` (Mega) and `effect` (Burgeoning) particles, returns `glass_bottle` in survival. |
| `ITM-04` | `staff` (Woodland Staff) | 1 | `done` | `RARITY_RARE`, `5.0` dmg, `-2.4` speed, `64.0` branch mining speed, 2-layer `custom_model_data` handle/crystal tint, copy/paste `JoCode` + `RootsJoCode`, clipboard sync, `read_only`, `max_uses` `ItemBarDef`, 512-block creative reach, tooltip. |
| `ITM-05` | `*_branch` (11) & `mangrove_roots` (1) block-items | 12 | `done` | `CREATIVE_TAB_HIDDEN` matching upstream `CREATIVE_TAB_ITEMS`. |
| `ITM-06` | Creative tab `dynamictrees:dynamictrees` | 1 (24 stacks) | `done` | Icon `oak_seed`, title `Dynamic Trees`, populated in exact upstream order via `Ui.creative_tab_set_stacks` (4 tinted `DendroPotion`s + `dirt_bucket` + `staff` + 18 seeds). |

## 4. Recipes, Loot, Tags & Damage Types

| ID | Surface | Count | Status | Notes |
|---|---|---|---|---|
| `RCP-01` | `dirt_bucket` (shaped) & `cocoa_beans` (shapeless -> 3) | 2 | `done` | Migrated to `26.4.1` `data/dynamictrees/recipe/`. |
| `RCP-02` | `seed_conversion` (`marrow:custom_crafting`) | 1 | `done` | All 14 sapling/apple/azalea/fungus -> seed and 12 reverse seed -> sapling pairs (one-way `apple` & `flowering_azalea`), `dirt_bucket` remainder, config-gated. |
| `RCP-03` | `mega_seed` (`marrow:custom_crafting`) | 1 | `done` | 2x2 of 4 identical `spruce`/`jungle`/`crimson`/`warped` seeds -> mega seed, config-gated. |
| `RCP-04` | `DendroPotion` brewing (4 recipes) | 4 | `done` | `minecraft:thick` + `charcoal` -> `biochar` via `26.4.1` `minecraft:brewing`; 3 chained `biochar` -> `depletion`/`mega`/`burgeoning` via `marrow:custom_brewing` (`.CraftEval`, rejects non-biochar and `META_ID_INVALID` inputs). |
| `DAT-01` | Block loot tables (vanilla-codec) + `NetVolume` drops | 17 JSON + runtime | `done` | `apple`, `cocoa`, 15 leaves/warts (shears/silk-touch/fortune); branches/saplings/potted/rooty handled atomically in `on_block_break` with `suppress_vanilla_drops()`, cancel-on-failed-drop, and persisted `queued_drops` retry. |
| `DAT-02` | Tags (`dynamictrees:*` & `minecraft:*`) | 41 | `done` | Block, item, entity_type, damage_type, biome, and `worldgen/placed_feature/feature_canceller_exclusions` tags migrated and validated for `26.4.1` (plus `include_c_tags: true`, 320 `c:*` tags). |
| `DAT-03` | `dynamictrees:falling_tree` damage type | 1 | `done` | `data/dynamictrees/damage_type/falling_tree.json` + death messages in `en_us.json`. |

## 5. Core Simulation, Entities & Worldgen

| ID | System | Status | Notes |
|---|---|---|---|
| `SIM-01` | `GrowSignal` & 7 `GrowthLogicKit`s (`default`, `azalea`, `conifer`, `dark_oak`, `jungle`, `mangrove_roots`, `nether_fungus`) | `done` | Iterative, bounded, `@budget(max_heap_allocs: 0)` probability/energy math, `sqrt(areaAccum) + tapering` back-propagation. |
| `SIM-02` | 8 `CellKit`s, `MatrixCell` maps, `BasicSolver` `0x0HCR`, `LeafClusters` | `done` | Exact zero-allocation hydration solver and 4-fold symmetric `LeafClusters` stamps. |
| `SIM-03` | Iterative `NodeInspector`s (`FindRoot`, `FindEnds`, `NetVolume`, `Inflator`, `Coder`, `Destroyer`, `KillTree`, `ClearOrphaned`) | `done` | Zero recursion, bounded (`MAX_NET_NODES = 2048`, `MAX_FELL_LEAVES = 3072`), fused-tree guard. |
| `SIM-04` | `NetVolume` -> log/stick drop math & `axeDamageMode` | `done` | `r * r * 64` voxels, `4096`/log, `8 * (v % 4096) / 4096` sticks, separate normal/stripped/resin/heart slots, Fortune/Silk Touch, `VANILLA`/`THICKNESS`/`VOLUME`. |
| `SIM-05` | Subtree pruning, whole-tree felling, `rooty_*` soil restoration | `done` | Side-branch break removes only that subtree; base break clears `trunk_shell`s, surface roots, unbinds any `Creaking`, and restores primitive soil. |
| `SIM-06` | `JoCode` & `RootsJoCode` encoder/decoder/rotator/builder | `done` | Exact 6-bit Base64 format, `dirmap`/`unfacingMap`, odd-length `RETURN` padding, iterative `CoderNode`. |
| `SIM-07` | `GenFeature`s (`fruit`, `pod`, `vines`, `weeping_vines`, `pale_hanging_moss`, `bee_nest`, `shroomlight`, `conifer_topper`, `bottom_flare`, `roots`, `root_system`, `podzol`, `alt_leaves`, `clear_volume`, `rot_soil`, `creaking_heart`) | `done` | Applied in `postGeneration` and `postGrow`, including stepped 2-segment surface buttress roots. |
| `SIM-08` | `Seed` voluntary auto-planting & `DendroPotion` substances (`Deplete`, `Mega`, `Growth`/Burgeoning) | `done` | Atomic `entity_item_take` before planting (zero dupe); `LingeringEffector` pulses every 24 ticks until fertility depletes with `effect` particles. |
| `SIM-09` | Branch climbing (`enableBranchClimbing`) | `done` | `MBLX_CLIMBABLE_PLAYER_DRY` on all 24 branch blocks, toggled live and synced to remote clients via `WorldWrite.set_block_flag_override`. |
| `ENT-01` | `dynamictrees:falling_tree` (`FallingTreeEntity`) | `done` | `MarrowPlainEntity` + server topple/gravity/bounce/water-splash/entity-damage + `S2C` sync + `Gpu.world_item_draw` (`WORLD_ITEM_FLAG_BLOCK_STATE \| WORLD_ITEM_FLAG_AUTO_LIGHT \| WORLD_ITEM_FLAG_MIN_LIGHT`) with gap-free 6-way stretched branch sleeves + `DTS1` v2 mid-fall reload single-drop and retryable `queued_drops`. |
| `ENT-02` | `dynamictrees:lingering_effector` (`LingeringEffectorEntity`) | `done` | `MarrowPlainEntity` + persisted `LingeringEffector` record in `DTS1` v2. |
| `WG-01` | `PoissonDisc` + `BiomeDatabase` (`world_gen/default.json`) in `HOOK_CHUNK_GEN` | `done` | Deterministic 2-round Luby MIS over 4x4 cells, order-independent, guaranteed `dist >= r_a + r_b` across chunk boundaries, all 22 biome rules (incl. nether forests & `lush_caves`). |
| `WG-02` | Vanilla tree/rooted-tree/fungus `FeatureCancellers`, `cancelVanillaVillageTrees`, `replaceNyliumFungi` | `done` | Config-gated `data/dynamictrees/marrow_worldgen/biome_feature_removals.json` (overworld `tree`/`fallen_tree`, `lush_caves` `root_system`, nether forest `huge_fungus`, `exclude_tag`), `pool_removals.json` (village `trees`, `decor`, `zombie/decor`), and `feature_block_swaps.json` (`crimson_forest_vegetation*`, `warped_forest_vegetation*`, `nylium_bonemeal`). |

## 6. Commands, Config, UI, Audio, Visuals & Localization

| ID | Surface | Status | Notes |
|---|---|---|---|
| `CMD-01` | `/dt` (alias `/dynamictrees`) - all 12 active subcommands + `/dtconfig` | `done` | `gettree`, `getroots`, `growpulse`, `killtree`, `fertility` (get/set), `settree`, `rotatejocode`, `createstaff`, `setcoordxor`, `clearorphaned` (hardened to `perm_level 2` to prevent non-op chunk griefing), `purgetrees`, `registry`. |
| `CMD-02` | `createtransformpotion`, `transform` | `n/a` | Commented out in upstream `DTCommand.java` (`1.8.0`). |
| `CFG-01` | `DTConfigs` (53 server/common options) + native 4-tab `ConfigScreen` (`OPEN_CONFIG` & `/dtconfig`) | `done` | `.bcfg` load/save with strict clamping; op-only rate-limited `NetC2s` sync (field IDs `0..=32` + reset `255`); `kit_vanilla` dark deepslate UI, session-only (no ghost screens). |
| `AUD-01` | 11 sound events, 29 `.ogg` files, subtitles | `done` | Exact upstream `sounds.json`, volume/pitch formulas, start/end/water/small/bare/fungus. |
| `VIS-01` | `ThickBranchRingsSource` 48x48 `SpriteSource` & chunk-baked `BranchBlockStateModel` | `done` | `assets/minecraft/atlases/blocks.json` (`marrow:concentric_rings`, `scale: 3`, 23 sprites) and 27 `assets/dynamictrees/marrow_models/*.json` (`marrow:connected_radius` for 22 branches, `resin_pale_oak_branch`, `pale_oak_creaking_heart_branch`, and 3 `surface_root`s). |
| `LOC-01` | 13 locales (`en_us` + 12 upstream translations) | `done` | Extended `en_us.json` so all 98 blocks, 33 items, 2 entities, and UI labels have clean names. |
| `CMP-01` | Optional `Patchouli` manual, `SereneSeasons`/`EclipticSeasons`, `Jade`/`Waila` | `n/a` | External Forge/NeoForge/Fabric mods not present on standalone Marrow. |
| `CMP-02` | `DynamicTreesPlus` (cacti, huge mushrooms) | `n/a` | Separate upstream addon repository. |
