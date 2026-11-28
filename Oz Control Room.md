---
title: Oz Control Room
type: moc
status: active
tags:
  - oz
  - oz/moc
aliases:
  - Oz Home
  - Control Room
updated: 2026-11-28
---

# Oz Control Room

> **Working title:** *Oz: The Road Home* (TBD)
> **Logline:** A girl dropped into a beautiful, broken fairy-tale land must borrow courage, heart, and brains from three shattered companions to topple a fraudulent wizard and find her way home.
> **Current Phase:** Post-**`P12.4`** Polish Complete · **Next Major Gemini 4 Carbon Cycle: `P1.5 → P12.5`** (see [[Prototype Progress Log]] & [[Gemini 4 Carbon - P1.5 to P12.5 Master Plan]])

This vault is the single source of truth for the game: design, world, systems, quests, technical direction, and the production plan. Start here, then follow links.

---

## Status Board

| Area | State | Owner |
| --- | --- | --- |
| Vision & pillars | Draft v0.1 | Design |
| Core loop & verbs | Draft v0.1 | Design |
| Summon system | Draft v0.1 | Design |
| Questline (Acts 1–4) | Draft v0.1 | Narrative |
| Bosses (4 + cold open) | Draft v0.1 | Design |
| Tech stack | Locked (Godot 4.8) | Tech |
| Vertical slice plan | Playable L1–L7 spine locked | Production |
| GUI & Presentation | Active (Unlocked 2026-11-23) | Tech / UI |

Legend: blocked · draft · locked · active

---

## Start Here

- **Why this game exists:** [[Vision & Pillars]]
- **What we are (and are not) building:** [[Scope, Audience & Platform]]
- **Legal guardrails for Oz IP:** [[IP & Legal]]
- **How a minute of play feels:** [[Core Loop]]
- **The signature verb:** [[Movement, Red Shoes & Kick]]
- **The hook:** [[Summon System]] · [[Companion Kits]] · [[Party Control and the Bond]]
- **The journey:** [[Main Questline]]
- **The plan:** [[Game Plan - Roadmap]]
- **Agent / build token budget:** [[Agent Token Efficiency]] (mandatory before Godot execution)
- **GUI / UX polish phase (when unlocked):** [[GUI & UX Roadmap]] — handoff for a future agent to enhance chrome without regressing the spine
- **Retail Completeness Audit & P6–P12 Roadmap:** [[Retail Completeness Audit & Phase P6-P12 Roadmap]] — honest player audit, Mermaid execution graph, and self-recursive phases P6–P12
- **Retail Quality Benchmarks:** [[Reference Benchmarks - Thrive & Alice Madness Returns]] — *Thrive* Godot 4 UI modularity + *Alice: Madness Returns* Rated-M dark fairytale craft

---

## Vault Map

| Folder | What lives here |
| --- | --- |
| `01 Vision` | Pillars, scope, legal/IP |
| `02 World` | Oz, regions, level flow |
| `03 Characters` | Dorothy, Toto, companions, witches, Wizard |
| `04 Systems` | Loop, movement, summons, inventory, progression, accessibility |
| `05 Enemies` | Enemy roster and counters |
| `06 Bosses` | Framework + four boss designs |
| `07 Quests` | Main questline and quest-by-quest beats |
| `08 Technical` | Engine decision, architecture, art/audio, prototype, [[Agent Token Efficiency]], [[GUI & UX Roadmap]] |
| `09 Production` | Roadmap, backlog, risks, open questions |
| `99 Meta` | Templates |

---

## The One-Page Pitch

- **Genre:** 3D action-adventure with summon-based combat and light stealth.
- **Camera:** Third-person action camera, readability-first arenas.
- **Length target:** 8–12 hours, premium single-player.
- **Platform:** PC/Steam Deck first; consoles later.
- **Fantasy:** *You are small and alone. You borrow power from broken friends. You go home.*
- **Hook:** Summon one companion at a time; each has its own resource meter (Courage / Heart / Brain) and a kit built around a single fantasy. Dorothy's silver shoes are the mobility verb that ties every fight together.
- **Structure:** Black-and-white Kansas prologue → house interior → steerable flight → landing on the East Witch → four regions, four bosses, three companions, the Wizard.

---

## Next Three Actions

1. Lock the **engine + platform** decision in [[Open Questions]].
2. Build the **“Feel First” prototype** (see [[Prototype Plan]]): move, blink-dodge, kick, one dummy enemy.
3. Approve the **vertical slice scope** — Munchkinland through the Scarecrow unlock ([[Q2 - The Lollipop Guild]]).

---

## Decision Log

| Date | Decision | Status |
| --- | --- | --- |
| 2026-10-26 | Vault created; design bible drafted from founder notes | Done |
| 2026-10-26 | Shoes treated as *silver* in canon, with red as a cosmetic/legal review item | Pending legal |
| 2026-10-26 | One active summon at a time (AI-driven, player-triggered abilities) | Proposed |
| 2026-11-05 | Agent sessions follow [[Agent Token Efficiency]] + godot-4-prototype skill before Oz Godot work | Locked |
| 2026-11-05 | Party Lead via [[Party Control and the Bond]]: agency swap, Shoes stay on Dorothy; arrows primary move | Locked |
| 2026-11-05 | Play order: [[Kansas Farmyard Prologue]] (L1) → Munchkinland landing (L2); GUI polish deferred until spine is solid | Locked |
| 2026-11-06 | GUI polish handoff documented in [[GUI & UX Roadmap]] (G0–G5); start only when founder unlocks GUI phase | Locked |
| 2026-11-06 | Presentation target: real stylized 3D (not Minecraft/voxel); Alice beautiful-corruption + Rockstar **craft** research; see [[GUI & UX Roadmap]] Visual north star | Locked |
| 2026-11-23 | Founder unlocked GUI & Presentation Phase: modern, sophisticated 2026 GUI overhaul replacing rudimentary prototype UI across HUD, Dialogue, Menus, Shell, and Theme | Locked / Active |

---

## Open Threads

See [[Open Questions]] for the full list. Top blockers: engine, camera model, summon control model, art style, title.
