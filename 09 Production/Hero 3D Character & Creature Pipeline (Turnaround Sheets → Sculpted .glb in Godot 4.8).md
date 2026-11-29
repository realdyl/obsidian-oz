---
title: Hero 3D Character & Creature Pipeline (Turnaround Sheets → Sculpted .glb in Godot 4.8)
type: production
status: active
tags:
  - oz
  - oz/production
  - oz/characters
  - oz/3d-pipeline
  - oz/2026-fidelity
  - oz/carbon
updated: 2026-11-29
---

# Hero 3D Character & Creature Pipeline (`P3.5` & `P6.5 → P10.5`)
### Turning Our 15 Archival Turnaround Sheets into True 2026–2027 Playable 3D `.glb` Models in Godot 4.8

> **Artistic North Star (Locked 2026-11-29):** The 15 character, creature, and companion turnaround sheets archived in `09 Production/Hero Character Sheets/` are **NOT just 2D dialogue portraits** — they are the **exact visual fidelity target for live 3D in-game models** during gameplay, exploration, combat, and 360° vignettes!
>
> Every sheet includes **Front + Back orthographics + Head Close-Up + Signature Prop/Garment Callouts**, making them ideal inputs for **Multi-View Image-to-3D (Hyper3D Rodin / Tripo3D / Meshy v3) → Blender Quad-Retopo & Rigging → Godot 4.8 Forward+ `.glb` (`Skeleton3D` + `SpringBoneSimulator3D` + `LookAtModifier3D` + Blend-Shape Visemes)**.

---

## 1. Master 15-Sheet Hero Asset Catalog & Technical Specs

