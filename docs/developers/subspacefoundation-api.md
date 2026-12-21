---
id: developers-subspacefoundation-api
slug: subspacefoundation-api
audience: developers
module: subspacefoundation
title: SubspaceFoundation Integration API
summary: How addon modules reuse FoundationAugmentContainer, FoundationFluids, machine frames, and SubspaceWrench.
order: 30
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["developers", "api", "subspacefoundation", "augments", "fluids"]
---

# SubspaceFoundation Integration API

## 1. Reusing Hardware Augments in Your Machines
Use `FoundationAugmentContainer` + `FoundationAugmentSlot` directly in your BlockEntity and Menu:

```java
// Inside your BlockEntity (capMultiplier = 1 for standard, 2 for Hyper/Quantum tiers)
private final FoundationAugmentContainer augments = new FoundationAugmentContainer(
    type -> true, // accepts Speed Coil, Energy Capacitor, and Matter Catalyst
    this::onAugmentsChanged,
    1
);

// Inside your serverTick
double speed = augments.getSpeedMultiplier(1.0);
double energyMult = augments.getEnergyCostMultiplier(1.0);
double matterMult = augments.getMatterCostMultiplier(1.0);
energyHandler.setCapacity(augments.getScaledEnergyCapacity(baseEnergyCap));
```

## 2. Accessing the 11 Animated Subspace Fluids
All 11 fluids are registered in `FoundationFluids` (`ALL_FLUIDS` list + direct holders like `FoundationFluids.SUBSPACE_MATTER`, `SOLAR_PLASMA`, `VOID_ICHOR`, `PRISMATIC_ESSENCE`) and tagged under `#c:<fluid_id>`.
Use `FoundationFluids.getFluidDisplayColor(Fluid)` to tint GUI gauges and 3D renderers consistently.

## 3. Shared Crafting Ingredients & Tags
- Standard tier machines should craft around `subspacefoundation:subspace_machine_frame` and `#c:ingots/subspace_alloy`.
- Upgraded tier machines should craft around `subspacefoundation:hyper_machine_frame`, `#c:gems/plasmarite`, and `#c:gems/singulite`.
- Wireless/logistics machines should craft around `subspacefoundation:subspace_conduit_core`.
