---
id: developers-subspacestorage-api
slug: subspacestorage-api
audience: developers
module: subspacestorage
title: "SubspaceStorage Developer & Addon API"
summary: "Architecture of SubspaceStorage (transactional compartment storages, ResourceHandler capabilities, upgrades, quantum frequencies, Storage Controller aggregation, Quantum Archive multiblock) and integration points on NeoForge 26.2."
order: 50
mc_versions: ["1.21.1", "26.1.2", "26.2"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["developers", "api", "subspacestorage", "storage", "capabilities", "transfer", "multiblock", "neoforge"]
---

# SubspaceStorage — Developer & Addon API

```mermaid
flowchart TB
  CS["CompartmentStorage&lt;C&gt;<br/>(SnapshotJournal, long math)"] --> ICS["ItemCompartmentStorage / FluidCompartmentStorage"]
  CS --> CMP["CompactingStorage"]
  ICS --> BE["Drawer block entities (ResourceHandler views)"]
  CMP --> BE
  QS["QuantumDrawerSavedData (per frequency)"] --> BE
  BE --> CTRL["StorageControllerBlockEntity<br/>AggregatedItemHandler / AggregatedFluidHandler"]
  ARC["QuantumArchiveBlockEntity<br/>(ArchivePattern, ArchiveUpkeep)"] --> CTRL
```

## 1. Capabilities (MC 26.2 transfer API)
Everything is exposed through `net.neoforged.neoforge.transfer`: `Capabilities.Item.BLOCK` → `ResourceHandler<ItemResource>`, `Capabilities.Fluid.BLOCK` → `ResourceHandler<FluidResource>`, `Capabilities.Energy.BLOCK` → `EnergyHandler`. There is no `IItemHandler`.

| Block entity | Item | Fluid | Energy |
| :--- | :---: | :---: | :---: |
| Item / Compacting / Quantum Drawer | ✅ | | |
| Fluid Drawer | | ✅ | |
| Storage Controller | ✅ (aggregated) | ✅ (aggregated) | |
| Quantum Archive | ✅ | ✅ | ✅ (insert only) |

Look them up as for any block: `level.getCapability(Capabilities.Item.BLOCK, pos, side)`.

## 2. Transactions
Every mutation goes through `SnapshotJournal.updateSnapshots(tx)`; `setChanged()` and client sync happen in `onRootCommit`. A non-committed `Transaction` (simulation) restores counter, prototype and lock exactly. Wrap multi-handler moves in one `Transaction`.

Capacities are computed in `long` with saturation (`CapacityRules`): item = `baseStacks × multiplier × prototype.getMaxStackSize()`, fluid = `baseBuckets × multiplier × 1000`.

## 3. Upgrades
- `UpgradeKind`: `DOWNGRADE, ALLOY, PHASITE, PLASMARITE, SINGULITE, QUANTUM` (capacity) and `VOID, REDSTONE, COLLECTOR, PUSHER, PULLER` (utility).
- `DrawerUpgrades`: 4 capacity slots (indices 0..3) + 3 utility slots (4..6), one upgrade per slot; multipliers summed, Downgrade wins; `tryInsert` / `tryRemove` refuse when a compartment would exceed the new capacity.
- Item tags: `subspacestorage:upgrades`, `…/capacity`, `…/utility` (`StorageTags.Items`). Upgrade items are `StorageUpgradeItem`.
- Multipliers come from `SubspaceStorageConfig.MULT_*`; behaviour of utility kinds lives in `UtilityTicker`.

## 4. Linking (`ILinkTarget` / `ILinkableMachine`)
Drawers, the Quantum Archive and the Storage Controller use the SubspaceLib wrench protocol: right-click a target to store it, right-click the controller (an `ILinkableMachine`) to bind. Links are validated against `getMaxLinkRange()` (Euclidean, config `controllerRange`), persisted as a `List<BlockPos>` and resolved through one `BlockCapabilityCache` per link; invalidation rebuilds the aggregate lazily.

## 5. Quantum Drawers
`FrequencyKey` (frequency + public/private owner) → shared storage in `QuantumDrawerSavedData`. The frequency owns the contents and capacity upgrades; each drawer owns only its utility upgrades (no Void). `QuantumBinding` / `QuantumAccess` resolve the shared storage; stock is counted once per frequency in a controller.

## 6. Compacting
`CompactingResolver` (default `RecipeCompactingResolver`) builds a `CompactingChain` of 1–3 tiers (ratios ×9 or ×4) from crafting recipes, lazily on the first insert into an empty drawer. Items with non-default components never start a chain.

## 7. Quantum Archive
- `ArchivePattern.layout(facing)`: 26 positions relative to the controller; `Part.CORNER` = `subspacefoundation:subspace_alloy_block`, `Part.CASING` = `subspacestorage:archive_casing`.
- `ArchiveUpkeep.nextOnline(formed, online, stored, cost, capacity)`: pure state machine; restart threshold is `min(cost × 20, capacity)` (at least one tick).
- Storages: `ArchiveStorage` (items, `archiveItemTypes`), `ArchiveFluidStorage` (`archiveFluidTypes`). Reads are lenient when config shrinks.
- `QuantumArchiveBlock` refuses removal (player, explosion, entity) while non-empty; its registered hardness is `-1` (machines that skip unbreakable blocks leave it alone) and `getDestroyProgress` mines an empty archive at hardness 5 for players.
- The Storage Controller only links storage (`StorageControllerBlockEntity.isStorageTarget`: drawers and the Quantum Archive), never other `ILinkTarget` machines.
- Network: `ArchiveSnapshotPayload` (server → client), `ArchiveClickPayload` (client → server).

## 8. Network payloads
`DrawerTogglePayload`, `SetFrequencyPayload`, `LinkConnectedPayload`, `ArchiveClickPayload` (play-to-server, `StreamCodec`s), registered in `StorageNetworking`.

## 9. Recipe viewers
`StorageJeiPlugin` (`@JeiPlugin`) and `StorageEmiPlugin` (`@EmiEntrypoint`) register info pages from `StorageInfoPages` (`jei.subspacestorage.info.*`). JEI and EMI are `compileOnly`; the common code never references them.

## 10. Rendering
Drawer faces are drawn by `DrawerRenderer` (`DrawerRenderState`, `renderDistance` config) and the archive by `ArchiveRenderer` (`ArchiveRenderState`), using the 26.2 render-state pipeline. Assets, recipes, tags, loot and lang (`en_us`, `fr_fr`) come from datagen (`StorageDataGen`).
