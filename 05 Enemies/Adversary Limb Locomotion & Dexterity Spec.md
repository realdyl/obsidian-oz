---
title: Adversary Limb Locomotion & Dexterity Spec
type: enemies
status: active
tags:
  - oz
  - oz/enemies
  - oz/animation
updated: 2026-11-29
---

# Adversary Limb Locomotion & Dexterity Spec (Zero Scooting Standard)

Every adversary in *Oz: The Road Home* must animate with the same procedural limb dexterity as Dorothy, Cowardly Lion (`lion_visual.gd`), and Toto (`toto_companion.gd`) — **zero rigid scooting**.

## 1. Kalidah Beasts (`kalidah_wilds.gd` & Poppy Field `oz_encounters.gd`)
- **Rig Hierarchy**:
  - `Visual/TorsoPivot`: Bears ribcage, haunches, tiger stripes, dorsal spines — pitches & bobs with quadruped bounding stride (`sin(phase * 2.0)`).
  - `Visual/HeadPivot`: Sabre-tiger head, ears, glowing eyes, twin fangs — prowling head bob + aggressive forward lunge on attack.
  - `Visual/TailPivot`: Segmented tiger tail — counter-swaying balance whip.
  - **4 Articulated Two-Segment Limbs (`leg_fl`, `leg_fr`, `leg_bl`, `leg_br`)**:
    - Each limb has a **Hip/Shoulder Pivot** (`Node3D`) containing an upper muscular leg + a **Knee/Elbow Pivot** (`Node3D`) containing the lower leg & razor-clawed paw.
- **Quadruped Gait**:
  - **Walk / Prowl (`spd <= 3.6`)**: Diagonal-pair trot (`FL+BR` opposite `FR+BL`, hip swing `±0.62 rad`, knee flex `0.55 rad` on lift phase so paws visibly pick up off the ground!).
  - **Chase / Bounding Gallop (`spd > 3.6`)**: Rotary predator gallop (front paws reach together, hind paws drive together, spine flexes `±0.14 rad`, dynamic body heave `absf(sin(phase)) * 0.14m`).
  - **Attack Slash**: Front-right paw rears high and sweeps forward while torso pitches into the strike.
  - **Idle Breathing**: Subtle ribcage rise/fall + prowling head scan + tail twitch.

## 2. Giant Forest Spider (`china_country.gd`)
- **Rig Hierarchy**:
  - `Visual/BodyPivot`: Cephalothorax + striped abdomen + 6 ruby eyes + articulated twin fangs/pedipalps.
  - **8 Articulated Two-Jointed Arachnid Legs (`coxa_piv` → `upper` → `knee_piv` → `lower`)**:
    - Each leg has a **Coxa/Hip Pivot** (controls forward-back scuttling sweep `rotation.y` AND vertical lift `rotation.z`) AND a **Knee Pivot** (bends/extends the lower chitin leg dynamically on every step!).
- **Alternating Tetrapod Arachnid Crawl**:
  - Real spider gait: Tripod/Tetrapod Group A (`L1, R2, L3, R4`) lifts (`+z`), sweeps forward (`+y`), and bends knees while Group B (`R1, L2, R3, L4`) stays planted and pushes backward — creating unmistakably creepy, lifelike 8-legged crawling coupled directly to horizontal velocity!
  - Abdomen bobs subtly, fangs click rhythmically, and on death all 8 knees curl upward cleanly above the forest floor.
