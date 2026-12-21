---
id: players-subspacelogistics
slug: subspacelogistics-guide
audience: players
module: subspacelogistics
title: "SubspaceLogistics — Combined Conduits, Quantum Link Nodes & Routing Nexus"
summary: "Complete player guide to SubspaceLogistics: EnderIO-style combined Energy/Fluid/Item/Redstone conduit bundles in 3 tiers, per-connection settings, augments and filters, Quantum Link Nodes, and the 3x3x3 cinematic Quantum Routing Nexus."
order: 80
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.1.0"
tags: ["subspacelogistics", "conduits", "energy", "fluid", "items", "redstone", "filters", "augments", "wireless", "multiblock"]
---

# SubspaceLogistics — Player Guide

**SubspaceLogistics** is the transport module of **SubspaceSuite**. It moves RF, fluids, items and redstone through **conduit bundles**: up to four different conduits share a single block, side by side, like EnderIO.

Distant networks are joined through powered **Quantum Link Nodes**. The 3×3×3 **Quantum Routing Nexus** removes every range and dimension limit.

```mermaid
flowchart LR
  GEN["Dynamo / Reactor"] -->|Extract| BUN["Conduit Bundle<br/>(Energy + Fluid + Item + Redstone)"]
  BUN -->|Insert| MAC["Machines / Inventories / Tanks"]
  BUN --- NODE_A["Quantum Link Node (freq 42)"]
  NODE_A -. "same dimension, ≤ 256+ blocks" .- NODE_B["Quantum Link Node (freq 42)"]
  NODE_B --- BUN2["Remote Bundle"]
  NEX["Quantum Routing Nexus (3x3x3)"] -. "unlimited range + cross-dimension" .-> NODE_A
```

---

## 1. Conduits & bundles

| Family | Phasite (T1) | Plasmarite (T2) | Singulite (T3) |
| :--- | ---: | ---: | ---: |
| Energy | 2,000 RF/t | 16,000 RF/t | 128,000 RF/t |
| Fluid | 250 mB/t | 1,000 mB/t | 4,000 mB/t |
| Item | 8 items / 20 ticks | 32 items / 10 ticks | 64 items / 5 ticks |
| Redstone | 16 colored channels (no tier) | | |

- **Placing** a conduit creates a bundle.
- **Using** another conduit on a bundle adds it to its own lane.
- Using a **higher tier** upgrades the conduit already there. Its settings and upgrades are kept, and the old conduit is returned.
- Conduits link only to the **same family and tier**.
- Rates are **per external connection**.
- **Subspace Wrench** (or any `c:tools/wrench`):
  - click an arm to cut or restore it;
  - **Shift-click** to remove a conduit.

## 2. Connection settings
Right-click a **connector plate** with an empty hand. There is one tab per conduit on that face.

| Setting | Families | Effect |
| :--- | :--- | :--- |
| Mode | all | `Insert`, `Extract`, `In / Out`, `Disabled`. Fluid/Item default to `Insert`; Energy to `In / Out`. |
| Channel | Item, Redstone | 16 colors; items only travel between equal channels. |
| Priority | Energy, Fluid, Item | `-99 .. 99`; highest served first, ties split evenly (Energy/Fluid) or nearest-first (Item). |
| Round-robin | Item | Cycles destinations instead of nearest-first. |
| Redstone gating | Energy, Fluid, Item | `High` / `Low` / `Never` with a **Redstone Control Augment**. The gate reads a Redstone Conduit channel in the same bundle, or the bundle's redstone power. |

## 3. Augments & filters

| Item | Slot | Effect |
| :--- | :--- | :--- |
| Throughput Augment | connection | +50% rate per unit (max 4) |
| Stack Augment | Item connection | x2 items per operation per unit (max 4) |
| Speed Coil (Foundation) | Item connection | -20% extraction interval per unit (max 4) |
| Redstone Control Augment | connection | Unlocks redstone gating |
| Range Augment | Quantum Link Node | +256 blocks pairing range per unit (max 4) |
| Item Filter | Item connection | 9 ghost slots, white/blacklist, NBT matching |
| Advanced Item Filter | Item connection | 18 ghost slots, + tag and mod matching |
| Fluid Filter | Fluid connection | 5 fluids (set with filled buckets), white/blacklist |

## 4. Thermo & compat conduits (v1.1.0)

| Conduit | Requires | MC 26.2 | MC 1.21.1 | Behavior |
| :--- | :--- | :---: | :---: | :--- |
| Thermo (Phasite / Plasmarite / Singulite) | — | ✅ | ✅ | 500 / 4,000 / 32,000 HU/t, hot to cold. Extract on a Living Singularity Reactor cools its core. Mekanism heat blocks are bridged when installed. |
| ME / Dense ME | Applied Energistics 2 | ✅ (AE2 alpha) | ✅ | AE2 cable inside the bundle: 8 / 32 channels. Cutting a face disconnects the grid. |
| Refined Storage | Refined Storage 2 | — | ✅ | RS network cable inside the bundle. |
| Gas (3 tiers) | Mekanism | — | ✅ | Chemicals, one per network, 250 / 1,000 / 4,000 mB/t. |

ME and RS conduits do **not** cross Quantum Link Nodes. Use the mod's own wireless solutions for that, such as AE2 P2P.

## 5. Quantum Link Nodes
1. Place a node next to your bundles at each end.
2. Power both nodes: **64 RF/t** while paired.
3. Tune the same **frequency** (0–9999).
   - **Private** frequencies pair only your own nodes.
   - **Public** frequencies are open to everyone.

Every conduit family crosses the link. The rules:
- same dimension;
- both nodes within each other's range: 256 blocks, plus 256 per Range Augment;
- both chunks loaded.

## 6. Quantum Routing Nexus (3×3×3)

| Position (from controller) | Block |
| :--- | :--- |
| 8 corners, 8 top/bottom edges, 4 middle sides | Routing Casing (×20) |
| 4 middle diagonals `(±1, 0, ±1)` | Subspace Conduit Core (Foundation) |
| Bottom center `(0, -1, 0)` | Routing Core |
| Top center `(0, +1, 0)` | Air or a conduit bundle (power input) |

Right-click the controller with the **Subspace Wrench** to play the violet laser-welding assembly cinematic.

Once online, every Link Node owned by its owner pairs at **unlimited range** and **across dimensions**. Upkeep is 256 RF/t, plus 512 RF/t per long-range link.
