---
id: developers-subspacelogistics-api
slug: subspacelogistics-api
audience: developers
module: subspacelogistics
title: "SubspaceLogistics Developer & Addon API"
summary: "Architecture of SubspaceLogistics conduit networks (custom conduit_type registry, IConduitTicker, ConduitNetworkManager, buffer persistence), capability expectations, Quantum Link Node pairing rules, and how to add custom conduit types on NeoForge 26.2, 26.1.2 and 1.21.1."
order: 45
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.1.0"
tags: ["developers", "api", "subspacelogistics", "conduits", "registry", "capabilities", "networks", "neoforge"]
---

# SubspaceLogistics — Developer & Addon API

```mermaid
flowchart TB
  REG["Registry subspacelogistics:conduit_type<br/>(ConduitType: group, tier, color, IConduitTicker, item)"] --> BE["ConduitBundleBlockEntity<br/>ConduitEntry[group]"]
  BE -->|refreshConnections: link / external masks| MGR["ConduitNetworkManager (server-wide)"]
  MGR -->|lazy BFS, through QuantumLinkNode partners| NET["ConduitNetwork<br/>members, connections, shared buffer"]
  NET -->|tick each server tick| TICK["IConduitTicker.tick(network, gameTime)"]
  BE -->|ModelData ConduitRenderData| MODEL["ConduitBundleModel (DynamicBlockStateModel)"]
```

## 1. Making your machine conduit-compatible
Conduits never need a hard dependency on your mod: they use the standard NeoForge capabilities.

| Conduit | 26.2 / 26.1.2 capability | 1.21.1 capability |
| :--- | :--- | :--- |
| Energy | `Capabilities.Energy.BLOCK` (`EnergyHandler`) | `Capabilities.EnergyStorage.BLOCK` (`IEnergyStorage`) |
| Fluid | `Capabilities.Fluid.BLOCK` (`ResourceHandler<FluidResource>`) | `Capabilities.FluidHandler.BLOCK` |
| Item | `Capabilities.Item.BLOCK` (`ResourceHandler<ItemResource>`) | `Capabilities.ItemHandler.BLOCK` |
| Redstone | `BlockState#isSignalSource()` (auto) or wrench-forced | same |
| Thermo *(v1.1.0)* | `SubspaceCapabilities.HEAT` (`subspacelib:heat`), then registered `HeatHandlers.Bridge`s (Mekanism `IHeatHandler` on 1.21.1) | same |
| ME *(v1.1.0)* | AE2 `AECapabilities.IN_WORLD_GRID_NODE_HOST` (handled by AE2) | same |
| RS / Gas *(v1.1.0, 1.21.1 only)* | RS2 `NetworkNodeContainerProvider` / Mekanism chemical handler | — |

- Capabilities are queried with the **side facing the conduit**. Honor `SideIoConfig` as SubspaceSuite machines do.
- When a capability appears or disappears without a block update, call `level.invalidateCapabilities(pos)` **and** notify neighbors.

## 2. Registering a custom conduit type

```java
public static final DeferredRegister<ConduitType> MY_TYPES =
        DeferredRegister.create(LogisticsConduitTypes.KEY, "mymod");

public static final DeferredHolder<ConduitType, ConduitType> MANA_CONDUIT = MY_TYPES.register("mana_conduit",
        () -> new ConduitType(ConduitGroup.ENERGY /* lane */, 1, 0xFF66CCFF, MyManaTicker.INSTANCE, MyItems.MANA_CONDUIT));
```

- `ConduitType` is a record: `(ConduitGroup group, int tier, int colorArgb, IConduitTicker ticker, Supplier<Item> item)`.
- A bundle holds **one conduit per `ConduitGroup`**. Two conduits link only if they share the **exact same `ConduitType`**.
- Place your conduit with `new ConduitItem(MANA_CONDUIT, props)`.
- v1.1.0 groups: `ME`, `RS`, `GAS` and `HEAT`. Ordinals are append-only.
- A bundle cross-section is a 3×3 grid: the 4 phase-1 groups take the corners, the 4 v1.1.0 groups the edges, and the center cell is free.

```java
public interface IConduitTicker {
    void tick(ConduitNetwork network, long gameTime);                                  // once per tick per live network
    boolean canConnectExternally(ServerLevel level, BlockPos pos, Direction face);     // server, on refresh
    default BufferKind bufferKind() { return BufferKind.NONE; }                        // NONE / ENERGY / FLUID / HEAT / CUSTOM
    default int bufferPerNode(ConduitType type) { return 0; }                          // RF, mB, HU/K or custom units per member
    // CUSTOM buffers (e.g. Mekanism chemicals): createCustomBuffer / customBufferAmount / customBufferResource
}
```

### Foreign-network conduits (`ConduitAttachment`, v1.1.0)
Conduits that join another mod's own network (AE2 grid, Refined Storage) move nothing through `IConduitTicker`. Instead, they register a server-side attachment factory:

```java
ConduitAttachment.Factories.register(ConduitGroup.ME, MeConduitAttachment::new);
// The bundle calls onLoad / onRemoved / onTopologyChanged / save / load,
// and exposes it through bundle.attachment(group) for capability providers.
```

Compat classes live in `compat/<mod>/`. They are only class-loaded behind `ModList.get().isLoaded(modid)`, and the APIs are `compileOnly`.

- Iterate `network.connections()` (`ConduitConnection`). These helpers already apply the connection settings:
  - `canInsert()` / `canExtract()`: mode and redstone gating;
  - `config()`: channel and priority;
  - `filter()`;
  - `scaledRate(base)`: Throughput Augments;
  - `neighborPos()` / `accessSide()`.

## 3. Network lifecycle & persistence
1. `ConduitBundleBlockEntity#onLoad` queues a **refresh**. `refreshConnections` recomputes link and external masks, then invalidates any network whose topology changed.
2. Detached entries are rebuilt **lazily**: breadth-first, at most `maxRebuildsPerTick` per tick, and never beyond `maxNetworkSize`.
3. A network owns its **buffer** while alive.
   - On save, each member writes its deterministic share: `total / n` plus the remainder for the first indexes.
   - On dissolution (break, unload, topology change), the buffer is split back into the members.
   - No `SavedData` is used.
4. Fluid networks merging with different fluids keep the **largest volume**. The other fluid is voided (buffer only, a few buckets at most).

## 4. Quantum Link Nodes & Nexus
- `FrequencyKey(owner, frequency)`: `owner == null` means a public frequency.
- `ConduitNetworkManager#linkMode(a, b)` returns one of three values:
  - `DIRECT`: same level, within `min(rangeA, rangeB)`;
  - `NEXUS`: an online `RoutingNexusBlockEntity` of either owner exists, and the cross-dimension config allows it;
  - `NONE` otherwise.
- Any change to a node's online state, frequency or scope, or to the Nexus online state, invalidates the networks around the affected nodes.

## 5. Rendering (26.2 / 26.1.2 vs 1.21.1)
- **26.2 / 26.1.2**: `ConduitBundleModel` implements `DynamicBlockStateModel`.
  - It is registered through `RegisterBlockStateModels` with blockstate `{"variants":{"":{"type":"subspacelogistics:conduit_bundle"}}}`.
  - It reads `level.getModelData(pos).get(ConduitRenderData.PROPERTY)` and caches one `SimpleModelWrapper` per packed topology.
- **1.21.1**: the same geometry (`ConduitGeometry`) is served by an `IDynamicBakedModel` through `ModelEvent.RegisterGeometryLoaders` (`"loader": "subspacelogistics:conduit_bundle"`). Only that class and its registration differ between branches.
