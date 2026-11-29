---
title: Gemini 4 Carbon — P1.5 to P12.5 Master Plan (True 2026 Visual Fidelity, Gameplay Depth & Optional OpenXR VR)
type: production
status: active
tags:
  - oz
  - oz/production
  - oz/roadmap
  - oz/carbon
  - oz/2026-fidelity
  - oz/vr
updated: 2026-11-29
---

# *Oz: The Road Home* — Gemini 4 Carbon Master Plan (`P1.5 → P12.5`)

> [!NOTE] **Multi-Cycle Quality-First Cadence (`P1.5 → P12.10`):**
> To prioritize unhurried AAA craftsmanship over cramming everything into one run, the grand 2026–2027 vision below is now staged cleanly across **6 sequential Major Carbon Cycles** in [[Multi-Cycle Carbon Roadmap (P1.5 to P12.10)]]:
> - **`P1.5 → P12.5` (Cycle 5 — UP NEXT):** Track A 2026–2027 Lighting (`AgX`, `SDFGI`/`SSIL`/`SSAO`/`SSR`, `VolumetricFog`, `AreaLight3D`), full 8+ PBR/SSS/Velvet/Tin shaders, `CameraAttributesPractical` Bokeh DoF, unified 9-Act `vignette_director.gd`, 2026–2027 gameplay HUD polish & smooth walk-to-mark staging.
> - **`P1.6 → P12.6` (Cycle 6):** Track B Sculpted `.glb` Hero Characters & Creatures (15 turnaround sheets), `SpringBoneSimulator3D`, `LookAtModifier3D`, 2-bone Foot-IK & 5-viseme blend shapes.
> - **`P1.7 → P12.7` (Cycle 7):** Vast Rolling-Terrain Open Worlds (`Terrain3D`), sinuous walled S-curve YBR (`Path3D`), multi-tier Winkie Iron Castle courtyard & chunk streaming.
> - **`P1.8 → P12.8` (Cycle 8):** GTA V-Style `[M]` Interactive World Map, `[R]` Guide Back to Yellow Brick Road GPS, rotating radar, firefly trails & 40-Second Rule off-road POIs.
> - **`P1.9 → P12.9` (Cycle 9):** ElevenLabs Neural Voice Pack, adaptive orchestral score & Boss/Combat mastery.
> - **`P1.10 → P12.10` (Cycle 10):** Optional OpenXR VR Diorama, 60 FPS retail optimization & signed Gold Master release.

> **Core Diagnosis (Updated 2026-11-29 after Post-`P12.4` Polish Passes 1–28):**
> Across 28 intensive playtest polish passes, we have already established a rock-solid playable foundation: symmetrical 16:9 cinema-safe GUI & universal Party Medallion Wheel, 8 custom seamless PBR textures, genuinely carved-out underground Kalidah chasms (450+ MultiMesh granite rocks + 22m 4-tier sculpted gloomy pit), articulated hip+knee / 8-leg adversary locomotion, 3 live Spyro-style 360° action vignettes, universal zero-occlusion front-facing dialogue staging, non-interrupting FIFO dialogue queueing, auto-trigger approach dialogue, contextual auto-lead switching, and character-consistent `E` / `F` / `C` controls.
>
> **Mission of `P1.5 → P12.5`:** Elevate **everything we have built AND the full planned scope** from strong indie 3D to **True 2026–2027 AA/AAA Stylized Dark-Fairytale Fidelity** — benchmarked directly against *GTA VI* (RAGE 9), *GTA V Enhanced*, and *Fortnite* (UE5.5+ Stylized AAA) and translated to **Godot 4.8 Forward+ Metal** (see full deep-research blueprint in [[2026-2027 AAA Visual & GUI Benchmark (GTA VI, GTA V, Fortnite → Godot 4.8)]]). Focus squarely on **eliminating blocky primitive geometry** (Track A in-engine shaders/lighting/terrain/DoF + Track B sculpted `.glb` characters & props), **character & object visual depth**, **cinematic 360° vignette & gameplay HUD polish**, 15-minute-per-act world density, and optional **OpenXR VR**.

---

## 1. Visual & Material Leap: Pushing Worlds & Characters to True 2026

