---
id: modpacks-subspacelogistics
slug: subspacelogistics-config-and-recipes
audience: modpacks
module: subspacelogistics
title: "SubspaceLogistics Configuration, Recipes, KubeJS & CraftTweaker"
summary: "Exhaustive reference for subspacelogistics-server.toml (per-tier conduit throughput, augments, network limits, Quantum Link Nodes, Routing Nexus), vanilla-format crafting recipes, tags, and copy-paste KubeJS / CraftTweaker scripts."
order: 70
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.1.0"
tags: ["subspacelogistics", "config", "toml", "recipes", "kubejs", "crafttweaker", "balancing", "conduits"]
---

# SubspaceLogistics — Modpack Configuration & Recipe Reference

SubspaceLogistics adds **no custom recipe type**. Every item is crafted with vanilla `minecraft:crafting_shaped` recipes, so any recipe tool can replace them. All balancing lives in `<world>/serverconfig/subspacelogistics-server.toml`.

---

## 1. Server config (`subspacelogistics-server.toml`)

### `[energy]` / `[fluid]` / `[item]`

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `phasiteEnergyRate` / `plasmariteEnergyRate` / `singuliteEnergyRate` | `int` | `2000` / `16000` / `128000` | `1 .. 2^31-1` | Max RF/t per external connection (`RF/t`), before Throughput Augments. |
| `phasiteFluidRate` / `plasmariteFluidRate` / `singuliteFluidRate` | `int` | `250` / `1000` / `4000` | `1 .. 1000000` | Max mB/t per external connection (`mB/t`). |
| `phasiteItemsPerOperation` / `plasmarite…` / `singulite…` | `int` | `8` / `32` / `64` | `1 .. 1024` | Items pulled per extraction operation. |
| `phasiteExtractInterval` / `plasmarite…` / `singulite…` | `int` | `20` / `10` / `5` | `1 .. 1200` | Ticks between extractions (`20 = 1 s`). Lower values mean more inventory scans. |

### `[heat]` / `[gas]` (v1.1.0)

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `phasiteHeatRate` / `plasmariteHeatRate` / `singuliteHeatRate` | `int` | `500` / `4000` / `32000` | `1 .. 100000000` | Max HU/t per connection; flow is also bounded by thermal equilibrium (`HU/t`). |
| `heatCapacityPerNode` | `int` | `50` | `1 .. 100000` | Heat capacity added by each Thermo Conduit to the network body (`HU/K`). |
| `maxTemperature` | `double` | `5000.0` | `400.0 .. 100000.0` | Max network temperature (`K`). |
| `phasiteGasRate` / `plasmariteGasRate` / `singuliteGasRate` | `int` | `250` / `1000` / `4000` | `1 .. 10000000` | Max chemical mB/t per connection (Mekanism, MC 1.21.1). |

ME / RS conduits have no config: AE2 and Refined Storage handle channels and energy themselves. Their recipes carry a `neoforge:mod_loaded` condition.

### `[network]`

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `bufferTicksPerNode` | `int` | `2` | `1 .. 200` | Energy/Fluid buffer contributed by each conduit block, in ticks of its base rate. |
| `maxNetworkSize` | `int` | `8192` | `16 .. 1000000` | Max conduit blocks per network (breadth-first rebuild guard). |
| `maxRebuildsPerTick` | `int` | `64` | `1 .. 10000` | Network rebuilds processed per server tick (smooths world-load spikes). |

### `[augments]`

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `throughputBonusPerAugment` | `double` | `0.5` | `0.0 .. 10.0` | `rate x (1 + count x bonus)` |
| `maxThroughputAugments` | `int` | `4` | `0 .. 64` | Counted per connection |
| `stackMultiplierPerAugment` | `int` | `2` | `1 .. 16` | `items x multiplier^count` (cap 1024) |
| `maxStackAugments` | `int` | `4` | `0 .. 64` | Counted per Item connection |
| `speedCoilIntervalReduction` | `double` | `0.2` | `0.0 .. 1.0` | `interval x (1 - count x reduction)`, min 1 tick |
| `maxSpeedCoils` | `int` | `4` | `0 .. 64` | Counted per Item connection |

### `[link_node]`

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `baseRange` | `int` | `256` | `8 .. 1000000` | Pairing range without a Nexus (`blocks`, same dimension). |
| `rangePerAugment` | `int` | `256` | `0 .. 1000000` | Extra range per Range Augment (`blocks`). |
| `maxRangeAugments` | `int` | `4` | `0 .. 64` | Range Augments counted per node. |
| `energyCapacity` | `int` | `100000` | `1000 .. 100000000` | Node RF buffer (`RF`). |
| `energyPerTick` | `int` | `64` | `0 .. 1000000` | RF/t while paired; `0` = free links. |

### `[nexus]`

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `energyCapacity` | `int` | `5000000` | `10000 .. 2000000000` | Nexus RF buffer (`RF`). |
| `baseCostPerTick` | `int` | `256` | `0 .. 10000000` | Idle upkeep while online (`RF/t`). |
| `costPerLink` | `int` | `512` | `0 .. 10000000` | Extra upkeep per long-range / cross-dimension link (`RF/t`). |
| `allowCrossDimension` | `boolean` | `true` | — | `false` keeps unlimited range but forbids cross-dimension links. |

---

## 2. Recipes & tags
- Recipes live in `data/subspacelogistics/recipe/*.json` and use the vanilla shaped format.
  - **26.2**: keys are plain strings (`"P": "subspacefoundation:phasite_crystal"`).
  - **1.21.1**: keys are objects (`"P": {"item": "subspacefoundation:phasite_crystal"}`).
- T1 conduits (×8) need `subspacefoundation:subspace_conduit_core`, Phasite, and the family ingredient: redstone, bucket or hopper.
- T2 and T3 (×8) are made from 8 conduits of the previous tier around a Plasmarite Shard or a Singulite Crystal.
- `c:tools/wrench` (item tag): any item in it acts as a conduit wrench. The Subspace Wrench is included.

## 3. KubeJS

```js
ServerEvents.recipes(event => {
  // Cheaper early-game energy conduits
  event.remove({ output: 'subspacelogistics:phasite_energy_conduit' })
  event.shaped('16x subspacelogistics:phasite_energy_conduit', ['III', 'RCR', 'III'], {
    I: 'minecraft:iron_ingot', R: 'minecraft:redstone', C: 'subspacefoundation:subspace_conduit_core'
  })
  // Gate the Nexus behind a Nether Star
  event.replaceInput({ output: 'subspacelogistics:routing_core' }, 'subspacefoundation:hyper_machine_frame', 'minecraft:nether_star')
})
```

## 4. CraftTweaker

```zenscript
craftingTable.remove(<item:subspacelogistics:quantum_link_node>);
craftingTable.addShaped("pack_link_node", <item:subspacelogistics:quantum_link_node>, [
  [<item:minecraft:ender_pearl>, <item:minecraft:diamond>, <item:minecraft:ender_pearl>],
  [<item:minecraft:diamond>, <item:subspacefoundation:subspace_machine_frame>, <item:minecraft:diamond>],
  [<item:minecraft:ender_pearl>, <item:subspacefoundation:subspace_alloy_ingot>, <item:minecraft:ender_pearl>]
]);
```

## 5. Balancing tips
- **Skyblock**: every ingredient comes from SubspaceFoundation, so its Skyblock fallback recipes keep Logistics reachable.
- **Large servers**:
  - raise `phasiteExtractInterval` to reduce inventory scans;
  - lower `maxNetworkSize` to cap rebuild cost;
  - set `allowCrossDimension=false` if cross-dimension logistics trivializes progression.
