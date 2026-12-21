---
id: modpacks-kubejs
slug: kubejs-examples
audience: modpacks
module: subspacefoundation
title: KubeJS Recipe Examples
summary: Ready-to-use KubeJS ServerEvents.recipes examples for SubspaceFoundation liquefying and custom frames.
order: 30
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["modpacks", "kubejs", "recipes", "javascript"]
---

# KubeJS Examples (`server_scripts/subspacefoundation.js`)

Because `subspacefoundation:liquefying` uses a flat JSON schema, `event.custom({...})` works natively out-of-the-box with zero custom KubeJS addons!

```js
ServerEvents.recipes(event => {
  // 1. Add a custom item -> Subspace fluid liquefying recipe
  event.custom({
    type: 'subspacefoundation:liquefying',
    ingredient: {
      item: 'minecraft:netherite_scrap',
      count: 1
    },
    fluid_output: {
      id: 'subspacefoundation:prismatic_essence',
      amount: 500
    },
    energy: 15000,
    processing_time: 100
  }).id('modpack:liquefying/prismatic_from_scrap')

  // 2. Add a tag-based liquefying recipe
  event.custom({
    type: 'subspacefoundation:liquefying',
    ingredient: {
      tag: 'c:stones',
      count: 4
    },
    fluid_output: {
      id: 'subspacefoundation:subspace_matter',
      amount: 500
    },
    energy: 3000,
    processing_time: 40
  }).id('modpack:liquefying/matter_from_stones')

  // 3. Remove a default liquefying recipe
  event.remove({ id: 'subspacefoundation:liquefying/subspace_matter' })

  // 4. Customize the Subspace Machine Frame recipe for an Expert pack
  event.remove({ output: 'subspacefoundation:subspace_machine_frame' })
  event.shaped('subspacefoundation:subspace_machine_frame', [
    'AGA',
    'GPG',
    'AGA'
  ], {
    A: '#c:ingots/subspace_alloy',
    G: '#c:glass_blocks',
    P: '#c:gems/phasite'
  })
})
```
