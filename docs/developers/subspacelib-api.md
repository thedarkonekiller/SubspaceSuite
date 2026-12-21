---
id: developers-subspacelib-api
slug: subspacelib-api
audience: developers
module: subspacelib
title: SubspaceLib Java API Reference
summary: Complete developer guide for SubspaceLib packages: energy, multi-tank fluids, SideIoConfig, menus, rendering, and cinematics.
order: 20
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.2.0"
tags: ["developers", "api", "subspacelib", "java"]
---

# SubspaceLib Java API Reference

`SubspaceLib` (`com.thedarkonekiller.subspacelib`) is 100% pure technical infrastructure with zero playable content.

## 1. Per-Face Configurable I/O (`sideconfig` & `api`)
Implement `IConfigurableSideMachine` on your `BlockEntity`:
```java
public class MyMachineBlockEntity extends BlockEntity implements IConfigurableSideMachine {
    private final SideIoConfig sideConfig = new SideIoConfig(true, true, this::setChanged);

    @Override
    public SideIoConfig getSideConfig() {
        return sideConfig;
    }
}
```
Then add `SideConfigPanel` in your `AbstractContainerScreen` — **`SubspaceLibNetworking` automatically handles `SideConfigPayload` packets and calls `level.invalidateCapabilities(pos)` for you!**

## 2. Energy & Multi-Tank Fluids (`energy` & `fluid`)
- `ScalableEnergyHandler`: dynamic `setCapacity(int)`, `consumeInternal(int)`, `receiveInternal(int)`, `drainFractionInternal(double)`, `getFillRatio()`.
- `MultiFluidTankHandler`: supports `1`, `2`, `4`, or `N` tanks with duplicate-fluid prevention and `findMatchingOrEmptyTank(resource, room)`.
- `FluidBucketHelper.interactWithTanks(player, hand, level, pos, handler, allowFill, allowDrain)`: smart multi-tank bucket filling/draining (never stuck on tank 0!).

## 3. Wrench Linking Contracts (`api`)
- Implement `ILinkTarget` on any machine that can be selected by the Subspace Wrench.
- Implement `ILinkableMachine` on any machine that links to targets (Relays, Harvesters, Wireless Power Nodes).

## 4. Recipes (`recipe`)
- `ItemInputSpec` & `FluidInputSpec`: KubeJS-ready `Codec` + `StreamCodec` supporting either exact ID or tag (`#c:...`).

## 5. 3D Laser & Hologram Rendering (`client.render`)
`SubspaceRenderGeometry` provides shader-safe (Sodium/Iris compatible) methods respecting `subspacelib-client.toml`:
- `submitLaserBeam(poseStack, collector, from, to, radius, coreColor, glowColor)`
- `submitTranslucentBox(...)`, `submitSolidBox(...)`, `submitBoxOutline(...)`

## 6. Multiblock Cinematics (`api.IMultiblockCinematic`)
Implement `IMultiblockCinematic` on multiblock controllers to hook into the upcoming `SubspaceCinematicEngine` (levitating blocks, laser welds, shockwaves, skippable camera orbit).

## 7. Native Heat (`heat`, v1.2.0)
`SubspaceCapabilities.HEAT` is a sided `BlockCapability<ISubspaceHeatHandler, @Nullable Direction>` named `subspacelib:heat`.

```java
public interface ISubspaceHeatHandler {
    double AMBIENT_TEMPERATURE = 300.0;          // Kelvin
    double getTemperature();                      // K
    double getHeatCapacity();                     // HU per K (> 0)
    double insertHeat(double amount, boolean simulate);   // HU accepted
    double extractHeat(double amount, boolean simulate);  // HU removed
}
```

- A body holds `(T - 300) x capacity` Heat Units (HU).
- `SimpleHeatHandler(capacity, maxTemperature, onChanged)` is a ready-made storage, bounded to `[300 K, maxTemperature]`. Persist it with:
  - MC 26.2: `serialize(ValueOutput)` / `deserialize(ValueInput)`;
  - MC 1.21.1: `save(CompoundTag)` / `load(CompoundTag)`.
  Both store a single `heat` double (HU above ambient).
- Consumers:
  - SubspaceLogistics Thermo Conduits, which move heat from hot to cold, bounded by equilibrium;
  - the SubspacePower Living Singularity Reactor, which exposes its core gauge.
- Register it like any capability:

```java
event.registerBlockEntity(SubspaceCapabilities.HEAT, MY_BE.get(), (be, side) -> be.getHeatHandler());
```
