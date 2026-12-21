---
id: developers-subspacefishing-api
slug: subspacefishing-api
audience: developers
module: subspacefishing
title: SubspaceFishing Developer & Integration Guide
summary: Overview of SubspaceFishing registries, capabilities, data components, networking, and datagen on NeoForge 26.2.
order: 55
mc_versions:
  - "26.2"
loader: NeoForge
mod_version: "1.0.0"
tags:
  - subspacefishing
  - api
  - capabilities
  - neoforge
---

# SubspaceFishing — Developer Guide

## Registries
- `FishingBlocks`: `RIFT_PROJECTOR`, `SUBSPACE_AUTO_ANGLER`.
- `FishingItems`: 4 rods, 5 baits, `RIFT_GRENADE`, 4 augments, 10 dimensional fish, `WORMHOLE_CRATE`.
- `FishingDataComponents`: `ROD_CONFIG` (`RodConfigData`), `ECHO_FISH_MEMORY` (`EchoFishMemoryData`).
- `FishingEntities`: `SUBSPACE_RIFT`, `SUBSPACE_BOBBER`, `RIFT_STRIDER`, `RIFT_GRENADE`.

## Capabilities
- `RiftProjectorBlockEntity`: `Capabilities.Energy.BLOCK`, `Capabilities.Fluid.BLOCK` (side-aware via `getSideConfig()`).
- `SubspaceAutoAnglerBlockEntity`: `Capabilities.Energy.BLOCK`, `Capabilities.Item.BLOCK` (side-aware via `getItemHandlerForSide(side)`).
