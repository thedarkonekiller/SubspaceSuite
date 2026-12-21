---
id: developers-subspacepower-api
slug: subspacepower-api
audience: developers
module: subspacepower
title: "SubspacePower Developer & Addon API"
summary: "Integrating with SubspacePower: querying subspacepower:fuel and subspacepower:coolant recipes, reading Living Singularity Reactor telemetry, and extending SubspacePower machines on NeoForge 26.2, 26.1.2 and 1.21.1."
order: 40
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.1.0"
tags: ["developers", "api", "subspacepower", "reactor", "recipes", "capabilities", "neoforge"]
---

# SubspacePower — Developer & Addon API

This guide documents how addon mods and companion modules in **SubspaceSuite** interact with `:subspace-power` (`subspacepower`) across both **Minecraft 26.2** (NeoForge `26.2.x`, Java 25) and **Minecraft 1.21.1** (NeoForge `21.1.x`, Java 21).

---

## 1. Gradle Dependency

Inside the `SubspaceSuite` monorepo:

```groovy
dependencies {
    implementation project(':subspace-lib')
    implementation project(':subspace-foundation')
    implementation project(':subspace-power')
}
```

Ensure `neoforge.mods.toml` declares a dependency on `subspacepower` (required or optional depending on your integration).

---

## 2. Querying Fuels & Coolants (`PowerRecipeLookup`)

`com.thedarkonekiller.subspacepower.recipe.PowerRecipeLookup` provides cached, version-abstracted lookups for both servers and clients (used internally by the Dynamo, Singularity Reactor, JEI, and EMI):

```java
// Match a FluidResource (MC 26.2) or FluidStack (MC 1.21.1) against all registered recipes
Optional<SubspaceFuelRecipe> fuel = PowerRecipeLookup.findFuel(level, fluidSample);
Optional<ReactorCoolantRecipe> coolant = PowerRecipeLookup.findCoolant(level, fluidSample);

// Enumerate all registered recipes (for custom GUI / JEI / EMI / ComputerCraft integrations)
List<RecipeHolder<SubspaceFuelRecipe>> allFuels = PowerRecipeLookup.getAllFuels(level);
List<RecipeHolder<ReactorCoolantRecipe>> allCoolants = PowerRecipeLookup.getAllCoolants(level);
```

- On **MC 26.2**, `PowerRecipeLookup` listens to `RecipesReceivedEvent` to mirror synced `RecipeMap` entries on the client.
- On **MC 1.21.1**, `PowerRecipeLookup` delegates directly to `level.getRecipeManager().getAllRecipesFor(...)`.

---

## 3. Capabilities & Block Entities

All three machines expose standard NeoForge capabilities through `PowerCapabilityBridge`:

| BlockEntity | Energy Capability | Fluid Capability | Item Capability | Interfaces |
| :--- | :--- | :--- | :--- | :--- |
| `SubspaceDynamoBlockEntity` | Extract-only RF (`OUTPUT`/`BOTH` sides) | Fuel tank (`INPUT`/`BOTH` sides) | — | `IConfigurableSideMachine`, `IAugmentableMachine`, `ILinkTarget` |
| `QuantumEnergyCellBlockEntity` | Bidirectional RF (per-face `SideIoConfig`) | — | — | `IConfigurableSideMachine`, `IAugmentableMachine`, `ILinkTarget` |
| `SingularityReactorBlockEntity` | Extract-only RF (up to `250k RF/t`) | 2-tank `MultiFluidTankHandler` (`0 = Fuel`, `1 = Coolant`) | Catalyst slot (`1` slot) | `IConfigurableSideMachine`, `IAugmentableMachine`, `ILinkTarget`, `IMultiblockController`, `IMultiblockCinematic` |

### Reading Reactor Telemetry

`SingularityReactorBlockEntity` exposes direct getters for HUDs, ComputerCraft/CC:Tweaked peripherals, or status displays:

- `isFormed()` — whether the 3×3×3 multiblock is currently valid.
- `getCoreHeat()` — current core heat (`0.0 .. 100.0`).
- `getActiveRfPerTick()` — actual RF/t output including augments, resonance, coolant bonus, and Overdrive.
- `isManualScram()` / `toggleManualScram()` — manual SCRAM state and toggle (network-synced via `ToggleReactorScramPayload`).
- `getOverdriveTicks()` — remaining ticks of Singularity Overdrive.
- `getStatus()` — current `MachineStatus` (`IDLE`, `WORKING`, `PAUSED`, `OUTPUT_FULL`, `ANOMALY`).

---

## 4. Multiblock Cinematic Hook

`SingularityReactorBlockEntity` implements `IMultiblockCinematic` from **SubspaceLib**:

- When assembled with a **Subspace Wrench**, `MultiblockAssemblyHelper.triggerAssemblyCinematic(serverLevel, this)` broadcasts a `MultiblockAssemblyPayload` to nearby players.
- Clients play a synchronized 85-tick 3D laser-welding + singularity-ignition sequence (`0xFFFF6D00` plasma-orange weld beams) with skippable orbital camera framing.

---

## 5. Multi-Version Notes (`26.2` ↔ `1.21.1`)

MC `26.1.2` (`dev/26.1`) uses the same APIs as the `26.2` column.

| Concept | MC `26.2` (`dev/26.2`) | MC `1.21.1` (`dev/1.21.1`) |
| :--- | :--- | :--- |
| Capabilities | `Capabilities.Energy/Fluid/Item.BLOCK` (`EnergyHandler`, `ResourceHandler`) | `Capabilities.EnergyStorage/FluidHandler/ItemHandler.BLOCK` (`IEnergyStorage`, `IFluidHandler`, `IItemHandler`) |
| BlockEntity Renderers | `BlockEntityRenderer<BE, RenderState>` + `SubmitNodeCollector` | `BlockEntityRenderer<BE>` + `MultiBufferSource` |
| GUI Packet Dispatch | `ClientPacketDistributor.sendToServer(new ToggleReactorScramPayload(pos))` | `PacketDistributor.sendToServer(new ToggleReactorScramPayload(pos))` |
| Serialization | `ValueOutput` / `ValueInput` + `preRemoveSideEffects` | `CompoundTag` + `HolderLookup.Provider` + `Block.onRemove` |
