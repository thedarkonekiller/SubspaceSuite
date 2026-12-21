---
id: modpacks-crafttweaker
slug: crafttweaker-examples
audience: modpacks
module: subspacefoundation
title: CraftTweaker ZenScript Examples
summary: Ready-to-use CraftTweaker scripts for adding and removing SubspaceFoundation liquefying recipes.
order: 40
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["modpacks", "crafttweaker", "zenscript", "recipes"]
---

# CraftTweaker Examples (`scripts/subspacefoundation.zs`)

Use CraftTweaker's `addJsonRecipe` with `<recipetype:subspacefoundation:liquefying>`:

```zenscript
// 1. Add a custom Liquefying recipe (Item -> Subspace Fluid)
<recipetype:subspacefoundation:liquefying>.addJsonRecipe("custom_solar_plasma", {
    "ingredient": {
        "item": "minecraft:magma_cream",
        "count": 2
    },
    "fluid_output": {
        "id": "subspacefoundation:solar_plasma",
        "amount": 500
    },
    "energy": 4000,
    "processing_time": 50
});

// 2. Add a tag-based Liquefying recipe
<recipetype:subspacefoundation:liquefying>.addJsonRecipe("tag_void_ichor", {
    "ingredient": {
        "tag": "c:gems/singulite",
        "count": 1
    },
    "fluid_output": {
        "id": "subspacefoundation:void_ichor",
        "amount": 1500
    },
    "energy": 6000,
    "processing_time": 40
});

// 3. Remove an existing Liquefying recipe by ID
<recipetype:subspacefoundation:liquefying>.removeByName("subspacefoundation:liquefying/prismatic_essence");
```
