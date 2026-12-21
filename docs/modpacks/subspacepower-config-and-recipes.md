---
id: modpacks-subspacepower
slug: subspacepower-config-and-recipes
audience: modpacks
module: subspacepower
title: "SubspacePower Configuration, DataPack Schema, KubeJS & CraftTweaker"
summary: "Exhaustive reference for subspacepower-server.toml, flat JSON schemas for subspacepower:fuel and subspacepower:coolant recipes, and copy-paste KubeJS / CraftTweaker scripts."
order: 60
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.1.0"
tags: ["subspacepower", "config", "toml", "datapack", "recipes", "kubejs", "crafttweaker", "fuels", "coolants"]
---

# SubspacePower — Modpack Configuration & Recipe Reference

SubspacePower is 100% data-driven. Modpack authors can balance global RF output, enable hardcore meltdowns, and register any modded fluid as a Dynamo/Reactor fuel or coolant via DataPacks, KubeJS, or CraftTweaker.

---

## 1. Server Config Reference (`subspacepower-server.toml`)

Located in `<world>/serverconfig/subspacepower-server.toml`.

### `[dynamo]`

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `dynamoEnergyCapacity` | `int` | `250000` | `10000 .. 100000000` | Base internal RF buffer of the Subspace Fluid Dynamo (`RF`). Scales with Energy Capacitors. |
| `dynamoMaxOutputPerTick` | `int` | `8192` | `256 .. 1000000` | Max RF pushed per tick to adjacent cables/machines (`RF/t`). |
| `dynamoFluidCapacityMb` | `int` | `16000` | `1000 .. 1000000` | Internal fuel tank capacity (`mB`). |
| `globalFuelOutputMultiplier` | `double` | `1.0` | `0.1 .. 20.0` | Global RF/t multiplier applied to **all** `subspacepower:fuel` recipes in both Dynamos and Reactors. |
| `globalFuelBurnTimeMultiplier` | `double` | `1.0` | `0.1 .. 20.0` | Global burn duration multiplier applied to **all** `subspacepower:fuel` recipes. |

### `[cell]`

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `energyCellBaseCapacity` | `int` | `5000000` | `100000 .. 1000000000` | Base RF capacity of the Quantum Energy Cell (`RF`). Reaches `25M+ RF` with 2× Energy Capacitor scaling. |
| `energyCellMaxTransferPerTick` | `int` | `50000` | `1000 .. 10000000` | Max RF/t input & output rate (`RF/t`). |

### `[reactor]`

| Key | Type | Default | Range | Unit / Effect |
| :--- | :---: | :---: | :---: | :--- |
| `reactorEnergyCapacity` | `int` | `25000000` | `500000 .. 2000000000` | Base internal RF buffer of the 3×3×3 Living Singularity Reactor (`RF`). |
| `reactorMaxOutputPerTick` | `int` | `250000` | `10000 .. 50000000` | Max RF/t pushed through controller, base bus, and Stabilizer Coils (`RF/t`). |
| `reactorTankCapacityMb` | `int` | `64000` | `4000 .. 4000000` | Capacity of **each** tank (Fuel & Coolant) in the Reactor (`mB`). |
| `reactorMaxResonanceMultiplier` | `double` | `4.0` | `1.5 .. 16.0` | RF/t multiplier at `0%` core heat; decreases linearly to `0x` at `100%` heat (hotter = less RF/t). |
| `reactorOverdriveBonus` | `double` | `1.5` | `1.1 .. 5.0` | Temporary RF/t multiplier during Singularity Overdrive (`+50%` default). |
| `reactorOverdriveDurationTicks` | `int` | `1200` | `100 .. 72000` | Duration of Overdrive per catalyst consumed (`ticks`, `1200 = 60s`). |
| `reactorScramHeatThreshold` | `double` | `0.95` | `0.50 .. 0.99` | Core heat fraction (`0.95 = 95%`) that triggers automatic SCRAM (`MachineStatus.ANOMALY`). |
| `enableCatastrophicMeltdown` | `boolean` | `false` | `true / false` | `false` = safe non-destructive SCRAM pause; `true` = singularity shockwave explosion at `100%` heat. |
| `reactorHeatCapacity` | `double` | `2000.0` | `10.0 .. 1000000.0` | *(v1.1.0)* Heat capacity (`HU/K`) exposed through `subspacelib:heat` to Thermo Conduits / Mekanism. Higher = slower external cooling. |
| `reactorKelvinPerHeatPercent` | `double` | `30.0` | `1.0 .. 1000.0` | *(v1.1.0)* `T = 300 K + coreHeat% x value` (default: 100% = 3,300 K). |
| `reactorAcceptExternalHeat` | `boolean` | `false` | `true / false` | *(v1.1.0)* `true` lets Thermo Conduits / heaters push heat INTO the core (less RF/t efficiency, more SCRAM risk). |

