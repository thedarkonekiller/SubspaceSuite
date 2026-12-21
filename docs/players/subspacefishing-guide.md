---
id: players-subspacefishing
slug: subspacefishing-guide
audience: players
module: subspacefishing
title: "SubspaceFishing — Dimensional Rift Fishing & Anomalies"
summary: "Complete player guide to SubspaceFishing: natural and projected Rifts, Rift Grenade, 4-tier RF fishing rods, 5 dimensional baits, 4 augments, 10 WTF dimensional fish and their effects, Wormhole Crate, Subspace Auto-Angler, and the Abyssal Rift-Strider mini-boss."
order: 100
mc_versions:
  - "26.2"
loader: NeoForge
mod_version: "1.0.0"
tags:
  - subspacefishing
  - fishing
  - rifts
  - rods
  - baits
  - augments
  - fish
  - anomalies
  - boss
---

# SubspaceFishing — Player Guide

**SubspaceFishing** (*Pêche de Failles Dimensionnelles*) adds high-tech dimensional rift fishing powered by **SubspaceFoundation** materials (`Phasite`, `Plasmarite`, `Singulite`, `Subspace Alloy`). Fish unstable anomalies, trigger **Overclock** critical windows, collect **10 unique WTF dimensional fish**, automate catches with the **Subspace Auto-Angler**, and face the **Abyssal Rift-Strider** mini-boss.

```mermaid
flowchart LR
  NAT["Natural Rift / Rift Grenade"] --> ROD["Subspace Rod (4 Tiers)"]
  PROJ["Rift Projector (RF + Catalyst)"] --> ROD
  PROJ --> AUTO["Subspace Auto-Angler (AFK)"]
  BAIT["5 Dimensional Baits"] --> ROD
  AUG["4 Fishing Augments"] --> ROD
  AUG --> AUTO
  ROD -->|Overclock Window| LOOT["10 WTF Fish + Wormhole Crate"]
  ROD -->|Instability Anomaly| BOSS["Rift Strider Mini-Boss"]
```

---

## 1. Dimensional Rifts (`subspace_rift`)

Vanilla fishing rods **cannot** interact with a Subspace Rift—you must use a **Subspace Fishing Rod**.

- **Natural Rifts:** Periodically spawn over open water or valid liquid surfaces (`5%` chance per eligible chunk-tick cycle, `5 min` / `6,000 ticks` lifetime by default).
- **Rift Grenade (`subspacefishing:rift_grenade`):** Throwable item (stacks to `16`) that instantly tears open a temporary dimensional Rift on impact.
- **Rift Projector (`subspacefishing:rift_projector`):** Powered machine that sustains an artificial Rift on demand:
  - **Energy Buffer:** `200,000 RF` | **Upkeep:** `250 RF/t` (base).
  - **Catalyst Tank:** `16,000 mB` — accepts any **SubspaceFoundation** fluid (`10 mB/s` consumed while active) to boost Rift tier and loot affinity.
  - **SubspacePower Synergy:** `25%` RF and catalyst upkeep reduction when powered directly by a **SubspacePower** generator, energy cell, or reactor port.

---

## 2. Subspace Fishing Rods (4 Tiers)

All rods are rechargeable RF tools (`50,000 RF` base capacity, `500 RF/cast` base cost) supporting a **Bait Slot**, **Augment Slots**, and **Overclock** critical reel-in windows (`30 ticks` / `1.5s`, `2.0x` loot multiplier).

| Tier | Item ID | EN Name | FR Name |
| :--- | :--- | :--- | :--- |
| 1 | `subspacefishing:phasite_rod` | Phasite Fishing Rod | Canne à pêche en phasite |
| 2 | `subspacefishing:plasmarite_rod` | Plasmarite Fishing Rod | Canne à pêche en plasmarite |
| 3 | `subspacefishing:singulite_rod` | Singulite Fishing Rod | Canne à pêche en singulite |
| 4 | `subspacefishing:subspace_alloy_rod` | Subspace Alloy Fishing Rod | Canne à pêche en alliage subspatial |

> [!TIP]
> Rods store configuration (`ROD_CONFIG` component) including equipped bait, installed augments, and linked target coordinates (for **Logistics Tether**).

---

## 3. Dimensional Baits (5 Types)

All baits stack to `64` and are placed in the rod's dedicated **Bait Slot**.

| Item ID | EN Name | FR Name |
| :--- | :--- | :--- |
| `subspacefishing:phase_lure` | Phase Lure | Leurre de phase |
| `subspacefishing:plasma_chum` | Plasma Chum | Appât à plasma |
| `subspacefishing:singularity_bait` | Singularity Bait | Appât à singularité |
| `subspacefishing:chrono_pulse` | Chrono Pulse | Impulsion chrono |
| `subspacefishing:void_resonator` | Void Resonator | Résonateur du vide |

---

## 4. Fishing Augments (4 Types)

