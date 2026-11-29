---
title: Prototype Progress Log
type: production
status: active
tags:
  - oz
  - oz/production
  - oz/prototype
updated: 2026-11-29
---

# Prototype Progress Log

Living log for Godot `oz/` vs this vault. Agents append dated bullets; do not delete history.

> [!IMPORTANT] **CURRENT PHASE STATUS (Single Source of Truth — DO NOT SKIP PHASES)**
> - **Last Completed Major Carbon Cycle:** **`P1.4 → P12.4`** (Completed 2026-11-26, plus Post-`P12.4` Playtest Polish Passes 1–28 through 2026-11-29)
> - **Current Position:** **Between Cycle 4 (`P12.4` DONE) and Cycle 5 (`P1.5` READY TO START)**
> - **Next Major Carbon Cycle (Up Now):** **`P1.5 → P12.5`** — *2026–2027 Lighting (`AgX`/SDFGI/Volumetrics), PBR Shaders, Unified 9-Act Vignettes & Gameplay HUD* ([[Gemini 4 Carbon - P1.5 to P12.5 Master Plan]])
> - **Long-Range Sequential Roadmap (`P1.5 → P12.10`):** Strictly ordered quality runs — see [[Multi-Cycle Carbon Roadmap (P1.5 to P12.10)]]

| Cycle | Focus / Scope | Status | Master Plan / Doc |
| --- | --- | --- | --- |
| `P1.0 → P12.2` | Core L1–L7 playable spine, party swap, combat, 2026 GUI foundation | **DONE** | [[Retail Completeness Audit & Phase P6-P12 Roadmap]] |
| `P1.3 → P12.3` | Carbon One-Shot: unified 2026 GUI palette, 360° floor-safe camera, boutique & grimoire overhaul | **DONE** | [[Gemini 4 Carbon - P1.3 to P12.3 One-Shot Master Plan]] |
| `P1.4 → P12.4` | Carbon Master + Passes 1–28: viseme lip-sync, `Z/X/C` kits, Kalidah Wilds (carved chasms) & China Country, 3 live 360° vignettes, 8 PBR textures, articulated adversary rigs, zero-cutoff dialogue queue, auto-lead switching & Golden `E`/`F`/`C` controls | **DONE** | [[Gemini 4 Carbon - P1.4 to P12.4 Master Plan]] |
| **`P1.5 → P12.5`** | **NEXT (UP NOW) — Cycle 5:** Track A 2026–2027 Visual Leap (`AgX`, `SDFGI`+`SSIL`+`SSAO`+`SSR`, `VolumetricFog`, `AreaLight3D`, full 8+ PBR/SSS/Velvet/Tin shaders), `CameraAttributesPractical` Bokeh DoF, unified 9-Act `vignette_director.gd`, gameplay HUD polish & smooth walk-to-mark staging | **READY TO START** | [[Gemini 4 Carbon - P1.5 to P12.5 Master Plan]] |
| `P1.6 → P12.6` | **Cycle 6:** Track B Sculpted `.glb` Hero Characters & Creatures from 15 turnaround sheets (`hero_visual_loader.gd`), `SpringBoneSimulator3D`, `LookAtModifier3D`, 2-bone Foot-IK & 5-viseme facial blend shapes | **PLANNED** | [[Hero 3D Character & Creature Pipeline (Turnaround Sheets → Sculpted .glb in Godot 4.8)]] |
| `P1.7 → P12.7` | **Cycle 7:** Vast Rolling-Terrain Open Worlds (`Terrain3D` `450m–900m` hills & valleys), sinuous walled S-curve Yellow Brick Road (`Path3D` + Road Generator), multi-tier Winkie Iron Castle courtyard, sculpted `.glb` foliage & `100m` chunk streaming | **PLANNED** | [[Vast Open-World Terrain, Winding Yellow Brick Road & GTA-Style Cartography Map (P1.5–P12.5)]] |
| `P1.8 → P12.8` | **Cycle 8:** GTA V-Style `[M]` Interactive World Map, Fog-of-War, `[R]` Guide Back to Yellow Brick Road GPS, rotating corner radar, diegetic firefly trails, Fast-Travel Shrines & 40-Second Rule off-road POIs across all 9 Acts | **PLANNED** | [[Vast Open-World Terrain, Winding Yellow Brick Road & GTA-Style Cartography Map (P1.5–P12.5)]] |
| `P1.9 → P12.9` | **Cycle 9:** ElevenLabs Neural Voice Pack, adaptive orchestral score & 3D spatial Foley, Wave 3 Boss `.glb` mastery, combat hit-stop/haptics & `★ THE VELVET ROAD` (NG+) tuning | **PLANNED** | [[Multi-Cycle Carbon Roadmap (P1.5 to P12.10)]] |
| `P1.10 → P12.10` | **Cycle 10:** Optional OpenXR VR Diorama (Quest 3 / Vision Pro), 60 FPS retail optimization, accessibility/localization & signed Gold Master release | **PLANNED** | [[Multi-Cycle Carbon Roadmap (P1.5 to P12.10)]] |

## 2026-11-29 — Vast Open-World Terrain, Winding Yellow Brick Road, Winkie Castle Courtyard & GTA-Style Cartography Blueprint (`P5.5 → P10.5`)
- **Archived 4 Environment & Architecture References (`09 Production/Environment & World References/`)**: Saved `01_bramble_rot_pass_winding_ybr.jpg`, `02_poppy_valley_party_ybr.jpg`, `03_poppy_s_curve_walled_ybr.jpg`, and `04_winkie_iron_castle_courtyard.jpg` (multi-tier rain-slicked courtyard, central overflowing cistern well, twin gothic staircases, arched ramparts & overhead iron-chain catwalks).
- **Authored [[Vast Open-World Terrain, Winding Yellow Brick Road & GTA-Style Cartography Map (P1.5–P12.5)]]**: Researched and specified vast `450m–900m` undulating rolling-terrain open worlds built on **`Terrain3D` + `Path3D` Godot Road Generator** (sinuous walled S-curve Yellow Brick Road over hills & valleys, zero flatland!), 40-Second Rule / Triangle Rule off-road POI density, `100m` chunk streaming + HLOD/Occlusion culling for 60 FPS Metal, and a **GTA V-style `[M]` Interactive World Map + Rotating Radar + `[R]` Guide Back to Yellow Brick Road GPS + Diegetic Firefly Trail**.

## 2026-11-29 — Archived 15 Hero Character & Creature Turnaround Sheets + Sculpted `.glb` 3D Pipeline (`P3.5` & `P6.5–P10.5`)
- **Archived All 15 Hero Turnaround Sheets (`09 Production/Hero Character Sheets/`)**: Versioned front/back/callout turnaround sheets for Dorothy (Oz Seeker, Red Seeker Couture, Kansas 1900s), Scarecrow, Tin Woodman, Cowardly Lion, Toto, Aunt Em, Uncle Henry, Kansas Poultry, Locasta, Glinda, Oscar Diggs (Wizard), Poppy Field Mice & Rescue Cart, and The Orchard Guardian (Gnarled Oak) as the **live 3D in-game visual fidelity target** (not just 2D portraits).
- **Authored [[Hero 3D Character & Creature Pipeline (Turnaround Sheets → Sculpted .glb in Godot 4.8)]]**: Specified exact `.glb` asset paths, LOD0 polygon budgets, PBR/SSS/Velvet/Tin/Fur shaders, `SpringBoneSimulator3D` chains, `LookAtModifier3D` gaze tracking, 5-viseme facial blend shapes, and non-destructive `systems/hero_visual_loader.gd` drop-in architecture for `P3.5` and `P6.5–P10.5`.

## 2026-11-29 — Deep Research & 2026–2027 AAA Architecture Blueprint (`P1.5 → P12.5`)
- **Authored [[2026-2027 AAA Visual & GUI Benchmark (GTA VI, GTA V, Fortnite → Godot 4.8)]]**: Benchmarked *GTA VI* (RAGE 9 RTGI, SSS skin, strand hair, cloth simulation, volumetrics), *GTA V Enhanced*, and *Fortnite* (UE5.5+ stylized silhouettes, RVT foliage blending, kinetic shader UI) and mapped every pillar to **Godot 4.8 Forward+ Metal** (`AgX` tonemapper, `SDFGI` + `SSIL` + `SSAO` + `SSR`, `VolumetricFog` + `FogVolumes`, `AreaLight3D`, `CameraAttributesPractical` bokeh DoF, `SpringBoneSimulator3D`, `LookAtModifier3D`, `Terrain3D` / height-blended ground, `Decal` weathering, and Track B sculpted `.glb` hero characters & props).
- **Updated [[Gemini 4 Carbon - P1.5 to P12.5 Master Plan]]**: Integrated all 28 Post-`P12.4` polish breakthroughs and the two-track "de-blockifying" strategy (Track A immediate in-engine 2026–2027 visual leap + Track B sculpted `.glb` character/prop pipeline) directly into `P1.5 → P12.5`.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 28: Global Non-Interrupting Dialogue Queueing, Tin Man `F`-Only Axe Chopping & Glinda Dorothy Auto-Lead `[C]`
- **Global Zero-Interruption Dialogue Queueing (`oz/systems/dialogue_ui.gd`, `oz/regions/wilds/kalidah_wilds.gd`)**:
  - Fixed the root cause of dialogue interruption when a timed vignette/narration line (`hold > 0.0`) arrived while an interactive `say_line()` (`_current_hold == 0.0`) was still speaking or typing — `DialogueUI.say()` now queues timed lines behind BOTH active timed narrations AND active `say_line()` lines, and `_process()` seamlessly pops the queue the moment the active line finishes speaking!
  - Updated `_fell_pine_bridge()`'s `"TIMBER!"` line to timed `dui.say(..., 2.6)` so it plays to completion before smoothly advancing into the 360° log-crossing vignette line (`"Steady now — single file across the fallen pine!"`).
- **Character-Consistent Action Controls (`oz/regions/wilds/kalidah_wilds.gd`, `oz/regions/quadling/glinda_court.gd`)**:
  - **Kalidah Wilds Chasm 2**: Removed `E` from pine chopping — Tin Man now uses **`F` ONLY** (his standard axe key) for all 3 strikes, with all dialogue, prompts, objectives, and world badges updated accordingly.
  - **Glinda's Court**: Verified Dorothy's 3× heel-click uses **`C`** (`Silver Heel-Click`, never `E`) and added automatic `Party.set_leader(&"dorothy")` when Glinda's dialogue ends or when stepping onto the Road Home pad.
