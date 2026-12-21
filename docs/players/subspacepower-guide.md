---
id: players-subspacepower
slug: subspacepower-guide
audience: players
module: subspacepower
title: "SubspacePower — Fluid Dynamos, Quantum Energy Cells & Living Singularity Reactor"
summary: "Complete player guide to SubspacePower: Subspace Fluid Dynamo, Quantum Energy Cell, 3x3x3 Living Singularity Reactor multiblock with 3D holographic core, resonance scaling, coolants, Overdrive catalysts, and safe SCRAM."
order: 70
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.1.0"
tags: ["subspacepower", "dynamo", "energy-cell", "reactor", "multiblock", "singularity", "rf", "fuels", "coolants"]
---

# SubspacePower — Player Guide

**SubspacePower** is the high-tech RF generation and energy storage module for **SubspaceSuite**. It turns every one of **SubspaceFoundation's** 11 animated dimensional fluids into scalable RF power—from a compact early-game **Subspace Fluid Dynamo** up to the dramatic 3×3×3 **Living Singularity Reactor** multiblock.

```mermaid
flowchart LR
  LIQ["Subspace / Quantum Liquefier"] -->|11 Subspace Fluids| DYN["Subspace Fluid Dynamo (1x1)"]
  LIQ -->|11 Subspace Fluids| REA["Living Singularity Reactor (3x3x3)"]
  COOL["Water / Cryo Aether / Chrono Mercury"] -->|Coolant Tank| REA
  CAT["Containment Core / Singulite"] -->|Overdrive Catalyst| REA
  DYN -->|RF/t| CELL["Quantum Energy Cell (5M - 25M+ RF)"]
  REA -->|Up to 250k RF/t| CELL
  CELL -->|Wireless via Subspace Relay| NET["SubspacePrint / SubspaceFoundation"]
```

---

## 1. Subspace Fluid Dynamo (Single-Block Generator)

The **Subspace Fluid Dynamo** burns any registered `subspacepower:fuel` fluid (all 11 Subspace fluids out of the box) to produce clean RF energy.

- **Internal Tank**: `16,000 mB` (right-click with buckets or pump via pipes/Subspace Relay).
- **Internal Buffer**: `250,000 RF` base (scales with **Energy Capacitor** augments), pushing up to `8,192 RF/t` automatically to adjacent energy consumers and cables.
- **Augment Slots (4)**:
  - **Speed Coil**: increases RF/t generation rate (and fuel consumption rate proportionally).
  - **Energy Capacitor**: expands the internal RF buffer.
  - **Matter Catalyst**: extends fuel burn duration for higher total RF per bucket!
- **Configurable Sides**: Open the GUI and click the **Sides** tab to toggle `INPUT`, `OUTPUT`, `BOTH`, or `DISABLED` per block face.

---

## 2. Quantum Energy Cell (Modular RF Storage)

The **Quantum Energy Cell** stores massive RF reserves inside a translucent containment frame whose 3D glowing core dynamically expands and shifts from cyan to magenta/white as it charges.

- **Base Storage**: `5,000,000 RF`.
- **Transfer Rate**: `50,000 RF/t` input/output (auto-pushes RF to `OUTPUT` / `BOTH` faces).
- **Augment Slots (4)**:
  - **Energy Capacitor**: applies **2×** scaling compared to standard machines—4 stacks / 8 capacitors push storage beyond `25,000,000 RF`.
  - **Speed Coil**: increases RF transfer throughput.
- **Subspace Relay Integration**: Link with a **Subspace Wrench** to act as a wireless RF bank for your entire base.

---

## 3. Living Singularity Reactor (3×3×3 Cinematic Multiblock)

When your factory demands tens or hundreds of thousands of RF/t, construct the **Living Singularity Reactor**—a 3×3×3 multiblock powered by a floating black-hole singularity suspended by four laser-emitting **Stabilizer Coils**.

### Structure Blueprint (3×3×3 relative to Controller at `0, 0, 0`)