| # | Character / Creature | Archived Turnaround Sheet | Target Godot `.glb` Path | LOD0 Budget | Key 2026–2027 Shaders & Secondary Physics (`SpringBoneSimulator3D`) |
| --- | --- | --- | --- | --- | --- |
| **01** | **The Scarecrow · The Unbound Mind** | `Hero Character Sheets/01_scarecrow_unbound_mind.jpg` | `assets/models/characters/scarecrow.glb` | 30k tris | Woven burlap normal/ORM + stitched leather patches + button eyes; `SpringBone` on frayed coat hem, floppy wizard-hat brim, straw wrist/ankle tufts & cane brass key. |
| **02** | **The Tin Woodman · The Clockwork Heart** | `assets/models/characters/tinman.glb` ← `02_tin_woodman_clockwork_heart.jpg` | `assets/models/characters/tinman.glb` | 35k tris | Micro-scratched brushed steel ORM (`metallic=0.92`, `roughness=0.28`), rotating brass elbow/knee gears, **pulsing crimson emissive Clockwork Heart** behind ornate gold filigree chest window, twin back steam-pipes emitting puffs, engraved battle-axe. |
| **03** | **Dorothy Gale · The Red Seeker (Dark Couture)** | `Hero Character Sheets/03_dorothy_red_seeker_couture.jpg` | `assets/models/characters/dorothy_red_seeker.glb` | 42k tris | Skin SSS + freckle detail, crimson velvet Fresnel corset + tiered black gothic lace skirt (`alpha_scissor`), silver buckled ankle boots, braided red leather whip (`WhipInHand` bone), wicker basket; `SpringBone` on twin braids & ruffled lace skirt. |
| **04** | **The Cowardly Lion · The Burden of Courage** | `Hero Character Sheets/04_cowardly_lion_burden_of_courage.jpg` | `assets/models/characters/lion.glb` | 38k tris | **Fur-Shell Parallax** golden coat + layered alpha-card mane & braided locks, ornate tooled leather & brass chest harness with swinging crimson Courage Medal; `SpringBone` on braided mane locks, medal & tufted tail; quadruped 4-leg Foot-IK. |
| **05** | **Dorothy Gale · The Seeker (Default Oz)** | `Hero Character Sheets/05_dorothy_the_seeker_oz.jpg` | `assets/models/characters/dorothy_oz.glb` | 42k tris | Skin SSS, crisp blue-white gingham cloth shader + laced plum velvet waist-corset & bow, ornate **engraved Silver Shoes** (`metallic=0.88`, starlight sparkle specular), wicker basket; `SpringBone` on twin braids, ribbons & ruffled gingham skirt. |
| **06** | **Toto · The Faithful Companion** | `Hero Character Sheets/06_toto_faithful_companion.jpg` | `assets/models/characters/toto.glb` | 22k tris | Shaggy brindle Cairn terrier fur-card layers over sculpted body, leather collar with gleaming silver star tag; `SpringBone` on floppy ear tips, star tag & wagging tail; 4-paw IK + basket-peek idle variant. |
| **07** | **Dorothy Gale · Kansas 1900s (Sepia/Grey)** | `Hero Character Sheets/07_dorothy_kansas_1900s.jpg` | `assets/models/characters/dorothy_kansas.glb` | 38k tris | Desaturated silver-gelatin prairie cotton pinafore, worn lace-up farm boots with dust decals, woven wicker basket; `SpringBone` on braids & apron bow. |
| **08** | **Kansas Farmyard Poultry · Hen & Rooster** | `Hero Character Sheets/08_kansas_farmyard_poultry.jpg` | `assets/models/creatures/kansas_poultry.glb` | 12k tris | Layered Barred Rock feather cards, anisotropic tail sheen, articulated pecking/scratching cycles & 3-hen herding animation bank. |
| **09** | **Uncle Henry · Henry Gale** | `Hero Character Sheets/09_uncle_henry_gale.jpg` | `assets/models/characters/uncle_henry.glb` | 30k tris | Weathered skin SSS, plaid flannel & faded denim overalls with mud/dust roughness variation, slouch hat, wooden-handle steel shovel, leather work boots. |
| **10** | **Glinda · The Queen of the South** | `Hero Character Sheets/10_glinda_queen_of_the_south.jpg` | `assets/models/characters/glinda.glb` | 45k tris | Skin SSS, crimson-rose silk & gold-brocade gown with **translucent sheer lace-trimmed veil sleeves**, jeweled gold crown, **glowing rose-crystal star scepter** (AreaLight/Omni emission); `SpringBone` on cascading auburn curls, sheer sleeves & bustled train. |
| **11** | **Aunt Em · Emily Gale** | `Hero Character Sheets/11_aunt_em_emily_gale.jpg` | `assets/models/characters/aunt_em.glb` | 30k tris | Weathered skin SSS, pinned bun hair, worn cotton pocketed apron over dark prairie skirt, silver cameo brooch, laced prairie boots; `SpringBone` on apron ties. |
| **12** | **Locasta · The Northern Star** | `Hero Character Sheets/12_locasta_northern_star.jpg` | `assets/models/characters/locasta.glb` | 44k tris | Luminous ivory-silver satin gown with emissive constellation embroidery, floating **starlight halo ring**, silver star wand, silver laced boots; `SpringBone` on sheer starlight veil sleeves & skirt train. |
| **13** | **Oscar Diggs · The Great and Terrible** | `Hero Character Sheets/13_oscar_diggs_wizard.jpg` | `assets/models/characters/oscar_diggs.glb` | 34k tris | Pinstripe Victorian tailcoat with elbow patches, brocade waistcoat, leather satchel, battered silk top hat with Omaha Fair ticket, brass megaphone (`O. DIGGS · OMAHA FAIR`) & brass lever control box. |
| **14** | **Field Mice & Timber Rescue Cart (Poppy Field)** | `Hero Character Sheets/14_poppy_field_mice_cart.jpg` | `assets/models/creatures/field_mice_cart.glb` | 28k tris | 4 sculpted harnessed field mice + goggles-wearing Mouse Captain with walking stick + lantern-lit timber cart (`AreaLight` warm glow) with rotating spoked wheels, coiled rope traces & animated mouse-pull galloping cycle! |
| **15** | **The Orchard Guardian · The Gnarled Oak** | `Hero Character Sheets/15_orchard_guardian_gnarled_oak.jpg` | `assets/models/creatures/orchard_guardian.glb` | 36k tris | Twisted PBR bark (`forest_pine_bark.jpg` + deep normal/cavity map), **glowing molten-amber eye & maw sockets**, moss-draped jaw, articulated root-stomping limbs, and spiked glowing iron-seed projectiles. |

*(Additional sheets to generate in `P3.5` to complete the entire cast: **Wicked Witch of the West**, **Kalidah Shadow-Beast**, **Winged Monkey**, **Giant Forest Spider**, and **Dainty China Princess**!)*

---

## 2. Production Workflow: Turnaround Sheet → Live Godot 4.8 `.glb`

