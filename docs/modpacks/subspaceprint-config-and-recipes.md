---
id: modpacks-subspaceprint
slug: subspaceprint-config-and-recipes
audience: modpacks
module: subspaceprint
title: SubspacePrint Configuration, DataPack Schema, KubeJS & CraftTweaker
summary: Exhaustive reference for subspaceprint-server.toml, flat JSON subspaceprint:printing recipes, and copy-paste KubeJS / CraftTweaker scripts.
order: 50
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["subspaceprint", "config", "datapack", "kubejs", "crafttweaker", "recipes"]
---

# SubspacePrint — Modpack Reference

## 1. Server Configuration (`subspaceprint-server.toml`)
- `[energy]`: `projectorEnergyCapacity` (`250,000`), `quantumProjectorEnergyCapacity` (`1,500,000`), `harvesterEnergyCapacity` (`250,000`), `matrixEnergyCapacity` (`4,000,000`).
- `[fluids]`: `projectorFluidCapacityMb` (`16,000`), `quantumProjectorFluidCapacityMb` (`64,000`), `matrixFluidCapacityMb` (`128,000`).
- `[printing]`: `globalPrintSpeedMultiplier` (`1.0`), `globalPrintEnergyMultiplier` (`1.0`), `globalPrintFluidCostMultiplier` (`1.0`), `quantumProjectorSpeedMultiplier` (`2.0`), `standardProjectorMaxLensTier` (`2`), `allowInternalOutputMode` (`true`), `enableInWorldBlockPlacement` (`true`), `enablePrintingAnomalies` (`true`).
- `[harvester]`: `harvesterMaxRange` (`16`), `harvesterMaxLinks` (`8`), `harvesterEnergyPerBlock` (`2,500`), `harvesterTicksPerBlock` (`20`), `harvesterSilkTouchDefault` (`false`), `harvesterAllowFrontHarvest` (`true`).
- `[matrix]`: `matrixSpeedMultiplier` (`2.0`), `matrixEnergyDiscount` (`0.85`), `matrixFluidDiscount` (`0.90`).

## 2. DataPack JSON Schema (`subspaceprint:printing`)
Place custom JSON files in `data/<namespace>/recipe/printing/<name>.json` (MC 26.2) or `data/<namespace>/recipe/printing/<name>.json` (MC 1.21.1):

```json
{
  "type": "subspaceprint:printing",
  "fluid_inputs": [
    { "tag": "c:subspace_matter", "amount": 500 },
    { "tag": "c:solar_plasma", "amount": 250 }
  ],
  "catalyst": { "item": "minecraft:iron_ingot", "count": 1 },
  "consume_catalyst": false,
  "result": { "id": "minecraft:iron_ore", "count": 1 },
  "place_in_world": true,
  "min_lens_tier": 1,
  "energy": 8000,
  "processing_time": 80,
  "hologram_color": "#00E5FF"
}
```

- `fluid_inputs`: `1` to `4` entries accepting either `"fluid": "mod:id"` or `"tag": "c:fluid_tag"` + `"amount"` (mB).
- `catalyst`: optional (`"item"` or `"tag"` + optional `"count"`).
- `consume_catalyst`: optional boolean (`false` by default — acts as reusable mold/template).
- `place_in_world`: optional boolean (`true` by default; ignored if result is not a `BlockItem`).
- `min_lens_tier`: integer `1..4`.

## 3. KubeJS Example
```js
ServerEvents.recipes(event => {
  event.custom({
    type: 'subspaceprint:printing',
    fluid_inputs: [
      { tag: 'c:prismatic_essence', amount: 500 },
      { tag: 'c:quantum_flux', amount: 500 }
    ],
    result: { id: 'minecraft:dragon_egg', count: 1 },
    place_in_world: true,
    min_lens_tier: 4,
    energy: 500000,
    processing_time: 400,
    hologram_color: '#9D4EDD'
  }).id('modpack:printing/dragon_egg');
});
```

## 4. CraftTweaker ZenScript Example
```zenscript
<recipetype:subspaceprint:printing>.addJsonRecipe("custom_diamond_block", {
    "type": "subspaceprint:printing",
    "fluid_inputs": [
        { "tag": "c:subspace_matter", "amount": 2000 },
        { "tag": "c:cryo_aether", "amount": 1000 }
    ],
    "result": { "id": "minecraft:diamond_block", "count": 1 },
    "place_in_world": true,
    "min_lens_tier": 3,
    "energy": 80000,
    "processing_time": 200,
    "hologram_color": "#00E5FF"
});
```
