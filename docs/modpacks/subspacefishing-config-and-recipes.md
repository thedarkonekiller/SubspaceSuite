---
id: modpacks-subspacefishing
slug: subspacefishing-config-and-recipes
audience: modpacks
module: subspacefishing
title: "SubspaceFishing Configuration, IDs, Tags & Balancing"
summary: "Exhaustive reference for subspacefishing-server.toml, all subspacefishing:* IDs (blocks, items, entities, tags), catalyst fluids, recipes, and RF/t balancing."
order: 90
mc_versions:
  - "26.2"
loader: NeoForge
mod_version: "1.0.0"
tags:
  - subspacefishing
  - config
  - toml
  - tags
  - recipes
  - balancing
---

# SubspaceFishing — Modpack Reference

## 1. Server Configuration (`subspacefishing-server.toml`)

Defined in `SubspaceFishingConfig.SPEC`.

### `[rifts]`
| Key | Type | Default | Range | Unit / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `naturalRiftSpawnChance` | `double` | `0.05` | `0.0` .. `1.0` | Probability per eligible chunk-tick cycle over open water/liquid. |
| `naturalRiftLifetimeTicks` | `int` | `6000` | `200` .. `72000` | Ticks (`6000` = 5 min). |

### `[projector]`
| Key | Type | Default | Range | Unit / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `riftProjectorEnergyPerTick` | `int` | `250` | `10` .. `100000` | `RF/t` continuous upkeep while active. |
| `riftProjectorEnergyCapacity` | `int` | `200000` | `10000` .. `50000000` | `RF` internal buffer. |
| `riftProjectorFluidCapacityMb` | `int` | `16000` | `1000` .. `256000` | `mB` catalyst tank capacity (16 buckets). |
| `riftProjectorCatalystMbPerSecond` | `int` | `10` | `0` .. `1000` | `mB/s` consumed per 20 ticks (`0` = non-consumed). |
| `riftProjectorSubspacePowerDiscount` | `double` | `0.25` | `0.0` .. `0.75` | Fractional RF & catalyst discount when powered by `SubspacePower`. |

### `[auto_angler]`
| Key | Type | Default | Range | Unit / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `autoAnglerEnergyCapacity` | `int` | `150000` | `10000` .. `50000000` | `RF` base internal buffer (before Energy Capacitor scaling). |
| `autoAnglerEnergyPerTick` | `int` | `120` | `10` .. `50000` | `RF/t` base active consumption. |
| `autoAnglerBaseCycleTicks` | `int` | `240` | `40` .. `6000` | Ticks per cycle (`240` = 12s). Never triggers Overclock/Mythic. |
| `autoAnglerRiftSearchRadius` | `double` | `6.0` | `2.0` .. `16.0` | Blocks around the Auto-Angler to locate a Rift. |

### `[rod]`
| Key | Type | Default | Range | Unit / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `rodCastEnergyCost` | `int` | `500` | `0` .. `100000` | `RF/cast`. |
| `rodEnergyCapacity` | `int` | `50000` | `5000` .. `10000000` | `RF` internal buffer. |

### `[overclock]`
| Key | Type | Default | Range | Unit / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `overclockWindowDurationTicks` | `int` | `30` | `5` .. `200` | Ticks (`30` = 1.5s). |
| `overclockLootMultiplier` | `double` | `2.0` | `1.0` .. `10.0` | Multiplier on catch quality/quantity. |

### `[anomalies]`
| Key | Type | Default | Range | Unit / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `enableWtfAnomalies` | `boolean` | `true` | — | Master toggle for non-destructive WTF anomalies. |
| `wtfAnomalyTriggerChance` | `double` | `0.15` | `0.0` .. `1.0` | Probability on catch or failed Overclock. |
| `wtfAnomalyIntensity` | `double` | `1.0` | `0.1` .. `3.0` | Global intensity multiplier. |
| `enableGravityInversionPocket` | `boolean` | `true` | — | Levitation + Slow Falling (no grief). |
| `enableMicroSingularityPull` | `boolean` | `true` | — | Pulls entities/items toward Rift center. |
| `enableRfSurge` | `boolean` | `true` | — | Discharges RF into nearby machines & rod. |
| `enableRiftStriderSummon` | `boolean` | `true` | — | Allows spawning `rift_strider` mini-boss. |
| `anomalyEffectRadius` | `double` | `8.0` | `2.0` .. `24.0` | Blocks radius for anomaly effects. |
| `rfSurgeEnergyAmount` | `int` | `25000` | `500` .. `1000000` | Base `RF` discharged (scaled by `wtfAnomalyIntensity`). |