Compatible with `IAugmentItem` slots on Subspace Rods and the **Subspace Auto-Angler** (stacks to `16`).

| Item ID | EN Name | FR Name | Role |
| :--- | :--- | :--- | :--- |
| `subspacefishing:logistics_tether` | Logistics Tether Augment | Amélioration lien logistique | Links rod catches directly to a target container/block position. |
| `subspacefishing:overclock_stabilizer` | Overclock Stabilizer Augment | Amélioration stabilisateur d'overclock | Improves Overclock critical window stability. |
| `subspacefishing:rift_resonator` | Rift Resonator Augment | Amélioration résonateur de faille | Enhances Rift resonance and anomaly interactions. |
| `subspacefishing:quantum_reel` | Quantum Reel Augment | Amélioration moulinet quantique | Boosts reeling performance and cycle efficiency. |

---

## 5. The 10 WTF Dimensional Fish & Effects

Every dimensional fish can be used actively for a unique ability (right-click):

| Item ID | EN / FR Name | Active Effect |
| :--- | :--- | :--- |
| `subspacefishing:voltaic_eel` | Voltaic Eel / *Anguille voltaïque* | Living RF battery (`250,000 RF`): right-click a machine to discharge RF into it, or air to recharge your rod. |
| `subspacefishing:quantum_echo_fish` | Quantum Echo-Fish / *Poisson écho quantique* | Hold an item in offhand & right-click to imprint a **SubspacePrint** prototype (`ECHO_FISH_MEMORY`). Right-click to materialize; Shift+Right-click to overwrite. |
| `subspacefishing:paradox_koi` | Paradox Koi / *Carpe paradoxe* | Right-click a ticking machine to apply `+200` ticks (`10s`), or air to rewind damage (`6.0` HP / 3 hearts), extinguish fire, and cleanse negative effects. |
| `subspacefishing:singularity_puffer` | Singularity Puffer / *Poisson-globe singularité* | Right-click to magnetize nearby items (`12` blocks) and gain **Resistance II**. |
| `subspacefishing:chrono_shark` | Chrono-Shark / *Chrono-requin* | Right-click to trigger **Haste III** & **Speed** (accelerated mining and attacks). |
| `subspacefishing:nebula_ray` | Nebula Ray / *Raie nébuleuse* | Right-click to launch a cosmic glide with **Slow Falling** & **Night Vision**. |
| `subspacefishing:glitch_carp` | Glitch Carp / *Carpe glitch* | Right-click to randomly phase-teleport (`10` blocks) or duplicate a raw ore held in your offhand. |
| `subspacefishing:plasma_swordfish` | Plasma Swordfish / *Espadon à plasma* | Flaming melee weapon (`+7.0` attack damage, `-2.2` attack speed), right-click plasma burst, or ultra-hot furnace fuel (`32` items). |
| `subspacefishing:void_anglerfish` | Void Anglerfish / *Baudroie du vide* | Right-click to reveal ores and Rifts through walls within range (Void Lantern). |
| `subspacefishing:dimensional_nautilus` | Dimensional Nautilus / *Nautile dimensionnel* | Right-click a **Rift Projector** to catalyze it with Prismatic Essence & `50 kRF`, or air to open a rare micro-loot cache. |

---

## 6. Wormhole Crate (`subspacefishing:wormhole_crate`)

Dimensional lootbox (stacks to `16`, Rare). Right-click to unseal:
- **Loot:** **SubspaceFoundation** metals/ores, advanced baits, fishing augments, and a chance for a **SubspaceStorage** core.
- **Synergy:** Can be recycled into **Subspace Alloy** or crafted into SubspaceStorage/Suite cores.

---

## 7. Subspace Auto-Angler (`subspacefishing:subspace_auto_angler`)

Automated fishing machine that fishes from any active **Subspace Rift** within range.
- **Energy Buffer:** `150,000 RF` (scales with Energy Capacitor augments) | **Upkeep:** `120 RF/t`.
- **Cycle Duration:** `240 ticks` (`12s` base). Intentionally slower than manual fishing and never triggers **Overclock** or **Mythic** catches.
- **Rift Search Radius:** `6.0` blocks.

---

## 8. WTF Anomalies & Rift Strider Mini-Boss (`subspacefishing:rift_strider`)

During Rift catches or failed Overclock windows, non-destructive **WTF anomalies** can trigger (`15%` base chance, `8.0` block radius):
- **Gravity Inversion Pocket:** Briefly levitates nearby entities with **Slow Falling** protection (no fall damage, no block changes).
- **Micro-Singularity Pull:** Smoothly pulls nearby entities and dropped items toward the Rift center.
- **RF Surge:** Discharges `25,000 RF` across nearby RF-capable machines and the fisher's rod.
- **Rift Strider Summon:** Spawns the **Rift Strider** (*Arpenteur de faille*), a fire-immune dimensional mini-boss (`0.85 × 2.4` hitbox, never destroys blocks).