---

## 2. DataPack JSON Schemas (Identical in MC 26.2 & 1.21.1)

### A. Fuel Recipe (`subspacepower:fuel`)

Path: `data/<namespace>/recipe/fuel/<name>.json`

```json
{
  "type": "subspacepower:fuel",
  "fluid": {
    "fluid": "subspacefoundation:solar_plasma",
    "amount": 100
  },
  "rf_per_tick": 1100,
  "burn_ticks": 110,
  "heat_per_tick": 1.2,
  "core_color": "#FFB703"
}
```

- `fluid`: `FluidInputSpec` supporting either `"fluid": "modid:fluid_name"` or `"tag": "c:biofuel"` plus `"amount"` in `mB`.
- `rf_per_tick`: Base RF generated per tick before augments, resonance, coolant bonus, and `globalFuelOutputMultiplier`.
- `burn_ticks`: Duration in ticks per `fluid.amount` consumed.
- `heat_per_tick`: Heat units added per tick in the Living Singularity Reactor (default `0.8`).
- `core_color`: Optional hex color (`#RRGGBB`, default `#00E5FF`) tinting the 3D singularity core & dynamo turbine.

### B. Coolant Recipe (`subspacepower:coolant`)

Path: `data/<namespace>/recipe/coolant/<name>.json`

```json
{
  "type": "subspacepower:coolant",
  "fluid": {
    "fluid": "subspacefoundation:cryo_aether",
    "amount": 15
  },
  "cooling_per_tick": 4.5,
  "output_bonus": 1.5
}
```

- `fluid`: `FluidInputSpec` (`"fluid"` or `"tag"`, plus `"amount"` in `mB` consumed per 10-tick cooling cycle).
- `cooling_per_tick`: Heat units removed per tick in the Living Singularity Reactor.
- `output_bonus`: Extra RF/t multiplier applied while this coolant is actively cooling (`1.0` = neutral, `1.5` = `+50%` RF/t).

---

## 3. KubeJS Examples (`server_scripts/subspacepower.js`)

```javascript
ServerEvents.recipes(event => {
  // Add a modded fluid (e.g., tag #c:ethanol) as a SubspacePower fuel
  event.custom({
    type: 'subspacepower:fuel',
    fluid: { tag: 'c:ethanol', amount: 100 },
    rf_per_tick: 450,
    burn_ticks: 100,
    heat_per_tick: 0.55,
    core_color: '#FF9E00'
  }).id('modpack:subspacepower/fuel_ethanol');

  // Add liquid nitrogen as a high-tier reactor coolant
  event.custom({
    type: 'subspacepower:coolant',
    fluid: { tag: 'c:liquid_nitrogen', amount: 10 },
    cooling_per_tick: 6.0,
    output_bonus: 1.65
  }).id('modpack:subspacepower/coolant_liquid_nitrogen');

  // Remove default water cooling in expert packs
  event.remove({ id: 'subspacepower:coolant/water' });
});
```

---

## 4. CraftTweaker ZenScript Examples (`scripts/subspacepower.zs`)

```zenscript
// Add a custom fuel via generic JSON recipe manager
<recipetype:subspacepower:fuel>.addJsonRecipe("custom_bio_fuel", {
  "fluid": { "tag": "c:biofuel", "amount": 100 },
  "rf_per_tick": 320,
  "burn_ticks": 90,
  "heat_per_tick": 0.45,
  "core_color": "#55FF77"
});

// Add a custom reactor coolant
<recipetype:subspacepower:coolant>.addJsonRecipe("custom_gelid_cryotheum", {
  "fluid": { "tag": "c:cryotheum", "amount": 15 },
  "cooling_per_tick": 5.5,
  "output_bonus": 1.6
});
```