| Pillar | Current Foundation (Post-Pass 28) | `P1.5 → P12.5` Target (True 2026) |
| --- | --- | --- |
| **Seamless PBR Texture Pipeline** | 8 custom seamless PBR albedos installed (`kansas_prairie_dust`, `munchkin_cobble_meadow`, `poppy_meadow_soil`, `forest_pine_bark`, `kalidah_granite`, `kalidah_pit_slate`, `china_porcelain_glaze`, `silver_cobble_ybr_worn`) — 5 wired live | Wire ALL 8 textures across every biome (`Kansas`, `Munchkinland`, `Poppy Field`, `Kalidah Wilds`, `China Country`) + generate normal/roughness/AO companion maps & expand [[PBR Texture & Environment Prompt Library]] for Winkie basalt, Emerald marble, and Quadling rose-alabaster. |
| **Skin, Fabric & Metal Shaders** | `StandardMaterial3D` albedo + roughness | Custom **Subsurface Scattering (SSS)** skin tint, **Anisotropic Silk/Velvet Fresnel sheen** (Dorothy's gingham/corset, Glinda's rose gown, Witch's lace), **Micro-scratched Brushed Tin PBR** on Tin Man, and **Procedural Fur-Shell Parallax** on Lion, Toto & Kalidah Beasts. |
| **Lighting, Volumetric Chasms & Post** | Single DirectionalLight + basic fog + unshaded abyssal void | **Godot 4.8 Volumetric Fog + God-Rays** (dramatic mist shafts rising out of Chasm 2's 22m carved gloomy pit & filtering through the dark forest canopy), **SSAO + SSIL** (real-time Yellow Brick Road gold bounce-light onto Dorothy's dress & legs), **ACES Filmic Tonemapping + Chromatic Bloom**, and **Regional Color-Grading LUTs** (Kansas Silver-Gelatin Noir → Munchkinland Candy-Gloom → Kalidah Slate-Dusk → Poppy Crimson Haze → Winkie Iron Storm → Emerald Cathedral Neon → Quadling Rose-Gold). |
| **World Materiality & Carved Terrain** | 3 segmented Kalidah plateaus with 100% open carved chasms, 450+ MultiMesh granite teeth & 22m 4-tier gloomy pit | **Triplanar PBR Ground & Cliff Relief Shaders** (normal-mapped mortar grooves on YBR, wet stone speculars in Winkie Keep & Chasm 2 cliffs, glazed porcelain reflections in China Country), **Ambient Falling Pebbles & Wind-Swaying Hanging Roots** in both chasms, **Interactive Foliage Bending** for all 5 party members, and **3D Volumetric Cloud Decks + Distant Emerald City Parallax Silhouettes**. |
| **GUI Vivid 2026 Micro-Detail** | Symmetrical 16:9 cinema-safe HUD, universal Party Medallion Wheel, clickable `[E]` continue chip, 2026 Arcane Hourglass | **Animated Gold-Leaf Specular Sheen** sweeping across unlocked medallions, **Auto-Lead Swap Medallion Pulse & Gilded Callout Banner** (e.g. Lion gold flash after Chasm 1 counsel, Tin Man silver flash after Chasm 2 counsel, Dorothy silver flash at Glinda's pad), **Dynamic Controller Glyph Auto-Swap** (PS5 DualSense `✕ ○ □ △` / Xbox `A B X Y` / Switch `B A Y X` / Keyboard `[E][F][C]`), **Live 3D Particle Embers** in Grimoire & Boutique, and **Directional Damage Vignette + Hit-Confirm Reticle**. |

---

## 2. Dynamics, Dexterity & Character Physicality (`P3.5 → P4.5`)

Building directly on [[Adversary Limb Locomotion & Dexterity Spec]], synchronized party walk/run gaits, personal-space formation separation, Jump-Stomp vase smashing, and Toto's failed vase mini-stomp:

1. **Zero-Scooting Foot-IK & Weight Transfer (All 5 Party Members + All Adversaries)**:
   - Upgrade procedural limbs with **smooth curved `SurfaceTool` lofted anatomy** (eliminating visible sphere seams at shoulders, elbows, hips, and knees) and **2-bone Foot-IK ground planting** on stairs, slopes, fallen pine logs, and uneven terrain.
   - Add **grounded paw/claw contact dust puffs**, **subtle torso roll & counter-rotation** on Lion, Toto, Kalidah Beasts, Poppy Chimera, and Giant Forest Spider, and **authentic weight-bearing inertia** (lean into turns, braking foot-plant on stop, anticipation crouch before jumps/pounces).
2. **Secondary Cloth, Hair, Ear & Straw Motion**:
   - Velocity-driven **skirt/hem & braid physics** on Dorothy; **floppy loose-jointed straw tufts & hat brim bounce** on Scarecrow; **subtle chest-gear & joint-steam puffs** on Tin Man; **golden mane ripple & tail sway** on Lion; **floppy ear bounce & excited tail wag** on Toto.
3. **Expressive Dialogue Dexterity & Smooth Walk-to-Mark Staging**:
   - Upgrade `Party._stage_party_for_dialogue()` from instant snap to a **crisp `0.35s` walk/trot-to-mark** where all playable characters naturally step into their evenly spaced front-facing arc and turn to face the NPC/speaker.
   - Add **Dynamic Eye-Look-At**, **micro-breathing + eye-blinking**, **speaker hand/head gestures** (pointing toward Chasm 1, the Towering Pine, the Emerald Throne, or Glinda's Road Home pad), and **real-time viseme mouth blend** synced to an optional **ElevenLabs / Neural Voice Pack** (preserving our global non-interrupting FIFO `DialogueUI` queue & TTS pronunciation normalizer).
4. **Tactile Combat & Character-Action Juice (Golden Control Rule)**:
   - Enforce the **Golden Control Rule** across every level: **`E`** = universal world interact/dialogue/doors/whimsy, **`F`** = each character's signature primary verb (Dorothy Kick, Scarecrow Caw, Tin Man Axe — including 3-strike Towering Pine chopping with hip-torque, wood-chip bursts & progressive trunk lean, Lion Roar, Toto Sonic Bark & cute failed vase mini-stomp), **`C`** = each character's equipped signature superpower (Dorothy Silver Heel-Click ×3 on Glinda's pad, Lace Whip, Oil-Slick Slide, etc.), paired with **contextual Auto-Lead Switching** after story dialogues.
   - Add **directional hit-stop**, **weapon arc ribbons & metallic axe/shoe sparks**, **parry spark bursts**, **controller haptics/rumble** (DualSense/Xbox/Switch), and **solid interactive environmental physics** (shattering porcelain shards, splashing Glinda pool ripples, falling pine debris clouds).

---

## 3. True 15-Minute-Per-Act Pacing & Mechanical Depth (`L1 → L7`)

Every single one of the **9 playable levels** gets upgraded to a rich, unhurried **15+ minute experience** with zero filler, preserving strict 1900 Baum book chronology (`L1 → L2 → L3a → L3b → L4 → L5 → L6a → L6b → L7`):

1. **L1 · Kansas (`15 min`)**: Wire `kansas_prairie_dust.jpg` PBR soil, expand pasture & creek culvert, add 3-hen herding minigame through the swinging coop gate, Storm Barometer & Barn Heirloom secrets, and interactive Cyclone wind-gust debris dodge.
2. **L2 · Munchkinland (`20–25 min`)**: Wire `munchkin_cobble_meadow.jpg` PBR village greens, multi-terrace village markets, 2-phase Lollipop Guild Marshal with parryable telegraph, and hidden subterranean Munchkin Debt Vault.
3. **L3a · Kalidah Wilds (`15–20 min`)**: Enhance both carved-out chasms with volumetric mist shafts, swaying roots & ambient falling pebbles; add **3rd Rope-and-Boulder Gorge Puzzle** (Scarecrow triggers crow-counterweight + Tin Man chops pine bridge), **Alpha Kalidah Matriarch** mini-boss with articulated pounce telegraphs, and **12+ Whimsies + River Raft Crossing** (Baum Ch. 8!).
4. **L3b · Deadly Poppy Field (`15–20 min`)**: Wire `poppy_meadow_soil.jpg` PBR earth beneath multiplied scarlet poppies, raised Clear-Air bluff terraces with 2 Field-Mouse Scout rescues, Wildcat Ambush before Mouse Queen coronation, and tactical Mice Cart escort with visible animated harness mice.
5. **L4 · Winkie Iron Castle (`20–25 min`)**: Climbable outer ramparts, Winkie Forge interior, wet basalt courtyard speculars, Winged Monkey rooftop dive telegraphs, and 3-phase Wicked Witch of the West boss arena.
6. **L5 · Emerald City (`20–25 min`)**: Walk-in Tailor of Vices couture showroom, `[G]` Green Spectacles optical-illusion treasure hunt across East/West Market Terraces, and live smooth-envelope Hot-Air Balloon launch sequence.
7. **L6a · Fighting Trees & Dainty China Country (`15–20 min`)**: Expanded 4-Oak Orchard Gauntlet, climbable porcelain stile wall, glazed `china_porcelain_glaze.jpg` specular reflections, delicate "Don't Break the Porcelain" optional bonus challenge in the Delft village, and **Giant Forest Spider** multi-phase web-arena boss with broodling waves & articulated 8-leg tetrapod stalking.
8. **L6b · Quadling Country (`15 min`)**: 3 Alabaster Reflecting Pool chime puzzles with volumetric water caustics, Quadling Hammer-Heads ridge overlook (Baum Ch. 22!), distant Emerald City skyline behind the party on the northern horizon, Glinda's full party farewell & Dorothy auto-lead `3× [C]` Silver Heel-Click ceremony.
9. **L7 · Kansas Homecoming (`15 min`)**: Interactive Porch Memory Gallery (view all unlocked Shattered Memories in 3D), Aunt Em & Uncle Henry reunion with walk-to-mark staging, and **`★ THE VELVET ROAD` (New Game+)** modifier unlock.

---

## 4. Spyro: Year of the Dragon-Style Dynamic 360° Action Vignettes (`P6.5 → P10.5`)

Building directly on our **3 live 360° vignettes** (Kalidah Chasm 1 Lion's-Mane Ride Leap, Kalidah Chasm 2 Single-File Fallen Pine Crossing, and Poppy Field Scarecrow+Tin Man Lion-Lift onto Mice Cart), unify and polish all set-pieces under a reusable `systems/vignette_director.gd` (short `2–4s`, zero-cut orbiting 360° camera, non-interrupting FIFO dialogue sync, cinema letterbox bars, and dynamic secondary particles):

1. **L1 · Kansas Farmyard — Cyclone House Lift-Off & Toto Cellar Dash**: Low-angle 360° spiral camera rising with the farmhouse as the prairie spins beneath Dorothy and Toto leaps into her arms.
2. **L2 · Munchkinland — Silver Shoes Claim & Companion Unlocks**:
   - **Silver Shoes Claim**: Sweeping 360° sparkle orbit around Dorothy's feet as the Silver Shoes lock on with chime bursts.
   - **Freeing the Scarecrow**: 360° orbit as Dorothy unties him from the cornfield pole, he tumbles comedically onto the straw, bounces upright, and tips his hat.
   - **Oiling the Tin Man**: 360° close orbit as the oil-can mists his rusted joints, gears click back to life, and he flourishes his gleaming axe.
   - **Calming the Cowardly Lion**: Heroic low-angle orbit as the Lion shakes off his timidity and lets out a golden mane-flaring roar.
3. **L3a · Kalidah Wilds — Chasm 1 Mane-Ride Leap & Chasm 2 Pine Fell + Crossing (Upgrade Existing!)**:
   - **Chasm 1**: Upgrade existing Lion's-Mane Ride Leap with clutching hand-poses, wind-streaked fur/braids, crouching coil anticipation, and granite dust landing bursts.
   - **Chasm 2**: Upgrade existing Towering Pine fell + single-file log crossing with a sweeping canyon-wide 360° shot watching Tin Man's 3rd `F` axe cleave, the giant pine creaking and crashing across the 22m carved gloomy pit with a dark slate dust & root-snap plume, then smooth single-file balance-walking across the trunk.
4. **L3b · Deadly Poppy Field — Lion-Lift & Field Mouse Rescue Cart (Upgrade Existing!)**:
   - Upgrade existing Scarecrow & Tin Man 360° Lion-lift with animated arm-cradling poses and a joyful low-to-ground 360° tracking shot as animated Field Mice hitch their silk harness and lean into pulling the cart out of the scarlet poppies.
5. **L4 · Winkie Country — Melting the Wicked Witch of the West**: Dramatic high-contrast 360° orbit around the Witch as Dorothy splashes the water bucket, emerald steam erupts, and the Witch dissolves down to her pointed hat & Golden Cap while the Winged Monkeys kneel.
6. **L5 · Emerald City — Toto Pulls the Curtain & The Great Balloon Escape**:
   - **Curtain Reveal**: Tight playful 360° swoop following Toto dashing behind the green velvet curtain and yanking it open to expose the sculpted 2026 Humbug Wizard frantically pulling levers.
   - **Balloon Ascent**: Sweeping upward 360° skyward orbit as the smooth silk hot-air balloon snaps its moorings and drifts into the emerald clouds while Dorothy & Toto sprint beneath it.
7. **L6a · Dainty China Country — Porcelain Stile Vault & Giant Spider Fall**: Graceful 360° arc as the party vaults over the glazed china wall (Scarecrow/Lion balancing carefully!) and a victorious low-angle orbit when the Lion slays the Giant Forest Spider and the forest beasts crown him King.
8. **L6b · Quadling Country — Glinda's Silver Heel-Click Ceremony**: Iconic 360° ascending swirl around Dorothy as she hugs Scarecrow, Tin Man, and Lion goodbye, clicks her Silver Heels three times with `[C]`, and lifts off in a dazzling silver spiral.
9. **L7 · Kansas Homecoming — Aunt Em & Uncle Henry Reunion**: Warm, slow 360° sepia-to-silver homecoming embrace on the prairie yard with Toto bounding around their heels.

---

## 5. Optional OpenXR VR Support Roadmap (Meta Quest 3 / Apple Vision Pro)

Godot 4.8 ships with native **`OpenXR` (`XRServer`, `XROrigin3D`, `XRCamera3D`, `XRController3D`)**:
- **Phase VR-1 (Diorama Third-Person VR — Zero Motion Sickness!)**: Like *Moss* & *Astro Bot*, render Oz as a **living tabletop/life-size 3D diorama** where the player looks around with full 6-DoF head tracking while controlling Dorothy & the party with DualSense / Quest Touch / Vision Pro hand-pinch + gamepad.
- **Phase VR-2 (Optional First-Person Inspection & Boutique Mirror)**: Toggleable 1st-person view inside interiors & The Tailor of Vices with snap-turn (`30°` increments) and vignette comfort blinders.
- **Target Platforms**: **Meta Quest 3 / 3S** (native Android OpenXR APK export) and **Apple Vision Pro** (Godot 4.8 visionOS Metal/OpenXR compositor).

---

## 6. Phase Execution Order (`P1.5 → P12.5`)

*(Full technical specifications & GTA VI / GTA V / Fortnite → Godot 4.8 mappings live in [[2026-2027 AAA Visual & GUI Benchmark (GTA VI, GTA V, Fortnite → Godot 4.8)]].)*

- **P1.5**: Full 8+ Custom PBR Material Pipeline & Non-Blocky Ground (`Terrain3D` / displaced heightmaps, `Decal` weathering/puddles/cracks, normal/roughness/ORM maps, Velvet Fresnel, Skin SSS, Brushed Tin, Stylized Rim-Light & Triplanar YBR/Chasm Shaders).
- **P2.5**: Godot 4.8 Forward+ Metal 2026–2027 Lighting Overhaul (`AgX` Tonemapper, `SDFGI` + `SSIL` + `SSAO` + `SSR`, `VolumetricFog` + localized `FogVolumes` in Chasm 2 / Poppy / Emerald, `AreaLight3D` windows/arches, Regional Color-Grading LUTs).
- **P3.5**: Non-Blocky Hero Characters & Living Dexterity (Track B Sculpted `.glb` Character Pipeline built directly from our 15 archived turnaround sheets — see [[Hero 3D Character & Creature Pipeline (Turnaround Sheets → Sculpted .glb in Godot 4.8)]] — via `systems/hero_visual_loader.gd` with automatic procedural fallback, 5-viseme facial blend shapes, native Godot **`SpringBoneSimulator3D`** cloth/braid/mane/ear physics, **`LookAtModifier3D`** gaze tracking, 2-bone Foot-IK, and Smooth Walk-to-Mark Dialogue Staging).
- **P4.5**: Combat Feel, Controls & Juice Pass (Golden `E`/`F`/`C` Control Audit, Directional Hit-Stop, Weapon Arc Trails, Parry Sparks, Pine-Chop Wood Chips, Multi-Whimsy Combo Popups, DualSense/Xbox/Switch Rumble Haptics).
- **P5.5**: 2026–2027 Gameplay HUD, GTA-Style Cartography Map & Cinematic Vignette Polish (**`CameraAttributesPractical` Physical Bokeh Depth-of-Field** + lens breathing in dialogue/vignettes, GTA-inspired smooth camera glide & gold medallion pulse on Auto-Lead Swap, shader-driven HUD sheen, Dynamic PS5/Xbox/Switch/KB Glyph Auto-Swap, world-space diegetic beacons, and **`[M]` Interactive World Map + Rotating Radar + `[R]` Guide Back to Yellow Brick Road** — see [[Vast Open-World Terrain, Winding Yellow Brick Road & GTA-Style Cartography Map (P1.5–P12.5)]]).
- **P6.5 → P10.5**: Vast Rolling-Terrain Open-World Expansion (`Terrain3D` hills & valleys + sinuous `Path3D` walled Yellow Brick Road + `systems/world_streamer.gd` + 40-second off-road POI density + multi-tier Winkie Iron Castle courtyard/ramparts/catwalks), Sculpted `.glb` Organic Foliage/Props (zero cone-stack trees!), and Unified `vignette_director.gd` across all 9 Acts (`L1` through `L7`, including River Raft in `L3a` and Hammer-Heads in `L6b`).
- **P11.5**: Optional OpenXR VR Diorama Rig (`systems/vr_manager.gd`) with automatic desktop fallback.
- **P12.5**: Full 5-Suite + VR/Controller Headless QA, 60 FPS Apple Silicon Metal Profiling, Obsidian Sync & Signed Release.
