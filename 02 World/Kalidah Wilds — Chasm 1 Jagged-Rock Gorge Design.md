---
title: Kalidah Wilds — Chasm 1 Jagged-Rock Gorge Design
type: world
status: active
tags:
  - oz
  - oz/world
  - oz/wilds
updated: 2026-11-29
---

# Kalidah Wilds — Chasm 1 Jagged-Rock Gorge Design (Baum Ch. 7)

## 1. Literary & Narrative Grounding
In L. Frank Baum's *The Wonderful Wizard of Oz* (Chapter 7, *"The Journey to the Great Oz"*):
> *"They had not gone far before they came to a great ditch that crossed the road and divided the forest as far as they could see on either side. It was a very wide ditch, and when they crept up to the edge and looked into it they could see it was also very deep, and there were many big, jagged rocks at the bottom."*

Chasm 1 must visually contrast completely with Chasm 2 (the **Raging Turquoise River Gorge** bridged by the Towering Ancient Pine):
- **Chasm 1**: Dry, treacherous **Jagged-Rock Ditch** — sharp towering rock blades, fractured boulders, crumbling yellow-brick brink slabs, emerald forest moss, and warm/cool rim lighting so the hazard is unmistakable *from the road approach*.
- **Chasm 2**: Wet **Raging Turquoise River Gorge** — foaming rapids, sheer river cliffs, and the towering pine felled by the Tin Man.

## 2. Camera Sightline & Silhouette Math
When the player approaches Chasm 1 (`z = -31.0 .. -19.0`, center `cz = -25.0`) on the Yellow Brick Road (`y = 0.08`), the 3rd-person camera sits near `(0, 2.6, -35.5)`. Any geometry hidden below `y = -1.8` is occluded by the north cliff lip!
Therefore:
- **Center Road Gap (`x = -5.5 .. +5.5`)**: Jagged rock spires and fractured boulder clusters rise from the chasm floor (`y = -4.6`) up to **`y = +0.20m .. +1.05m`** — visibly breaking above the cliff horizon right in front of Dorothy while leaving a clear dramatic arc above (`y = +1.4m .. +5.4m`) for the Cowardly Lion's leap!
- **Flanking Gorge Walls (`|x| = 5.5 .. 42.0`)**: Massive cathedral-like jagged rock fangs and layered stone buttresses soar up to **`y = +1.4m .. +3.2m`**, framing the Yellow Brick Road gap like stone jaws.

## 3. PBR Material & Lighting Craftsmanship (Matching Glinda's Court Reflecting Pools)
Using real PBR textures (`winkie_basalt.jpg` & `yellow_brick.jpg`) via `WorldKit.make_pbr_mat()`:
1. **Sunlit Pale Granite** (`winkie_basalt.jpg`, tint `Color(0.76, 0.72, 0.68)`, roughness `0.78`) — catches dusk sky light on sharp upper rock ridges so every peak pops cleanly!
2. **Weathered Canyon Slate** (`winkie_basalt.jpg`, tint `Color(0.50, 0.47, 0.52)`, roughness `0.84`) — rugged mid-crag stone bodies and stepped cliff strata.
3. **Deep Basalt Shadow** (`winkie_basalt.jpg`, tint `Color(0.24, 0.22, 0.28)`, roughness `0.90`) — lower abyss bedrock and shadowed bases.
4. **Glinting Amber-Quartz Veins** (`Color(0.95, 0.80, 0.46)`, metallic `0.35`, emission `0.42`) — razor-thin mineral shards & fractured crystal seams catching the canyon rim light.
5. **Emerald Forest Moss** (`Color(0.18, 0.42, 0.22)`, roughness `0.92`) — organic moss shelves wedged into cliff crevices.
6. **Crumbling Yellow-Brick Brink Slabs** (`yellow_brick.jpg`, tint `Color(0.95, 0.82, 0.30)`) — broken road chunks tilting downward into the jagged rocks along both `z = -31.0` and `z = -19.0`.
7. **Canyon Rim Uplighting**: Two warm amber/violet `OmniLight3D` pools nestled inside the ditch (`y = -0.8`, range `18m`) casting dramatic upward rim highlights across the faceted rock teeth so they never turn into dark silhouettes!
