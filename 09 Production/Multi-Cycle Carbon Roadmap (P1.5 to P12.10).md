---
title: Multi-Cycle Carbon Roadmap (P1.5 to P12.10 — Quality-First Retail Progression)
type: production
status: active
tags:
  - oz
  - oz/production
  - oz/roadmap
  - oz/carbon
  - oz/retail
updated: 2026-11-29
---

# *Oz: The Road Home* — Multi-Cycle Gemini 4 Carbon Roadmap (`P1.5 → P12.10`)

> **Core Philosophy — Quality Runs Over Cramming:**
> Reaching true **2026–2027 AAA stylized fidelity** (benchmarked against *GTA VI*, *GTA V Enhanced*, and *Fortnite* in Godot 4.8 Forward+ Metal) requires dedicated, focused craftsmanship per major pillar rather than rushing everything into one overcrowded cycle.
>
> **Strict Sequential Rule (Zero Phase Skipping):**
> - Every major cycle executes strictly in order: **`1.5 → 1.6 → 1.7 → 1.8 → 1.9 → 1.10`** (and `1.11+` for post-launch expansions).
> - Inside every cycle, sub-phases execute strictly in order (**`P1.x → P12.x`**), ending with full headless QA (`exit 0`), 60 FPS Apple Silicon Metal profiling, and an explicit status bump in [[Prototype Progress Log]].

---

## Master Cycle Progression Tracker (`P1.0 → P12.10`)