### `[fish]`
| Key | Type | Default | Range | Unit / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `voltaicEelRfAmount` | `int` | `250000` | `500` .. `10000000` | `RF` discharged per Voltaic Eel. |
| `paradoxKoiTickBoost` | `int` | `200` | `20` .. `2400` | Extra server ticks applied to a BlockEntity. |
| `paradoxKoiRewindHeal` | `double` | `6.0` | `0.0` .. `40.0` | Health points restored (`2.0` = 1 heart). |

---

## 2. Exhaustive Registry IDs (`subspacefishing:*`)

### Blocks (`2`)
- `subspacefishing:rift_projector` (metal, hardness `4.5`, blast `8.0`, light `3`/`11` active, no occlusion)
- `subspacefishing:subspace_auto_angler` (metal, hardness `4.5`, blast `8.0`, light `2`/`8` active, no occlusion)

### Items (`23` non-block + `2` block items)
- **Block Items:** `rift_projector`, `subspace_auto_angler`
- **Rods (4):** `phasite_rod`, `plasmarite_rod`, `singulite_rod`, `subspace_alloy_rod` (stack `1`, component `ROD_CONFIG`)
- **Baits (5):** `phase_lure`, `plasma_chum`, `singularity_bait`, `chrono_pulse`, `void_resonator` (stack `64`)
- **Throwable (1):** `rift_grenade` (stack `16`, Rare)
- **Augments (4):** `logistics_tether`, `overclock_stabilizer`, `rift_resonator`, `quantum_reel` (stack `16`)
- **Dimensional Fish (10):** `voltaic_eel`, `quantum_echo_fish` (`ECHO_FISH_MEMORY`), `paradox_koi`, `singularity_puffer`, `chrono_shark`, `nebula_ray`, `glitch_carp`, `plasma_swordfish` (stack `16`, +7 dmg / -2.2 speed), `void_anglerfish`, `dimensional_nautilus` (stack `16`)
- **Lootbox (1):** `wormhole_crate` (stack `16`, Rare)

### Entities (`4`)
- `subspacefishing:subspace_rift` (`MISC`, `1.2 × 1.2`, fire-immune, no loot table)
- `subspacefishing:subspace_bobber` (`MISC`, `0.3 × 0.3`, fire-immune, no save, no loot table)
- `subspacefishing:rift_grenade` (`MISC`, `0.25 × 0.25`, no loot table)
- `subspacefishing:rift_strider` (`MONSTER`, `0.85 × 2.4`, eye `2.05`, fire-immune)

### Tags
- `#subspacefishing:rods` — All 4 tiered Subspace fishing rods.
- `#subspacefishing:baits` — All 5 dimensional baits.
- `#subspacefishing:augments` — All 4 fishing augments.
- `#subspacefishing:dimensional_fish` (and `#minecraft:fishes`) — Dimensional fish species.

---

## 3. Catalyst Fluids & Recipes

- **Catalyst Fluids:** The **Rift Projector** accepts **any** `SubspaceFoundation` fluid in its `16,000 mB` tank (`10 mB/s` default upkeep). Using a `Dimensional Nautilus` on a Rift Projector injects **Prismatic Essence** + `50 kRF`.
- **Recipes:** Generated via `FishingRecipeProvider` using **SubspaceFoundation** materials (`phasite_crystal`, `plasmarite_shard`, `singulite_crystal`, `subspace_alloy_ingot`).
- **RF/t Summary:**
  - `Rift Projector`: `250 RF/t` (`187.5 RF/t` with `SubspacePower` 25% discount)
  - `Subspace Auto-Angler`: `120 RF/t` (`28,800 RF` per `240`-tick cycle)
  - `Subspace Fishing Rod`: `500 RF/cast` (`100` casts per `50,000 RF` charge)
