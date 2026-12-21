---
id: players-subspacestorage
slug: subspacestorage-guide
audience: players
module: subspacestorage
title: "SubspaceStorage — Drawers, Quantum Drawer, Storage Controller & Quantum Archive"
summary: "Complete player guide to SubspaceStorage: item and fluid drawers (1x1, 1x2, 2x2), compacting and quantum drawers, capacity and utility upgrades, the Configuration Tool, the Storage Controller and the 3x3x3 Quantum Archive multiblock."
order: 90
mc_versions: ["1.21.1", "26.1.2", "26.2"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["subspacestorage", "storage", "drawers", "upgrades", "compacting", "quantum", "controller", "multiblock"]
---

# SubspaceStorage — Player Guide

**SubspaceStorage** is the mass-storage module of **SubspaceSuite**, in the style of Functional Storage. It adds item and fluid **drawers**, **compacting** and **quantum** drawers, **upgrades**, a **Storage Controller** and the 3×3×3 **Quantum Archive**.

```mermaid
flowchart LR
  D["Item / Fluid / Compacting / Quantum Drawers"] -->|Wrench link| C["Storage Controller<br/>(range 8)"]
  A["Quantum Archive (3x3x3)"] -->|Sneak + Wrench| C
  C -->|one item handler + one fluid handler| P["Pipes / Conduits / Machines"]
  U["Capacity & utility upgrades"] --> D
```

---

## 1. Drawers

| Drawer | Compartments | Base per compartment (stacks or buckets) |
| :--- | :---: | :---: |
| 1×1 | 1 | 32 |
| 1×2 | 2 | 16 |
| 2×2 | 4 | 8 |

- **Item capacity** = base × upgrade multiplier × the item's max stack size.
- **Fluid capacity** = base × upgrade multiplier × 1000 mB.
- A compartment holds one resource type, set by the first insert.
- **Left-click** the front face to extract; other faces mine the drawer.
- A drawer has **4 capacity slots** and **3 utility slots**.
- Items with components (damaged tools, enchanted books) are never merged with different components.

### Configuration Tool
| Action | Effect |
| :--- | :--- |
| Right-click a compartment (front face) | Toggle its **lock** (an empty compartment cannot be locked) |
| Sneak + right-click any face | Open the drawer menu: locks, hide count, hide item, void switch, upgrade slots |

## 2. Compacting Drawer
Stores one item over up to **3 linked tiers** (nugget / ingot / block), resolved from crafting recipes (3×3 = ×9, 2×2 = ×4). Capacity: **32 stacks** of the highest tier. Non-reversible recipes only create the valid tier.

## 3. Quantum Drawer
All Quantum Drawers tuned to the same **frequency** (public, or private to the placing player) share one inventory and its capacity upgrades. Contents belong to the frequency and are kept when the block is broken. Base capacity **32**. Item only; it does not accept the Void upgrade.

## 4. Upgrades

| Capacity upgrade | Multiplier |
| :--- | :---: |
| Alloy | ×4 |
| Phasite | ×8 |
| Plasmarite | ×16 |
| Singulite | ×32 |
| Quantum (around a Quantum Singularity) | ×64 |

Multipliers are **summed** across slots (1 if none). The **Downgrade** upgrade limits each compartment to **1 stack** and overrides everything. Adding a Downgrade or removing an upgrade is **refused** while a compartment holds more than the new capacity.

| Utility upgrade | Effect |
| :--- | :--- |
| Void | Destroys overflow (manual switch in the menu) |
| Redstone | Comparator signal proportional to the fill level |
| Collector | Picks up matching dropped items within **3 blocks** every **20 ticks** |
| Pusher | Moves 1 stack (1000 mB for fluids) every **10 ticks** into the block behind the drawer |
| Puller | Moves 1 stack (1000 mB for fluids) every **10 ticks** from the block behind the drawer |

## 5. Storage Controller
Aggregates all linked drawers into **one item handler and one fluid handler**.
1. **Subspace Wrench**: right-click a drawer to store it, then right-click the controller to link or unlink it.
2. Range: **8 blocks** by default.
3. The **Link connected drawers** button links every drawer connected to the controller.
4. Sneak + right-click the controller with the wrench clears its links.

Two Quantum Drawers on the same frequency linked to one controller are counted once.

## 6. Quantum Archive (3×3×3)
```mermaid
flowchart TB
  CTRL["Quantum Archive controller<br/>(centre of one face)"] --- CASE["18 Archive Casings<br/>(edges, face centres, core)"]
  CTRL --- CORN["8 Subspace Alloy Blocks<br/>(corners)"]
  RF["RF supply (20 RF/t)"] --> CTRL
```
- Build the 3×3×3 cube **behind** the controller, then right-click the controller with a **Subspace Wrench**.
- Holds **64 item types** and **16 fluid types** by default; each type up to 65,536 stacks / buckets.
- Consumes **20 RF/t**. Without power the contents are kept but I/O is blocked; it restarts once about 20 ticks of upkeep are buffered.
- Open the controller to browse contents and take or insert stacks and fluid containers.
- It **cannot be broken while it holds anything** and resists explosions; machines (drills, quarries, block breakers) never break it, even empty: mine it by hand once emptied. The controller item never carries the contents.
- Sneak + right-click with the wrench selects it as a Storage Controller link target.

## 7. Recipes (summary)
All recipes use raw materials: a drawer is never an ingredient.

| Item | Pattern |
| :--- | :--- |
| Item Drawer 1×1 | 8 Subspace Alloy Ingots around a wooden chest |
| Compacting Drawer | Alloy ingots, a Piston (top centre), a chest (centre) |
| Quantum Drawer | Alloy, 2 Quantum Singularities, 2 Singulite Crystals, Ender Chest |
| Storage Controller | Alloy, 2 Comparators, 2 Redstone, a Diamond |
| Quantum Archive | 4 Singulite, Quantum Singularity, 2 Ender Chests, Hyper Machine Frame, Comparator |
| Archive Casing (×4) | Alloy, Phasite Crystals, Obsidian |
| Quantum Singularity | 4 Singulite Crystals + Nether Star (shapeless) |

See the modpack reference for exact shapes.