### Step 1: Multi-View Image-to-3D Generation
1. Crop clean **Front** and **Back** views from each turnaround sheet in `09 Production/Hero Character Sheets/`.
2. Feed Front + Back views into **Hyper3D Rodin (Gen-1.5/Gen-2)**, **Tripo3D v2.5**, or **Meshy v3** (Multi-View mode, Quad-Mesh output, 4K PBR Albedo + Normal + Roughness + Metallic).
3. For complex hero props (Dorothy's whip/basket, Tin Man's engraved axe, Glinda's star scepter, Oscar's brass megaphone, Mice Cart), generate them as **separate sub-meshes** so they can attach cleanly to hand sockets (`BoneAttachment3D`) and toggle visibility (e.g., Dorothy's `WhipInHand` rule!).

### Step 2: Blender Cleanup, Retopology, Visemes & Rigging
1. **Scale & Orientation**: Real-world scale (`1 Blender unit = 1m`: Dorothy `1.62m`, Tin Man `1.88m`, Scarecrow `1.82m`, Lion `1.15m` shoulder height, Toto `0.38m`, Orchard Guardian `4.2m`), facing `-Y` with `+Y` up, **`Ctrl + A → All Transforms`** strictly applied.
2. **Clean Quad Topology**: Establish clean edge loops around shoulders, elbows, hips, knees, and mouth/eyes so zero pinching or blocky facets appear during combat or close-up dialogue.
3. **5-Viseme Facial Blend Shapes** (matching `DialogueUI`'s live lip-sync engine!):
   - Author 5 lightweight morph targets on every speaking character: `viseme_closed`, `viseme_AA`, `viseme_OO`, `viseme_EE`, `viseme_MID` + `blink_L/R` so `WorldKit.apply_viseme_to_actor()` drives true 2026 facial animation instead of box-mouth scaling!
4. **Skeleton & Animation Bank**:
   - Humanoids: Mixamo / Rigify standard humanoid skeleton (`Hips → Spine → Chest → Neck → Head`, arms/hands, legs/feet) + dedicated secondary bone chains (`Braid_L/R`, `Skirt_F/B/L/R`, `CoatTail_L/R`, `Veil_L/R`).
   - Quadrupeds (Lion, Toto, Field Mice) & Creatures (Orchard Guardian, Spider): Clean custom Blender rigs with IK leg targets and tail/ear/mane chains.
   - Export as uncompressed **glTF 2.0 Binary (`.glb`)** into `oz/assets/models/`.

### Step 3: Non-Destructive Godot 4.8 Drop-In Architecture (`HeroVisualLoader`)
- Build a lightweight `systems/hero_visual_loader.gd` helper used by `dorothy_visual.gd`, `scarecrow.gd`, `tinman.gd`, `lion.gd`, `toto_companion.gd`, and `world_kit.gd`:
  - Checks `ResourceLoader.exists("res://assets/models/characters/<id>.glb")`.
  - **If `.glb` exists**: Instantiates the sculpted `.glb` scene inside `Visual`, wires `AnimationTree` (`Idle / Walk / Run / Jump / Attack / Cast / Dialogue`), attaches **`SpringBoneSimulator3D` + `SpringBoneCollision3D`** (keeping `Skeleton3D` strictly at scale `1.0`!), attaches **`LookAtModifier3D`** (Spine → Neck → Head), upgrades materials with our 2026 **Skin SSS / Velvet Fresnel / Brushed Tin / Fur-Shell shaders**, and binds the 5 blend-shape visemes to `DialogueUI`!
  - **If `.glb` is not yet present**: Seamlessly falls back to our existing procedural visual rig so **every single level remains 100% playable and QA-verified** while hero `.glb` models are dropped in one by one!

---

## 3. Rollout Priority Across Future Carbon Cycles

- **Wave 1 (`P3.5` — Core 5 Playable Heroes + Kansas Family)**:
  - `05_dorothy_the_seeker_oz.jpg`, `07_dorothy_kansas_1900s.jpg`, `03_dorothy_red_seeker_couture.jpg`, `06_toto_faithful_companion.jpg`, `01_scarecrow_unbound_mind.jpg`, `02_tin_woodman_clockwork_heart.jpg`, `04_cowardly_lion_burden_of_courage.jpg`.
- **Wave 2 (`P6.5–P8.5` — Story NPCs & Iconic Set-Piece Creatures)**:
  - `11_aunt_em_emily_gale.jpg`, `09_uncle_henry_gale.jpg`, `08_kansas_farmyard_poultry.jpg`, `12_locasta_northern_star.jpg`, `14_poppy_field_mice_cart.jpg`, `13_oscar_diggs_wizard.jpg`, `15_orchard_guardian_gnarled_oak.jpg`, `10_glinda_queen_of_the_south.jpg`.
- **Wave 3 (`P9.5–P10.5` — Remaining Bosses & Boutique Couture Variants)**:
  - Wicked Witch of the West, Kalidah Shadow-Beast, Winged Monkeys, Giant Forest Spider, Dainty China Princess, and additional Tailor of Vices unlockable outfits!