| Layer | Pattern | Blocks Needed |
| :---: | :--- | :--- |
| **Bottom (`Y - 1`)** | 4 corners `(±1, -1, ±1)` = `Reactor Casing`, center `(0, -1, 0)` = `Subspace Alloy Block` | 4× `Reactor Casing` + 1× `Subspace Alloy Block` |
| **Middle (`Y`)** | Center `(0, 0, 0)` = `Singularity Reactor` Controller, 4 horizontal cardinals `(±1, 0, 0)` & `(0, 0, ±1)` = `Stabilizer Coil` | 1× `Singularity Reactor` + 4× `Stabilizer Coil` |
| **Top (`Y + 1`)** | 4 corners `(±1, +1, ±1)` = `Reactor Casing`, center `(0, +1, 0)` = Air (floating 3D Singularity Core) | 4× `Reactor Casing` |

> [!TIP]
> Right-click the **Singularity Reactor** controller with a **Subspace Wrench** once built to assemble the multiblock and trigger the **SubspaceCinematicEngine** 3D laser-welding sequence (`[Space]` / `[Esc]` skips).

### Dynamic Heat, Resonance & Cooling

1. **Heat & Efficiency (4.0× → 0×)**: As the singularity burns fuel, core heat rises from `0%` toward `100%`. Higher heat **reduces** output: RF/t is **4.0×** the base fuel output at `0%` heat (`reactorMaxResonanceMultiplier`) and decreases linearly to `0` at `100%`. At the SCRAM threshold the reactor produces nothing until it cools down.
2. **Coolant Tank**: Pump a `subspacepower:coolant` fluid into the coolant tank to absorb excess heat (consumed only while the core is hot, never at `0%`) and unlock an extra **Coolant Output Bonus** (up to **+50% RF/t** with **Cryo Aether**).
3. **Overdrive Catalyst Slot**: Insert a **Containment Core** or **Singulite Crystal** to trigger **Singularity Overdrive** (`+50% RF/t` for `60s` per item).
4. **Safe Emergency SCRAM**:
   - At `95%` heat (`reactorScramHeatThreshold`), the reactor automatically enters **SCRAM (`MachineStatus.ANOMALY`)**, pausing fuel burn safely without exploding until it cools down (or until you press the **SCRAM / Resume** button in the GUI).
   - Hardcore modpacks can optionally enable `enableCatastrophicMeltdown = true` in `subspacepower-server.toml`.

---

## 4. Built-in Fuels & Coolants

### Fuels (`subspacepower:fuel`)

| Fluid | Tier | Base Output (RF/t) | Burn Time (per 100 mB) | Heat / tick |
| :--- | :---: | :---: | :---: | :---: |
| **Subspace Matter** | 1 | `120 RF/t` | `80 ticks` | `0.25` |
| **Nebula Mist** | 1 | `180 RF/t` | `90 ticks` | `0.30` |
| **Astral Nectar** | 2 | `260 RF/t` | `100 ticks` | `0.40` |
| **Void Ichor** | 2 | `360 RF/t` | `100 ticks` | `0.55` |
| **Sculk Resonance** | 2 | `420 RF/t` | `95 ticks` | `0.60` |
| **Cryo Aether** | 2 | `480 RF/t` | `110 ticks` | `0.35` |
| **Chrono Mercury** | 3 | `640 RF/t` | `120 ticks` | `0.75` |
| **Quantum Flux** | 3 | `850 RF/t` | `120 ticks` | `0.90` |
| **Solar Plasma** | 3 | `1,100 RF/t` | `110 ticks` | `1.20` |
| **Crimson Singularity** | 4 | `1,600 RF/t` | `130 ticks` | `1.50` |
| **Prismatic Essence** | 4 | `2,200 RF/t` | `150 ticks` | `1.80` |

### Coolants (`subspacepower:coolant`)

| Fluid | Consumption | Cooling / tick | RF Output Bonus |
| :--- | :---: | :---: | :---: |
| **Water** | `50 mB` | `1.0` | `1.00×` |
| **Nebula Mist** | `25 mB` | `1.8` | `1.10×` |
| **Sculk Resonance** | `25 mB` | `2.4` | `1.15×` |
| **Chrono Mercury** | `20 mB` | `3.2` | `1.30×` |
| **Cryo Aether** | `15 mB` | `4.5` | `1.50×` |

> [!NOTE]
> All fuels and coolants are viewable in **JEI**, **EMI**, and the in-game **GuideMe** manual (`[G]` on any SubspacePower block or item).
