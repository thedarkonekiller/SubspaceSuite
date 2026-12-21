---
id: players-fluids-liquefiers
slug: fluids-and-liquefiers
audience: players
module: subspacefoundation
title: 11 Animated Subspace Fluids & Liquefiers
summary: How to produce all 11 animated Subspace fluids, trigger Fluid Singularity Reactions, and use the Quantum Liquefier.
order: 30
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["players", "fluids", "liquefier", "quantum-liquefier"]
---

# 11 Animated Subspace Fluids & Liquefiers

All 11 fluids feature smooth animated textures, stackable buckets (up to 64), and comfortable swimming physics (no drowning bar!).

## Default Liquefying Recipes
| Fluid | Default Ingredient | Output | Energy | Time |
| :--- | :--- | :--- | :--- | :--- |
| **Subspace Liquid Matter** | 2× Cobblestone *(or 1× Phasite → 1,000 mB)* | 250 mB | 2,000 RF | 40 t |
| **Void Ichor** | 1× Ender Pearl *(or 1× Singulite → 1,000 mB)* | 500 mB | 4,000 RF | 60 t |
| **Solar Plasma** | 2× Blaze Powder *(or 1× Plasmarite → 1,000 mB)* | 500 mB | 4,500 RF | 50 t |
| **Cryo Aether** | 1× Blue Ice | 500 mB | 3,500 RF | 50 t |
| **Quantum Flux** | 2× Prismarine Crystals | 500 mB | 5,000 RF | 60 t |
| **Chrono Mercury** | 1× Clock | 500 mB | 6,000 RF | 70 t |
| **Crimson Singularity** | 1× Redstone Block | 500 mB | 4,500 RF | 50 t |
| **Astral Nectar** | 4× Glowstone Dust | 500 mB | 3,500 RF | 45 t |
| **Nebula Mist** | 2× Amethyst Shard | 500 mB | 4,000 RF | 50 t |
| **Sculk Resonance** | 1× Echo Shard | 500 mB | 7,500 RF | 80 t |
| **Prismatic Essence** | 1× Nether Star | 1,000 mB | 20,000 RF | 120 t |

## Subspace Liquefier vs Quantum Liquefier
- **Subspace Liquefier**: 1 input slot, 1 output tank (16,000 mB), 250k RF buffer, Speed Coil & Energy Capacitor slots.
- **Quantum Liquefier**: **4 parallel input slots**, **2 independent output tanks** (64,000 mB each), 1M RF buffer, **2× augment cap**, and a dedicated **Matter Catalyst** slot that multiplies fluid output (+15% per catalyst by default)!

## Fluid Singularity Reactions
Mixing two different Subspace fluids in the world triggers exotic block reactions (e.g. `Solar Plasma + Cryo Aether → Crying Obsidian / Blue Ice`, `Quantum Flux + Astral Nectar → Emerald Ore / Glowstone`). Modpack authors can disable this in `subspacefoundation-server.toml`.
