# Dynamic Trees Parity Manifest (`PARITY.md`)

- **Upstream:** `DynamicTreesTeam/DynamicTrees` (https://github.com/DynamicTreesTeam/DynamicTrees)
- **Pinned branch / version:** `develop/26.1.2` (`mod_version=1.8.0`, Minecraft `26.1.2`, JDK 25)
- **Pinned commit SHA:** `e3953cfebcc3c8c4cdbc2393df8d961eb1f0e1d6`
- **License:** MIT (`LICENSE` blob SHA `b83c0837885981563fc5af4fe31f67cfa8554605`)
- **Target:** Standalone Marrow (`snap-0784086b`, `marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x1979CAB093B1DAB5`), unmodified vanilla Minecraft `26.4.1`
- **Status:** **`BLOCKED_ON_CORE`** (untagged working slice; `v0.0.1` withheld until every `blocked:*` row is resolved)
- **Scope note:** Cacti and huge mushrooms (red/brown) are in the separate addon `DynamicTreesPlus`, not base `DynamicTrees` `1.8.0`.

## Summary

| Status | Count |
|---|---|
| `done` | 35 |
| `blocked:*` | 13 |
| `n/a` (optional external-mod compat / commented-out upstream) | 3 |
| `todo` | 0 |

## 1. Registries (Families, Species, Leaves, Soils, Fruits, Pods)

| ID | Surface | Upstream Count | Ported | Status | Notes |
|---|---|---|---|---|---|
| `REG-01` | Families (`acacia`, `birch`, `cherry`, `crimson`, `dark_oak`, `jungle`, `mangrove`, `oak`, `pale_oak`, `spruce`, `warped`) | 11 | 11 | `done` | Exact `max_branch_radius` (8 or 24), `primary`/`secondary` thickness (3/4 for fungi), `max_signal_depth` (64 for jungle). |
| `REG-02` | Species (incl. `apple_oak`, `azalea`, `cocoa`, `jungle_undergrowth`, `oak_undergrowth`, `mega_{crimson,jungle,spruce,warped}`, `pale_oak`, `swamp_oak`, `tall_birch`) | 22 | 22 | `done` | Exact JSON parameters, `common_override`, `mega_species`, `force_soil`, `acceptable_soils`, `world_gen_acceptable_soils`. |
| `REG-03` | `LeavesProperties` (15 blocks + `bare`) | 16 | 16 | `done` | Exact `cell_kit`, `smother`, `light_requirement`, `scruffy`, `wart`, `can_grow_on_ground`. |
| `REG-04` | `SoilProperties` (30 `rooty_*` + 3 substitutes: `farmland`, `powder_snow`, `snow_block` -> `dirt`) | 33 | 33 | `done` | Exact `SoilHelper` bitmasks, `spreadable` `dirt` and `netherrack`. |
| `REG-05` | Fruits (`apple`) & Pods (`cocoa`) | 2 | 2 | `done` | `apple` `age=0..3`, `cocoa` `age=0..2` x 4 facings x `radius_offset=4..8`. |
| `REG-06` | Upstream `JoCode` tables (`jo_codes/*.txt`) | 22 files (2,771 lines) | 2,631 canopy + 140 mangrove root | `done` | Embedded verbatim in `jocodes_data.blood`. |

## 2. Blocks (98 / 98 Registered)

| ID | Block Group | Count | Status | Notes |
|---|---|---|---|---|
| `BLK-01` | `*_branch` (11) & `stripped_*_branch` (11) (`r=1..8` basic, `r=1..24` thick) | 22 | `blocked:GAP-DT-02,GAP-MI-01,GAP-DT-04,GAP-DT-05,GAP-JDT-07` | Registered with working `radius` + 6-way zero-gap/zero-Z-fight multipart sleeves, `MSH2`, `MBLX`, stripping, and `set_pos_break_speed`. Blocked on neighbor-aware chunk-baked model (no extra 6 bools), exact in-block neighbor-radius `VoxelShape`, player-only dry climbing, `r <= 7` waterlog cap, and dedicated-client hardness sync. |
| `BLK-02` | `pale_oak_creaking_heart_branch`, `resin_pale_oak_branch` | 2 | `blocked:GAP-DT-06,GAP-DT-02` | Registered with `hidden`, `creaking_heart_state` (`uprooted`/`dormant`/`awake` day/night tick), axe-strip reveal, resin overlay, and Silk Touch/resin drops. Blocked on vanilla `Creaking` `instanceof CreakingHeartBlockEntity` binding. |
| `BLK-03` | `mangrove_roots`, `mossy_mangrove_roots` (`layer=exposed\|filled\|covered`) | 2 | `blocked:GAP-DT-02,GAP-MI-01,GAP-DT-05` | Registered with 3 layers, moss cap, 6-way sleeves, and `RootsJoCode` builder. Blocked on neighbor-aware model/shape and `VegetationBlock` support on `layer=covered`. |
| `BLK-04` | `SurfaceRootBlock` (`dark_oak_root`, `jungle_root`, `pale_oak_root`) | 3 | `blocked:GAP-DT-02,GAP-MI-01` | Registered with `radius=1..8` and 4-way horizontal arms. Blocked on `NONE/LOW/MID/HIGH` stepped-slope neighbor-aware model and `VoxelShape`. |
| `BLK-05` | `DynamicLeavesBlock` (13) & `*_wart` (2) (`distance=1..7`, `persistent`, `waterlogged`) | 15 | `blocked:GAP-MA-02,GAP-RFTB-01,GAP-ID-07,GAP-DT-05` | All 15 registered with `MSH2` `[2,0,2]..[14,8,14]` collision (warts full cube), `CellKit` aging, and loot. 6 untinted (`cherry`, `azalea`, `flowering_azalea`, `pale_oak`, `crimson_wart`, `warped_wart`) render in full color; 9 foliage-tinted await `GAP-MA-02`. Also blocked on per-entity pass-through (`GAP-RFTB-01`), `BEV_FALL_ON` canopy crash, and `animateTick` leaf particles. |
| `BLK-06` | `DynamicSaplingBlock` (`*_sapling`) | 20 | `blocked:GAP-MA-02` | All 20 registered with exact shapes, upstream `smartmodel`s, planting, random-tick/bonemeal transition, neighbor break, and seed drop. Foliage-tinted sapling caps await `GAP-MA-02`. |
| `BLK-07` | `SoilBlock` (`rooty_*`, incl. `rooty_water`, `rooty_mangrove_aerial_roots`) | 30 | `blocked:GAP-MA-02,GAP-RFTB-02,GAP-DT-03` | All 30 registered with `fertility=0..15`, `is_variant`, `DTS1` species persistence, spread, decay to primitive soil, and bonemeal/potion support. `rooty_grass_block` `tintindex: 0` and `roots.json` `tintindex: 1` (`woodRingColor`/`woodBarkColor`) await multi-layer `BlockTintSource`. |
| `BLK-08` | `apple` (`FruitBlock`, `age=0..3`) | 1 | `done` | Exact 4 upstream models, `MSH2` shapes, random tick, `canBoneMealFruit`, RMB harvest at `age=3`, neighbor/support drop, loot table. |
| `BLK-09` | `cocoa` (`OffsetablePodBlock`, `age=0..2`, `facing`, `radius_offset=4..8`) | 1 | `done` | Exact 15 upstream models, 60 `MSH2` shapes, random tick, `canBoneMealPods`, RMB harvest at `age=2`, auto-adjusts `radius_offset` on trunk growth, loot table. |
| `BLK-10` | `potted_sapling` (`PottedSaplingBlock`, 20 species) | 1 | `blocked:GAP-MA-02,GAP-DT-03` | Pot/unpot with `Seed`, break drops pot + seed, 20 `potted_saplings/*.json` models. Foliage-tinted species await `GAP-MA-02`/`GAP-DT-03`. |
| `BLK-11` | `trunk_shell` (`TrunkShellBlock`, `core_dir` x `core_radius=9..24`) | 1 | `blocked:GAP-MI-01` | Exact 128 `MSH2` protrusion boxes, invisible model, delegates break/strip/bonemeal/potion/find-root to core `ThickBranchBlock`. Uses `core_radius` state prop until `GAP-MI-01`. |

## 3. Items (33 / 33 Registered) & Creative Tab

| ID | Item Group | Count | Status | Notes |
|---|---|---|---|---|
| `ITM-01` | `*_seed` (18 species seeds) | 18 | `done` | Plantable on valid soil (and water for `mangrove`/swamp `oak`), pottable, compostable (`30%`), `MCP1` `code`/`force_plant`/`lifespan` tooltips, auto-planting dropped `ItemEntity`. |
| `ITM-02` | `dirt_bucket` | 1 | `blocked:GAP-MA-07` | Places `minecraft:dirt` and returns `minecraft:bucket` in survival (fixes upstream `26.1.2` missing bucket return; zero dupe). Kept as remainder in `seed_conversion` via `.CraftEval`; external vanilla recipes await `GAP-MA-07` self `craft_remainder`. |
| `ITM-03` | `dendro_potion` (5 enum types: 4 active `biochar`, `depletion`, `mega`, `burgeoning`; 1 inactive `harvest`) | 1 (4 active variants) | `done` | Canonical `MCP1` `dynamictrees:potion_index` + vanilla `minecraft:custom_model_data` tint, dynamic name/description tooltip, returns `glass_bottle` in survival. |
| `ITM-04` | `staff` (Woodland Staff) | 1 | `done` | `RARITY_RARE`, `5.0` dmg, `-2.4` speed, `64.0` branch mining speed, 2-layer `custom_model_data` handle/crystal tint, copy/paste `JoCode` + `RootsJoCode`, clipboard sync, `read_only`, `max_uses` `ItemBarDef`, 512-block creative reach, tooltip. |
| `ITM-05` | `*_branch` (11) & `mangrove_roots` (1) block-items | 12 | `done` | `CREATIVE_TAB_HIDDEN` matching upstream `CREATIVE_TAB_ITEMS`. |
| `ITM-06` | Creative tab `dynamictrees:dynamictrees` | 1 (24 stacks) | `done` | Icon `oak_seed`, title `Dynamic Trees`, populated in exact upstream order via `Ui.creative_tab_set_stacks` (4 tinted `DendroPotion`s + `dirt_bucket` + `staff` + 18 seeds). |

## 4. Recipes, Loot, Tags & Damage Types

| ID | Surface | Count | Status | Notes |
|---|---|---|---|---|
| `RCP-01` | `dirt_bucket` (shaped) & `cocoa_beans` (shapeless -> 3) | 2 | `done` | Migrated to `26.4.1` `data/dynamictrees/recipe/`. |
| `RCP-02` | `seed_conversion` (`marrow:custom_crafting`) | 1 | `done` | All 14 sapling/apple/azalea/fungus -> seed and 12 reverse seed -> sapling pairs (one-way `apple` & `flowering_azalea`), `dirt_bucket` remainder, config-gated. |
| `RCP-03` | `mega_seed` (`marrow:custom_crafting`) | 1 | `done` | 2x2 of 4 identical `spruce`/`jungle`/`crimson`/`warped` seeds -> mega seed, config-gated. |
| `RCP-04` | `DendroPotion` brewing (4 recipes) | 4 | `done` | `minecraft:thick` + `charcoal` -> `biochar` via `26.4.1` `minecraft:brewing`; 3 chained `biochar` -> `depletion`/`mega`/`burgeoning` via `marrow:custom_brewing` (`#758`, `.CraftEval`, rejects non-biochar inputs). |
| `DAT-01` | Block loot tables (vanilla-codec) + `NetVolume` drops | 17 JSON + runtime | `done` | `apple`, `cocoa`, 15 leaves/warts (shears/silk-touch/fortune); branches/saplings/potted/rooty handled atomically in `on_block_break` with `suppress_vanilla_drops()`. |
| `DAT-02` | Tags (`dynamictrees:*` & `minecraft:*`) | 40 | `done` | Block, item, entity_type, damage_type, and biome tags migrated and validated for `26.4.1`. |
| `DAT-03` | `dynamictrees:falling_tree` damage type | 1 | `done` | `data/dynamictrees/damage_type/falling_tree.json` + death messages in `en_us.json`. |

## 5. Core Simulation, Entities & Worldgen

| ID | System | Status | Notes |
|---|---|---|---|
| `SIM-01` | `GrowSignal` & 7 `GrowthLogicKit`s (`default`, `azalea`, `conifer`, `dark_oak`, `jungle`, `mangrove_roots`, `nether_fungus`) | `done` | Iterative, bounded, `@budget(max_heap_allocs: 0)` probability/energy math, `sqrt(areaAccum) + tapering` back-propagation. |
| `SIM-02` | 8 `CellKit`s, `MatrixCell` maps, `BasicSolver` `0x0HCR`, `LeafClusters` | `done` | Exact zero-allocation hydration solver and 4-fold symmetric `LeafClusters` stamps. |
| `SIM-03` | Iterative `NodeInspector`s (`FindRoot`, `FindEnds`, `NetVolume`, `Inflator`, `Coder`, `Destroyer`, `KillTree`, `ClearOrphaned`) | `done` | Zero recursion, bounded (`MAX_NET_NODES = 2048`, `MAX_FELL_LEAVES = 3072`), fused-tree guard. |
| `SIM-04` | `NetVolume` -> log/stick drop math & `axeDamageMode` | `done` | `r * r * 64` voxels, `4096`/log, `8 * (v % 4096) / 4096` sticks, separate normal/stripped/resin/heart slots, Fortune/Silk Touch, `VANILLA`/`THICKNESS`/`VOLUME`. |
| `SIM-05` | Subtree pruning, whole-tree felling, `rooty_*` soil restoration | `done` | Side-branch break removes only that subtree; base break clears `trunk_shell`s, surface roots, and restores primitive soil. |
| `SIM-06` | `JoCode` & `RootsJoCode` encoder/decoder/rotator/builder | `done` | Exact 6-bit Base64 format, `dirmap`/`unfacingMap`, odd-length `RETURN` padding, iterative `CoderNode`. |
| `SIM-07` | `GenFeature`s (`fruit`, `pod`, `vines`, `weeping_vines`, `pale_hanging_moss`, `bee_nest`, `shroomlight`, `conifer_topper`, `bottom_flare`, `roots`, `root_system`, `podzol`, `alt_leaves`, `clear_volume`, `rot_soil`, `creaking_heart`) | `done` | Applied in `postGeneration` and `postGrow`. |
| `SIM-08` | `Seed` voluntary auto-planting & `DendroPotion` substances (`Deplete`, `Mega`, `Growth`/Burgeoning) | `done` | Atomic `entity_item_take` before planting (zero dupe); `LingeringEffector` pulses every 24 ticks until fertility depletes. |
| `SIM-09` | Branch climbing (`enableBranchClimbing`) | `blocked:GAP-DT-04` | Requires player-only, non-waterlogged, config-gated `LivingEntity.onClimbable`. |
| `ENT-01` | `dynamictrees:falling_tree` (`FallingTreeEntity`) | `done` | `MarrowPlainEntity` + server topple/gravity/bounce/water-splash/entity-damage + `S2C` sync + `Gpu.world_item_draw` (`WORLD_ITEM_FLAG_BLOCK_STATE`) + `DTS1` mid-fall reload single-drop. (Optional retained/biome-tinted upgrade noted under `GAP-BG2-03`.) |
| `ENT-02` | `dynamictrees:lingering_effector` (`LingeringEffectorEntity`) | `done` | `MarrowPlainEntity` + persisted `LingeringEffector` record in `DTS1`. |
| `WG-01` | `PoissonDisc` + `BiomeDatabase` (`world_gen/default.json`) in `HOOK_CHUNK_GEN` | `done` | Deterministic 2-round Luby MIS over 4x4 cells, order-independent, guaranteed `dist >= r_a + r_b` across chunk boundaries, all 22 biome rules (incl. nether forests & `lush_caves`). |
| `WG-02` | Vanilla tree/rooted-tree/fungus `FeatureCancellers`, `cancelVanillaVillageTrees`, `replaceNyliumFungi` | `blocked:GAP-DT-01` | Requires `marrow_worldgen` feature/pool removals and `MAX_DEFERRED_CHUNK_GEN_WRITES` backpressure. |

## 6. Commands, Config, UI, Audio, Visuals & Localization

| ID | Surface | Status | Notes |
|---|---|---|---|
| `CMD-01` | `/dt` (alias `/dynamictrees`) - all 12 active subcommands + `/dtconfig` | `done` | `gettree`, `getroots`, `growpulse`, `killtree`, `fertility` (get/set), `settree`, `rotatejocode`, `createstaff`, `setcoordxor`, `clearorphaned` (hardened to `perm_level 2` to prevent non-op chunk griefing), `purgetrees`, `registry`. |
| `CMD-02` | `createtransformpotion`, `transform` | `n/a` | Commented out in upstream `DTCommand.java` (`1.8.0`). |
| `CFG-01` | `DTConfigs` (53 server/common options) + native 4-tab `ConfigScreen` (`OPEN_CONFIG` & `/dtconfig`) | `done` | `.bcfg` load/save with strict clamping; op-only rate-limited `NetC2s` sync; `kit_vanilla` dark deepslate UI, session-only (no ghost screens). |
| `AUD-01` | 11 sound events, 29 `.ogg` files, subtitles | `done` | Exact upstream `sounds.json`, volume/pitch formulas, start/end/water/small/bare/fungus. |
| `VIS-01` | `ThickBranchRingsSource` 48x48 `SpriteSource` & chunk-baked `BranchBlockStateModel` | `blocked:GAP-DT-02` | Currently uses 3x3 UV-exact tiled `*_log_top` and `BlockState` 6-way multipart sleeves. |
| `LOC-01` | 13 locales (`en_us` + 12 upstream translations) | `done` | Extended `en_us.json` so all 98 blocks, 33 items, 2 entities, and UI labels have clean names. |
| `CMP-01` | Optional `Patchouli` manual, `SereneSeasons`/`EclipticSeasons`, `Jade`/`Waila` | `n/a` | External Forge/NeoForge/Fabric mods not present on standalone Marrow. |
| `CMP-02` | `DynamicTreesPlus` (cacti, huge mushrooms) | `n/a` | Separate upstream addon repository. |