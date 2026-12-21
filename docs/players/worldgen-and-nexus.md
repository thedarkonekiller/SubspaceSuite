---
id: players-worldgen-nexus
slug: worldgen-and-nexus
audience: players
module: subspacefoundation
title: Dimensional Ores, Fluid Geodes & Resonance Nexus
summary: Finding Phasite, Plasmarite, and Singulite ores, sealed underground fluid geodes, and assembling the 3x3x3 Subspace Resonance Nexus with a 3D laser welding cinematic.
order: 50
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.1.0"
tags: ["players", "worldgen", "ores", "geodes", "multiblock", "cinematic"]
---

# Dimensional Ores, Sealed Fluid Geodes & Resonance Nexus

## 1. Dimensional Ores (Fortune & Silk Touch Compatible)
| Ore | Dimension | Height Range | Drops | Common Tag |
| :--- | :--- | :--- | :--- | :--- |
| **Phasite Ore / Deepslate Phasite Ore** | Overworld | `Y = -56..24` | 1–2 Phasite Crystals | `#c:ores/phasite` |
| **Plasmarite Ore** | The Nether | `Y = 12..96` | 1–2 Plasmarite Shards | `#c:ores/plasmarite` |
| **Singulite Ore** | The End | `Y = 20..72` | 1–2 Singulite Crystals | `#c:ores/singulite` |

*Skyblock players can still craft all 3 crystals from vanilla resources if `enableSkyblockFallbackRecipes = true`.*

## 2. Sealed Underground Fluid Geodes
Rare spherical chambers sealed inside **Subspace Geode Shell** (zero cave flooding!) spawn for the **3 primary fluids only**:
- **Overworld Deep** (`Y = -48..-8`): `Subspace Liquid Matter` Geode (lined with Deepslate Phasite Ore)
- **The Nether** (`Y = 24..88`): `Solar Plasma` Geode (lined with Plasmarite Ore)
- **The End** (`Y = 28..64`): `Void Ichor` Geode (lined with Singulite Ore)

## 3. Subspace Resonance Nexus (3×3×3 Cinematic Multiblock)
Assemble a **3×3×3** structure around the **Subspace Resonance Nexus** controller:
- **Center**: `Subspace Resonance Nexus`
- **8 Outer Corners** (`±1, ±1, ±1`): `Subspace Machine Frame`
- **4 Horizontal Sides + Bottom Center**: `Subspace Alloy Block`
- **Top Center**: `Subspace Conduit Core`

Right-click the controller with a **Subspace Wrench** to launch the **3D Laser Welding Assembly Cinematic**!
- Press **`Shift`** or **`ESC`** at any time to skip the camera glide.
- Once formed, the Nexus generates ambient Subspace resonance power (`256 RF/t` default, configurable) and pushes RF out of its top Conduit Core and bottom Alloy Block.