| Major Cycle | Codename / Focus | Primary Deliverables | Status | Companion Spec |
| --- | --- | --- | --- | --- |
| **`P1.0 → P12.2`** | *Foundation* | Core 9-level spine, party swap, combat, 2026 GUI shell | **DONE** | [[Retail Completeness Audit & Phase P6-P12 Roadmap]] |
| **`P1.3 → P12.3`** | *Carbon One-Shot* | Unified dark-velvet/gold GUI palette, 360° floor-safe camera, Boutique & Grimoire overhaul | **DONE** | [[Gemini 4 Carbon - P1.3 to P12.3 One-Shot Master Plan]] |
| **`P1.4 → P12.4`** | *Carbon Master + Passes 1–28* | Viseme lip-sync, all-party `Z/X/C` kits, `L3a Kalidah Wilds` (carved chasms!) & `L6a China Country`, 3 live 360° vignettes, 8 PBR textures, articulated adversary rigs, zero-cutoff dialogue queue, auto-lead switching & Golden `E`/`F`/`C` controls | **DONE** | [[Gemini 4 Carbon - P1.4 to P12.4 Master Plan]] |
| **`P1.5 → P12.5`** | **Cycle 5 · 2026–2027 Lighting, PBR Shaders, Vignettes & Gameplay HUD (Track A)** | Wire all 8+ PBR textures + Normal/Roughness/AO + Velvet/SSS/Tin/Rim shaders; Godot 4.8 **`AgX` + `SDFGI` + `SSIL` + `SSAO` + `SSR` + `VolumetricFog`/`FogVolumes` + `AreaLight3D`**; **`CameraAttributesPractical` Bokeh DoF**; unified `vignette_director.gd` (all 9 Acts); 2026–2027 gameplay HUD (auto-lead pulse, shader sheen, PS5/Xbox/Switch/KB glyph auto-swap) & smooth walk-to-mark dialogue staging. | **NEXT (UP NOW)** | [[Gemini 4 Carbon - P1.5 to P12.5 Master Plan]] & [[2026-2027 AAA Visual & GUI Benchmark (GTA VI, GTA V, Fortnite → Godot 4.8)]] |
| **`P1.6 → P12.6`** | **Cycle 6 · Non-Blocky Sculpted `.glb` Heroes, NPCs & Living Dexterity (Track B)** | Convert our **15 archived hero turnaround sheets** (`09 Production/Hero Character Sheets/`) into sculpted `.glb` models via `systems/hero_visual_loader.gd` (with procedural fallback); native **`SpringBoneSimulator3D`** cloth/braid/mane/veil/ear physics, **`LookAtModifier3D`** gaze tracking, 2-bone Foot-IK, and 5-viseme facial blend shapes across all 5 playable heroes, Kansas family, Locasta, Glinda, Oscar Diggs, Field Mice Cart & Orchard Guardian. | **PLANNED** | [[Hero 3D Character & Creature Pipeline (Turnaround Sheets → Sculpted .glb in Godot 4.8)]] |
| **`P1.7 → P12.7`** | **Cycle 7 · Vast Rolling-Terrain Open Worlds & Sinuous Winding Yellow Brick Road** | Replace flatlands with **`Terrain3D`** rolling hills & valleys (`450m–900m` regions), sinuous walled S-curve Yellow Brick Road (**`Path3D` + Godot Road Generator + Terrain3D Connector**), multi-tier **Winkie Iron Castle Courtyard** (`04_winkie_iron_castle_courtyard.jpg` with wet cobbles, cistern well, twin staircases, ramparts & chain catwalks), `Decal` puddles/cracks/petals, sculpted `.glb` organic trees/foliage (zero cone-stacks!), and `100m` chunk streaming (`systems/world_streamer.gd`) + HLOD/Occlusion culling. | **PLANNED** | [[Vast Open-World Terrain, Winding Yellow Brick Road & GTA-Style Cartography Map (P1.5–P12.5)]] |
| **`P1.8 → P12.8`** | **Cycle 8 · GTA V-Style Interactive World Map (`[M]`), Off-Road Exploration & 15-Min-Per-Act Density** | Ship `systems/world_map_manager.gd`, pan-and-zoom dark-velvet **`[M]` Interactive World Map** with Fog-of-War, right-click custom waypoints, **`[R]` Guide Back to Yellow Brick Road** `NavigationServer3D` GPS routing, GTA-style rotating corner radar, diegetic golden firefly trails, Fast-Travel Waystone Shrines, and full **40-Second Rule** off-road POIs across all 9 Acts (3-hen herding, Debt Vault, River Raft, Hammer-Heads ridge, Porch Memory Gallery, Velvet Sanctums). | **PLANNED** | [[Vast Open-World Terrain, Winding Yellow Brick Road & GTA-Style Cartography Map (P1.5–P12.5)]] |
| **`P1.9 → P12.9`** | **Cycle 9 · Neural Voice Acting, Adaptive Orchestral Score, Boss Mastery & Combat Juice** | Replace OS TTS with **ElevenLabs Neural Voice Pack** driven by 5-viseme facial blend shapes; dynamic orchestral dark-fairytale adaptive soundtrack & 3D spatial Foley; Wave 3 Boss `.glb` polish (Wicked Witch 3-phase arena, Alpha Kalidah Matriarch, Giant Forest Spider multi-phase web arena); parry sparks, directional hit-stop, DualSense/Xbox/Switch haptics & **`★ THE VELVET ROAD` (NG+)** tuning. | **PLANNED** | *Detailed spec to be authored entering `P1.9`* |
| **`P1.10 → P12.10`** | **Cycle 10 · Optional OpenXR VR Diorama, 60 FPS Gold Optimization & Retail Release Certification** | Ship `systems/vr_manager.gd` (Diorama Third-Person VR + optional 1st-person Boutique/interior inspection for Meta Quest 3 & Apple Vision Pro), accessibility & localization pass, locked 60 FPS Metal/Vulkan/DX12 profiling, Steam/macOS/Windows/Console signed packaging, stress QA, and **1.0 Retail Gold Master**. | **PLANNED** | *Detailed spec to be authored entering `P1.10`* |
| **`P1.11+`** | *Post-Launch Expansions* | Future Carbon cycles: *The Marvelous Land of Oz* / *Ozma* expansion acts, seasonal Tailor of Vices couture collections, Photo Mode & Community Modding SDK. | **FUTURE** | *Post-1.0* |

---

## How Each Major Cycle Advances Safely
1. **Enter Cycle `1.x`**: Confirm the previous cycle is marked **`DONE`** in [[Prototype Progress Log]] with all QA suites green (`exit 0`).
2. **Execute `P1.x → P12.x` in Order**: Never skip from `1.5` to `1.7`; each cycle builds the exact engine/asset foundation the next cycle relies on (Lighting/Shaders in `1.5` → `.glb` Characters lit by those shaders in `1.6` → Vast `Terrain3D` Worlds populated by those characters in `1.7` → GTA V Map navigating those vast worlds in `1.8` → Full Voice/Audio/Boss polish in `1.9` → VR & Retail Gold Master in `1.10`).
3. **Close Cycle `1.x`**: Run full QA + Apple Silicon Metal 60 FPS check, mark **`P1.x → P12.x` DONE** in [[Prototype Progress Log]], and promote **`P1.(x+1) → P12.(x+1)`** to **`NEXT (UP NOW)`**.
