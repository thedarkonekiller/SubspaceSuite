---
id: modpacks-datapack-schema
slug: datapack-schema
audience: modpacks
module: subspacefoundation
title: DataPack JSON Recipe Schema
summary: Flat JSON schema for subspacefoundation:liquefying recipes and #c:* common tags.
order: 20
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["modpacks", "datapack", "json", "liquefying", "tags"]
---

# DataPack JSON Recipe Schema

## `subspacefoundation:liquefying`
Place files in `data/<your_namespace>/recipe/liquefying/<recipe_name>.json`:

```json
{
  "type": "subspacefoundation:liquefying",
  "ingredient": {
    "item": "minecraft:diamond",
    "count": 1
  },
  "fluid_output": {
    "id": "subspacefoundation:quantum_flux",
    "amount": 1000
  },
  "energy": 8000,
  "processing_time": 60
}
```

### Field Reference
| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `type` | String | Yes | Must be `"subspacefoundation:liquefying"`. |
| `ingredient` | Object | Yes | Either `{ "item": "<id>", "count": N }` OR `{ "tag": "<tag_id>", "count": N }`. |
| `fluid_output` | Object | Yes | `{ "id": "<fluid_id>", "amount": <mB> }` (works with ANY modded or Subspace fluid!). |
| `energy` | Positive Int | Yes | Base total RF cost before global config & augments. |
| `processing_time` | Positive Int | Yes | Base duration in ticks (`20 ticks = 1 second`). |

### Tag Example (`ingredient` using `#c:gems/phasite`)
```json
{
  "type": "subspacefoundation:liquefying",
  "ingredient": {
    "tag": "c:gems/phasite",
    "count": 1
  },
  "fluid_output": {
    "id": "subspacefoundation:subspace_matter",
    "amount": 1250
  },
  "energy": 2500,
  "processing_time": 30
}
```