- **Verification**: All 5 Godot 4.8 headless QA suites (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`, `retail_p3_sim.gd`) passed with `exit 0`.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 27: Chasm Auto-Lead Switching (Lion & Tin Man) + Reliable `E` & `F` Pine Chopping
- **Auto-Switch Lead After Both Kalidah Chasm Dialogues (`oz/regions/wilds/kalidah_wilds.gd`)**:
  - After Chasm 1 (Jagged Rocks) counsel finishes, `Party.set_leader(&"lion")` automatically switches control to the **Cowardly Lion** so the player can press `E` immediately to leap across.
  - After Chasm 2 (Gloomy Pit) counsel finishes, `Party.set_leader(&"tinman")` automatically switches control to the **Tin Man** so the player can chop the Towering Pine immediately.
- **Fixed `F` Axe Chop on the Towering Pine (`oz/regions/wilds/kalidah_wilds.gd`)**:
  - Aligned `PINE_POS` (`GreatChasmPineStump`) to `Vector3(0.0, 0.0, 34.2)` matching the visible `_pine_pivot` trunk (was offset `2.8m` to the right, causing Tin Man's axe sphere to miss!) and widened its hit cylinder (`radius = 1.10`, `height = 2.4`).
  - Added direct `Input.is_action_just_pressed("kick")` (`F`) handling alongside `interact` (`E`) with a `0.35s` `_pine_chop_cd` debounce so both `E` and `F` reliably deliver all 3 Tin Man axe strikes.
- **Verification**: All 5 Godot 4.8 headless QA suites (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`, `retail_p3_sim.gd`) passed with `exit 0`.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 26: Uncovered Both Carved-Out Chasms (Removed Covering Horizon Ground Apron) & Deep 4-Tier Sculpted Gloomy Pit
- **Root Cause Fixed — Uncovered Both Carved-Out Chasms (`oz/systems/world_kit.gd`, `oz/regions/wilds/kalidah_wilds.gd`)**: Discovered that `WorldKit.add_horizon_hills()` spawned a continuous `HorizonGroundApron` flat slab at `y = -0.09` (top at `-0.01m`) spanning the entire world — literally covering over both Chasm 1 (`z = -31..-19`) and Chasm 2 (`z = +35..+48`) and hiding all underground canyon geometry beneath a flat green/grey sheet. Added optional `include_apron: bool = true` to `WorldKit.add_horizon_hills()`, passed `false` in `kalidah_wilds.gd`, and replaced it with 3 segmented outer forest aprons (`HorizonApronNorth`, `HorizonApronMid`, `HorizonApronSouth`) aligned strictly to the 3 plateaus so both chasms plunge 100% open underground.
- **Deep Carved-Out 4-Tier Gloomy Pit (`oz/systems/world_kit.gd` → `build_kalidah_gloomy_pit`)**: Upgraded Chasm 2 into a genuine carved-out underground abyss descending `22m` with 4 depth-darkening `kalidah_pit_slate.jpg` strata (`slate_rim` → `slate_mid` → `slate_deep` → unshaded pitch-black void floor/shaft), **140 MultiMesh cliff-wall crags & vertical rock ribs** (`GloomyPitCliffCrags`), **72 irregular eroded rim boulders** (`GloomyPitRimBoulders`) breaking the straight plateau edges, mossy lip tufts, **48 vertical hanging petrified roots** (`forest_pine_bark.jpg`), crumbling `silver_cobble_ybr_worn.jpg` bricks, 14 wispy deep abyssal mist ribbons (`y = -5.6..-12.5m`), and subtle cool rim lights grazing the carved cliff faces.
- **Verification**: All 5 Godot 4.8 headless QA suites (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`, `retail_p3_sim.gd`) passed with `exit 0`.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 25: 8 Custom PBR Textures Installed, True Pitch-Black Abyssal Pit (Chasm 2), Universal Front-Facing NPC Staging & Seamless Auto-Trigger Dialogue

- **Installed All 8 User-Generated Seamless PBR Textures (`assets/textures/`):**
  - Saved all 8 custom textures (`kalidah_granite.jpg`, `kalidah_pit_slate.jpg`, `forest_pine_bark.jpg`, `silver_cobble_ybr_worn.jpg`, `poppy_meadow_soil.jpg`, `china_porcelain_glaze.jpg`, `munchkin_cobble_meadow.jpg`, `kansas_prairie_dust.jpg`) into `oz/assets/textures/` and wired `kalidah_granite.jpg`, `kalidah_pit_slate.jpg`, `forest_pine_bark.jpg`, `silver_cobble_ybr_worn.jpg`, and `china_porcelain_glaze.jpg` live in-game.
- **Unmistakable Deep, Dark, Gloomy Pit on Kalidah Chasm 2 (`systems/world_kit.gd`):**
  - Eliminated the grazing-angle "flat grey path" illusion and gate-like wooden rails: textured `kalidah_pit_slate.jpg` jagged cliff rims now plunge within `1.4m` into a pure unshaded pitch-black `18m` abyssal void wall & floor, lined with 28 irregular slate outcrops, crumbling worn yellow bricks, 34 vertical hanging petrified roots, and narrow eerie wisps far below.
- **Universal Face-to-Face Dialogue Staging (`systems/party_manager.gd`):**
  - Fixed Kansas L1 & L7 side-view Aunt Em framing: `_collect_stageable_party()` now falls back to `"player"` + `"toto"` when `Party._members` is empty (Kansas), and `_face_node_toward()` rotates root NPC nodes directly when they have no `Visual` child so Aunt Em, Glinda, China Princess, and all playable characters automatically assume cleanly-spaced front-facing positions on every level.
- **Consistent Auto-Trigger Dialogue on Approach Across ALL Levels (`farmyard.gd`, `kalidah_wilds.gd`, `wizard_tower.gd`, `china_country.gd`, `glinda_court.gd`, `homecoming.gd`):**
  - Matching Munchkinland's Locasta, approaching Aunt Em (Kansas L1 & L7), Chasm 1 & Chasm 2 brinks (Kalidah Wilds), the Emerald Throne (Wizard Tower), the China Princess (China Country), and Glinda (Glinda's Court) now automatically begins dialogue & stages the party seamlessly without requiring an extra `E` press.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 24: Winkie Castle `apply_fear` & `lion.gd` Fix, Custom Granite PBR Texture, Clear-Depth Gloomy Pit, 3-Chop Auto-Crossing & Poppy Lion Forward Run

- **Fixed Winkie Castle Runtime Error & Global Code-Mode Lock (`actors/enemies/winged_monkey.gd`, `actors/companions/lion.gd`, `systems/combat_fx.gd`):**
  - Updated `winged_monkey.gd`'s `apply_fear(dur, _from_pos = Vector3.ZERO)` to accept the 2nd origin argument passed by Lion's Roar (`lion.gd:272`) and Toto's Curtain-Pull Dash, removing the runtime error that jumped Godot into code mode (and cleaned up the two stray `c` characters accidentally typed into `lion.gd:272-273` while whipping!). Also guarded `CombatFx.whip_lash()`'s `look_at()` against vertical collinearity when whipping overhead Winged Monkeys.
- **Custom Nano Banana Natural-Grey Granite PBR Texture & Prompt Library (`assets/textures/kalidah_granite.jpg`, `systems/world_kit.gd`, Obsidian):**
  - Generated a dedicated flat-lit natural grey mountain granite PBR albedo texture (`kalidah_granite.jpg`) replacing the Glinda marble pattern on Chasm 1's 450+ jagged rocks, and authored [[PBR Texture & Environment Prompt Library]] with 8 seamless texture prompts for `P1.5 → P12.5`.
- **Crystal-Clear Abyssal Chasm 2 Gloomy Pit (`systems/world_kit.gd`):**
  - Removed the upper translucent fog sheets that made Chasm 2 look like a flat grey path; kept the upper 9m open air over a pitch-black 22m unshaded void with vertical striated cliff ribs, snapped timber guard rails, dangling roots, and deep-only mist (`y = -9.5, -14.5`).
- **Safe Forward-Facing Chasm 1 & 2 Counsel Staging + 3-Chop Auto-Crossing (`systems/party_manager.gd`, `regions/wilds/kalidah_wilds.gd`):**
  - Added `Party.set_dialogue_stage_override()` so Chasm 1 counsel stages the party safely `6m` back from the jagged rocks (`z = -37.2`) and Chasm 2 counsel stages everyone cleanly in front of the Towering Pine (`z = 28.8`) facing forward toward the tree & Emerald City.
  - Required **3 Tin Man chops** (`1/3 → 2/3 → 3/3` with axe swing, sparks, and progressive trunk lean) to fell the Towering Pine, immediately transitioning into the 360° single-file pine-log crossing vignette once the tree lands.
- **Poppy Field Lion Forward Run (`regions/poppy/poppy_road.gd`):**
  - Oriented the waking Lion to step forward off the front of the cart and face directly toward the exit checkpoint / Emerald City while running forward instead of sidestepping.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 23: Multiplied Grey Jagged-Rock Gorge, Deep Gloomy Pit (Chasm 2), Articulated Adversary Limb Locomotion & Guaranteed First-Pass Poppy Sleep

- **Multiplied Natural-Grey Jagged-Rock Gorge (`systems/world_kit.gd`, `regions/wilds/kalidah_wilds.gd`):**
  - Replaced dark charcoal basalt with bright veined natural-grey PBR stone (`quadling_marble.jpg` tinted across pale limestone grey, weathered ash granite, and cool slate grey) and multiplied rock density ~4× via 3 `MultiMeshInstance3D` batches (`220` sharp grey stone spires + `160` angular fractured grey blades/boulders + `70` pale quartz shards + emerald moss & crumbling Yellow Brick Road slabs).
- **Chasm 2 Deep Gloomy Bottomless Pit (`systems/world_kit.gd`, `regions/wilds/kalidah_wilds.gd`):**
  - Built `WorldKit.build_kalidah_gloomy_pit()` replacing the bright river with a plunging 18m stepped abyssal pit, 4 layered eerie fog/gloom curtains, 24 gnarled petrified roots dangling over both rims, eerie lantern posts, and dim indigo/moss uplighting beneath the fallen pine log.
- **Zero-Scooting Articulated Adversary Limb Locomotion (`kalidah_wilds.gd`, `oz_encounters.gd`, `china_country.gd`, Obsidian Spec):**
  - Authored [[Adversary Limb Locomotion & Dexterity Spec]] and upgraded Kalidah Beasts (Wilds), Kalidah Shadow-Chimera (Poppy Field — also stays visibly fallen & solid on death), and Giant Forest Spider (China Country) with full two-jointed hip+knee articulated walking/galloping & alternating tetrapod 8-legged arachnid crawling rigs.
- **Guaranteed 100% First-Pass Poppy Field Sleep (`regions/poppy/poppy_road.gd`):**
  - Coupled `dorothy_sleep` and `lion_sleep` to both time AND field penetration depth (`z >= -2.0` hard trigger, clamping drop coordinates cleanly inside the scarlet poppies) so sprinting, jumping, or Silver-Blinking can never bypass the first-pass slumber.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 22: Glinda-Pool Grade PBR Jagged-Rock Gorge (Kalidah Chasm 1) & Natural "Roar" TTS Pronunciation

- **PBR Jagged-Rock Gorge Architecture (`systems/world_kit.gd`, `regions/wilds/kalidah_wilds.gd`, Obsidian Spec):**
  - Authored architectural design spec [[Kalidah Wilds — Chasm 1 Jagged-Rock Gorge Design]] solving why earlier dark below-rim rocks were hidden behind the north cliff lip.
  - Built `WorldKit.build_kalidah_jagged_rock_gorge()` with Glinda-Pool grade PBR craftsmanship (`winkie_basalt.jpg` across sunlit pale granite, weathered slate, and deep basalt strata; `yellow_brick.jpg` crumbling road slabs tilting off both rims; glinting amber-quartz crystal veins; emerald forest moss shelves; 28 hero jagged rock teeth rising `+0.18m..+1.05m` visibly above the cliff rim across the road gap; 36 flanking cathedral crag jaws rising `+1.35m..+3.15m`; and dual warm/cool canyon `OmniLight3D` uplighting).
- **Natural "Roar" TTS Pronunciation (`systems/dialogue_ui.gd`, `regions/wilds/kalidah_wilds.gd`):**
  - Replaced `"ROOOAR!"` with `"Roar!"` in the Lion's Chasm 1 leap line and added a universal TTS normalizer in `DialogueUI.speak_tts()` so elongated all-caps `"ROOOAR"` / `"ROAR"` is always spoken naturally as `"Roar"` instead of spelled out letter-by-letter.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 21: Baum Ch. 7 Jagged-Rock Ditch (Kalidah Chasm 1) & Poppy Field 360° Scarecrow/Tin Man Lion-Lift Vignette

- **Book-Accurate Jagged Rocks Filling Chasm 1 (`regions/wilds/kalidah_wilds.gd`):**
  - Sculpted a dense bed of 54+ multi-faceted jagged obsidian-granite rock teeth, tilted boulders, and stepped craggy cliff ledges filling the entire Chasm 1 ditch — with 26 hero crag spires packed directly beneath the Yellow Brick Road gap rising up to `y = -0.25` below the rim so Baum Ch. 7's *"big, jagged rocks at the bottom"* are immediately unmistakable.
- **Poppy Field 360° Scarecrow & Tin Man Lion-Lift Vignette (`regions/poppy/poppy_road.gd`):**
  - Eliminated the jagged gravity-fighting Lion fling onto the cart by pausing physics during the lift and choreographing a smooth Spyro-style 360° orbiting vignette (`LionLoadActionCam` + cinema letterbox): Scarecrow & Tin Man walk up on either side of the sleeping Lion, bend down together, smoothly hoist him up, carry him over to the wooden Mice Cart bed, and lay him gently on the planks before returning control to the player to manually haul him south to clear air.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 20: Universal Unobstructed Dialogue Staging, Lion-Lead Mane-Ride Leap & Tin Man Chasm 2 Counsel + 360° Log-Crossing Vignette

- **Universal Zero-Occlusion Dialogue Staging (`systems/party_manager.gd`):**
  - Expanded party-only counsel staging into a wide 360° open circle (`radius = 3.25m`, evenly dispersed ~`3.8m` apart) facing an empty interior center so the dialogue camera always shoots from clear open space — plus added `_is_sightline_blocked()` camera-corridor occlusion detection across ALL dialogue scenes so Tin Man (or any companion) never stands in front of Scarecrow or any speaking character.
- **Chasm 1 — Require Lion Lead + Faithful "Hold Fast to the Lion's Mane" 360° Leap Vignette (`regions/wilds/kalidah_wilds.gd`):**
  - Strictly required `Party.leader_id() == &"lion"` to trigger Chasm 1's leap in either direction (north → south or south → north), with a clear toast prompt if another character presses `E`.
  - Choreographed the 360° vignette to match Baum's dialogue: Dorothy, Scarecrow, Tin Man, and Toto climb onto & cling tightly to the Cowardly Lion's golden mane/back, and **only the Lion** roars, sprint-charges, and leaps high across the jagged Rocky Abyss before everyone hops cleanly off into formation on the far side.
- **Chasm 2 — Counsel Dialogue, Tin Man-Only Chop, Permanently Solid Gorge Barrier & 360° Pine-Log Crossing Vignette (`regions/wilds/kalidah_wilds.gd`):**
  - Added 4-line Chasm 2 Counsel dialogue (`CHASM2_COUNSEL_LINES`) with zero-occlusion 360° dialogue framing before chopping the Towering Pine.
  - Restricted felling the Towering Pine (`[E]` or `[F]` axe) strictly to **Tin Man Lead** (`&"tinman"`).
  - Kept `Chasm2ImpassableBarrier` (`11.2m` deep across the river gorge) permanently solid so characters can never walk straight across the empty chasm beside the log.
  - Added a Spyro-style **360° Timber-Log Crossing Vignette** (`_perform_pine_log_crossing()`): once the pine is felled, **any character** can press `E` at either brink to walk the entire party single-file along the top of the fallen pine trunk across the foaming turquoise river gorge.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 19: Fix Kalidah Chasm 1 `E` Debugger Crash & Plan `P1.5 → P12.5` 360° Action Vignettes

- **Fixed Kalidah Chasm 1 `E` Runtime Type Error (`regions/wilds/kalidah_wilds.gd`):**
  - Fixed `CombatFx.roar_shockwave()` call inside `_perform_lion_chasm_leap()` that was passing `4.6` (`float`) as argument 3 instead of `forward: Vector3` (`Vector3(0.0, 0.0, dir_z), 4.6`), which caused Godot to break into the script debugger ("code mode") when pressing `E` at Chasm 1. Also added a safe distance guard on `_leap_cam.look_at()`.
- **Planned Full 9-Act Spyro-Style 360° Action Vignettes (`Gemini 4 Carbon - P1.5 to P12.5 Master Plan.md`):**
  - Added Section 3 detailing 9 act-spanning dynamic 360° action vignettes (`systems/vignette_director.gd`) for the upcoming `P1.5 → P12.5` Carbon cycle.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 18: Kalidah Wilds Rocky Abyss (Chasm 1) & Spyro-Style 360° Dynamic Party Sprint-Leap Cutscene

- **Distinct Impassable Chasm 1 ("The Jagged Rocky Abyss") vs. Chasm 2 ("The Raging Turquoise River Gorge") (`regions/wilds/kalidah_wilds.gd`):**
  - Redesigned Chasm 1 into a dramatic dry rocky abyss with violet mist layers, 18 jagged obsidian-granite stone fangs/spires jutting up from the chasm floor, glowing amber brink beacons, and a full-width impassable cliff barrier (`Chasm1ImpassableBarrier`, removing the walk-around root arch) so Chasm 1 is visually distinct from Chasm 2's turquoise river gorge and cannot be walked across on foot.
- **Spyro: Year of the Dragon-Style Dynamic 360° Party Sprint-Leap Action Vignette (`regions/wilds/kalidah_wilds.gd`):**
  - Pressing `E` at Chasm 1's brink (reliably active in both directions) now triggers a sweeping 360° dynamic orbiting action camera (`ChasmLeapActionCam`) with cinema letterbox bars as all 5 playable characters (**Dorothy, Lion, Scarecrow, Tin Man, and Toto**) sprint-charge the cliff rim and launch in a staggered athletic parabolic leap across the abyss with afterimage trails and landing shockwave puffs.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 17: Universal Oz Forward Facing, Distant Emerald City Horizons & Toto Failed Vase Mini-Stomp

- **Universal Forward Facing on Spawn (`actors/dorothy/player_controller.gd`, `systems/party_manager.gd`, all Oz regions):**
  - Fixed root cause of Dorothy & companions facing backward on `kalidah_wilds.tscn` and post-Munchkinland levels: `empower_shoes()` had been starting a `0.45s` absolute `visual.rotation:y` tween (`0.0 → TAU`) that overwrote `Party.face_all_forward(PI)` after spawn. Added `empower_shoes(silent: bool = false)` with `.as_relative()` rotation tweening, cancelled any lingering `_empower_tween` inside `Party.face_all_forward()` (which also aligns Toto), and wired forward facing across all Oz levels.
- **Distant Emerald City Horizon Spires (`kalidah_wilds.gd`, `west_castle.gd`, `china_country.gd`, `glinda_court.gd`):**
  - Placed `WorldKit.add_emerald_skyline(...)` straight ahead at the end of the Yellow Brick Road on `kalidah_wilds.gd`, `west_castle.gd`, and `china_country.gd` (matching Munchkinland & Poppy Road), and far **behind** the party (`z = +145`) in `glinda_court.gd` so in Quadling Country you turn around to see the Emerald City in the distance behind you.
- **Toto Failed Mini-Stomp Attempt on Vases (`actors/companions/toto_companion.gd`):**
  - When Toto stands on top of a destructible vase and presses `F`, he hops up (`velocity.y = 5.4`), lands back down onto the vase with a harmless `*tink!* Too small!` ring/label and playful head-tilt flourish, failing to shatter it because he's too small (ground-level direct barks still shatter vases).

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 16: Natural Party Personal-Space Separation & Unified Gameplay/Dialogue Frame Margins

- **Natural Party Formation & Zero-Clipping Personal Space (`systems/locomotion_util.gd`, `player_controller.gd`, `scarecrow.gd`, `tinman.gd`, `lion.gd`, `toto_companion.gd`, `party_manager.gd`):**
  - Added staggered per-character formation slots (`Locomotion.party_formation_slot`) behind/flanking the active Lead so Dorothy, Scarecrow, Tin Man, Lion, and Toto each stand their own ground instead of converging onto the same point.
  - Added universal personal-space separation (`Locomotion.apply_party_separation`) with generous per-character radii (`0.84m` humanoids, `1.02m` Lion, `0.56m` Toto) plus wall-safe hard-overlap depenetration so no playable characters ever clip inside one another, and widened `_stage_party_for_dialogue()` arc radius (`3.65m`, `118°` span).
- **Unified Top-Left Objective & Bottom-Center Dialogue Padding (`ui/play_hud.tscn`, `ui/play_hud.gd`, `systems/dialogue_ui.gd`):**
  - Synced `ObjectivePanel` (`10px` below visible top edge) and `DialogueUI` (`46px` / `37px` outer ornate frame above visible bottom edge) dynamically to `DialogueUI`'s live cinema letterbox bars so both cards keep the exact same visual margin from the visible screen edge in both regular gameplay and dialogue.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 15: Symmetrical 16:9 Dialogue/HUD Margins & Toto Ground-Only Bark Vase Shatter

- **Symmetrical 16:9 Margins (`ui/play_hud.tscn`, `systems/dialogue_ui.gd`):**
  - Aligned `ObjectivePanel` (`offset_top = 38.0`) and `DialogueUI` (`offset_bottom = -46.0`, accounting for its `9px` ornate outer frame) so both cards sit with identical clean breathing room strictly inside the 28px cinema frame.
- **Toto Ground-Only Direct Bark Vase Shatter (`actors/companions/toto_companion.gd`):**
  - Blocked `_do_bark()` from shattering a vase whenever Toto is standing on top of it (`global_position.y - vp.y >= 0.25` and `d_v < 1.15`), requiring Toto to face and bark directly at the vase from the ground.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 14: Toto Sonic Bark Shatters Vases Across All Levels

- **Toto Sonic Bark Shatters Vases (`actors/companions/toto_companion.gd`):**
  - Added `"destructibles"` group handling to `_do_bark()` so Toto's sonic bark (`F`) shatters vases directly in front of him (`<= bark_radius`, `3.6m` / `5.0m` with Silver Collar) across every level in the game.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 13: Toto Sonic-Bark-Only Vase Smash & Fix Per-Frame `_sync_dialogue_quiet_hours` Party Gauge Gate

- **Toto Sonic-Bark-Only Vase Smash (`actors/companions/toto_companion.gd`):**
  - Removed `try_stomp_vase_under()` from Toto's `_do_bark()` so tiny Toto only shatters vases via the sonic power of his Bark (`F`), while Dorothy, Scarecrow, Tin Man, and Lion retain Jump-Stomp vase smashing.
- **Party Medallion Wheel & Armament Dock Live on ALL Oz Levels (`ui/play_hud.gd`):**
  - Removed the remaining `and (_roster_text != "")` check in `_sync_dialogue_quiet_hours()` (line 593) that was re-hiding `_party_wheel` and `_armament_dock` every frame on Poppy Field, Kalidah Wilds, Winkie Castle, Emerald City, Dainty China Country, and Glinda's Court.

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 12: Top-Left Objective Card Safe-Area Fix & Universal Party Medallion Wheel Across All Oz Levels

- **Top-Left Objective Card 16:9 Safe-Area Fix (`ui/play_hud.tscn`, `ui/play_hud.gd`):**
  - Explicitly set `PlayHUD.layer = 10` (above `CinemaLetterboxLayer` at layer `6`) and positioned `ObjectivePanel` at `offset_left = 20.0`, `offset_top = 28.0` so the top-left objective card sits 100% inside the 16:9 frame and is never overlapped by the cinema letterbox bar during dialogue.
- **Universal Bottom-Left Party Medallion Wheel Across All Oz Levels (`ui/play_hud.gd`):**
  - Removed the `_roster_text != ""` gate on `_party_wheel` and `_armament_dock` so the identical bottom-left character gauge (with active Lead centered, live `Tab`/`1–5` rotation, and blacked-out locked companions) now appears automatically on **every Oz level** (`Munchkinland`, `Kalidah Wilds`, `Poppy Field`, `Winkie Castle`, `Emerald City`, `Dainty China Country`, `Glinda's Court`) and stays hidden only in Kansas (`kansas_mode == true`).

## 2026-11-29 — Post-P12.4 Playtest Polish Pass 11: Solid Fallen Adversaries, 16:9 Safe-Area Letterbox Layer Fix & Zero-Cutoff Narration Queue

- **Solid Fallen Adversaries Across All Levels (`china_country.gd`, `kalidah_wilds.gd`, `puppet_munchkin.gd`, `winged_monkey.gd`):**
  - Switched slain adversaries (Giant Forest Spider, Kalidah Beasts, Rogue Munchkins/Marshals, Winged Monkeys) from `collision_layer = 0` → `collision_layer = 1` (World Solid, combat Layer 4 removed) and kept Kalidahs & Winged Monkeys visibly downed on the ground so players and companions walk around every slain foe just like fallen Fighting Trees.
- **16:9 Safe-Area & Cinema Letterbox Layer Fix (`systems/dialogue_ui.gd`, `project.godot`):**
  - Moved the cinema letterbox bars onto their own lower `CanvasLayer` (`layer = 6`, strictly behind `PlayHUD` at `10` and `DialogueUI` at `18`), trimmed bar height to `28px`, increased Dialogue card bottom safe-area padding (`-32px`), and locked `window/stretch/aspect="keep"` in `project.godot` so neither the top-left Objective card nor the bottom Dialogue card ever clips on 16:9 widescreen displays.
- **Zero-Cutoff Narration Queue & Narration-Aware Loading Screen (`systems/dialogue_ui.gd`, `systems/level_transition.gd`):**
  - Added a FIFO `_narration_queue` in `DialogueUI` so rapid ambient/pickup narrations (e.g. Shattered Memory + Treasure Chest inside buildings, Whimsy lines, level intros) play sequentially to completion instead of cutting each other off, while player-driven `E` conversations stay instant.
  - Updated `LevelTransition.go_to()` to hold the hourglass screen briefly (up to `6.5s`) while `DialogueUI.is_narration_busy()` is true so exit narrations (like Glinda's 3× Silver Heel-Click) finish cleanly before the next level loads.

## 2026-11-28 — Post-P12.4 Playtest Polish Pass 10: Impassable Kalidah River Gorge & Cliff Walls, Restored Wide Oz Throne-Hall Shot & Natural Death-Curled Spider

- **Impassable Kalidah Wilds River Gorge (`regions/wilds/kalidah_wilds.gd`):**
  - Replaced the flat brown gap at the Second Chasm with sheer rocky canyon cliff walls, jagged brink boulders, and a shimmering turquoise canyon river with foaming white rapids (`y = -3.6`) across both chasms.
  - Added a full-width solid `Chasm2ImpassableBarrier` (`114m × 8m`) along the north brink (`z = 35.1`) that blocks crossing until Tin Man chops down the Towering Pine (`_fell_pine_bridge()`), making the tree-bridge puzzle unmistakable and strictly enforced.
- **Restored Grand Wide Oz Projection Shot (`systems/party_manager.gd`):**
  - Pulled the Wizard Projection dialogue camera back to `18.8m` (`fov = 54°`) behind the staged party so Dorothy, Scarecrow, Tin Man, Lion, and Toto are visible in the foreground looking up at the full blazing Emerald Projection Head & golden pylons, while preserving close-ups when party members speak.
- **Natural Spider Death-Curl Above Ground (`regions/south/china_country.gd`):**
  - Replaced the sideways tip with an authentic spider death-curl: the Giant Forest Spider slumps gently onto the forest floor (`position.y = -0.35`) while all 8 articulated legs curl tightly inward/upward (`±62°`), eliminating all underground leg clipping.

## 2026-11-28 — Post-P12.4 Playtest Polish Pass 9: Jump-Stomp Vase Smash, Wizard Projection Wide Camera & Party Facing, 2026 Sculpted Wizard, Sideways Dead Spider, Unified Rustic Chicken Coop & Elaborate Kansas Shutter/Cellar

- **Jump-Stomp Vase Smash (`systems/locomotion_util.gd`, `player_controller.gd`, `scarecrow.gd`, `tinman.gd`, `lion.gd`, `toto_companion.gd`):**
  - Added `Locomotion.try_stomp_vase_under(actor)` so pressing `F` while standing on top of any destructible vase launches the character upward (`velocity.y = 6.4`) and slams down in a golden `"✦ STOMP SMASH!"` shockwave that shatters the vase beneath their feet across all 5 playable characters.
- **Wizard Projection Camera & Full-Party Facing (`systems/party_manager.gd`):**
  - Fixed `WizardProjection` front direction (`+Z` down the Great Hall) so all active party members stage cleanly in front of Oz (`arc_radius = 9.4m`) and immediately face the Projection from line 1, and pulled the Projection camera back to a grand theatrical wide shot (`11.4m`) framing the full holographic head & astrolabe halo while keeping tight close-ups for party speakers.
- **2026 Flagship Humbug Wizard Model (`systems/world_kit.gd`):**
  - Upgraded `build_humbug_wizard()` with emerald-velvet Victorian frock coat & flared coattails, satin lapels, gold-brocade double-breasted waistcoat with pocket-watch chain & fob, emerald silk cravat with ruby stickpin, silver showman hair fringe & handlebar mustache, gold pince-nez spectacles, spatted dress boots, silk opera top hat & Omaha ticket.
- **Natural Sideways Dead Giant Forest Spider (`regions/south/china_country.gd`):**
  - Adjusted the slain spider's final pose (`rotation_degrees.z = 76°`, `position.y = 0.88`) so it rests visibly sideways on top of the forest floor instead of clipping underground.
- **Unified Rustic Chicken Coop Interior (`regions/kansas/homecoming.gd`):**
  - Switched Homecoming's Chicken Coop interior to `WorldKit.build_kansas_interior(_coop_fitout, "Chicken coop")` so both Kansas levels share the exact same wider, rustic wood-plank interior.
- **Elaborate Kansas L1 Shutter & Cellar Choreography (`regions/kansas/farmyard.gd`):**
  - Animated Dorothy turning & reaching out to swing the heavy farmhouse shutter shut with a latch burst, and physically swinging both slanted storm-cellar bulkhead doors open (`68°`) with glowing subterranean lantern light before the cyclone arrives.

## 2026-11-28 — Post-P12.4 Playtest Polish Pass 8: Clickable Dialogue Continue, Lion Dialogue Camera, Dead Spider Pose, Chicken Coop TTS, Kansas Aunt Em Facing & 4-Rogue Opening Squad

- **Clickable `"E continue ▸"` Button + Cursor During Dialogue (`systems/dialogue_ui.gd`, `systems/party_manager.gd`):**
  - Exposed the mouse cursor (`MOUSE_MODE_VISIBLE`) during active dialogue shots and converted `[E] continue ▸` into a hover-highlighted clickable `Button` (`CURSOR_POINTING_HAND`) that triggers `"interact"` on click.
- **Cowardly Lion Dialogue Camera Framing (`systems/party_manager.gd`):**
  - Added a quadruped Lion framing profile (`look_y = 0.72`, `cam_y = 1.02`, `desired_dist = 2.15`) so the Cowardly Lion's full face, mane, and body are clearly visible above the dialogue box whenever he speaks.
- **Giant Forest Spider Passes Out Dead (`regions/south/china_country.gd`):**
  - Instead of vanishing on death (`visible = false`), the Giant Forest Spider rolls onto its back (`rotation_degrees.z = 174°`, `position.y = 0.52`) and remains visibly passed-out dead on the forest floor.
- **Chicken Coop TTS Pronunciation (`systems/dialogue_ui.gd`):**
  - Normalized `"coop"` → `"koop"` in `speak_tts()` only so macOS TTS pronounces *"chicken coop"* naturally instead of *"chicken cooperative"* while keeping on-screen text spelled `"Chicken Coop"`.
- **Kansas L1 Aunt Em & Uncle Henry Outward Facing (`regions/kansas/farmyard.gd`):**
  - Set `rotation_degrees.y = 180.0` in `_add_person()` (matching `homecoming.gd`) so Aunt Em and Uncle Henry face outward away from the farmhouse toward Dorothy on both Kansas levels.
- **Balanced Munchkinland Opening Squad (`regions/munchkinland/landing_square.gd`):**
  - Capped initial landing rogue Munchkins to **4 total** (instead of 7) so the opening encounter feels snappy and fair.

## 2026-11-28 — Post-P12.4 Playtest Polish Pass 7: Fix `E`-Key Debugger Crash (`bool(null)`) & Beautified Tin Man `Z`/`C` Oil-Slick Slide

- **Fixed `E`-Key Debugger Break ("Code Mode") Across All Levels (`systems/dialogue_ui.gd`, `player_controller.gd`, `kansas_controller.gd`):**
  - Diagnosed the exact runtime error via live `Input.action_press("interact")` simulation: `bool(dui_p.get("visible"))` threw `Invalid call. Nonexistent 'bool' constructor.` whenever `E` was pressed (e.g. collecting Whimsies on Homecoming, Poppy Field, etc.), causing Godot to jump into Script Editor.
  - Added typed `DialogueUI.is_showing() -> bool` and replaced `bool(.get("visible"))` in both `player_controller.gd` and `kansas_controller.gd` — verified zero errors across simulated `E` presses.
- **Beautified Tin Man Oil-Slick Slide (`systems/combat_fx.gd`, `actors/companions/tinman.gd`):**
  - Upgraded Tin Man's `Z`/`X` → `Oil-Slick Slide` → `C` superpower with `CombatFx.oil_slick_trail()` (5 glossy iridescent amber-obsidian oil puddles with rainbow-gold/cyan specular swirl rings lasting `5.2s`, plus 14 ballistic spraying amber oil droplets, flourish animation, `18.5 m/s` skate surge, `"✦ SLIPPED!"` enemy bind + 12 damage, vase shatter, and multi-whimsy glide collection).

## 2026-11-28 — Post-P12.4 Playtest Polish Pass 6: Full-Party Dialogue Stillness, Natural Pouring Hourglass Sand, Smooth Spike-Free Hot-Air Balloon & Zero-Crash Whimsy `E` Collection

- **Full-Party Dialogue Stillness (`player_controller.gd`, `kansas_controller.gd`, `scarecrow.gd`, `tinman.gd`, `lion.gd`, `toto_companion.gd`):**
  - Froze horizontal velocity & locomotion for **all** playable characters (Lead and followers alike) whenever `Party.is_dialogue_active()` is true so characters stand naturally still and attentive during conversations with zero re-approaching or residual walk strides.
- **Natural Pouring Hourglass Sand (`systems/level_transition.gd`):**
  - Preserved the 2026 emerald-gold-violet color scheme and celestial astrolabe ring while upgrading the hourglass animation to an authentic `1.55s` upright sand pour (top bulb drains smoothly with funnel dimple → thin sparkling golden stream through the narrow glass waist → rising conical mound in the bottom bulb) followed by a smooth eased `0.65s` 180° turn.
- **Smooth Spike-Free Victorian Hot-Air Balloon (`systems/world_kit.gd`):**
  - Removed the 16 protruding vertical cigar-ribs that looked like spikes around the crown in `build_hot_air_balloon()`, replacing them with a smooth, classic teardrop silk envelope, flush lower-throat piping seams, and delicate equator tassels.
- **Zero-Crash Whimsy `E` Collection Across All Levels (`systems/whimsy.gd`, `systems/dialogue_ui.gd`):**
  - Eliminated the Godot debugger break when collecting Whimsies with `E` on Homecoming, Poppy Field, and other levels by replacing non-uniform `Area3D` scaling (`Vector3(1.45, 0.65, 1.45)` on a `SphereShape3D`) with deferred collision/monitoring disable + uniform scaling, guarding `is_instance_valid(_hud / _label / area)`, and adding a `2.4m` nearest-whimsy fallback in `try_collect()`.

## 2026-11-28 — Post-P12.4 Playtest Polish Pass 5: Glinda/All-Level Dialogue Progression, Synchronized Party Walk/Run Gaits, Multi-Console Alignment, Natural Dorothy Dialogue Arms & 9-Level Chronological Narrative Sync

- **Glinda's Court & All-Level Dialogue `E` Progression (`systems/party_manager.gd`, `glinda_court.gd`, `china_country.gd`, `kalidah_wilds.gd`, `homecoming.gd`):**
  - Tightened NPC front-arc staging radius to `3.15m` and added active-conversation guards (`_glinda_line > 0`, `_princess_idx > 0`, `_counsel_idx > 0`, `_aunt_line > 0`) so pressing `E` or Gamepad East always advances every dialogue cleanly across all levels.
- **Synchronized Party Walk/Run Gait (`systems/locomotion_util.gd`, `player_controller.gd`, `scarecrow.gd`, `tinman.gd`, `lion.gd`, `toto_companion.gd`):**
  - Added `Locomotion.is_party_running()` (4-way double-tap, `Shift`, PS5/Xbox/Switch `L3` toggle, `L2`/`LT`/`ZL` hold) so all following playable characters automatically run when the active Lead runs and walk when the active Lead walks (outside combat).
- **Multi-Console Controller Alignment (`locomotion_util.gd`, `toto_companion.gd`, `shop_menu.gd`, `grimoire_menu.gd`, `play_hud.gd`):**
  - Added `L2`/`LT`/`ZL` sprint hold, Toto gamepad superpowers (`L1`/`R1` cycle, `Triangle`/`Y`/`X` or `R2` cast), Boutique & Grimoire `D-Pad Up/Down` + `L1`/`R1` tab cycling + `Start` close, and `Select`/`Back` Green Spectacles toggle.
- **Natural Dorothy Dialogue Arms (`actors/dorothy/dorothy_visual.gd`, `player_controller.gd`, `kansas_controller.gd`):**
  - Suppressed `play_interact()` during active dialogue (`Party.is_dialogue_active()` / visible `DialogueUI`) and fixed `_arm_r.rotation.x` sign (`-1.18` backwards fling → `+0.82` natural forward reach) so Dorothy's arm never flings behind her back when talking or interacting.
- **9-Level Baum (1900) Chronological Narrative Sync (`regions/munchkinland/landing_square.gd`, `regions/emerald_city/wizard_tower.gd`):**
  - Updated end-of-Munchkinland narration, objectives, way-markers, and portal arch from *"Poppy Field"* → **The Kalidah Wilds & Great Chasms (Ch. VII)** (L2 → L3a → L3b Poppy Field).
  - Updated end-of-Emerald-City objectives, compass, prompts, and hourglass transition from *"Glinda's court (L5)"* → **The Fighting Trees & Dainty China Country (Ch. XVIII–XXI)** on the road south to Glinda (L5 → L6a → L6b Glinda's Court → L7 Kansas Homecoming).

## 2026-11-28 — Post-P12.4 Playtest Polish Pass 4: Universal Dialogue Front-Arc Party Staging & Phase Tracker

- **Universal Dialogue Front-Arc Staging & Zero-Occlusion Camera (`systems/party_manager.gd`, `actors/companions/tinman.gd`, `scarecrow.gd`, `lion.gd`, `toto_companion.gd`):**
  - Added `_stage_party_for_dialogue()` in `Party` so whenever any conversation begins with an NPC (Glinda, Locasta, Wizard of Oz, China Princess, Aunt Em, Uncle Henry, etc.), **all active playable party members** (Dorothy, Toto, Scarecrow, Tin Man, Lion) are automatically arranged in a well-spaced semicircular arc (`4.25m` radius, `28°` spacing) **strictly in front of the NPC's facing direction** (`-global_basis.z`), never behind Glinda or any other NPC.
  - Clamped the Spyro dialogue camera strictly inside the open stage (`<= 46%` of the gap between speaker and listener) with stature-tuned framing (Toto vs Humanoid vs Giant Wizard) so neither the NPC nor any companion can ever stand between the camera and the speaking character.
  - Added `Party.is_dialogue_active()` and paused companion follow-AI across Tin Man, Scarecrow, Lion, and Toto during active dialogue so companions remain attentively posed in their front-facing arc for the entire scene.
- **Canonical Phase Status Tracker (`09 Production/Prototype Progress Log.md`, `Oz Control Room.md`):**
  - Added a top-level **Current Phase Status** banner & cycle table (`P1.0–P12.2` → `P1.3–P12.3` → `P1.4–P12.4` [DONE] → **`P1.5–P12.5` [NEXT]** → `P1.6–P12.6`) so phase status is always unambiguous.

## 2026-11-26 — Post-P12.4 Playtest Polish Pass 3: 2026 Arcane Hourglass, Poppy Single-Switch, All-Level Forward Facing, Universal Gilded Chain, Fixed Menus & Marquee Chapter Select

- **Magical 2026 Loading Hourglass (`systems/level_transition.gd`):** Upgraded `HourglassCanvas` with celestial halo, counter-rotating astrolabe rune ring, emerald-violet glass bulbs, waist vortex, and 24 sparkling falling gold sand grains.
- **Poppy Field Single-Switch Randomized Sleep Lead (`regions/poppy/poppy_road.gd`):** Fixed double-switching by choosing randomly once between Scarecrow or Tin Man (`_flesh_switch_done`).
- **Forward Road Facing & Camera Alignment (`systems/party_manager.gd`, `kalidah_wilds.gd`, `china_country.gd`, `poppy_road.gd`):** Added `Party.face_all_forward(yaw_rad)` so every `+Z` Oz level spawns facing forward down the Yellow Brick Road.
- **Universal Gilded Chain (`player_controller.gd`, `kalidah_wilds.gd`, `china_country.gd`):** Works on 2+ foes (Twin-Tether), 1 foe (Anchor-Shackle on Giant Spider/Witch/Kalidah), and 0 foes (defensive chain sweep).
- **Fixed Menu Sizes & Ping-Pong Marquee Chapter Select (`shop_menu.gd`, `grimoire_menu.gd`, `marquee_button.gd`, `title_screen.gd`, `pause_menu.gd`):** Locked Boutique & Grimoire dimensions and added smooth right-to-left ↔ left-to-right ping-pong marquee labels with horizontal scrolling disabled.

## 2026-11-26 — Neon Playtest Polish Pass: Nano Banana Pro Icons, Multi-Whimsy 2× Strike, PS5/Xbox/Switch Gamepad Support, Whip Ownership/Visibility Rule, Title Resume, Zero-Duplicate F/C Kits, 4-Way Humanized Sprint, Expanded Chapters & P1.5–P12.5 Master Plan

- **Installed 9 User-Generated Nano Banana Pro Icons (`assets/art/icons/`):** Replaced `dorothy_heels`, `dorothy_slippers`, `dorothy_fishnets`, `dorothy_thong_lingerie`, `arm_heel_click` and added companion superpower medallions `arm_scarecrow`, `arm_tinman`, `arm_lion`, and `arm_toto` wired into `ui/widgets/armament_dock.gd`.
- **Multi-Whimsy 2× Strike Bonus (`systems/whimsy.gd`):** Collecting `>= 2` whimsies in a single strike (`Lace Whip`, `Harvest Gust`, `Magnetic Gear-Pull`) now awards **2× points** with a golden HUD toast & world popup.
- **Full PS5 DualSense / Xbox Series / Nintendo Switch Pro Gamepad Support (`systems/locomotion_util.gd`, `systems/party_manager.gd`, `player_controller.gd`, `scarecrow.gd`, `tinman.gd`, `lion.gd`):** Mapped Left Stick (360° move), Right Stick (360° camera), L3 (Sprint), South (Jump/Blink), West (`F` Combat), East (`E` Interact), North/R2 (`C` Superpower), L1/R1 (`Z`/`X` cycle), D-Pad L/R (Lead Swap), D-Pad Up/Down (Shop/Grimoire), Start (Pause), and Select (Green Spectacles).
- **Dorothy's Whip Visibility & Ownership Rule (`dorothy_visual.gd`, `player_controller.gd`):** `WhipInHand` is hidden by default and only appears in Dorothy's hand when she **owns `Lace Whip Mastery` from the Boutique AND has selected Slot 1 (`Lace Whip`) via `Z`/`X`**.
- **Dialogue Overlap Fix, All 9 Chapters in Pause Select & Title Screen Live Resume (`dialogue_ui.gd`, `pause_menu.gd`, `title_screen.gd`, `save_manager.gd`):** DialogueUI now strictly suppresses itself on the Title Screen and whenever Pause, Settings, Shop, or Grimoire is open. Returning to Title snapshots `SaveManager.snapshot_live_resume()` and displays **`▶ RESUME CURRENT GAME`** on the Title Screen. Added all 9 acts to `PauseMenu.CHAPTERS`.
- **Deduplicated `F` vs `C` Superpowers (`scarecrow.gd`, `tinman.gd`, `armament_dock.gd`):** Removed `Murder of Crows` from Scarecrow's `C` slots (replaced with `Patchwork Tether`) and `Timber Shockwave` from Tin Man's `C` slots (replaced with `Magnetic Gear-Pull`), reserving each character's signature combat verb strictly for `F`.
- **4-Way Double-Tap Sprint & Humanized 2026 Running Biomechanics (`locomotion_util.gd`, `dorothy_visual.gd`):** Enabled double-tap sprint across Up, Down, Left, and Right (`↑↑`/`↓↓`/`←←`/`→→` & `WASD`) and refined running biomechanics with natural spine counter-rotation, double-frequency center-of-mass float, asymmetric knee drive, and compact athletic elbow pump.
- **Expanded `Kalidah Wilds` (`L3a`) & `Dainty China Country` (`L6a`):** Lengthened both maps (`±104–108m`), increased encounters (4 × 85 HP Kalidah Beasts, 4 Fighting Oaks, 160 HP Giant Forest Spider), and expanded whimsies to 10+ per chapter with clustered multi-whimsy pairs.
- **Obsidian Planning & Missing Art Prompts:** Authored [[Gemini 4 Carbon - P1.5 to P12.5 Master Plan]] (2022 → 2026 visual/shader/lighting leap + optional OpenXR VR roadmap) and [[Missing Loading Screens, Portraits & Bestiary Prompts]] (6 missing Nano Banana Pro prompts).

## 2026-11-26 — Gemini 4 Carbon `P1.4 → P12.4` Master Iteration: Viseme Lip-Sync + ElevenLabs Hook, Zero-Occlusion Dialogue Camera, All-Party `Z`/`X`/`C` Kits, `↑↑` Sprint, 2 New Book Levels (`Kalidah Wilds` & `Dainty China Country`), Victorian Silk Balloon & 2026 Plaques

- **Bespoke Painted Boutique & Ability Icons + Obsidian Prompt Library (`assets/art/icons/shop/*`, `ui/widgets/shop_item_icon.gd`, `10 Prompt Libraries/Image Generation/Couture Footwear, Hosiery & Ability Icons Prompts.md`):**
  - Replaced placeholder stars on new Boutique items (`dorothy_heels`, `dorothy_slippers`, `dorothy_fishnets`, `dorothy_thong_lingerie`) and Dorothy's new `Silver Heel-Click` (`arm_heel_click.png`) with bespoke painted gothic-couture icons and documented all prompts in [[Couture Footwear, Hosiery & Ability Icons Prompts]].
- **Phoneme/Viseme Mouth Sync ("Oos" & "Ahs") + ElevenLabs Voice Hook + Zero-Occlusion Dialogue Camera (`systems/world_kit.gd`, `systems/dialogue_ui.gd`, `systems/party_manager.gd`, `dorothy_visual.gd`, `scarecrow_visual.gd`, `tinman_visual.gd`, `lion_visual.gd`):**
  - Built articulated 3D `MouthRig` (`UpperLip`, `LowerLip`, `MouthCavity`, `TeethHint` / hinged jaw) across Dorothy, Scarecrow, Tin Man, Lion, and all story NPCs (`WorldKit._build_npc_face`), driven at 60 FPS by real-time digraph/vowel phoneme mapping (`AH`, `OO`, `EE`, `MID`, `Closed`) synced to spoken dialogue.
  - Added `ElevenLabsVoicePlayer` in `dialogue_ui.gd` that automatically plays drop-in ElevenLabs voice-clone clips at `res://assets/audio/voices/<speaker_slug>/<md5_10>.ogg|.mp3|.wav` before falling back to OS TTS.
  - Upgraded `Party.enter_dialogue_shot()` to part all non-speaking/non-listening party members `±2.65m` outside the camera-to-speaker corridor so companions (e.g. Tin Man) never block the talking character, and fixed Lion's `calm_and_join()` in `glinda_court.gd` so he follows the party in Quadling Country.
- **Dorothy's `Silver Heel-Click` (`C` × 3), Cut-Crystal `Hypnotic Perfume`, & All-Party `Z`/`X`/`C` Superpowers (`armament_dock.gd`, `play_hud.gd`, `player_controller.gd`, `scarecrow.gd`, `tinman.gd`, `lion.gd`, `toto_companion.gd`, `combat_fx.gd`, `glinda_court.gd`):**
  - Added `Silver Heel-Click` to Dorothy's `Z`/`X`-toggleable `C` controls in every Oz level and wired Glinda's Road Home pad (`glinda_court.gd`) so clicking **`C` 3 times** taps her Silver Heels in a starlight burst to return to Kansas.
  - Added a sculpted 3D Cut-Crystal `PerfumeAtomizer` in Dorothy's left hand with a directional spray cone and billowing rose-amethyst mist vortex (`CombatFx.perfume_cloud`).
  - Wired full 4-ability `Z`/`X`/`C` superpower kits for **Scarecrow**, **Tin Woodman**, **Cowardly Lion**, and **Toto**, dynamically updating `ArmamentDock` whenever the Lead changes (`1–5` / `Tab`).
- **Double-Tap Up Arrow (`↑↑`) Athletic Sprint & Anti-Stuck Obstacle Steering (`locomotion_util.gd`, `puppet_munchkin.gd`, all character visuals):**
  - Added `340ms` double-tap `Up Arrow` / `W` running trigger with distinct athletic sprint / rotary feline & terrier bounding gallop biomechanics across all 5 characters, plus 3-whisker cottage avoidance and 8-ray radial stall recovery (`460ms`) so neither players nor Rogue Munchkins get wedged on buildings.
- **West Castle Debugger Break Fix & Progressive 3-Stage Siege (`combat_fx.gd`, `winged_monkey.gd`, `west_castle.gd`):**
  - Added missing `CombatFx.hit_sparks()` (resolving the runtime debugger break when Winged Monkeys dived) and staged Winkie Keep into a peaceful south road spawn (`z=+58`) followed by 3 progressive waves (`Vanguard` → `Courtyard Sky-Stalkers` → `Inner Sanctum Witch`).
- **Victorian 16-Gore Silk Hot-Air Balloon & 2026 Smoked-Glass World Plaques (`world_kit.gd`, `homecoming.gd`, `wizard_tower.gd`, `west_castle.gd`, `poppy_road.gd`):**
  - Built `WorldKit.build_hot_air_balloon()` (fluted 16-gore silk envelope, meridian bands, scalloped bunting & tassels, 12 rigging cables, twin copper burners with flame glow, woven wicker gondola & 6 sandbags), moored in Emerald City (`wizard_tower.gd`) and drifting in monochrome over Kansas (`homecoming.gd`).
  - Upgraded `WorldKit.make_world_badge()` to a depth-free 2026 smoked-obsidian & gold-rim floating pill plaque (`no_depth_test = true`, tight proximity fade), permanently eliminating wall-sliced labels like `"Exit Chicker"`.
- **Two New 24-Chapter Book-Faithful Levels (`regions/wilds/kalidah_wilds.*`, `regions/south/china_country.*`, `title_screen.gd`):**
  - **`L3a · The Kalidah Wilds & Great Chasms` (Ch. VII):** Interactive Spyro-camera chasm counsel, Lion's Courage Leap over the First Chasm, 2 sculpted 3D **Kalidah Beasts** (bear bodies + sabre-tiger heads), and Tin Man's Towering Pine chop that topples `90°` across the Second Chasm into a solid walkable bridge.
  - **`L6a · Fighting Trees & Dainty China Country` (Ch. XVIII–XXI):** Fighting Trees Orchard, gleaming white-and-cobalt glazed **Dainty China Country** with miniature Delft teapot cottages & interactive **China Princess** dialogue, and the **Giant 8-Legged Forest Spider** boss crowning the Lion King of Beasts.
- **Verification:** All 5 Godot 4.8 headless simulation suites (`smoke_check`, `kansas_sim`, `play_sim`, `act34_sim`, `retail_p3_sim`) verified `exit 0` with zero script errors across all 9 playable campaign scenes.

## 2026-11-26 — Neon Pre-Carbon Iteration: Couture Footwear/Hosiery, Sculpted 3D Whip, Vase Shattering Synergy, Spyro Dialogue Camera, Winged Monkeys & Marshals

- **Boutique Footwear & Hosiery Layering (`systems/save_manager.gd`, `ui/shop_menu.gd`, `actors/dorothy/dorothy_visual.gd`):**
  - Added selectable **Silver Enchanted Slippers**, **Silver Stiletto Heels**, **Velvet Lace Fishnets**, and **Crimson Thong & Fishnets** (`+20% Allure`) in Dorothy's Boutique as independent layered slots (`equipped_footwear`, `equipped_hosiery`) that preview live on the 3D turntable and persist across all levels alongside any dress.
- **2026 Sculpted Continuous 3D Held Whip & Whip-Crack Choreography (`dorothy_visual.gd`, `combat_fx.gd`, `player_controller.gd`):**
  - Replaced the disconnected whip capsules with a continuous 26-segment `SurfaceTool` braided bullwhip hanging naturally from Dorothy's right hand (velvet-and-brass grip, rose pommel, bolster knot, smooth tapered catenary lash, glowing ruby tip).
  - Upgraded Dorothy's whip-crack animation to a 2-stage athletic coil-and-snap (`dorothy_visual.gd`) and replaced the static cylinder with a 12-segment animated sinusoidal S-wave whip lash + supersonic white-gold crack ring & ruby spark shower (`combat_fx.gd`).
- **Visual 3D Vase Shattering & `C`-Ability Synergy (`destructible_prop.gd`, `whimsy.gd`, `combat_fx.gd`, `player_controller.gd`):**
  - Added `CombatFx.shatter_porcelain()` (11 tumbling ballistic 3D porcelain/mint/gold shards) so vases visually shatter on both `F` and destructive `C` attacks (`Lace Whip`, `Gilded Chain`), which also smash-collect nearby whimsies.
  - Non-destructive enchantment `C` abilities (`Hypnotic Perfume`, `Silk Bindings`) enchant nearby vases and whimsies with a rose-amethyst aura (`"♥ PERFUMED · 2× REWARD!"`) so shattering or collecting them afterward awards **2× Desire Fragments / Whimsy points**.
- **Spyro: Year of the Dragon-Style Cinematic Dialogue Camera (`party_manager.gd`, `dialogue_ui.gd`, `farmyard.gd`, `landing_square.gd`, `wizard_tower.gd`, `glinda_court.gd`, `homecoming.gd`):**
  - Added `Party.enter_dialogue_shot()` / `exit_dialogue_shot()` with consistent 180° axis shot/reverse-shot framing, `44°` cinematic FOV, gentle breathing sway, auto-facing, and animated 44px top/bottom cinema letterbox bars across all 5 major story conversations.
- **Winged Monkeys & Lollipop Guild Marshals in L4 Winkie Castle (`actors/enemies/winged_monkey.gd`, `regions/winkie/west_castle.gd`):**
  - Built the **Winged Monkey (Sky-Stalker)** enemy from the concept sheet (articulated flapping bat-wings, spiked brass pauldrons, amber eyes, swooping dive-bomb AI) and spawned **3 Winged Monkeys + 2 Armored Lollipop Guild Marshals** guarding the Wicked Witch of the West's courtyard.
- **Obsidian Carbon Pre-Planning (`09 Production/Gemini 4 Carbon - P1.4 to P12.4 Master Plan.md`):**
  - Cataloged all 6 newly uploaded Boss/Creature/Throne concept sheets and added explicit new-level recommendations (`L3a Kalidah Wilds`, `L6a Fighting Trees & Dainty China Country`) for Gemini 4 Carbon's `P1.4 → P12.4` pass.
- **Verification:** All 5 Godot 4.8 headless simulation suites (`smoke_check`, `kansas_sim`, `play_sim`, `act34_sim`, `retail_p3_sim`) verified `exit 0` with zero script errors.

## 2026-11-25 — Interactive Back-and-Forth Dialogue Overhaul & Book-Length Runtime Blueprint (3.5–4.5 Hours)

- **Game-Wide Interactive Back-and-Forth Conversations (`farmyard.gd`, `landing_square.gd`, `wizard_tower.gd`, `glinda_court.gd`, `homecoming.gd`):**
  - Eliminated all one-sided NPC monologues across all 7 Acts so every story exchange alternates naturally between speakers (dynamically swapping portrait medallions and nameplates on every turn):
    - **L1 Kansas:** Aunt Em ↔ Dorothy porch exchange & Uncle Henry ↔ Dorothy storm banter.
    - **L2 Munchkinland:** Locasta ↔ Dorothy full 8-line back-and-forth (replacing 8 consecutive Locasta lines).
    - **L5 Emerald City:** OZ (projection) ↔ Dorothy ↔ Scarecrow ↔ Tin Man ↔ Lion throne-room audience.
    - **L6 Quadling Country:** Glinda ↔ Dorothy ↔ Scarecrow ↔ Tin Man ↔ Lion heartfelt farewell & Silver Shoes reveal.
    - **L7 Kansas Homecoming:** Aunt Em ↔ Dorothy ↔ Toto joyful porch reunion.
- **Book-Length Runtime & Pacing Blueprint (`09 Production/Book-Length Runtime & Pacing Blueprint.md`, `09 Production/Gemini 4 Carbon - P1.4 to P12.4 Master Plan.md`):**
  - Authored a full **24-chapter Baum (1900) → 7-Act runtime blueprint** targeting **~3.5 to 4.5 hours (240–300 min)** to match thoroughly reading *The Wonderful Wizard of Oz* cover-to-cover, detailing per-act minute budgets, anti-filler design pillars, multi-terrace landmarks (Kalidah Chasm, Fighting Trees Orchard, Dainty China Country, Balloon Launch), and 5-character swapping puzzles for Gemini 4 Carbon.
- **Verification:** All 5 Godot 4.8 headless simulation suites (`smoke_check`, `kansas_sim`, `play_sim`, `act34_sim`, `retail_p3_sim`) verified `exit 0` with zero script errors.

## 2026-11-25 — Post-P12.3 Playtest Polish Pass 2 & Gemini 4 Carbon `P1.4 → P12.4` Master Plan

- **Low-Angle 360° Camera Allowance (`systems/party_manager.gd`, `actors/dorothy/kansas_controller.gd`, `tools/retail_p3_sim.gd`):**
  - Expanded upward pitch ceiling to `17.5°` with tighter floor clearance (`0.18m`) and `CAM_MIN_LEN = 2.3m`, allowing low dramatic upward hero angles while strictly preventing the camera from ever dipping beneath the floor.
- **Living Tree Anti-Stuck Fix (`actors/enemies/living_tree.gd`):**
  - Widened solid trunk collider (`radius = 1.08m`, `height = 4.6m`), added per-frame anti-embed pushout for all party members (`< 1.38m -> 1.44m`), and added fallen-log clearance pushout on death so players can never get trapped inside apple-throwing trees.
- **Poppy Field Rescue, Solid Wind Fountain & Cart-Lion Separation (`regions/poppy/poppy_road.gd`):**
  - Replaced the flat walk-through cyan `ClearAir` orb with a solid `StaticBody3D` sculpted alabaster & gold Crystal Wind-Fountain Pedestal with orbiting wind-rings (collider toggles cleanly with visibility).
  - Enforced `2.65–2.95m` solid separation between the Mice Cart and the sleeping Lion in `_tick_haul` so the cart never rolls over or clips through him.
  - Replaced the jerky wake-up snap for Dorothy and the Lion with smooth stand-up & animated walk-to-meadow choreography (`_waking_dorothy` / `_waking_lion` + `set_locomotion`).
- **Settings Menu Contrast Fix (`ui/theme/oz_theme_factory.gd`):**
  - Added a dedicated dark smoked-velvet `pressed` StyleBox and bright ivory `font_pressed_color` for `CheckButton`, eliminating the unreadable light-on-light contrast on toggled-ON options such as *"Combat Hit-Stop & Screen Shake"*.
- **Dorothy's Held 3D Lace Whip & Always-Visible Crack (`actors/dorothy/dorothy_visual.gd`, `actors/dorothy/player_controller.gd`):**
  - Mounted a sculpted 3D `WhipInHand` (engraved brass/velvet hilt, rose pommel, crimson-silk braided lash & glowing ruby tip) directly in Dorothy's right hand across Oz scenes, and ensured pressing `C` (Lace Whip) always fires a visible `CombatFx.whip_lash` + ruby flash + `"✦ CRACK!"` even when no enemy is in range.
- **Solid World Props (`systems/world_kit.gd`):**
  - Added Layer-1 `StaticBody3D` colliders to Emerald City Fountains (`radius = 2.45m`), Grand Portal Arch pillars (`radius = 0.48m`), Wooden Signposts, Gnarled Trees, and Street Lanterns.
- **Gemini 4 Carbon `P1.4 → P12.4` Master Plan (`09 Production/Gemini 4 Carbon - P1.4 to P12.4 Master Plan.md`):**
  - Authored the full 12-phase expansion blueprint for **15-minute-per-act pacing** (expanded multi-terrace geography, side-quests, & bespoke sub-activities across L1–L7) and **beautified `Z`/`X`/`C` superpower kits** for all 5 playable characters (Dorothy, Scarecrow, Tin Man, Lion, Toto).
- **Verification:** All 5 Godot 4.8 headless simulation suites (`smoke_check`, `kansas_sim`, `play_sim`, `act34_sim`, `retail_p3_sim`) verified `exit 0` with zero script errors.

## 2026-11-23 — Phase P5: Universal Jump, Solid Dais Platforms, Sealed Emerald Double Doors, Volumetric Oz Projection, Unified L7 Kansas & Label3D Sweep

- **Universal `Space` Jump + Low-Curb Step & Solid Platforms (`locomotion_util.gd`, `player_controller.gd`, `scarecrow.gd`, `tinman.gd`, `lion.gd`, `toto_companion.gd`, `glinda_court.gd`, `world_kit.gd`):**
  - Lowered `Locomotion.try_step` foot probe to `y = 0.025m` and added real vertical `Space` jumping (`velocity.y = 7.2–7.6`) across all 5 playable characters.
  - Added full `StaticBody3D` + `CylinderShape3D` colliders to Glinda's Pavilion marble dais (`top y = 0.11m`, Glinda at `y = 0.12m`) and made `YellowBrickRoad` strips flush (`top y = 0.03m`) so feet always rest cleanly on top of every surface.
- **Emerald Palace Sealed Double Doors & Volumetric Oz Projection (`wizard_tower.gd`, `world_kit.gd`):**
  - Added `WorldKit.build_palace_double_doors()` creating full-width `10.0m × 7.5m` ornate hinged Emerald & Gold Double Doors (and outer Emerald City double gates) with full-span colliders so players must press `E` to swing them open `105°` inward.
  - Added custom Fresnel rim-glow + horizontal scanlines spatial shader (`WorldKit.make_hologram_material`) and rebuilt `WorldKit.build_oz_projection_head()` into a multi-plane chiseled titan visage with scowling brow arches, deep orbital cavities, blazing golden-amber eyes, sweeping mustache wings, hinged rune jaw, rear 16-ray sunburst mandorla & rotating astrolabe strictly behind the head, and flanking brass projector pylons.
  - Added `_projection_dismissed` lock so once Oz's projection collapses at `Beat.CURTAIN`, `_pulse_projection` never restores it.
- **L7 Kansas Homecoming Unified with L1 Kansas (`homecoming.gd`):**
  - Upgraded Aunt Em (`build_kansas_farmer(aunt_em, true)`), added interactive Uncle Henry (`build_kansas_farmer(uncle_henry, false)`), removed the static sphere Toto stub so playable 3D Toto accompanies Dorothy, and added dressed Gale Farmhouse, Barn, 3D Clothesline, Lattice Windmill, swaying B&W prairie grass, and collidable horizon hills.
- **Game-Wide `Label3D` Sweep (`wizard_tower.gd`, `west_castle.gd`, `poppy_road.gd`, `glinda_court.gd`, `farmyard.gd`, `homecoming.gd`):**
  - Removed all remaining floating sky titles and raw white labels, replacing them with Tier-1 wooden signposts, Tier-2 architectural crests, and Tier-3 styled world badges.
- **Verification:** `SMOKE_OK`, `KANSAS_OK`, `PLAY_OK` (`BLINK dist=1.70`, `TIN_PATH_OK`, `TAB_CYCLE_OK`), `ACT34_OK` (`ACT5_OK`, `ACT6_OK`, `ACT7_OK`) — all exited 0 with zero script errors.

## 2026-11-23 — Phase P4: Toto Controls, WYSIWYG Ground/Hills, All-Party Sprint, Natural Hill Climbing, Wizard Tower & Glinda's Court Overhaul

- **Toto Controls, All-Party Smooth Sprint & Natural Hill/Stair Climbing (`toto_companion.gd`, `locomotion_util.gd`, `player_controller.gd`, `scarecrow.gd`, `lion.gd`, `tinman.gd`):**
  - Fixed Toto arrow-key/WASD locomotion (switched from non-existent `camera_relative_move` call to `Input.get_vector` + `Party.camera_basis_node()` + `Locomotion.steer`).
  - Replaced Dorothy's instant single-frame teleport skip with a smooth high-speed `Space` sprint burst + continuous `1.8×` running mode, and added `Space` sprinting across **all 5 playable characters** (Dorothy, Scarecrow, Tin Man, Lion, Toto).
  - Removed the `25 m/s` forward teleport on smooth slopes in `Locomotion.try_step()` so hills are climbed naturally at normal walking speed and vertical stairs step rhythmically.
  - Added anti-oblivion failsafe floor recovery (`y < -3.5`) across all 5 party controllers.
- **WYSIWYG Collidable Borders, Emerald Skyline & Oil Can (`world_kit.gd`, `landing_square.gd`):**
  - Made `WorldKit.add_ground_apron()` and `WorldKit.add_horizon_hills()` full `StaticBody3D` collidable geometry and expanded Munchkinland's primary floor (`220×360`) so zero invisible border ledges exist.
  - Removed the legacy floating dark sphere + invisible `8×4×8` blocker (`_spawn_west_omen`).
  - Moved `WorldKit.add_emerald_skyline` ahead down the Yellow Brick Road (`Vector3(0, 0, 195)`) so players walk **toward** the Emerald City towers.
  - Fixed signpost back-face arrow orientation (`⬅  %s  ✦` vs `✦  %s  ➔`) and added a hammered-brass arrowhead cap on the 3D wooden pointer tip.
  - Upgraded Tin Man's Oil Can to `WorldKit.build_oil_can_visual()` (domed brass & copper oiler on a stone plinth).
- **L3 Poppy Field Smooth Rescue & Styled Badges (`poppy_road.gd`):**
  - Replaced instant Dorothy teleport on Clear Air with a smooth 2-second cooperative carry-out tween into `SafeMeadow`, and upgraded Mice Cart & Clear Air labels to styled Tier-3 `WorldKit.make_world_badge()` plaques.
- **L5 Emerald City / Wizard's Palace & L6 Glinda's Court Overhaul (`wizard_tower.gd`, `glinda_court.gd`, `world_kit.gd`):**
  - Crowned the Wizard's Palace with `WorldKit.build_emerald_palace_facade()` matching Munchkinland's crystalline spires; replaced the flat green circle Oz face with `WorldKit.build_oz_projection_head()` (towering 3D emerald-plasma visage, furrowed brow, blazing amber eyes, articulated rune-jaw & flame-shard beard, rotating brass-emerald astrolabe halo rings) and `WorldKit.build_humbug_wizard()`.
  - Transformed Glinda's Court with sculpted 24-segment `WorldKit.build_glinda_visual()` and `WorldKit.dress_glinda_court()` (8-column Alabaster & Rose-Gold Temple Rotunda, chandelier, Ruby-Filigree Throne, mirror-water Reflecting Pools with 3D lotus blossoms, wind-swaying rose trees, swaying meadow grass, and Silver-Shoe Compass Rose Altar).
- **Verification:** `SMOKE_OK`, `KANSAS_OK`, `PLAY_OK` (`BLINK dist=2.27`, `TIN_PATH_OK`, `TAB_CYCLE_OK`), `ACT34_OK` (`ACT5_OK`, `ACT6_OK`, `ACT7_OK`) — all exited 0 with zero script errors.

## 2026-11-23 — Phase P3: Horizon Continuity, Sculpted Lion & Crows, 4-Wall Interiors, Signage Style Guide, Playable Toto, Poppy Carpet & Kansas Overhaul

- **Style Guide & Centered UI Shell (`08 Technical/Typography & Signpost Style Guide.md`, `ui/shell/pause_menu.gd`, `ui/shell/settings_menu.gd`):**
  - Authored [[Typography & Signpost Style Guide]] defining the 3-tier diegetic signage system (flush engraved arrow signposts, wrought-iron & walnut architectural building crests, and dark-velvet/gold world badges).
  - Fixed `SettingsMenu` bottom-right offset by wrapping both Pause and Settings cards in a full-viewport `CenterContainer` (with `"← Back to Pause Menu"` + `Esc` return).
- **Munchkinland Edges, Lion Anatomy, Crows & Enclosed Interiors (`world_kit.gd`, `lion_visual.gd`, `scarecrow_visual.gd`, `tinman_visual.gd`, `combat_fx.gd`, `landing_square.gd`):**
  - Added continuous horizon ground apron (`add_ground_apron`) + tighter outer hill skirts so zero sky-void drop-offs appear at Munchkinland's edges.
  - Rebuilt Cowardly Lion with horizontal organic feline anatomy (chest ribcage, lumbar waist, rounded haunches, 2-tier 18-tuft mane, articulated jaw, 3-toed paws, S-tail) and replaced the blocky green hedge den with `WorldKit.build_lion_sanctuary()` (mossy boulders, twisted-root arch, swaying ferns, lantern-berries).
  - Upgraded Scarecrow & Tin Man with articulated joint cuffs/ball-joints, brass buttons, and glowing clockwork heart jewel; upgraded `CombatFx.crow_storm()` to 9 sculpted 3D crows with continuous 4-cycle flapping 2-segment wings & fanned tails.
  - Closed the 4th front wall (`+Z`) + ceiling slab + ornate interior Exit Doorway in `WorldKit.build_rich_interior()`.
  - Upgraded YBR directional signposts (text flush on both faces of the wooden plank, zero floating text above) and building signs (`make_building_crest_sign`).
- **Playable Toto (`Tab` / Key `5`) + `F` BARK (`toto_companion.gd`, `party_manager.gd`, `play_hud.gd`, `combat_fx.gd`):**
  - Promoted `TotoCompanion` to a playable `CharacterBody3D` Lead (`Party.ID_TOTO`, Slot `5 Toto` in `PlayHUD`) with **`F` BARK** (`CombatFx.bark_wave()` sonic startle/fear ring + scent trail).
- **Winkie Castle Cistern & Witch Melt (`west_castle.gd`, `west_witch_boss.gd`, `world_kit.gd`, `combat_fx.gd`):**
  - Replaced flat cistern box + neon stick with `WorldKit.build_water_cistern()` (octagonal carved stone & copper well, iron arch, chain & wooden bucket, puddles).
  - Choreographed `CombatFx.water_splash_and_melt()` (water splash arc, billowing steam/smoke plumes, spiraling melt into a persistent obsidian-crimson puddle with her pointed gothic hat left behind).
- **L3 Deadly Poppy Field (`poppy_road.gd`, `world_kit.gd`, `dorothy_visual.gd`, `player_controller.gd`, `lion.gd`):**
  - Upgraded `WorldKit.build_poppy_beds()` to hardware-instanced `MultiMeshInstance3D` rendering **2,400+ swaying scarlet poppies**.
  - Added progressive drowsiness dialogue (`35%` Dorothy sleepy line, `65%` Lion yawn), realistic **lying-down sleeping poses** (`set_sleeping`) + rising `"Z · z"` slumber particles, smooth Lead-transition toast, and parabolic lift-and-place loading onto the **top center of the Mice Cart flatbed** (zero wheel clipping).
- **L1 Kansas Farmyard Deep Overhaul (`farmyard.gd`, `world_kit.gd`):**
  - Fixed Farmhouse interior collider trap & waist-clipping (disables exterior collider while inside, enclosed 4-wall monochrome prairie interiors with clear center foyer).
  - Replaced floating grey rectangles with `WorldKit.build_clothesline()` (cedar T-posts, sagging hemp rope, clothespins, hanging shirts/sheets), replaced neon sticks with `WorldKit.build_prairie_lantern_marker()`, sculpted woven wicker `build_wicker_basket()`, 4-leg `build_lattice_windmill()`, articulated `build_kansas_farmer()` for Aunt Em & Uncle Henry, and rolling grey prairie horizon hills.
- **Verification:** `SMOKE_OK`, `KANSAS_OK`, `PLAY_OK`, `ACT34_OK` (`ACT5_OK`, `ACT6_OK`, `ACT7_OK`) — all exited 0 with zero script errors.

## 2026-11-23 — Phase P2: World Polish, Combat Choreography, Interiors, Toto L1–L7 & Whimsy Boons

- **Horizon, Hills & Foliage (`oz/systems/world_kit.gd`, `oz/regions/munchkinland/landing_square.gd`):**
  - Removed the giant mint-green `EmeraldSpeck` rectangle, tilted `EastCrook` monolith, and `WinkieHaze` slab; replaced with a distant crystalline **Emerald City skyline** (`add_emerald_skyline`).
  - Pushed decorative horizon hills strictly outside playable bounds and added **walkable, collidable meadow hills** (`add_walkable_meadow_hills` with matching `StaticBody3D` + `SphereShape3D`) so characters climb hills instead of sinking/swimming through them.
  - Replaced random ground pegs with swaying multi-blade **grass tufts & wildflowers** outside the YBR corridor (`absf(x) > 4.2`), driven by a custom wind + character-rustle vertex shader (`make_wind_grass_material`, updated live via `PlayHUD`), plus wind-sway shader on tree canopies (`make_leaf_wind_material`).
  - Replaced giant floating billboards (`"The road goes on."`, Locasta head text, duplicate interior labels) with crooked 3D **wooden signposts** (`make_wooden_signpost`) and distance-culled `Label3D`s.
- **Characters, Locomotion & Combat Choreography:**
  - **Dorothy (`dorothy_visual.gd`, `player_controller.gd`, `silver_shoes.gd`):** Added diamond-lattice **fishnet stockings** shader (`make_fishnet_material`), sculpted **high-heeled silver stilettos**, smoother 24-segment curves, multi-joint walk/run/idle breathing, `E` interact gesture, choreographed high-heel roundhouse/snap kick (`play_kick()` + `CombatFx.kick_arc` — removing rigid root bobbing), and a 3-ring starlight vortex on Silver Shoes pickup.
  - **Wicked Witch of the West (`west_castle.gd`, `world_kit.gd`):** Replaced the 3-primitive red triangle with a Baum-canon silhouette (pale gaunt face, black eye-patch, single glowing eye, obsidian & crimson velvet corset gown, gothic witch hat, iron umbrella-staff) and upgraded castle braziers to ornate iron lanterns.
  - **Companions (`scarecrow_visual.gd`, `lion_visual.gd`, `scarecrow.gd`, `lion.gd`, `combat_fx.gd`):** Centered **Scarecrow** inside a lush cornfield (`Vector3(4.5, 0.08, 28.0)`); added `play_caw()` + 8 articulated 3D flapping crows (`CombatFx.crow_storm`), `play_roar()` (rearing up on hind legs) + golden sonic shockwave (`CombatFx.roar_shockwave`), and idle breathing.
  - **Toto Across All Levels (`actors/companions/toto_companion.gd`, `kansas/toto.gd`, `ui/play_hud.gd`):** Sculpted 3D Cairn Terrier visual shared between Kansas and L2–L7, auto-spawned by `PlayHUD` to trot alongside Dorothy throughout Oz.
- **Interiors, Poppy Field & Whimsy Intrinsic Value:**
  - **Interiors (`WorldKit.build_rich_interior`):** Furnished `DebtCottage` and cottages with planked floors, parlor rug, wainscoting, rafters, hanging candelabrum, brick fireplace with 3D fire, stocked bookshelves, desk/ledgers, and framed wall plaques.
  - **L3 Deadly Poppy Field (`poppy_road.gd`):** Replaced flat red boxes with swaying 3D scarlet poppy flower beds (`build_poppy_beds`) and a carved wooden **Mice Cart** with spoked wheels & 6 harnessed 3D field mice (`build_mice_cart_visual`).
  - **Whimsy (`systems/whimsy.gd`, `landing_square.gd`):** Added interactive 3D squash/launch/spin pickup celebrations + `CombatFx` bursts and **Road's Blessing** intrinsic boon tiers (`25` Swift Heels +15% blink, `50` Bonded Courage, `75` Silver Trail) with HUD toast notifications.
- **Verification:** `SMOKE_OK`, `KANSAS_OK`, `PLAY_OK`, `ACT34_OK` (`ACT5_OK`, `ACT6_OK`, `ACT7_OK`) — all exited 0 with zero script errors.

## 2026-11-23 — GUI & Presentation Overhaul (Unlocked & Master Architecture)

- **User:** Unlocked GUI overhaul phase. Current GUI is very rudimentary and basic (looks like a poor Minecraft clone). Must look **2026, modern, & sophisticated**. Provided open-source reference repos in `+ Gaming` (notably *Thrive* in Godot).
- **Status:** GUI Phase formally **UNLOCKED** in [[Oz Control Room]] and [[GUI & UX Roadmap]].
- **Planning & Architecture (Gemini 3 Flash):**
  - Analyzed Godot 4.8 project state, test harnesses, current `PlayHUD`, `DialogueUI`, and `LevelTransition`.
  - Confirmed 100% pass on all headless simulation suites (`smoke_check`, `kansas_sim`, `act34_sim`).
  - Outlined 2026 Modern & Sophisticated UI Architecture:
    1. **Design System & Theme Engine**: Procedural vector styling (`StyleBoxFlat`, high-DPI font overrides, dynamic margins, rounded corner geometry, subtle inner borders, drop shadows, and dual-palette system for Oz Warm Storybook vs Kansas Cold Prairie).
    2. **Modern Modular HUD (`ui/play_hud.*`)**: Retains 100% API compatibility (`set_objective`, `set_prompt`, `set_kansas_mode`, `set_party_roster`) while replacing flat `ColorRect`s with responsive widgets (`ObjectiveBanner` with `FINAL STEP` badge, `ContextPrompt` keycap badge, `ControlsStrip` pill, `LeadRoster` character chips, and modern threat radar).
    3. **DialogueUI v2 (`systems/dialogue_ui.gd`)**: Upgraded to a polished storybook frame with speaker badge, typewriter animation, advance indicator, and audio cue hooks.
    4. **In-Game Shell (`ui/shell/`)**: Full Pause menu (Esc toggle with mouse capture release), Settings modal (Volume, Display, A11y, Controls), and Restart Checkpoint.
    5. **Visual & Presentation Upgrades**: Alignment with *Alice: Madness Returns* beauty-and-decay mood and Rockstar-class cinematic camera & HUD restraint.
- **Execution Plan**: Staged execution for Gemini 4 Neon across G1 (Theme & Core HUD), G2 (Dialogue & Shell), and G3 (Polish & Visual integration).
- **Shipped (2026-11-23 — Execution Complete):**
  - `oz/ui/theme/oz_theme_factory.gd` — dual 2026 theme engine (Oz Storybook warm glass/gold vs Kansas Prairie film-noir slate).
  - `oz/ui/widgets/threat_radar.gd` — directional top-HUD threat rail with shape-accessible pips (Marshal diamond vs rogue circle), distance, and live count (retaining hidden `ThreatCompass` contract label for `play_sim`).
  - `oz/ui/play_hud.tscn` & `oz/ui/play_hud.gd` — Objective plaque with `★ FINAL STEP` highlight, `[E]` keycap-parsed Context Prompt pill, Lead Roster + `[F]` Kit Verb chip wired to `Party`, `show_toast` connected to `Party.swap_failed`, sleek Controls pill, auto-styled/relayouted level external labels, and `Fade` contract preserved.
  - `oz/systems/dialogue_ui.gd` — DialogueUI v2 storybook card with raised Speaker Nameplate, 75 cps typewriter reveal, `[E]` continue chip, Oz/Kansas auto-matching, and `set_tts_enabled`.
  - `oz/ui/shell/pause_menu.gd` & `oz/ui/shell/settings_menu.gd` — `Esc` pause shell with objective recap, checkpoint restart, and Settings (Master Volume, Mouse Sensitivity, UI Scale 80–140%, Fullscreen, TTS toggle).
  - `oz/systems/level_transition.gd` — refined vector brass/glass `HourglassCanvas` and storybook chapter title card plaque.
  - **Verification:** `SMOKE_OK`, `KANSAS_OK`, `PLAY_OK`, `ACT34_OK` (`ACT5_OK`, `ACT6_OK`, `ACT7_OK`), `UI_API_SMOKE_OK` — all exited 0 with zero script errors.

## 2026-11-23 — Phase P1: 3D Characters, Rogue Munchkins, Storybook Architecture & Auto-Git Policy

- **Auto-Git Policy:** Created `oz/AGENTS.md` and updated `oz/README_DEV.md` so both `oz` and `obsidian-oz` enforce the [[Auto Git Policy]] (commit + push after verified passes).
- **3D Label Culling & Dialogue Quiet Hours:**
  - `oz/systems/world_kit.gd` (`WorldKit.apply_label3d_culling`) applies `visibility_range_end = 15.0` self-fade and restrained `pixel_size` across all world `Label3D`s so distant signs no longer pile up on the horizon.
  - `oz/ui/play_hud.gd` hides `LeadBar`, `PromptCenter`, and `ControlsPanel` while `DialogueUI` is open so party badges never peek behind the dialogue card.
- **Character & Rogue Munchkin Visual Overhaul:**
  - `oz/actors/enemies/puppet_munchkin.gd` — replaced static capsule/stick primitives with articulated Cabaret-Horror Marionettes (flared waistcoat, brass buttons, ruffled collar, cracked porcelain mask, glowing button eyes, crooked top hat, licorice cane; Marshal gets gilded shako + plume, shoulder epaulettes, breastplate, and halberd) plus procedural walk/telegraph/lunge/confused/feared limb animation.
  - `oz/actors/dorothy/dorothy_visual.gd` — layered gingham skirt with lace petticoat hem, wrap-around waist sash with sculpted back bow & ribbon tails, puffed sleeves, crossed pinafore straps, braided pigtails with bows.
  - `oz/actors/companions/` (`scarecrow_visual.gd`, `tinman_visual.gd`, `lion_visual.gd`) — ragged coat tails/floppy hat/straw bursts, riveted boiler chest/pauldrons/heart-latch/funnel/curved axe, and 10-tuft storm-cloud mane/muzzle/ears.
  - `WorldKit.build_locasta_visual` — layered starlight gown, capelet, silver hair, filigree star crown, and crystal wand.
- **Munchkinland Architecture, Trees, Lanterns & Horizon (`landing_square.gd` + `world_kit.gd`):**
  - Replaced flat box roofs on all cottages and Guild Hall with pitched storybook gable roofs, overhanging eaves, stone plinths, half-timbered beams, glowing paned windows with shutters & flower boxes, front porch awnings, crooked chimneys, and subtle stitch seams.
  - Upgraded border trees to gnarled multi-limb trees, lined the YBR spine with gold curb stones & alternating crooked wrought-iron street lanterns, and ringed the outer border with rolling horizon hills.
- **Verification:** `SMOKE_OK`, `KANSAS_OK`, `PLAY_OK`, `ACT34_OK` (`ACT5_OK`, `ACT6_OK`, `ACT7_OK`) — all exited 0 with zero script errors.

## 2026-11-06 — GUI & UX Roadmap (handoff)

- **User:** Vault must hold a GUI roadmap so a future agent can significantly enhance GUI/UX when polish phase starts.
- **Note:** [[GUI & UX Roadmap]] under `08 Technical` — pillars, current `play_hud` / DialogueUI / LevelTransition APIs, UX debt, phases **G0–G5**, component checklist, per-level acceptance, handoff blurb.
- Linked from [[Oz Control Room]], [[Art & Audio Direction]], [[Milestones & Backlog]], [[Accessibility & Difficulty]], `AGENTS.md`.
- Gate unchanged: do not start chrome work until founder unlocks GUI phase; spine logic first.

## 2026-11-06 — Presentation north star (anti-Minecraft / real 3D)

- **User:** Do not ship looking like a Minecraft knockoff from prototype basics; want a **real 3D game**. Use vault Alice references; Rockstar (RDR / GTA V–VI) as deep craft research.
- **Updates:** [[GUI & UX Roadmap]] Visual north star + **P0–P4** presentation track interleaved with G chrome; anti-targets; Alice + Rockstar craft tables; quality bar; per-level presentation acceptance.
- [[Art & Audio Direction]] pillars + references + UI minimal-chrome note aligned.
- Control Room decision locked. Still **do not execute** presentation rebuild until founder unlocks GUI/visual phase.

## 2026-11-06 — L3 Deadly Poppy Field (book spine insert)

- **User:** Poppy nap is book (Baum ch.VIII–IX), not MGM-only. Want **own level** in proper sequence between Munchkin party and West.
- **Renumber:** L1 Kansas · L2 Munchkin · **L3 Poppy** · L4 West · L5 Emerald · L6 Glinda · L7 Homecoming.
- **Code:** `regions/poppy/poppy_road.*` — sleep meter (flesh), SC/Tin immune, carry Dorothy south, wildcat→Mouse Queen, mice cart haul Lion, YBR south FINAL STEP → West. Whimsy off-scent only.
- **Wiring:** L2 south gate / F10 → Poppy (`_go_poppy_road`); F12 L2 skips to West; Poppy F9/F10 → West.
- Headless: `SMOKE_POPPY_OK` · `POPPY_OK` · `L2_POPPY_WIRED` · `ACT3_POPPY_OK`.

## 2026-11-06 — L5 pad fix · L6 Kansas homecoming finale

- **User:** L5 Road Home pad did nothing (no hourglass / next level). Wanted a return-home scene like L1, balloon-or-book-true mapped; **L6** interactive finale.
- **Book map:** Dorothy does **not** ride the balloon (Wizard's exit). Home = **Silver Shoes** · three heel clicks · prairie landing · Aunt Em. Distant balloon silhouette on L6 = flavor only.
- **L5 fix:** pad live from REVEAL; auto CHOICE on step; tall marker; **E ×3 heels** → `LevelTransition.go_to(homecoming)` (was `play_exit` only). F9 → L6.
- **L6:** `regions/kansas/homecoming.*` — B&W land → Aunt Em → porch FINAL STEP → epilogue sting. F8/F9 skips. Whimsy grey.
- Headless: `SMOKE_L6_OK` · `HOME_OK` · `ACT6_OK` · `GLINDA_PAD_OK`.

## 2026-11-06 — L3 open YBR · Whimsy every level · L5 Glinda

- **User:** Winkie road to Emerald sealed by solid gatehouse block; YBR must always be the path to the next level; whimsy on every level (same pattern, regional variation); develop L5.
- **L3 exit fix:** removed solid `Gatehouse` fill. Open arch = `GatePillarL/R` + `GateArch` lintel; continuous `YellowBrickRoad` / `YellowBrickRoadN` / `YellowBrickRoadGate` through the wall gap; glowing `EmeraldGatePad` at `YBR_EMERALD_GATE (0,0.08,-50)`; `PLAY_BOUND_Z` 56. ROAD_OPEN objective = follow YBR **north** through open arch · E green pad → Emerald (not walk into a building mass).
- **Whimsy autoload** `systems/whimsy.gd` — `setup` / `try_collect` / `prompt_if_near`; palettes `kansas` · candy/munchkin · `winkie` · `emerald` · `glinda`. Wired L1 Kansas, L3 West, L4 Emerald, L5 Glinda (L2 keeps local off-road whimsy; same bounce/giggle/chime/dance pattern). Never story-gated.
- **L5 scaffold:** `regions/quadling/glinda_court.*` — YBR south from Emerald exit → Glinda (Good Witch of the **South**) multi-line counsel (shoes always home) → pink **Road Home** pad FINAL STEP · E → ending sting. F8 skip counsel · F9 ending. L4 curtain/choice/DONE + F9 → Glinda via hourglass.
- Headless: `SMOKE_OK` / `SMOKE_L3_L4_OK` / `SMOKE_L5_OK` · `WEST_YBR_OPEN` / `WEST_OK` / `EMERALD_OK` / `GLINDA_OK` / `ACT34_OK` / `ACT5_OK` · `PLAY_OK`.

## 2026-11-06 — L2 linear YBR geography

- **User correction:** Locasta was wedged in the fallen house; companions sat left/right of spawn (Scarecrow east / Lion NE / Tin west). Request: Locasta **before** the house on a longer approach; **follow the Yellow Brick Road** to find each character in sequence; expand territory as needed.
- **Spine (south = +Z):** spawn `YBR_SPAWN (0,-52)` → Locasta `YBR_LOCASTA (0,-28)` clear of house (~z=-5) → house/Shoes → Scarecrow `(0,28)` → Lion `(0,62)` → Tin `(0,95)` → tree `(0,110)` → marshal `(0,118)` → West gate `YBR_WEST_GATE (0,128)`.
- Bounds `PLAY_BOUND` **72×140**; continuous NS brick strips; cottages/whimsy off-centerline only.
- Locasta counsel + objectives all say “follow the YBR south”; compass OPEN_ROAD points at West gate.
- Headless: `PLACE_OK` (Locasta before house + sequenced z) · `PLAY_OK` · `SMOKE_OK`.

## 2026-11-05

### Flow
- Play order locked: **L1 Kansas farmyard** → **L2 Munchkinland landing** ([[Kansas Farmyard Prologue]]).
- GUI polish deferred until spine is stable (Control Room decision).

### Kansas (L1)
- Beats: basket → Toto → **latch shutter** → **cellar check** → debris storm → large hit → Munchkinland.
- Landmarks: barn, fence ring, clothesline wind, windmill blades, glowing interact markers.
- Cannot fail out of story (debris delays only).
- Headless: `KANSAS_OK` via `tools/kansas_sim.gd`.
- Playtest: **F9** → Munchkinland; **F8** → force storm path.

### Munchkinland (L2)
- Expanded map: hills, road spur, cottage clusters, fence lines (still one scene).
- Combat spine from [[Enemy Roster]] / [[Main Questline]] compressed:
  1. Silver Shoes
  2. Clear landing rogue swarm (kick lesson)
  3. Free Scarecrow → crow-field swarm (CAW confuse)
  4. Calm Lion (trust)
  5. Oil Tin Man
  6. Chop Living Tree (axe armor-break)
  7. Marshal rogue (armored mini)
  8. Open road
- Headless: `PLAY_OK` via `tools/play_sim.gd`.

### Kit verbs (Lead + F) — readable VFX
| Lead | F | Effect |
| --- | --- | --- |
| Dorothy | KICK | Arc + label + knockback/hitstop |
| Scarecrow | CAW | AoE ring + confuse status on puppets |
| Lion | ROAR | Expanding rings + fear flee + knockback |
| Tin Man | AXE | Slash + **armor_break** tag |

Shared FX: `systems/combat_fx.gd`. Enemies chase **current Lead** (Bond).

### Dorothy look (locked)
- Age **18**, M-rated adult presentation (Dylan lock 2026-11-05) — see [[Dorothy & Toto]].
- Full-body procedural mesh: hips, torso, bust silhouette, limbs, pigtails, walk cycle (`actors/dorothy/dorothy_visual.gd`).

### Controls
- Move: arrows primary, WASD secondary.
- Camera: free **360°** yaw (mouse look auto-capture; **RMB+WASD** orbit; **Z/C** orbit).
- Tab / 1–4 Lead when present+unlocked.

### Companions + Lead
- Tab via Party `_unhandled_input`; HUD explains blocks.
- Full-body procedural Scarecrow, Lion, Tin Man.
- Party `reset_party` on landing `_enter_tree`.
- **Follow current Lead**: Dorothy + all bonded friends trail whoever is Leading (not Dorothy-only).

### Playtest polish (v0.4.1)
- Scarecrow moved to east clearing `(10, 0.08, 18.5)` with **SCARECROW** beacon (was wedged at PinkCottage).
- Lion at north road `(0, 0.08, -22)` with orange **LION** posts past the gate.
- Tin Man on **west block terrace** with step ramps + grass; oil can on terrace.
- Label3D signs billboarded (fixes backwards DEBTS / road text).
- Enter/exit cottages with **E** (Pink/Blue/Debt/Guild + new Candy/Mint homes).
- Rogue Munchkin puppets: limbs + head (no snowman silhouette).
- Kansas shadow swim: bias/blur + Ground/player cast_shadow off.
- Headless: `PLACE_OK` · `FOLLOW_OK` · `PLAY_OK` · `KANSAS_OK` · `SMOKE_OK`.
- Scarecrow free is **E at the pole** after shoes + clear landing swarm — not automatic on kill-all. Baked puppets tagged `wave=landing`; empty square auto-advances; HUD explains early E.
- Building enter/exit: keep `_active_interior` while inside so E always exits (fixes Lion stuck after door Area lost). Walls mute while inside; party free members teleport with Lead.
- Companion unlocks (Scarecrow / Lion / oil / Tin) key off **current Lead** position — any bonded Lead can free the next in order.
- Interiors are **large hollow rooms** (~9×7) with furniture + warm lights. Entering hides exterior shell, shows interior fitout, pulls camera in (spring 2.6 / FOV 72) so any Lead can read the room.
- Tin Man unwedged: terrace + oil + Tin at far west `(-32, 1.05, 2)`; BlueCottage relocated to `(-6, 16)`; Mint Home to `(-8, 22)`; west road spur + TIN MAN markers.
- Lion den: open horseshoe thicket at `(6, -24)` — lion peeks from hollow (not buried in a green cube). Orange posts + "a trembling thicket" label.
- Doors: closed **DoorSeal** blocks walk-in; only **E** enters (teleport + interior view). Seal restores on E exit.
- Tin path: **WallWest** moved to x=-48 (was -24 sealing the terrace); east-facing stepped ramp; living tree past Tin at (-38) so FREE_TIN is reachable first.
- **Layout expand (crowding fix):** ground pads out to ~±60; cottages spread far from spawn (Pink 48,40 village edge · Blue −28,30 · Guild −24,−30 · Debt 30,−28 · Candy/Mint far). Scarecrow **east cornfield (44,4)** pole + stalks + approach aisle · Lion 10,−36 · Tin −42 terrace. Clear plaza on enter.
- **Scarecrow not wedged:** moved off PinkCottage; open field east of square with `_build_cornfield` (rows, clearing, west road aisle, low fence).
- **Signposts:** wooden board + painted face + bolts/chain; way markers use 3D chevron aimed at real target (no lying text arrows). Gentle sway.
- **HUD compass** (Kansas-style): 8-way arrow + target label + ahead/left/right/behind + meters; tracks beat target via camera basis.
- **Sticky threat compass:** top-center HUD live-updates nearest live munchkin (arrow · wave · dir · meters · live count). Separate from objective compass.
- **Rogues hunt the Lead:** map-scale `hunt_range` (~120); no freeze-wander outside short notice; faster approach when far; sneak always walks toward Lead.
- **Party fight:** rogues target all unlocked/present bodies via `Party.pick_threat_target` (spread + soft stick). Non-Lead Dorothy/Scarecrow/Lion/Tin auto-engage nearest foe with their kit; Tab still manual Lead.
- **Doors:** walls stay solid inside (no walk-through exit); DoorSeal only; staggered party walk-in/out procession (not pop teleport).
- **Map borders:** solid rails + tree thicket on Kansas and Munchkinland edges (no abyss fall).
- **Tin axe:** arm chop + `CombatFx.axe_arc` swing trail (not torso headbutt flash).
- **Hourglass level transition:** autoload `LevelTransition` — large spinning hourglass ~2s on level enter and on exit/change_scene (Kansas↔Munchkinland, OPEN_ROAD sting). Skipped headless.
- **Witches (book-true):** Locasta (Good North) greets near landing; East witch remains cold-open dead (not a greeter); Wicked West = distant NW omen only until later boss.
- **Locasta first beat:** `MEET_LOCASTA` before Shoes — glowing greeter on the path from spawn, multi-line E dialogue that teaches Shoes / Scarecrow E / Lion / Tin / F kick / West later. Compass points to her until done.
- **Rogue map bounds:** puppets clamp to play half ~56×52 (inside MapBorder); march_from_afar never spawns past rails; always chase Lead (no idle rim); faster far sprint; threat compass ignores/clamps OOB.
- **Auto-git policy:** [[Auto Git Policy]] + AGENTS.md — commit/push oz + vault after verified passes.
- Headless: `LOCASTA_OK` · `BOUNDS_OK` · `HUNT_OK` · `HUNT_BOUNDS_OK` · `PLACE_OK` · `MULTI_TARGET_OK` · `PLAY_OK` · `KANSAS_OK`.

## 2026-11-06

### Act spine L3–L4 (prototype)
- Play order locked in code + [[Regions & Level Flow]] **Prototype spine**:
  - **L1** Kansas → **L2** Munchkinland → **L3** Winkie West castle → **L4** Emerald City Wizard tower
- **Book vs game:** Baum visits Emerald **before** West (commission); vault/prototype put West boss **before** Emerald curtain finale. Documented on Regions note. Optional future short first-Emerald commission on YBR between L2/L3.
- **Not** named "Tower of Oz" — Emerald City / Wizard's palace-tower; approach is **Yellow Brick Road**.

### L3 Winkie · West castle (`regions/winkie/west_castle.*`)
- Dark iron/ember palette, fog, braziers, keep towers — **not** Munchkinland candy.
- Full party starts free (prototype). Court winkie-tint puppets → face **Witch of the West**.
- Boss: hover smoke armor; Tin **axe** (`armor_break`) grounds her; **ruptured cistern water** (E draw → E douse) = **Baum melt** finish (book-true; film bucket is the same undoing).
- F8 force water-ready · F9 / north gate → Emerald.
- Headless: `WEST_OK` · `WEST_PRESENT` · `WEST_WATER_BEAT` via `tools/act34_sim.gd`.

### L4 Emerald City (`regions/emerald_city/wizard_tower.*`)
- YBR strip from approach → green gates → glass spires → throne projection **OZ**.
- Audience multi-line → pull **curtain** → humbug man → road-home stub (Glinda not built).
- F8 skip to audience · F9 done stub.
- Headless: `EMERALD_OK` · `YBR_OK` · `EMERALD_PRESENT`.

### Wiring
- L2 `OPEN_ROAD` spawns south **Yellow Brick Road** gate (E) → West; **F10** West · **F11** Emerald.
- `SMOKE_OK` / `SMOKE_L3_L4_OK` load all four scenes.
- Hourglass `LevelTransition` titles for West / Emerald enter-exit.

### Polish pass (L4 enter + speech + locomotion)
- **Enterable Wizard palace-hall**: gates → approach stairs → glowing palace doors (E) → hollow great hall, columns, throne dais (not a solid exterior box only).
- **Oz projection**: screen + face (eyes/mouth pulse) while mysterious; **body figure** of the humbug appears when curtain is pulled (vault P1 spectacle → P3 man).
- **E audience fix**: dialogue advances inside the hall (was dead because throne radius was too tight after gate teleport).
- **DialogueUI** autoload: on-screen speaker/body panel + OS TTS when available (AI VO path later: clip bank / ElevenLabs / local XTTS into `DialogueUI.speak`).
- **Locasta**: full-ish silhouette (legs, layered robe, bodice, arms, hat brim, wand, aura) — not cone+ball only.
- **Interiors**: title-flavored props (mayor desk/ledger, market counter/shelves, cottage bed/hearth) + plaques — not anonymous junk cubes.
- **Locomotion** autoload: shared step-up (~1.15m) + wall-steer for Dorothy, companions, and rogue munchkins; Tin terrace uses longer shallow stair run.
- **End-gates (Oz-true, no portals)**: L2 south YBR pad E → hourglass West; L3 north Emerald gate E → hourglass Emerald; L4 curtain E → choice E → hourglass sting. Objectives labeled **FINAL STEP**.
- Headless still `SMOKE_OK` / `SMOKE_L3_L4_OK` / `ACT34_OK`.

### Kansas L1 storm + farm rethink
- **Spread objectives:** basket ~barn west path; Toto ~east chicken run; house/Aunt center — no more three E markers in one cluster.
- **Basket:** larger wicker mesh + “Toto's basket” Label3D.
- **Aunt Em** + **Uncle Henry** full-ish B&W figures; Em multi-line porch dialogue (DialogueUI); Henry runs for stock in storm.
- **Cellar clarified:** Em already below; Dorothy too late — not a mystery third E.
- **FINAL STEP (book-true):** glowing farmhouse door E during cyclone → **house lift** ride → white-out hourglass → Munchkinland (not random debris as the only end).
- Distant grey cyclone funnel only — **no Kansas rainbow** (B&W lock + IP: no “Over the Rainbow”).
- Film-only left out: Professor Marvel wagon, Miss Gulch double.
- `kansas_sim` asserts spread distances + house-lift path → `KANSAS_OK`.

### Playability pass (KS layout · L2 YBR · whimsy · L3 melt clarity)
- **Kansas layout:** basket open south yard `(10, 0.05, 24)` — not wedged in a building; Toto east run; expansive prairie pads + map border ~56m; farmhouse/barn/coop **enterable** (E teleport interiors, walls stay solid; storm farmhouse door still wins in `STORM_RUN`).
- **Aunt Em chronology:** lines only **after** Toto is bagged — never “go get Toto” again.
- **L2 after party:** **FINAL STEP** = follow continuous **Yellow Brick Road south** to glowing West gate (pad + tall post + way markers). YBR spine extended to gate; play bounds widened; Locasta greets ~22m **north** on the road (not on top of spawn) with LOCASTA→ markers.
- **Whimsy (optional side fun):** bounce toadstools, giggle blooms, candy chimes, dance ring — **Whimsy** score HUD; not required for story.
- **L3 West defeat (clear path):** F/axe **weaken** only → **GROUNDED — WATER!** → compass → **Cistern** (blue beacon) → **E draw water** → **E douse Witch**. She cannot die by F alone. Lighting brighter (readable dusk, less fog).
- Headless: `SMOKE_OK` / `SMOKE_L3_L4_OK` / `KANSAS_OK` / `ACT34_OK` / `WEST_OK` / `EMERALD_OK`.

## Related

- [[Kansas Farmyard Prologue]]
- [[Agent Token Efficiency]]
- [[Auto Git Policy]]
- [[Prototype Plan]]
- [[Dorothy & Toto]]
- [[Enemy Roster]]
- [[Party Control and the Bond]]
- [[Ozma, Locasta & Glinda]]
- [[Witch of the West]]

### 2026-11-06 — L3 Poppy rescue clarity
- Both flesh stick first pass; Clear Air (1/3) · Mice Cart (2/3) · E Lion haul (3/3)
- oz ship after smoke/act34 OK


---

## 2026-11-23 — Phase P5.5 Hotfixes (Oz Curtain Reveal, Glinda Pools, L1/L7 Kansas Parity & Storm) + Retail Audit & P6–P12 Master Roadmap

### Fixes Shipped (`realdyl/oz`)
1. **Emerald City Theatrical Velvet Curtain & Oscar Diggs Reveal (`world_kit.gd`, `wizard_tower.gd`)**:
   - Replaced stationary red box wall with `WorldKit.build_velvet_curtain()` (gilded brass rod, curtain rings, pleated crimson-velvet `LeftDrape`/`RightDrape` panels, gold hem & tassels).
   - Pressing `E` at the curtain now smoothly parts both velvet drapes (`scale.x -> 0.22`), illuminates a warm golden spotlight, and animates sculpted **Oscar Diggs** (`build_humbug_wizard`, facing `+Z` with spectacles, white moustache, coat, and brass projector console) stepping forward out from behind the curtain.
2. **Glinda's Court Reflecting Pools & Surface Clipping Sweep (`world_kit.gd`)**:
   - Upgraded `dress_glinda_court()` reflecting pools from un-collided `0.38 m` visual boxes to solid collidable `StaticBody3D` basins (`top y = 0.08 m`) so characters' feet always stand cleanly on top of every surface with zero leg/body clipping.
3. **L1 Kansas Farmhouse, Enterable Interiors, Storm Softlock Fix & Tornado Takeoff (`farmyard.gd`)**:
   - Dressed L1 `Farmhouse` identically to L7 `homecoming.gd` (`WorldKit.dress_cottage_exterior` + `GALE FARMHOUSE` crest sign + hidden flat `.tscn` roof + swaying B&W prairie grass).
   - Upgraded Kansas Farmhouse & Barn interiors to spacious, warmly lit 4-wall rooms with Exit Doors and Munchkinland's `_set_indoor_camera(true)` (`SpringArm3D` pulls cleanly inside to `2.45 m`, `fov = 72°`) so Dorothy is 100% visible inside every building.
   - Fixed storm-trigger softlock where talking to Aunt Em before finding Toto/Basket burned `aunt_talked = true` and prevented `Phase.NEED_SHUTTER`/`NEED_CELLAR` progression; allowed flexible shutter/cellar progression once Aunt Em has spoken.
   - Upgraded `_add_cyclone_funnel()` to a 9-tier twisting volumetric funnel cloud with overhead storm anvil, orbiting debris planks, dynamic lightning flashes, camera shake, and a dramatic `4.2 s` spiraling house takeoff.
   - Swept all remaining raw floating `Label3D`s in Kansas (`Chicken run`, `HouseDoor`, `Chicken coop`) to styled world badges.

### Obsidian Planning & Master Roadmap (`realdyl/obsidian-oz`)
- Authored [[Retail Completeness Audit & Phase P6-P12 Roadmap]] with an honest human-player audit, Mermaid phase graph, and self-recursive Phase **P6 → P12** execution blueprints (GUI Mega-Upgrade, Rated-M Combat & Kinky Armaments, 3× World Scale, Multi-Phase Bosses, Tailor of Vices Outfit Shop & Side Quests, AAA Visual Pipeline, and Audio/Shipping Polish).
- Authored [[Reference Benchmarks - Thrive & Alice Madness Returns]] and linked both into [[Oz Control Room]].

### Verified Headless Godot 4.8 Simulations (All Exited 0)
- `smoke_check.gd`: `SMOKE_OK`, `SMOKE_L3_POPPY_OK`, `SMOKE_L3_L4_OK`, `SMOKE_L5_OK`, `SMOKE_L6_OK`, `SMOKE_L7_OK`
- `kansas_sim.gd`: `KANSAS_OK` (`STORM_RUN_OK`, `DOOR_REVEAL_OK`, `HOUSE_LIFT_OK phase=7`)
- `play_sim.gd`: `PLAY_OK` (`BLINK dist=1.70`, `TIN_PATH_OK`, `TAB_CYCLE_OK leader=scarecrow`)
- `act34_sim.gd`: `ACT34_OK`, `ACT3_POPPY_OK`, `WEST_OK`, `EMERALD_OK`, `GLINDA_OK`, `HOME_OK`, `ACT5_OK`, `ACT6_OK`, `ACT7_OK`


---

## 2026-11-23 — Phase P6 Complete (Retail GUI Mega-Upgrade, Diegetic HUD, Oz Grimoire, Save/Load Slots + Polish Fixes)

### Targeted Fixes & World Polish (`realdyl/oz`)
1. **Authentic Kansas Storm Debris (`regions/kansas/debris.gd`)**: Replaced flying grey boxes with 5 sculpted, tumbling Kansas farm debris silhouettes (8-spoke Wagon Wheel, Splintered Prairie Fence Section, Louvered Farmhouse Shutter, Iron-Hooped Farm Barrel, Corrugated Tin Roof Sheet).
2. **Munchkinland Out-of-Bounds Rogue Munchkin Fixed (`landing_square.gd`)**: Cleared baked `WallNorth` and anchored `_tag_baked_landing_puppets()` to a safe in-bounds rally point ahead/beside Dorothy so no rogue Munchkin ever spawns trapped behind her border.
3. **Gothic Bramble & Wrought-Iron Snare Grotto for the Lion (`world_kit.gd`)**: Replaced the rounded blob den with `build_lion_sanctuary()` featuring tiered craggy mossy cliffs, overhanging keystone arch, gnarled roots, crimson-thorn brambles, wrought-iron hunter's snare stakes & iron chain links, and warm amber woodland lanterns.
4. **Grassy Hills Burying Characters Fixed (`world_kit.gd`)**: Pushed `add_horizon_hills()` cleanly outside the `MapBorder` (`margin = visual_r + 14.0`) with matching full-width `SphereShape3D` colliders (`visual_r = rad * 1.35`) so hill skirts never poke into the walkable map or bury characters.
5. **Animated Flowing Water Shader (`world_kit.gd`, `landing_square.gd`)**: Added `WorldKit.make_flowing_water_material()` (dual-layer scrolling wave ripples, shimmering caustics, vertex wave motion, and Fresnel sky reflection) applied across Glinda's Court reflecting pools, Winkie Castle Water Cistern, and Munchkinland WellWater.
6. **Interactive Building Interior Activities (`systems/interior_pickup.gd`, `world_kit.gd`, `farmyard.gd`)**: Populated Kansas Farmhouse, Barn, and all Munchkinland cottage interiors with interactive **Gilded Desire Chests (`+15 Desire`)** and rotating **Shattered Memory Keepsakes** that unlock lore in the Oz Grimoire and restore Silver-Rose Vitality.

### Phase P6 — Retail-Grade GUI Mega-Upgrade & Diegetic M-Rated HUD (`realdyl/oz`)
- **Centralized `SaveManager` Autoload (`systems/save_manager.gd`)**: *Thrive*-style decoupled signal bus managing 3 persistent JSON save slots (`user://saves/slot_1..3.json`), Desire Fragments, Silver-Rose Vitality (`5/5` petals), Allure gauge, and Shattered Memories / Bestiary / Companion catalogs.
- **Diegetic *Alice*-Class Retail HUD (`ui/play_hud.gd`)**: Added top-right **Silver-Rose Vitality Cluster** (5 glowing rose petals), **Allure/Desire Filigree Bar**, live Desire counter, gilded Memory/Desire toast notifications, and the **`[Q]` Companion Quick-Wheel Overlay**.
- **Oz Grimoire / Codex (`ui/grimoire_menu.gd`, `[J]` key)**: *Thriveopedia*-inspired 4-tab dark-velvet & gold-filigree codex (*Quests & Controls*, *Companions*, *Bestiary*, *Shattered Memories*).
- **Pause Menu Save/Load Manager (`ui/shell/pause_menu.gd`)**: Added one-click **Oz Grimoire (J)** and **3-Slot Save / Load / Delete** panel directly inside the centered Pause Shell.

### Verified Headless Godot 4.8 Simulations (All Exited 0)
- `smoke_check.gd`: `SMOKE_OK` (`L1–L7`)
- `kansas_sim.gd`: `KANSAS_OK`
- `play_sim.gd`: `PLAY_OK` (`SCARECROW_WALK dist=1.76`, `BLINK dist=1.70`, `TAB_CYCLE_OK`)
- `act34_sim.gd`: `ACT34_OK` (`POPPY`, `WEST`, `EMERALD`, `GLINDA`, `HOME`)


---

## 2026-11-23 — Phase P7 Complete (Rated-M Kinky Armaments, Allure/Enamored AI, 3-Hit Combos, Rapture/Hysteria Mode + 10 Visual & UX Fixes)

### Screenshot & UX Fixes (`realdyl/oz`)
1. **Oz Grimoire (`J`) Mouse Cursor & Keyboard Tabs (`ui/grimoire_menu.gd`)**: Restored `Input.MOUSE_MODE_VISIBLE` on open (`MOUSE_MODE_CAPTURED` on close) plus `Left/Right` & `1–4` keyboard tab switching.
2. **Kansas Distinct Chicken Coop, Wire Fence & 8 Sculpted 3D Chickens (`world_kit.gd`, `farmyard.gd`)**: Built `WorldKit.build_chicken_coop()` (raised timber coop, sloped roof, nesting bay, wooden ramp, see-through chicken-wire fenced run, and 5 sculpted 3D prairie chickens outside + 3 chickens roosting inside the coop interior).
3. **Toto Grounded + Light Marker Offset (`regions/kansas/toto.gd`, `farmyard.gd`)**: Grounded Toto's paws firmly at `y = 0.0` trotting beside Dorothy (fixed floating `y = 0.55`) and offset the prairie lantern marker `2.0 m` beside Toto so it never impales him.
4. **Removed Obtrusive External Rectangular Doors & Shutter Clipping Text (`farmyard.gd`)**: Removed detached door plates in front of Kansas buildings (triggers sit invisibly flush with each building's built-in architectural door) and removed the wall-clipping shutter badge.
5. **Dorothy Faces Emerald City on Munchkinland Spawn (`landing_square.gd`)**: Oriented Dorothy, her `Visual`, and `CameraPivot` toward `+Z` down the Yellow Brick Road toward Locasta & the Emerald City spires.
6. **Naturalistic Lion Cave Den & Curved-Lid Treasure Chest (`world_kit.gd`, `landing_square.gd`)**: Replaced boxy Lion den slabs with an organic low-poly stone cave vault + draping ivy vines + iron snare chains; upgraded interior chests to vaulted brass-banded treasure chests with inner jewels; hid stray baked pink door slabs & floating `DEBTS` / `Deadly Poppy Field` sky `Label3D`s.
7. **Haunted Living Oak Solid Trunk (`actors/enemies/living_tree.gd`)**: Upgraded to a gnarled multi-root Haunted Oak with glowing amber eyes and `collision_layer = 1 | 4` so rogues can never clip inside the trunk.

### Phase P7 — Rated-M Combat Loop, Kinky Armaments & Rapture/Hysteria Mode (`realdyl/oz`)
- **4 Rated-M "Tools of Allure"** (`player_controller.gd`, `combat_fx.gd`, `puppet_munchkin.gd` — `[C]` cast, `[Z/X]` swap):
  - **The Lace Whip**: Crimson-lace lash pulling enemies into Kick range + `apply_bind(2.2)` + `+5 Desire`.
  - **Silk Bindings**: Magenta-silk cocoon immobilizing up to 3 nearby foes (`+50%` damage vulnerability).
  - **Hypnotic Perfume**: Expanding rose-violet mist applying **`♥ ENAMORED`** (`5.0 s`, halts attacks, bonus `+8 Desire` on execution).
  - **The Gilded Chain**: Tethers 2 foes with a golden beam mirroring `75%` of damage between them.
- **3-Hit Stiletto Kick Combo** (`F`: `10 → 14 → 22` dmg finisher with hit-stop & bonus Desire).
- **Rapture / Hysteria Desperation Mode (`H` key)**: 10-second crimson-vignette overdrive (`2.5×` damage, invulnerability, bonus Desire on every hit, pulsing `RaptureOverlay` on `PlayHUD`).

### Verified Headless Godot 4.8 Simulations (All Exited 0)
- `smoke_check.gd`: `SMOKE_OK` (`L1–L7`)
- `kansas_sim.gd`: `KANSAS_OK`
- `play_sim.gd`: `PLAY_OK` (`BLINK dist=1.70`, `KICK hp 30 -> 20`, `SCARECROW_WALK dist=1.61`, `TAB_CYCLE_OK`)
- `act34_sim.gd`: `ACT34_OK` (`POPPY`, `WEST`, `EMERALD`, `GLINDA`, `HOME`)


---

## 2026-11-23 — Phase P8 Complete (World Expansion, Emerald Boulevard & Tailor of Vices + 14 Visual, Physics & Polish Fixes)

### Screenshot & Gameplay Fixes (`realdyl/oz`)
1. **Kansas Fence Chime, Rustic Fences & Chicken Coop Swinging Gate (`farmyard.gd`, `world_kit.gd`)**: Cleared sporadic flat baked fence slabs, moved Fence Chime clear of obstacles, and added a hinged auto-swinging wooden gate (`95°`) on the chicken-wire run.
2. **Authentic Wicker Basket + Carried in Dorothy's Hand + Toto Forward Walk (`world_kit.gd`, `farmyard.gd`, `toto.gd`)**: Rotated the braided handle vertically (`90°`), offset the lantern marker beside the basket, attached a carried wicker basket directly to Dorothy's hand on pickup, and fixed Toto walking backwards (`atan2(-x, -z)`).
3. **Physical Kansas Storm Debris Knockdown (`farmyard.gd`)**: Storm debris hits now physically knock Dorothy back & down with recoil tilt and recovery instead of vanishing silently.
4. **Rated-M Blood / Ichor Splatter & Hit Reactions (`combat_fx.gd`, `puppet_munchkin.gd`, `west_witch_boss.gd`)**: Added `CombatFx.blood_splatter()` (arterial crimson droplet arcs + ground spatter pool for Munchkins; dark shadow-ichor for the Wicked Witch).
5. **Rebuilt Locasta & Glinda (Zero Waist-Poles!) + Glinda Facing & Water Splashes (`world_kit.gd`, `glinda_court.gd`)**: Removed the protruding tilted waist cylinders on both Locasta and Glinda, rebuilt smooth tiered royal silk ballgowns with detailed eyes & lips, rotated Glinda `180°` to face Dorothy, and added `CombatFx.water_splash()` droplets & ripple rings when wading through the reflecting pools.
6. **Zero Z-Fighting on Treasure Chests & Poppy Gate (`world_kit.gd`, `poppy_road.gd`)**: Offset brass chest bands cleanly outside wood faces and lifted `WestGatePad` cleanly above road height.
7. **Baum-Canon Flanking Fighting Trees (`living_tree.gd`, `landing_square.gd`)**: Replaced the single center-road tree with a flanking pair of Fighting Trees on the left & right of the Yellow Brick Road that lash branches and hurl thorny seed-pods (public-domain Baum Ch. 19 canon, avoiding MGM-only apple-throwing).
8. **Poppy Field Facing & Smooth Sleep Transition (`poppy_road.gd`)**: Oriented party `+Z` down the Poppy Road on spawn and added a smooth `0.75 s` collapse-asleep transition before handing Lead to Scarecrow.
9. **Solid Winkie Water Cistern (`world_kit.gd`)**: Added a solid `StaticBody3D` + `CylinderShape3D` collider to the octagonal stone cistern so characters can never walk through it.
10. **Emerald City Sealed Gates, Flush Approach Terrace & Unobstructed Wizard (`wizard_tower.gd`)**: Sealed the outer gate walls seamlessly to `MapBorder`, added a flush `PalaceLandingTerrace` eliminating the stair drop-off pit, and moved the velvet curtain & Oscar Diggs forward completely clear of the throne wall.

### Phase P8 — World Expansion & Emerald City Boulevard (`wizard_tower.gd`)
- Added **Disney-World Fairy-Tale Emerald Boulevard** gilded crystal lampposts lining the plaza approach and **The Tailor of Vices** ornate velvet boutique pavilion (`+25 Desire` Velvet Blessing).

### Verified Headless Godot 4.8 Simulations (All Exited 0)
- `smoke_check.gd`: `SMOKE_OK` (`L1–L7`)
- `kansas_sim.gd`: `KANSAS_OK`
- `play_sim.gd`: `PLAY_OK` (`BLINK dist=1.70`, `KICK hp 30 -> 20`, `TAB_CYCLE_OK`)
- `act34_sim.gd`: `ACT34_OK` (`POPPY`, `WEST`, `EMERALD`, `GLINDA`, `HOME`)


---

## 2026-11-23 — Phase P9 Complete (Multi-Phase Boss Overhaul, Boss Health HUD, AoE Telegraphs + Emerald Castle Ramparts, Wind Chimes & L7 Barn)

### Targeted Fixes (`realdyl/oz`)
1. **Fanciful Storybook Wind-Chime Whimsies (`systems/whimsy.gd`)**: Replaced bare chime blocks with sculpted curved shepherd-hook stands, gilded crown rings, 5 staggered tubular chime bells, and crystal star wind-catchers.
2. **Enterable Barn on L7 Kansas Homecoming (`regions/kansas/homecoming.gd`)**: Added enterable Barn door trigger, warmly lit 4-wall interior (hay bales, exit door, Desire Chest), and indoor camera matching L1 Kansas.
3. **Disney-World Fairy-Tale Emerald City Ramparts (`world_kit.gd`, `wizard_tower.gd`)**: Dressed the entire Emerald City curtain wall with `WorldKit.dress_emerald_city_wall()` — 6 soaring crystal-roofed castle turrets with gold finials, crenellated battlements, arched glowing stained-glass bays, royal crimson-gold banners, and flanking flowing-water Emerald Crystal Fountains.
4. **Unobstructed Wizard Reveal Stage (`wizard_tower.gd`)**: Widened interior Great Hall colonnade from `x = ±8.0` to `x = ±11.4` so no standing column blocks Oscar Diggs when the velvet curtain draws back.

### Phase P9 — Multi-Phase Bosses, Boss HUD & Telegraphed AoE Rings (`realdyl/oz`)
- **Retail Boss Health & Phase HUD Bar (`ui/play_hud.gd`)**: Added top-center gilded-crimson `BossHealthBar` with live phase readout (`show_boss_bar` / `hide_boss_bar`).
- **Telegraphed Ground AoE Danger Rings (`systems/combat_fx.gd`)**: Added `CombatFx.aoe_telegraph()` — expanding warning rings that fill and detonate.
- **Multi-Phase Wicked Witch of the West & Lollipop Guild Marshal (`west_witch_boss.gd`, `puppet_munchkin.gd`)**: Live Boss Health/Phase HUD tracking + Witch Phase I/II telegraphed violet Hex Fire Rings (accelerating in Phase II below 65% HP) + Phase III Water-Douse vulnerability.

### Verified Headless Godot 4.8 Simulations (All Exited 0)
- `smoke_check.gd`: `SMOKE_OK` (`L1–L7`)
- `kansas_sim.gd`: `KANSAS_OK`
- `play_sim.gd`: `PLAY_OK`
- `act34_sim.gd`: `ACT34_OK` (`POPPY`, `WEST`, `EMERALD`, `GLINDA`, `HOME`)


---

## 2026-11-23 — Phase P10 Complete (Interactive Tailor of Vices Shop UI, Live 3D Outfits & Armory + 10 World & UX Fixes)

### Phase P10 — Interactive "The Tailor of Vices" Shop UI & Live Outfits (`realdyl/oz`)
- **Shop UI (`ui/shop_menu.gd`)**: Accessible via **`[B]` key**, **Pause Menu (`Esc` → The Tailor of Vices)**, or stepping into the Emerald Plaza Boutique. Features 5 character tabs (*Dorothy*, *Scarecrow*, *Tin Man*, *Lion*, *Toto*), live `♦ Desire Fragments` balance, color swatches, perk descriptions, and one-click **Buy / Equip** buttons.
- **Live 3D Outfit & Weapon Application (`systems/save_manager.gd`)**: Purchased outfits & weapon upgrades (`Velvet Corset Couture`, `Silver-Lace Sovereign`, `Lace Whip Mastery`, `Burlap & Leather`, `Obsidian Crowmaster`, `Chrome & Crimson Velvet`, `Primal Gold Harness`, `Silver-Spiked Collar`) immediately apply live to the active 3D character models in the world.

### Targeted World, Animation & HUD Fixes (`realdyl/oz`)
1. **Toto Rides Inside Dorothy's Basket (`regions/kansas/toto.gd`)**: After claiming Toto in Kansas, Toto now hops directly into Dorothy's carried wicker basket with his head, ears, and wagging tail peeking over the rim.
2. **Fighting Tree Throwing Arms & Persistent Fallen Trunk (`actors/enemies/living_tree.gd`)**: Added articulated shoulder-arm boughs that visibly wind back and hurl seed-pods; defeated trees now topple onto the grass and remain fallen instead of disappearing.
3. **Poppy Field Meadow Sleep, Breezy Meadow Shrine & Smooth Cart Rescue (`regions/poppy/poppy_road.gd`)**: Dorothy & Lion now collapse inside the scarlet poppy meadow beside the road (`x = -5.4` / `x = 5.8`), removed mid-air asleep `Label3D`s, replaced the bare Clear Air orb with a sculpted `Breezy Meadow Shrine` archway, and smoothly tweened the Lion stepping off the cart + cart parking with zero popping.
4. **All Whimsical Objects Beautified (`systems/whimsy.gd`)**: Upgraded `bounce` to a Spotted Storybook Toadstool Trampoline and `giggle` to a Floating Crystal Fairy-Lantern with filigree halo ring; moved Emerald City `Gate dance` whimsy clear of the flanking fountains.
5. **Grandiose Portal Archway Checkpoints (`world_kit.gd`, `poppy_road.gd`, `west_castle.gd`, `glinda_court.gd`)**: Added `WorldKit.build_grand_portal_arch()` (gilded columns, crystal-crowned arch, glowing floor rune medallion) on level exits.
6. **Winkie Castle Walls & Boss HUD Overlap Fixed (`west_castle.gd`, `west_witch_boss.gd`, `play_hud.gd`)**: Aligned `WallN_L`/`WallN_R` flush with the north gate pillars, hid the Boss Health Bar immediately on `begin_melt()`, and shifted `LevelCompass` cleanly below the Boss Bar whenever active so HUD elements never overlap.
7. **L7 Kansas Chicken Coop Parity (`regions/kansas/homecoming.gd`)**: Added the matching Chicken Coop + Swinging Fence Gate + 5 sculpted 3D chickens to L7 Kansas Homecoming.

### Verified Headless Godot 4.8 Simulations (All Exited 0)
- `smoke_check.gd`: `SMOKE_OK` (`L1–L7`)
- `kansas_sim.gd`: `KANSAS_OK`
- `play_sim.gd`: `PLAY_OK`
- `act34_sim.gd`: `ACT34_OK` (`POPPY`, `WEST`, `EMERALD`, `GLINDA`, `HOME`)


---

## 2026-11-23 — Phase P11 Complete (2026 AAA Visual Pipeline: ACES Filmic, Glow/SSAO & Destructible Urns + Munchkinland Exit Fix, Animated Chickens & Silver Shoes Anim)

### Targeted Fixes (`realdyl/oz`)
1. **Munchkinland Progression Softlock Fixed (`landing_square.gd`)**: `Beat.TREE_GATE` and `Beat.MARSHAL` now immediately advance if `tree_down` or `marshal_down` was already achieved before entering that beat, and `_ensure_west_road_gate()` now renders the ornate `GrandPortalArch` (`ROAD TO POPPY FIELD`).
2. **Solid Fallen Tree Log (`actors/enemies/living_tree.gd`)**: Defeated Fighting Trees now keep `collision_layer = 1` with their `CollisionShape3D` rotated horizontally along the fallen trunk so players walk around the fallen log instead of passing through it.
3. **Animated Waddling & Pecking Chickens (`systems/chicken_actor.gd`, `world_kit.gd`)**: All sculpted 3D Kansas chickens now actively waddle around their fenced run and bob to peck grain.
4. **Aunt Em No-Repeat Dialogue (`regions/kansas/farmyard.gd`)**: Pressing `E` after Aunt Em finishes her 3 lines no longer repeats her idle line over and over (matching Locasta's clean behavior).
5. **Continuous Flush YBR Curbs (`world_kit.gd`)**: Replaced gapped peg-like curb blocks in `dress_ybr_spine()` with continuous flush golden-stone curbs (`height = 0.06 m`).
6. **Choreographed Silver Shoes Put-On & Full Visible Feet (`player_controller.gd`)**: Claiming the Silver Shoes now triggers a dip-twirl + silver ankle sparkle burst and raises `Visual.position.y = 0.03` so Dorothy's entire Silver Shoes sit cleanly on top of every surface.

### Phase P11 — 2026 AAA Visual Pipeline (`realdyl/oz`)
- **Forward+ ACES Filmic Post-Processing (`world_kit.gd`)**: Added `WorldKit.apply_aaa_post_processing(env, biome)` enabling ACES Filmic tonemapping, subtle HDR Glow/Bloom, and SSAO across Munchkinland, Emerald City, and Glinda's Court.
- **Destructible Gilded Porcelain Urns (`systems/destructible_prop.gd`, `world_kit.gd`, `landing_square.gd`)**: Added breakable porcelain urns along Munchkinland that shatter on `F`/`C` hit and drop `+5 Desire Fragments`.

### Obsidian Planning (`realdyl/obsidian-oz`)
- Authored [[Tailor of Vices - Visual Shop Overhaul Plan]] (3D `SubViewport` turntable preview + custom illustrated icons + stat delta bars).
- Added the **Recursive Sub-Phase Iteration Protocol (`P1.1 → P12.1`)** to [[Retail Completeness Audit & Phase P6-P12 Roadmap]].

### Verified Headless Godot 4.8 Simulations (All Exited 0)
- `smoke_check.gd`: `SMOKE_OK` (`L1–L7`)
- `kansas_sim.gd`: `KANSAS_OK`
- `play_sim.gd`: `PLAY_OK` (`SCARECROW_WALK dist=1.81`, `TINMAN_WALK dist=1.27`, `TAB_CYCLE_OK`)
- `act34_sim.gd`: `ACT34_OK` (`POPPY`, `WEST`, `EMERALD`, `GLINDA`, `HOME`)

## Phase P12 — Procedural SFX Audio, Accessibility/Difficulty Presets & Visual Polish Pass (Complete)
- **Munchkinland Scarecrow Unlock Blocker Fixed (`systems/destructible_prop.gd`, `regions/munchkinland/landing_square.gd`)**: Removed destructible porcelain urns from the `"enemies"` group (moved to `"destructibles"` while keeping `collision_layer = 1 | 4` so kicks still shatter them) and restricted `_count_live_landing()` strictly to `CharacterBody3D` enemies. Threat Compass restored to `7 live` and `Beat.FREE_SCARECROW` unlocks cleanly upon clearing the landing swarm.
- **Illustrated Tailor of Vices Product Icons (`ui/widgets/shop_item_icon.gd`, `ui/shop_menu.gd`)**: Replaced all flat `ColorRect` color blocks with bespoke 64×64 custom-drawn vector illustrations inside gilded velvet medallions (gingham dress, velvet corset gown, silver-lace sovereign gown, coiled crimson lace whip, straw hat/tunic, leather bandolier, raven cloak, tin plate & funnel, crimson velvet sash, lion mane, primal gold crown-harness, Cairn terrier, and silver-spiked collar).
- **Emerald City Skyline Ahead in Poppy Field (`regions/poppy/poppy_road.gd`)**: Added `WorldKit.add_emerald_skyline(self, Vector3(0.0, 0.0, 128.0))` and softened crimson fog density (`0.0042`) so the gleaming Emerald Tower rises on the horizon along the Yellow Brick Road.
- **Enterable Chicken Coop on L7 Kansas Homecoming (`regions/kansas/homecoming.gd`)**: Added full enterable interior (`E` door trigger + 4-wall timber room + nesting boxes + roosting perches + 3 animated sculpted chickens + interior chest + Exit Door badge + indoor camera zoom) matching L1 Kansas.
- **Phase P12 Procedural SFX & Accessibility**:
  - Added zero-dependency `AudioFx` autoload (`systems/audio_manager.gd`) synthesizing 16-bit PCM `AudioStreamWAV` SFX (`kick`, `whip`, `urn`, `chime`, `chest`, `buy`, `ui_click`, `rapture`) with a 6-voice player pool, wired into combat, destructibles, and the shop.
  - Added **Difficulty Presets (`Story 0.6x / Standard 1.0x / Nightmare 1.6x`)**, **Screen Shake toggle**, and **High-Contrast HUD toggle** in `ui/shell/settings_menu.gd` + `SaveManager`.
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.
- **Next**: Ready for recursive polish cycle **`P1.1 → P12.1`**!

## Phase P1.1 — Tailor of Vices 3D Boutique Stage, Drop-In Audio Loader & Prompt Libraries (Complete)
- **Live 3D Boutique Turntable Stage (`ui/shop_menu.gd`)**: Upgraded *The Tailor of Vices* to a `980×560` split-screen retail boutique with a live `SubViewportContainer` (`own_world_3d = true`), gilded rotating marble pedestal, drag-to-spin camera interaction, live sculpted 3D preview of the active character (`Dorothy`, `Scarecrow`, `Tin Man`, `Lion`, `Toto`), hover-to-preview outfit tinting, and a live 3-bar **Stat Comparison Strip** (`Allure Gain`, `Agility / Aura`, `Combat Edge`).
- **Drop-In Studio Audio Loader (`systems/audio_manager.gd`)**: Enhanced `AudioFx` to auto-load custom `.ogg`/`.wav`/`.mp3` files from `oz/assets/audio/{music,sfx,voices}/` (preferring user-generated Suno / ElevenLabs / CC0 assets over procedural fallbacks), and created the `oz/assets/audio/` folder scaffold.
- **Obsidian `10 Prompt Libraries/` Populated**: Created `00 - Asset Sourcing & Folder Guide.md`, `Audio Generation/Music/Suno Music Prompts.md`, `Audio Generation/Sound FX/SFX Generation Prompts.md`, `Audio Generation/Voices & Characters/Voice Profiles & Line Scripts.md`, and `Image Generation/Concept Art, Couture & Texture Prompts.md`.
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.

## Phase P2.1 — Tailored AAA GUI Remodel (Matching Approved References) (Complete)
- **Reusable Antique-Brass Filigree & Rose Vitality Widgets (`ui/widgets/ornate_frame.gd`, `ui/widgets/rose_vitality_bar.gd`)**: Created custom-drawn double-bordered antique-brass corner filigree frames (`#C49E5A` / `#E8C67A`) and the 5 Crimson-Silver Rose Buds on a thorny silver vine matching `ref_03_gameplay_hud.jpg`.
- **The Tailor of Vices Boutique Remodel (`ui/shop_menu.gd`)**: Remodeled directly after `ref_05_boutique_ui.jpg` — Left 40% live 3D spotlight turntable on a dark obsidian-marble pedestal inlaid with concentric golden rings + character nameplate plaque; Right 60% 2×3 gilded square medallion grid, 12-pip segmented gold stat bars (`VITALITY`, `ALLURE`, `COMBAT EDGE`), and hammered-gold `BUY & EQUIP` CTA.
- **Oz Grimoire Two-Page Book Spread (`ui/grimoire_menu.gd`)**: Remodeled directly after `ref_01_grimoire_ui.jpg` — Open leather-and-brass double-page velvet parchment spread with left-edge stitched bookmark tabs (`QUESTS`, `COMPANIONS`, `ARMAMENTS`, `BESTIARY`, `SHATTERED MEMORIES`), glowing silver-rose active tab, selectable left-page entries, center spine crease, and framed right-page lore/portrait view.
- **Gameplay HUD & Pause/Main Menu Shell (`ui/play_hud.gd`, `ui/shell/pause_menu.gd`)**: Added antique-brass filigree overlays (`OrnateFrame`) to the Objective Plaque, Vitality Ribbon, and full-screen Pause Menu with the Silver-Rose `OZ: THE ROAD HOME` crest (`ref_02_main_menu_ui.jpg`), and swapped plain vitality symbols for `RoseVitalityBar`.
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.

## Phase P3.1 — Party Portraits in HUD & Dialogue + High-Detail 3D Character Visual Overhaul (Complete)
- **Painted Party Portraits Wired into Gameplay HUD & Dialogue (`ui/play_hud.gd`, `systems/dialogue_ui.gd`)**:
  - Bottom-left Party Roster slots now display the cropped 256×256 painted character portraits (`Dorothy`, `Scarecrow`, `Tin Man`, `Lion`, `Toto`), dynamically scaling up for the active Lead and dimming for locked companions.
  - Dialogue Box now displays a gilded 92×92 antique-brass Speaker Portrait Medallion whenever Dorothy, Scarecrow, Tin Man, Lion, or Toto speaks.
- **High-Detail 3D Character Visual Overhaul (Gameplay + 3D Boutique Turntable)**:
  - **Dorothy (`dorothy_visual.gd`)**: Procedural royal-blue & white gingham check shader on skirt/bodice, dark-plum Victorian velvet corset waist-cincher with hammered antique-gold filigree buckle & rims, dark-plum back bow & petticoat hem, and ornate silver instep filigree buckles on her Silver Shoes.
  - **Scarecrow (`scarecrow_visual.gd`)**: Cross-stitched leather button eyes, brass gear-button badge & tucked raven feather on hat, crossed rope chest straps, brass belt buckle, and gnarled wooden walking staff with hanging brass key.
  - **Tin Woodman (`tinman_visual.gd`)**: Center gilded filigree clockwork heart cage with glowing crimson heart, twin brass-and-iron steam exhaust pipes on his back, glowing amber-gold clockwork eyes, and spiked riveted shoulder pauldrons.
  - **Cowardly Lion (`lion_visual.gd`)**: Ornate dark-leather & antique-gold chest harness with crimson-ribboned golden Courage Medal & ruby center.
  - **Toto (`toto_companion.gd`)**: Dark leather collar with sculpted gleaming silver 5-point star charm pendant.
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.

## Phase P4.1 — Character-Specific 3D & GUI Fidelity Blueprint + Enemy & Boss Visual Overhaul (Complete)
- **Obsidian Spec (`08 Technical/Character-Specific 3D & GUI Fidelity Blueprint.md`)**: Documented all 20 approved Character, Subcharacter, Enemy, and Boss design sheets into exact 3D mesh/shader construction specs and character-specific GUI treatments.
- **3D Enemy & Boss Visual Overhaul (`actors/enemies/puppet_munchkin.gd`, `systems/world_kit.gd`)**:
  - **Munchkin Guild Enforcer**: Added ruffled cream neck collar, rosy painted porcelain cheeks, bell-tipped rose pointed hat, and gold-filigree short hatchet blade (`enemy_05_munchkin_enforcer.jpg`).
  - **Lollipop Guild Marshal Boss**: Added candied-crimson spiked armored pauldrons, plumed shako hat with golden lollipop-swirl emblem, and massive serrated ceremonial cleaver (`enemy_06_marshal_boss.jpg`).
  - **Wicked Witch of the West (Baum Canon)**: Added sculpted raven head atop her folded dark-iron umbrella-staff, silver-grey braided hair, forged-iron eyepatch, and crown-banded witch hat (`enemy_04_wicked_witch.jpg`).
  - **Oz Volumetric Hologram**: Upgraded twin flanking pylons into coiled brass Tesla towers with glowing emerald arc orbs and giant interlocking brass projector gears (`enemy_02_oz_hologram.jpg`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.

## Phase P5.1 — Kansas Farmstead Architecture Fidelity Pass (Complete)
- **Archived 6 Kansas Farmstead References (`Generated References/Buildings/Kansas/`)** & created `08 Technical/Buildings & Architecture Visual Fidelity Spec.md`.
- **3D Architectural Upgrades (`systems/world_kit.gd`)**:
  - **Farmhouse & Cottage Exteriors**: Added leaning spoked wooden wagon wheel beside the front porch (`bldg_01_gale_farmhouse.jpg`).
  - **Parlor & Cottage Interiors**: Added braided oval floor rug and cast-iron pot-belly stove with tall vertical stovepipe (`bldg_05_farmhouse_interior.jpg`).
  - **Prairie Lattice Windmill**: Added wooden water trough and cast-iron hand water pump with lever handle at the tower base (`bldg_06_windmill_clothesline.jpg`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.

## Phase P6.1 — Munchkinland Storybook Architecture & Interior Fidelity Pass (Complete)
- **Archived 4 Munchkinland Architecture References (`Generated References/Buildings/Munchkinland/`)** & expanded `08 Technical/Buildings & Architecture Visual Fidelity Spec.md` with Section 2.
- **3D Munchkinland Architectural Upgrades (`systems/world_kit.gd`)**:
  - **Cottage Exteriors**: Added glowing circular stained-glass rosette window in the front gable peak (`munch_04_cottage_exterior.jpg`).
  - **Cottage Interiors**: Added 3 gilded wall-mounted smiling porcelain masks and a tufted rose-velvet parlor settee (`munch_01_cottage_interior.jpg`).
  - **Street Lanterns**: Added a delicate glowing hanging Northern Star charm beneath the iron cross-arm (`munch_02_signpost_lantern.jpg`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.

## Phase P7.1 — Winkie Castle & Emerald City Landmarks Fidelity Pass (Complete)
- **Archived 4 Winkie & Emerald References (`Generated References/Buildings/Winkie_Emerald/`)** & expanded `08 Technical/Buildings & Architecture Visual Fidelity Spec.md` with Section 3.
- **3D Landmark Upgrades (`systems/world_kit.gd`)**:
  - **Winkie Courtyard Water Cistern**: Added arched forged-iron dome canopy, spiked finial, spoked winch wheel, and twin hanging wooden water buckets (`we_04_winkie_courtyard.jpg`).
  - **Wizard's Velvet Curtain Throne Room**: Added 3 colossal interlocking brass clockwork gear rings behind the parting crimson velvet drape (`we_01_wizard_throne_room.jpg`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.

## Phase P8.1 — Quadling Country Pavilion & Oz Realm Portal Arches Fidelity Pass (Complete)
- **Archived 2 Quadling References (`Generated References/Buildings/Quadling/`)** & completed all 4 sections of `08 Technical/Buildings & Architecture Visual Fidelity Spec.md` (16/16 building & landmark references archived).
- **3D Architectural Upgrades (`systems/world_kit.gd`)**:
  - **Grand Portal Arches (`build_grand_portal_arch`)**: Added the 4 glowing Oz Realm Gemstones (Sapphire Blue, Emerald Green, Ruby Red, Topaz Gold) set into gilded bezels across the arch lintel (`quad_01_portal_arch.jpg`).
  - **Glinda's Ruby-Rose Pavilion (`dress_glinda_court`)**: Added a radiant golden 8-point starburst crown atop Glinda's rose dome and warm rose-gold glowing water lanterns lining the lotus reflecting pools (`quad_02_glinda_pavilion.jpg`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P9.1 — Core Story Quest Objects Fidelity Pass & Grimoire Quest Icons (Complete)
- **Archived 5 Core Story Quest Object References (`Generated References/Objects/Quest/`)** & created `08 Technical/Objects, Armaments & Props Visual Fidelity Spec.md` (`obj_01_water_cistern_bucket.jpg` through `obj_05_field_mouse_cart.jpg`).
- **GUI Quest Icons (`oz/assets/art/icons/`, `ui/grimoire_menu.gd`)**:
  - Cropped 256×256 painted icons for `silver_shoes.png` and `wicker_basket.png`.
  - Wired `silver_shoes.png` (Current Chapter) and `wicker_basket.png` (Controls & Keybindings) into the Oz Grimoire Quests tab (`[J]`).
- **3D Hero Quest Prop Upgrades (`systems/world_kit.gd`)**:
  - **Winkie Courtyard Water Cistern (`build_water_cistern`)**: Added the heavy iron-banded oak water bucket sitting beside the cistern rim with dual iron hoops, brimming shimmering water, and forged bail handle (`obj_01_water_cistern_bucket.jpg`).
  - **Tin Man's Vintage Oil Can (`build_oil_can_visual`)**: Upgraded base from stone plinth to a mossy forest tree stump with cut wood rings and moss collar, plus an angled brass filler cap on the reservoir shoulder (`obj_02_oil_can.jpg`).
  - **Dorothy's Wicker Picnic Basket (`build_wicker_basket`)**: Added twin slightly-ajar hinged wicker picnic lids atop the basket rim (`obj_04_wicker_basket.jpg`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P10.1 — Kinky Armaments Icon Integration, HUD Slot & 3D Combat VFX Overhaul (Complete)
- **Archived 4 Kinky Armament References (`Generated References/Objects/Armaments/`)** & expanded `08 Technical/Objects, Armaments & Props Visual Fidelity Spec.md` with Section 2 (`arm_01_crimson_whip.jpg`, `arm_02_poppy_atomizer.jpg`, `arm_03_gilded_chain.jpg`, `arm_04_silk_ribbon.jpg`).
- **Painted Armament Icons & Live GUI (`oz/assets/art/icons/`, `ui/play_hud.gd`, `ui/grimoire_menu.gd`)**:
  - Cropped 256×256 PNG icons: `arm_whip.png`, `arm_atomizer.png`, `arm_chain.png`, `arm_ribbon.png`.
  - Added a gilded 24×24 framed `_armament_icon` thumbnail beside the `[C]` Armament HUD slot in `play_hud.gd` that dynamically swaps as the player cycles armaments (`[Z/X]`).
  - Wired all 4 icons into `ARMAMENT_LORE` in `grimoire_menu.gd` (`[J]` → `ARMAMENTS`).
- **3D Combat VFX Fidelity Pass (`systems/combat_fx.gd`)**:
  - `whip_lash`: Burgundy-crimson silk lash with faceted ruby-crystal & golden filigree tip impact burst.
  - `silk_cocoon`: Iridescent dusty-rose/lavender silk rings paired with an orbiting glowing golden knotwork halo.
  - `perfume_cloud`: Dual-shell amethyst-violet and rose-pink narcotic mist bloom.
  - `gilded_chain`: Hammered antique-gold tether with twin engraved rose-copper shackle anchor flashes.
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P11.1 — Shattered Memories Codex Integration & Full Grimoire Art Completion (Complete)
- **Archived 5 Shattered Memory References (`Generated References/Objects/Memories/`)** & expanded `08 Technical/Objects, Armaments & Props Visual Fidelity Spec.md` with Section 3 (`mem_01_cyclone_ledger.jpg` through `mem_05_emerald_spectacles.jpg`).
- **Painted Shattered Memory Icons (`oz/assets/art/icons/`, `ui/grimoire_menu.gd`)**:
  - Cropped 256×256 PNG icons: `mem_cyclone_ledger.png`, `mem_aunt_em_locket.png`, `mem_guild_ledger.png`, `mem_porcelain_mask.png`, `mem_emerald_spectacles.png`.
  - Wired all 5 icons 1-to-1 into `MEMORY_CATALOG` in `grimoire_menu.gd` (`[J]` → `SHATTERED MEMORIES`), completing 100% real painted artwork across all 5 tabs of the Oz Grimoire!
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P12.1 — World Interactive Props, Destructibles & Whimsy Fidelity Pass (Complete)
- **Archived 4 World Prop References (`Generated References/Objects/WorldProps/`)** & completed all 4 sections of `08 Technical/Objects, Armaments & Props Visual Fidelity Spec.md` (**18/18 total Object & Prop references archived!**).
- **Cropped Desire Chest Icon (`oz/assets/art/icons/desire_chest.png`)** from `prop_02_desire_chest.jpg`.
- **3D World Prop & Whimsy Upgrades (`systems/world_kit.gd`, `regions/munchkinland/landing_square.gd`)**:
  - **Munchkinland Crystal Wind Chimes (`build_crystal_chimes`)**: Replaced the placeholder cyan box in `landing_square.gd` with a sculpted scrolling wrought-iron garden hanger, chandelier crown ring, alternating silver bells, and luminous faceted crystal prisms (`prop_01_crystal_chimes.jpg`).
  - **Breakable Porcelain Urn (`spawn_destructible_urn`)**: Upgraded to a rococo mint-and-blush porcelain amphora with scalloped gilded foot & flared rim, twin scrolling gold handles, and blush rose medallions (`prop_03_porcelain_urn.jpg`).
  - **Yellow Brick Road Gas Streetlamp (`make_street_lantern`)**: Added stepped octagonal cast-iron pedestal base, twin Victorian ladder cross-bar, and spiked crown finial atop the glowing amber lantern hood (`prop_04_ybr_streetlamp.jpg`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P1.2 — Act-by-Act Scene & Lighting Style Sheets Archive & Level Transition Backdrops (Complete)
- **Archived 9 Act-by-Act Scene & Lighting Style Sheets (`Generated References/Environments/Scenes/`)** & created `08 Technical/Environments, Lighting & Biome Visual Fidelity Spec.md` covering all 7 Acts (L1–L7).
- **Exported 7 Optimized 1280×720 Painted Scene Backdrops (`oz/assets/art/scenes/`)**: `kansas_calm.jpg`, `munchkinland.jpg`, `poppy_field.jpg`, `winkie_castle.jpg`, `emerald_city.jpg`, `glinda_court.jpg`, `kansas_homecoming.jpg`.
- **Hourglass Level Transition Upgrade (`systems/level_transition.gd`)**: Added full-bleed 16:9 Act artwork behind the translucent veil (`alpha = 0.56`) and spinning antique brass hourglass, automatically matched to the destination Act via `_pick_backdrop_for(title)`.
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P2.2 — Seamless Tileable PBR Surface Texture Integration Across All 7 Acts (Complete)
- **Archived 6 Seamless Tileable PBR Surface Textures (`Generated References/Environments/Textures/`)** & expanded `08 Technical/Environments, Lighting & Biome Visual Fidelity Spec.md` with Section 2.
- **Exported 6 Square 512×512 Seamless Tiles (`oz/assets/textures/`)**: `kansas_wood.jpg`, `quadling_marble.jpg`, `winkie_basalt.jpg`, `yellow_brick.jpg`, `caustic_water.jpg`, `emerald_marble.jpg`.
- **Triplanar PBR World Material Pipeline (`systems/world_kit.gd`)**:
  - Added cached `load_pbr_tex()` and `make_pbr_mat()` (`uv1_triplanar = true`) supporting both `ResourceLoader.load` and `Image.load_from_file`.
  - Wired `yellow_brick.jpg` onto the continuous Yellow Brick Road mosaic paving & curb rails (`dress_ybr_spine`).
  - Wired `kansas_wood.jpg` onto monochrome Kansas Gale Farmhouse & Barn walls/timbers (`dress_cottage_exterior`).
  - Wired `winkie_basalt.jpg` onto the Winkie Castle Courtyard Water Cistern masonry (`build_water_cistern`).
  - Wired `emerald_marble.jpg` onto the Art-Deco Emerald City Palace forecourt boulevard (`build_emerald_palace_facade`).
  - Wired `quadling_marble.jpg` & `caustic_water.jpg` onto Glinda's 8-column Pavilion marble dais and lotus reflecting pools (`dress_glinda_court`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P3.2 — Tailor of Vices Boutique Painted Couture Product Icons Overhaul (Complete)
- **Archived 10 Couture & Style References (`Generated References/Couture/Shop/`)** & created `08 Technical/Boutique Couture & Product Art Spec.md` (1 Global Style Moodboard + 9 Boutique Couture renders).
- **Cropped 9 Square 256×256 Boutique Product Icons (`oz/assets/art/icons/shop/`)**: `dorothy_gingham.png`, `dorothy_velvet.png`, `dorothy_sovereign.png`, `dorothy_whip_plus.png`, `scarecrow_classic.png`, `scarecrow_obsidian.png`, `tinman_royal.png`, `lion_primal.png`, `toto_spiked.png`.
- **Upgraded `ShopItemIcon` (`ui/widgets/shop_item_icon.gd`)**: Mapped all 13 `SHOP_CATALOG` items to their real painted 256×256 couture/portrait artwork framed in antique brass (74×74 medallions) with cached texture loading and graceful vector fallback.
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P4.2 — Studio Character Portrait Bust Upgrade (Complete)
- **Archived 5 Dedicated Studio Portrait Busts (`Generated References/Couture/Portraits/`)** & expanded `08 Technical/Boutique Couture & Product Art Spec.md` with Section 3.
- **Upgraded 6 Live 256×256 Portraits (`oz/assets/art/portraits/`)**: Face-centered studio crops replacing turnaround-sheet crops for `dorothy.png`, `glinda.png`, `oz_hologram.png`, `wizard.png`, `wicked_witch.png`, and `locasta.png` across the Party Medallion Wheel, Dialogue Box, and Oz Grimoire.
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P5.2 — Best-of-Batch Seamless PBR Texture A/B Selection (Complete)
- **Archived 5 Batch-2 Texture Variants (`Generated References/Environments/Textures/Batch2/`)** & documented the A/B art-direction review in `08 Technical/Environments, Lighting & Biome Visual Fidelity Spec.md`.
- **Promoted 4 Batch-2 Winners into `oz/assets/textures/`**: Upgraded `yellow_brick.jpg` (sun-lotus radial cobbles), `emerald_marble.jpg` (richer Art-Deco lattice), `quadling_marble.jpg` (crisper rose filigree), and `kansas_wood.jpg` (uniform plank rhythm), while retaining Batch 1's symmetric `winkie_basalt.jpg` and `caustic_water.jpg`.
- **Verification**: `tools/smoke_check.gd` exited `0` (`SMOKE_OK`).


## Phase P6.2 — Act Title Cards Integration & Gemini 4 Carbon 2026 Overhaul Blueprint (Complete)
- **Archived 4 Act Title Cards (`Generated References/Environments/TitleCards/`)** — completing **100% of all planned image asset libraries**!
- **Exported & Wired Hero & Act Loading Art (`oz/assets/art/scenes/`, `systems/level_transition.gd`)**:
  - Exported `title_hero_oz.jpg` (default hero key art) and `title_kansas_cyclone.jpg` (cyclone/storm transitions), and promoted the iconic Munchkinland spiral plaza (`munchkinland.jpg`) and Emerald City lion-fountain gates (`emerald_city.jpg`).
- **Gemini 4 Carbon Preparation (`08 Technical/Gemini 4 Carbon — 2026 Vivid GUI & Shader Overhaul Plan.md`)**: Authored the complete asset inventory, custom CanvasItem shader roadmap (gilded metallic sheen, frosted plum-velvet blur, liquid rose vitality bar), micro-interaction targets, and 3D ACES/Sobel-normal material polish plan for Phases P7.2–P12.2.
- **Verification**: `tools/smoke_check.gd` exited `0` (`SMOKE_OK`).


## Phase P7.2 — 2026 Vivid Shader-Driven GUI, Circular Party Wheel, Armament Dock & Couture Combat Perks (Complete)
- **GPU CanvasItem Shader Suite (`oz/ui/shaders/`)**: Authored `frosted_velvet_backdrop.gdshader` (obsidian-plum damask + drifting gold dust motes + Kansas mix), `circle_medallion.gdshader` (anti-aliased convex-glass circular portrait/icon mask, animated gold rim sweep, radial cooldown wipe), and `rapture_vignette.gdshader` (*Alice*-class crimson-thorn perimeter vignette).
- **Full `ref_03_gameplay_hud.jpg` HUD Realization (`oz/ui/widgets/`, `oz/ui/play_hud.gd`)**:
  - Built `party_medallion_wheel.gd` (bottom-left circular 5-portrait dial with 70×70 center Lead, 4 orbiting 44×44 companions, golden tether spokes, bond pips, and spring-scale swap pop).
  - Built `armament_dock.gd` (bottom-right 4 circular brass Armament medallions with live radial cooldown wipe & pulsing `[H] RAPTURE` readiness pill).
  - Built `allure_gauge.gd` (crested magenta-to-molten-gold liquid `ALLURE` bar with hung nameplate + faceted glowing `DESIRE` crystal plaque & rolling counter) and upgraded `rose_vitality_bar.gd` (5 multi-tier Crimson-Silver Roses on thorny vine with scattering petal particles on damage).
- **Modal & Logic Polish (`grimoire_menu.gd`, `shop_menu.gd`, `pause_menu.gd`, `dialogue_ui.gd`, `save_manager.gd`, `player_controller.gd`, `audio_manager.gd`)**:
  - Added left-row portraits, draping golden silk bookmark ribbon, and page-turn tweens/SFX to the Oz Grimoire.
  - Added scroll-wheel 3D turntable zoom and `+XX%` stat delta labels to *The Tailor of Vices* Boutique.
  - Fixed `SaveManager` slot persistence for `owned_items`, `equipped_outfits`, and `difficulty`, and wired real Couture combat perks (`+25%`/`+40%` Allure multiplier, `-15%` Sovereign Blink cooldown, and `+8` Lace Whip Mastery damage & `13.5m` reach).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script errors.


## Phase P8.2 — Dynamic Volumetric Cloud & Weather Skies (L1–L7) + 2026 Flagship Dorothy Overhaul (Complete)
- **Dynamic Volumetric Cloud, Cirrus & Seasonal Weather Sky System (`oz/ui/shaders/oz_dynamic_sky.gdshader`, `systems/world_kit.gd`, `L1–L7` regions)**:
  - Authored a real-time GPU `shader_type sky` dome featuring multi-stop Rayleigh gradients, Mie sun/moon forward scattering, high-altitude swept cirrus streaks, domain-warped 5-octave FBM cumulus clouds with directional sun-offset self-shadowing & silver-lining rims, organic `weather_variance` cloud-cover drift, twilight stars, Emerald aurora ribbons, and internal storm-cloud sheet lightning.
  - Wired biome-specific seasonal sky & weather presets across all 7 Acts (`kansas`, `munchkin`, `poppy`, `winkie`, `emerald`, `glinda`, `homecoming`), including live supercell storm-cloud buildup & lightning pulses in `farmyard.gd` (`WorldKit.set_sky_storm_factor`).
- **2026 Flagship Character Benchmark — Dorothy Gale (`actors/dorothy/dorothy_visual.gd`, `player_controller.gd`, `kansas_controller.gd`, `combat_fx.gd`, `ui/shop_menu.gd`, `systems/save_manager.gd`)**:
  - Rebuilt Dorothy from the ground up with zero blocky primitives: sculpted heart-shaped face, upturned nose, Cupid's-bow lips, ears with stud earrings, rosy freckled cheeks, almond eyes with dual-tone irises + pupils + twin specular catchlights + upper lashes + autonomous blinking eyelids + combat-reactive brows, articulated palm + thumb + 4-finger hands, 4-joint spring-physics twin braids with silk ribbon bows, and a dynamic 12-pleat skirt with 20 scalloped lace beadlets.
  - Built 3 custom spatial cloth shaders (3-tone woven linen gingham, anisotropic crushed velvet, iridescent starlight satin) and 5 authentic `set_outfit(id)` builds (`kansas_pinafore`, `dorothy_gingham`, `dorothy_velvet`, `dorothy_sovereign`, `dorothy_whip_plus`), eliminating brute-force mesh tinting on Dorothy's skin/eyes in both *The Tailor of Vices* Boutique and the live world, and animating live breathing/blinking/braid-sway/heel-clicks on the 3D Boutique turntable.
  - Upgraded Dorothy's dexterity & powers: turn-velocity banking, airborne jump/float pose & landing cushion, automatic + `[V]` whimsical Silver-Shoe Heel-Click flourish, shimmering Silver-Shoe Blink departure silhouette afterimages (`CombatFx.blink_afterimage`), expressive Armament cast animations (`play_cast`), and 3 distinct martial arts stiletto kick animations (Snap Kick, `360°` Spinning Heel Sweep, Leaping Starlight Pirouette Finisher).
- **Documentation & Verification**: Authored `08 Technical/Dorothy 2026 Flagship Character & Dynamic Sky Spec.md`, updated `03 Characters/Dorothy & Toto.md`, and verified all 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script/shader errors.


## Phase P9.2 — Playable Party 2026 Flagship Overhaul: Scarecrow, Tin Woodman, Cowardly Lion & Toto (Complete)
- **The Scarecrow (`actors/companions/scarecrow_visual.gd`, `scarecrow.gd`)**:
  - Rebuilt with woven burlap & obsidian crow-velvet spatial shaders, cross-stitched button eyes, 7-stitch grin, physics-swaying bent witch hat with brass gear badge & raven feather, split swallowtail coat physics, articulated 4-finger hands holding his gnarled staff + swinging brass skeleton key, curled-toe leather boots, 3 bespoke Couture builds (`scarecrow_classic`, `scarecrow_leather`, `scarecrow_obsidian`) with real Crow Scatter / Confusion perks, turn banking, and automatic / `[V]` hat-tip flourish.
- **The Tin Woodman (`actors/companions/tinman_visual.gd`, `tinman.gd`)**:
  - Rebuilt with brushed-steel / oxidized-rust spatial shader, glowing amber clockwork eyes, hinged jaw, funnel helm with spout/handle/spikes, living pulsing crimson Clockwork Heart inside a gilded filigree chest cage, continuously spinning brass waist/elbow/knee gears, twin steam boiler tanks, articulated 4-finger gauntlets, sculpted sabaton boots, etched crescent Woodsman Axe, 2 bespoke Couture builds (`tinman_classic`, `tinman_velvet` with crimson fringed sash & `+10` Axe Cleave perk), 2-stage alternating axe cleave animations, and automatic / `[V]` heart-tap flourish.
- **The Cowardly Lion (`actors/companions/lion_visual.gd`, `lion.gd`)**:
  - Rebuilt with directional feline fur shader, 22-tuft 2-tier windswept mane + braided mane locks with gold beads, blinking amber eyes with slit pupils & twin catchlights, whiskers, twitching ears, articulated fanged jaw with pink tongue, 2-segment 4-toe ivory-clawed legs, 2-segment physics S-tail, 2 bespoke Couture builds (`lion_classic` courage medal, `lion_primal` gilded ruby war-harness with wider/longer Roar Fear perk), turn banking, airborne pounce pose, and automatic / `[V]` mane-shake flourish.
- **Toto (`actors/companions/toto_companion.gd`) & Boutique Integration (`ui/shop_menu.gd`, `systems/save_manager.gd`)**:
  - Rebuilt with shaggy brindle terrier fur shader (monochrome-aware for L1/L7), bushy brows & whisker ruff, blinking eyes with twin catchlights, perking pointed ears, 3-toe paws, 2 Couture collars (`toto_classic` leather + silver star, `toto_silver_collar` 8-spike sterling silver collar + wider bark aura), playful play-bow flourish (`[V]`), and true `set_outfit` + live idle animation on *The Tailor of Vices* 3D turntable for all 5 playable party members.
- **Documentation & Verification**: Authored `08 Technical/Playable Party 2026 Flagship Character Spec.md` and verified all 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script/shader errors.


## Phase P10.2 — 2026 High-Fidelity Whimsies, Building Interiors, Desire Chests & Bespoke 3D Keepsakes (Complete)
- **Unified 2026 Whimsical Objects (`systems/world_kit.gd`, `systems/whimsy.gd`, `regions/munchkinland/landing_square.gd`)**:
  - Replaced all placeholder whimsy primitives with `WorldKit.build_whimsy_visual(area, kind, palette)` + live `_process` ambient animation: 2-tier swaying **Crystal Wind Chimes** (`prop_01_crystal_chimes.jpg`), ribbed-stem **Storybook Spotted Toadstools** with baby satellite mushrooms, 6-petal **Giggle-Bloom Fairy Lanterns** with dual counter-rotating gilded astrolabe rings, and **Gazebo Dance Rings** with 6 wrought-iron lantern bollards & orbiting starlight motes.
- **High-Fidelity Oz & Kansas Building Interiors (`systems/world_kit.gd`, `regions/kansas/farmyard.gd`, `systems/interior_pickup.gd`)**:
  - Upgraded `build_rich_interior()` with PBR plank floors, gothic arched stained-glass bay windows + draped plum velvet curtains (`prop_03_porcelain_urn.jpg`), 6-candle crystal-drop brass chandelier, four-poster quilted cottage beds, carved turned-leg counting desks with open ledgers/quills/candlesticks, rococo porcelain tabletop vases, mantle clocks, and tufted cabriole-leg settees.
  - Built `build_kansas_interior()` replacing all raw `_ks_prop` boxes across the Kansas Farmhouse (pot-belly cast-iron woodstove + kettle, iron-frame quilt bed, kitchen hutch, turned-leg table & chairs), Barn (twine-bound hay bales, horse stall, 8-spoke wagon wheel, workbench), and Chicken Coop (straw nesting boxes with eggs & perched chickens).
  - Upgraded `add_interior_activities()` with the brimming 16-crystal **Carved Walnut & Brass Desire Chest** (`prop_02_desire_chest.jpg`) + opening crimson-gold burst VFX, and **5 bespoke sculpted 3D Shattered Memory keepsakes** (`kansas_barn_diary`, `kansas_locket`, `munchkin_silver_ledger`, `munchkin_porcelain_mask`, `emerald_spectacles`).
- **Verification**: All 4 headless Godot 4.8 simulations (`smoke_check.gd`, `kansas_sim.gd`, `play_sim.gd`, `act34_sim.gd`) exited `0` with zero script/shader errors.


---

## 2026-11-25 — Phase P11.2 Complete (Live Store Outfit Sync Across All Levels, 2026 Flagship Sub-Characters Overhaul & Glossy Tactile Jewel Pause Menu)

### 1. Live Store Outfit & Object Synchronization Across All Levels (`systems/save_manager.gd`, `actors/dorothy/dorothy_visual.gd`, `actors/companions/*_visual.gd`, `actors/companions/toto_companion.gd`, `regions/kansas/toto.gd`)
- **Universal World Sync (`SaveManager.apply_outfit_to_world`)**: Upgraded group lookup to scan `player`, `toto`, `companions`, and `party` (with `"tin"` substring matching so `TinMan` and `TinWoodman` both match), resolving `Visual/Body` or nested `Body` children and invoking `set_outfit(resolved_id)` immediately on purchase or equip.
- **Reactive `SaveManager.state_changed` Listeners**: Connected Dorothy, Scarecrow, Tin Woodman, Cowardly Lion, Oz Toto, and Kansas Toto directly to `SaveManager.state_changed` so outfits and objects purchased in *The Tailor of Vices* appear instantaneously on every character in whatever level they are currently standing in — and persist seamlessly across all L1–L7 transitions.
- **Kansas L1 & L7 Couture Parity**: Updated `dorothy_visual.gd` to honor equipped store Couture (`dorothy_velvet`, `dorothy_sovereign`, `dorothy_whip_plus`) even in `greyscale` Kansas scenes (falling back to `"kansas_pinafore"` only for default gingham), and added `set_outfit()` + `SaveManager` sync to `regions/kansas/toto.gd` so Toto's Silver-Spiked Collar appears in Kansas L1 as well.

### 2. 2026 Flagship High-Fidelity Sub-Characters Overhaul (`systems/world_kit.gd`, `actors/enemies/puppet_munchkin.gd`)
- **Shared 2026 Sculpted Face & Articulated Hand Builders (`WorldKit._build_npc_face`, `_build_npc_hand`)**: Heart-shaped cranium, tapered jaw, sculpted nose bridge/tip, ears, almond sclera + iris + pupil + specular catchlight, arched brows, Cupid's-bow lips, optional forged-iron riveted eyepatch, and contoured palms with thumbs + 4 tapered fingers.
- **Locasta (`build_locasta_visual`)**: 12-pleat fluted starlight ballgown, sculpted 2026 face, braided silver hair, articulated fingered hands, crystal-ring scepter, and Northern Star halo.
- **Glinda (`build_glinda_visual`)**: 12-pleat snow-white & rose-silk ballgown, sculpted 2026 face, cascading auburn braids, fingered hands, ruby-star scepter & tiara.
- **Wicked Witch of the West (`build_west_witch_visual` — Baum 1900 PD canon)**: Chalk-pale gaunt 2026 face with single fierce amber eye & forged-iron riveted eyepatch, silver side braid, 10-pleat obsidian & crimson gothic corset gown with gold boning, fingered hands gripping a raven-pommel iron umbrella-staff.
- **Oscar Diggs / Humbug Wizard (`build_humbug_wizard`)**: Sculpted lace-up boots (zero box feet), gold watch chain on waistcoat, sculpted face with curled handlebar moustache & torus gold spectacles, silk top hat with tucked Omaha Fair ticket, fingered hands, and an upgraded Geared Brass Projector Console with glowing emerald lens & lever knobs.
- **Aunt Em & Uncle Henry (`build_kansas_farmer`, L1 & L7)**: Monochrome 2026 faces & fingered hands; 10-pleat prairie skirt & cameo pin for Aunt Em; sculpted lace-up boots, buckled suspenders, handlebar moustache & banded prairie hat for Uncle Henry.
- **6 Harnessed Field Mice (`build_mice_cart_visual`)**: Pink noses, glossy dark eyes with specular catchlights, inner/outer ears, and torus golden thread harnesses.
- **Rogue Munchkin Enforcers & Lollipop Guild Marshals (`puppet_munchkin.gd`)**: Exposed brass clockwork gear inside the cracked porcelain mask, 5-segment curved stitched grin, glowing eyes with specular catchlights, and sculpted leather boots with spats replacing blocky `BoxMesh` feet.

### 3. 2026 Glossy Tactile Jewel Pause / Main Menu Redesign (`ui/shell/pause_menu.gd`)
- Replaced the flat, tightly stacked dark rectangles with a generous `560×610` beveled modal card (`30 px` padding, `16 px` vertical spacing, `22 px` corners, `6 px` bottom 3D bevel), jeweled crest header + pill-framed `GAME PAUSED` subtitle, and recessed `✦ CURRENT OBJECTIVE` ribbon card.
- Engineered color-coded 3D-cushion jewel buttons (`_style_jewel_button` with `6 px` bottom cushion bevel, hover rim glow, pressed sink depth, text outlines, and `AudioFx` feedback):
  - **Hero Emerald Jewel CTA**: `▶   RESUME GAME` (`56 px` tall)
  - **2-Column Chunky Feature Tiles** (`58 px` tall): Royal Amethyst `📖 GRIMOIRE (J)` + Crimson-Ruby `♦ BOUTIQUE (B)` with live Desire Fragment counter badge
  - **Sapphire-Velvet Utility Stack** (`48 px` tall, `12 px` spacing): Save/Load, Settings & Controls, Restart Checkpoint
  - **Garnet Exit Footer** separated by a gold divider: `✕   Quit to Desktop`
- Upgraded the 3-Slot Save/Load sub-panel with individual recessed slot cards, jewel Save/Load/Delete buttons, `Esc` sub-panel return, and Kansas monochrome theme parity.

### Verified Headless Godot 4.8 Simulations (All Exited 0, Zero Script Errors)
- `smoke_check.gd`: `SMOKE_OK` (`L1–L7`)
- `kansas_sim.gd`: `KANSAS_OK` (`STORM_RUN_OK`, `DOOR_REVEAL_OK`, `HOUSE_LIFT_OK phase=7`)
- `play_sim.gd`: `PLAY_OK` (`LOCASTA_OK`, `BLINK dist=1.70`, `TIN_PATH_OK`, `TAB_CYCLE_OK leader=scarecrow`)
- `act34_sim.gd`: `ACT34_OK` (`POPPY_OK`, `WEST_OK`, `EMERALD_OK`, `GLINDA_OK`, `HOME_OK`, `ACT5_OK`, `ACT6_OK`, `ACT7_OK`)


---

## 2026-11-25 — Phase P12.2 Complete (Unified 2026 Royal Jewel Palette, Universal OrnateFrame Perimeter Fix, Dialogue/HUD Padding & Gemini 4 Carbon P1.3–P12.3 Master Plan)

### 1. Root-Cause Perimeter Fix for All Framed UI Panels (`ui/widgets/ornate_frame.gd`)
- Fixed the core Godot `PanelContainer` layout collision where `OrnateFrame` was shrunk into the inner `content_margin` rect and drew gold borders directly on top of dialogue text, buttons, and HUD labels.
- `OrnateFrame` now detects `get_parent() is PanelContainer` and expands to `Rect2(-position, parent.size).grow(-outer_pad)`, ensuring every gold filigree border hugs the outer card perimeter cleanly with guaranteed breathing room across the entire game.

### 2. Unified 2026 Obsidian-Plum, Burnished-Gold & Imperial-Emerald Palette (`ui/theme/oz_theme_factory.gd`, `ui/shell/pause_menu.gd`, `ui/shop_menu.gd`)
- Replaced the sporadic 7-color Pause Menu scheme with `OzThemeFactory.style_royal_button(...)` shared identically between the **Pause Menu**, **The Tailor of Vices Boutique**, and **Save/Load Slots**:
  - `primary` (Imperial Emerald `#16684A` + Burnished Gold rim) for Hero CTAs (`RESUME GAME`, `BUY & EQUIP`, `Save`)
  - `featured` (Royal Velvet Amethyst + Gold rim) for `GRIMOIRE (J)` and active Shop Character Tabs
  - `crimson` (Velvet Crimson-Rose + Gold rim) for `BOUTIQUE (B)`
  - `secondary` (Unified Obsidian Velvet + Antique Brass rim) for all utility actions (`Save/Load`, `Settings`, `Restart`, inactive Shop Tabs, `Close`, `Back`)
  - `danger` (Muted Velvet Garnet) for `Quit to Desktop` & Delete Slot
- Increased Pause Menu card sizing (`600×648`) and outer safe-zone padding (`46 px` horizontal, `38/36 px` vertical), plus widened Shop outer padding (`34/28 px`) and detail card padding (`22/16 px`).

### 3. Dialogue Pop-Up & HUD Safe-Zone Padding (`systems/dialogue_ui.gd`, `ui/theme/oz_theme_factory.gd`)
- Expanded `DialogueUI` content margins to `44 px` horizontal and `28/24 px` vertical, shifted the speaker nameplate to `x = 38`, and raised `make_panel_style` HUD padding to `26×18 px` so dialogue lines (e.g., `"Hee-hee!"`), `[E] continue ▸`, and top-left objective text sit cleanly inside the dark velvet interior without ever touching gold borders.

### 4. Gemini 4 Carbon One-Shot Master Plan (`09 Production/Gemini 4 Carbon - P1.3 to P12.3 One-Shot Master Plan.md`)
- Authored the complete **12-phase (`P1.3 → P12.3`) One-Shot Master Plan** in Obsidian covering: 2026 GPU UI shaders, live 3D Title Screen, Nano Banana asset pipeline integration, Companion Synergy Puzzles, Destructible Props, Velvet Sanctums, Side Quests (*Vile Requests*), Perfect Blink-Dodge, Style Rank, multi-phase bosses, act-by-act runtime expansion, and a ready-to-paste Carbon invocation prompt.


---

## 2026-11-25 — Phases P1.3 through P12.3 Complete (Gemini 4 Carbon One-Shot Retail & 2026 GUI Master Iteration)

### 1. Retail 360° Camera Floor-Clamp, Layer-1 Collision & DualSense Right-Stick (`systems/party_manager.gd`, `actors/dorothy/player_controller.gd`, `actors/dorothy/kansas_controller.gd`)
- Eliminated the under-the-floor camera bug across all 7 levels and all 5 playable characters via a triple-layer AAA guard:
  1. Dynamic max-pitch solver (`pivot_h - CAM_FLOOR_CLEARANCE` vs `spring_length`, capped at `-3.5°`) so looking upward stops gracefully above the bricks/grass and never sees beneath terrain slabs.
  2. Enabled `SpringArm3D` Layer-1 world collision (`SphereShape3D(0.22)`, `margin = 0.24`, party bodies excluded) + smooth scroll-wheel zoom (`2.5m–6.2m`).
  3. Added PlayStation DualSense / Xbox Gamepad Right-Stick 360° orbit & floor-safe pitch (`JOY_AXIS_RIGHT_X` / `JOY_AXIS_RIGHT_Y` with `0.16` radial deadzone) plus per-frame `Camera3D` world-Y floor enforcement.

### 2. 2026 Reference-True GPU UI Shaders, Live Title Screen, Gothic Pause Menu, Open-Book Grimoire, Boutique & HUD (`P1.3 → P3.3`)
- **Custom GPU Shaders (`ui/shaders/`)**: Added `ui_velvet_plaque.gdshader` (smoked bronzed-obsidian velvet micro-grain & gold hover sheen), `ui_book_parchment.gdshader` (aged royal-plum parchment with deckle edges & central spine crease), and `emerald_spectacles.gdshader` (`[G]` toggleable Baum-canon Locked Green-Tinted Spectacles optical lens!).
- **Winged Silver-Rose & Clockwork Crest (`ui/widgets/gothic_crest.gd`, `ui/widgets/ornate_frame.gd`)**: Added interlocking antique-brass corner cogwheels (`clockwork_gears = true`), multi-petal glowing Silver Rose crest, swept metallic feather wings, ribbon scroll banner, and floating Silver-Rose focus cursor.
- **2026 Retail Title Screen (`ui/shell/title_screen.tscn`, `ui/shell/title_screen.gd`, `project.godot`)**: Ken Burns animated hero key art (`title_hero_oz.jpg`), drifting emerald/gold embers, gothic bramble silhouettes, smoked bronzed-obsidian filigree plaque buttons (`CONTINUE`, `NEW JOURNEY`, `CHAPTER SELECT`, `LOAD SAVE`, `THE TAILOR OF VICES`, `SETTINGS`, `QUIT`), and live Silver-Rose cursor.
- **Unified Gothic Filigree Pause Menu (`ui/shell/pause_menu.gd`)**: Harmonized 1:1 with the Title Screen & Boutique (zero rainbow color clash), generous `48 px` safe-zone margins, embedded **Chapter Select (Acts I–VII)**, Save/Load Slots, and Title Screen return.
- **Open Leather-Bound Oz Grimoire (`ui/grimoire_menu.gd`)**: Stacked cream page-fan edges, 3 sculpted antique-brass clasps on right cover, glowing Silver-Rose active bookmark tab, 6 tabs (*Quests & Vile Requests*, *Companions*, *Armaments*, *Curios*, *Bestiary*, *Shattered Memories*), and direct Curio equipping.
- **Tailor of Vices Boutique (`ui/shop_menu.gd`, `ui/widgets/shop_item_icon.gd`)**: Added 12-spoke zodiac brass ring dais + volumetric theatrical spotlight cone, 6th **`✦ Curios`** tab with hovering shoe-relic halo preview, and `INSPECT IN GRIMOIRE` shortcut.
- **Diegetic Gameplay HUD (`ui/play_hud.gd`)**: Added `CURRENT OBJECTIVE` `◈` diamond formatting + live `• Vile Request (x/y)` sub-objective line, animated **Style Rank Emblem** (`D · DARING` → `★ SOVEREIGN · 2.25× DESIRE`), and `[G]` Green-Tinted Spectacles lens toggle.

### 3. Combat Mastery, Synergy Puzzles, Velvet Sanctums, Side Quests & Multi-Phase Bosses (`P4.3 → P12.3`)
- **Combat & Progression (`systems/save_manager.gd`, `actors/dorothy/player_controller.gd`)**:
  - **Silver Mirage (Perfect Blink-Dodge)**: Blinking near active threats triggers a silver-starlight stun ring, `+26` Style points, and bonus Desire.
  - **Combo & Allure Style Rank (`D → C → B → A → S → ★ SOVEREIGN`)**: Multiplies Desire Fragment gains up to `2.25×` (`3.37×` in New Game+).
  - **4 Silver-Shoe Curios / Charms**: *Echoing Silver Heel* (`+10` AoE wave on 3rd kick), *Thorn of Allure* (`+35%` vs Bound/Enamored), *Tin Clockwork Locket* (`6 Max HP` + heal on boss ground), and *Winged Cap Sigil* (`25%` faster Blink).
- **Act-by-Act Expansion (`systems/oz_encounters.gd` + all 7 region scripts)**:
  - **L1 Kansas**: *The Dropping Barometer* side quest (Storm Barometer + Aunt Em's Silver Thimble).
  - **L2 Munchkinland**: *Vile Request: Sugar & Chains* (Guild Tax Coffers + Scarecrow Crow-Bell Totem), Toto Scent Cache, 8 destructible porcelain urns, **Velvet Sanctum of Echoes**, and Phase-II Marshal Whirlwind AoE telegraph.
  - **L3 Poppy Canyon**: *Vile Request: Queen's Lost Scouts* Scent-Chimes, **Kalidah Shadow-Chimera** mini-boss, and **Velvet Sanctum of Thorns**.
  - **L4 Winkie Castle**: *Vile Request: Unchained Iron* Slave-Shackle Pylons, **Sanctum of the Winged Cap**, and Phase-II Witch Winged-Monkey flanking dive telegraphs.
  - **L5 Emerald City**: *Vile Request: Behind Green Glass* Humbug Illusion Seals (`[G]` Spectacles) and **Velvet Sanctum of Clockwork**.
  - **L6 Glinda's Court**: *Vile Request: China Country Harmony* Alabaster Porcelain Chimes & Rose-Quartz Urns.
  - **L7 Kansas Homecoming**: Interactive **Porch Memory Album** and automatic **`★ THE VELVET ROAD` (New Game+)** unlock!

### Verified Headless Godot 4.8 Simulations (All 5 Exited 0, Zero Script Errors)
- `smoke_check.gd`: `SMOKE_OK` (`L1–L7`)
- `kansas_sim.gd`: `KANSAS_OK`
- `play_sim.gd`: `PLAY_OK`
- `act34_sim.gd`: `ACT34_OK` (`L3–L7`)
- `retail_p3_sim.gd`: `TITLE_SCREEN_OK`, `STYLE_RANK_OK`, `CURIO_CHARM_6HP_OK`, `VILE_REQUEST_OK`, `VELVET_ROAD_NG_PLUS_OK`, `CAMERA_FLOOR_CLAMP_OK`, `MUNCHKIN_SANCTUM_AND_PUZZLES_OK`, `GRIMOIRE_6_TABS_OK`, `BOUTIQUE_6_TABS_OK`, `RETAIL_P3_ALL_OK`


---

## 2026-11-25 — Post-P12.3 Playtest Polish Hotfix (Portrait Crop, Dialogue Layering, Solid Interior Walls, 2-Way Kansas Gate & Z/C Input Fix)

- **Uncropped Circular Portrait Medallions (`ui/shaders/circle_medallion.gdshader`, `systems/dialogue_ui.gd`):** Pulled the circular alpha mask (`0.460..0.478`) and brass bezel (`0.402..0.476`) cleanly inside the UV quad with a `0.022` anti-aliased margin, and locked `_portrait_frame`/`_portrait_tex` to `SIZE_SHRINK_CENTER` `96×96` square `STRETCH_SCALE` so no character portrait ring ever clips.
- **Dialogue Tucked Behind All Menus (`systems/dialogue_ui.gd`, `ui/grimoire_menu.gd`):** Lowered `DialogueLayer` from `layer = 80` to `layer = 18` (strictly below Grimoire `28`, Boutique `30`, and Pause Menu `100`) and auto-hid `_box` while `get_tree().paused` (restoring seamlessly on close). Also moved Grimoire's `BookmarkRibbon` onto a full-rect overlay on `cover` so it drapes cleanly from the top-right corner instead of overlapping text.
- **Solid 4-Wall Interior Containment (`systems/world_kit.gd`, `regions/kansas/farmyard.gd`, `regions/munchkinland/landing_square.gd`, `regions/kansas/homecoming.gd`):** Added `WorldKit.add_interior_wall_colliders(...)` and `set_interior_colliders_enabled(...)` across every Oz & Kansas interior so players are physically contained within the 4 walls until pressing `E` to exit.
- **Solid Kansas Chicken-Run Fence & Two-Way Swinging Gate (`systems/world_kit.gd`):** Added 5 solid `StaticBody3D` fence wing colliders (`CoopFenceColliders`) plus a solid closed gate leaf (`CoopGateSolid`) that smoothly disables and swings naturally **away from Dorothy** (`+95°` entering, `-95°` exiting) based on her approach side.
- **Unbound `Z` & `C` from 360° Camera Orbit (`project.godot`, `actors/dorothy/player_controller.gd`):** Rebound `camera_left`/`camera_right` to `[` / `]` so `Z`/`X` cleanly cycle Dorothy's 4 Armaments and `C` casts her active superpower (with a helpful HUD toast if pressed before claiming the Silver Shoes).
