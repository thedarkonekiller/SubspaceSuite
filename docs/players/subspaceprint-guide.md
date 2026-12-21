---
id: players-subspaceprint
slug: subspaceprint-guide
audience: players
module: subspaceprint
title: SubspacePrint — 3D Laser Printing & Wireless Harvesting
summary: Complete player guide to Subspace & Quantum Projectors, 4-tier Optical Print Lenses, Print Pattern Cards, Wireless Laser Harvesters, and the 3x3x3 Subspace Print Matrix multiblock.
order: 60
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["subspaceprint", "projector", "harvester", "lenses", "multiblock", "hologram"]
---

# SubspacePrint — 3D Laser Printing & Wireless Harvesting

**SubspacePrint** (`subspaceprint`) turns the **11 animated Subspace fluids** from `SubspaceFoundation` into physical blocks and rare items using 3D holographic laser fabrication!

## 1. Core Automation Loop
```mermaid
flowchart LR
    LIQ["Subspace / Quantum Liquefier"] -- "Subspace Fluids" --> REL["Subspace Relay"]
    REL -- "Wireless RF + Fluids" --> PROJ["Subspace / Quantum Projector"]
    PROJ -- "3D Holographic Print (Y+1)" --> BLK["Materialized Block"]
    HARV["Laser Harvester"] -- "3D Wireless Laser Harvest" --> BLK
    HARV -- "Auto-Push Output" --> CHEST["Storage / Pipes"]
```

## 2. Subspace Projector & Quantum Projector
- **Subspace Projector** (`Subspace Machine Frame`): 2 Subspace fluid tanks (`16,000 mB` each), 1 output slot, supports Lens Tiers `1–2` by default, 1× Hardware Augment stacking.
- **Quantum Projector** (`Hyper Machine Frame`): 4 Subspace fluid tanks (`64,000 mB` each), 4 output slots, supports all 4 Lens Tiers (`1–4`), `2×` base printing speed, `2×` Hardware Augment stacking (`Speed Coil`, `Energy Capacitor`, `Matter Catalyst`).
- **Hybrid Output Toggle**:
  - **In-World Mode**: Materializes real blocks directly above the Projector (`Y + 1`) with rising holographic scan-plane visuals.
  - **Buffer Mode**: Outputs items directly into internal slots and auto-pushes out `OUTPUT` faces.
- **Safe Anomaly Protection**: If an unrelated solid block blocks `Y + 1` in In-World Mode, the Projector enters a safe non-destructive **ANOMALY** pause until cleared.

## 3. 4-Tier Optical Print Lenses & Pattern Cards
| Lens | Tier | Laser Speed | Unlocked Fabrication |
| :--- | :---: | :---: | :--- |
| **Phasite Print Lens** | 1 | `100%` | Coal, Iron, Copper, Redstone, Lapis, Amethyst, Quartz, Clay, Wood |
| **Plasmarite Print Lens** | 2 | `135%` | Gold, Diamond, Obsidian, Crying Obsidian, Glowstone, Blue Ice, Blaze Rod, Phasite Ore |
| **Singulite Print Lens** | 3 | `175%` | Emerald, Ancient Debris, Sculk Catalyst, Echo Shard, Shulker Shell, Plasmarite & Singulite Ores |
| **Prismatic Master Lens** | 4 | `250%` | Nether Star, Heart of the Sea, Heavy Core, Beacon |

Use a **Print Pattern Card** (`Shift + Right-Click` to copy, `Right-Click` to paste) to clone recipes across Projectors and Print Matrices.

## 4. Wireless Laser Harvester
1. **Right-Click** any Projector with the **Subspace Wrench**, then **Right-Click** the **Laser Harvester** (up to `8` links within `16` blocks).
2. Unlinked Harvesters automatically mine breakable blocks directly in front of them.
3. Toggle **STD / SILK** in the GUI for **Silk Touch** harvesting (`1.5×` RF).

## 5. Subspace Print Matrix (3×3×3 Cinematic Multiblock)
Build around the **Subspace Print Matrix** controller `(0, 0, 0)`:
- **8 Outer Corners** `(±1, ±1, ±1)`: `Subspace Machine Frame` (or `Hyper Machine Frame`)
- **4 Horizontal Sides** `(±1, 0, 0)`, `(0, 0, ±1)`: `Subspace Conduit Core`
- **Bottom Center** `(0, -1, 0)`: `Subspace Alloy Block`
- **Top Center** `(0, +1, 0)`: **Air** (central holographic spire)

Right-click with a **Subspace Wrench** to play the 3D laser welding cinematic (`SubspaceCinematicEngine`) and unlock **4× parallel batch fabrication** with `-15%` RF and `-10%` fluid cost discounts!
