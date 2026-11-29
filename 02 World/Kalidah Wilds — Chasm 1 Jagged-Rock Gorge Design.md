---
title: Kalidah Wilds — Chasm 1 Jagged-Rock Gorge & Chasm 2 Gloomy Pit Design
type: world
status: active
tags:
  - oz
  - oz/world
  - oz/wilds
updated: 2026-11-29
---

# Kalidah Wilds — Two Great Chasms Visual Design Sprint (Baum Ch. 7)

## 1. Chasm 1 (`z = -25.0`): Multiplied Natural-Grey Jagged-Rock Gorge
- **Why rocks looked black previously**: `winkie_basalt.jpg` has an almost-black base albedo; multiplying it by medium tints rendered near-black silhouettes.
- **Grey Stone Palette (harmonized with Kalidah dusk & Yellow Brick Road)**:
  - **Sunlit Pale Limestone Grey**: `quadling_marble.jpg` tinted `Color(0.76, 0.77, 0.80)`, roughness `0.78` — crisp bright grey highlights on upper jagged peaks.
  - **Weathered Ash Granite Grey**: `quadling_marble.jpg` tinted `Color(0.58, 0.60, 0.64)`, roughness `0.84` — primary rock mass.
  - **Cool Slate Grey**: `quadling_marble.jpg` tinted `Color(0.42, 0.44, 0.49)`, roughness `0.88` — deeper crevices & stepped cliff walls.
  - **Pale Quartz-Silver Veins**: `Color(0.86, 0.88, 0.92)`, subtle `0.22` emission — mineral glint along jagged edges.
  - **Emerald Forest Moss**: `Color(0.20, 0.44, 0.24)` — organic tufts wedged into rock cracks.
- **Poppy-Field-Scale Multiplied Density (`MultiMeshInstance3D` — 450+ sculpted rocks in 3 batched draw calls!)**:
  - **220 Sharp Jagged Grey Crag Spires** (`5-sided CylinderMesh` needles, varied tilt & height) packed densely across the entire `110m × 12m` ditch — extra dense right inside the Yellow Brick Road gap (`x = -8..+8`, rising visibly up to `y = +0.25m..+1.10m`) and towering cathedral-grey jaws (`+1.5m..+3.4m`) on the flanks.
  - **160 Angular Fractured Grey Boulders & Slabs** (`PrismMesh` / tilted `BoxMesh` shards) wedged tightly around the spire bases so there are zero bare flat floor gaps.
  - **70 Pale Quartz & Moss Accent Shards** plus **crumbling Yellow Brick Road slabs** tilting off both rims + dual warm-moonlit & cool-silver canyon rim `OmniLight3D` pools.

---

## 2. Chasm 2 (`z = 41.5`): The Deep, Dark, Gloomy Bottomless Pit
- **Visual Contrast**: Replaces the bright river with a truly **deep, gloomy, eerie abyssal pit** beneath and around the Towering Ancient Pine bridge:
  - **Plunging 18m Vertical Chasm Shaft**: Multi-tiered dark weathered slate-grey & shadowed cliff walls stepping down to an abyssal void floor at `y = -18.0` (pure pitch void `Color(0.015, 0.012, 0.025)`).
  - **4 Layered Eerie Drifting Fog / Gloom Sheets**: Translucent indigo-charcoal & faint eerie sickly-emerald mist planes hovering at `y = -1.1, -3.4, -6.5, -10.5` so depth fades convincingly into darkness.
  - **Gnarled Petrified Dead Roots & Dangling Cliff Vines**: 24 twisted dead roots curling over both rims and hanging down into the dark pit.
  - **Crumbling Rim Stone & Weathered Warning Posts**: Fractured road bricks + dim eerie lantern posts framing the pine bridge landing points.
  - **Subtle Eerie Abyssal Uplight**: Low-intensity cold indigo (`Color(0.26, 0.30, 0.56)`) & ghostly pale-moss (`Color(0.22, 0.42, 0.36)`) lights buried deep down at `y = -5.5` so the pit walls read with moody, terrifying depth rather than flat black.
