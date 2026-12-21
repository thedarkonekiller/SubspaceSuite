---
id: developers-cinematic-api
slug: cinematic-multiblock-api
audience: developers
module: subspacelib
title: SubspaceCinematicEngine & Multiblock API
summary: How any SubspaceSuite module can trigger 3D levitation, laser-welding, shockwave, and skippable camera cinematics on multiblock assembly.
order: 25
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.1.0"
tags: ["developers", "api", "cinematics", "multiblock", "rendering"]
---

# SubspaceCinematicEngine & Multiblock API

Any module in `SubspaceSuite` (`SubspacePower`, `SubspaceDimensions`, `SubspaceBio`, etc.) can trigger a full 3D in-world multiblock assembly cinematic in **3 lines of code**!

## 1. Implement `IMultiblockController` & `IMultiblockCinematic`
```java
public class MyReactorControllerBlockEntity extends BlockEntity
        implements IMultiblockController, IMultiblockCinematic {

    @Override
    public boolean tryAssembleWithWrench(Level level, @Nullable Player player) {
        if (!level.isClientSide() && checkStructure(level)) {
            this.formed = true;
            MultiblockAssemblyHelper.triggerAssemblyCinematic((ServerLevel) level, this);
            return true;
        }
        return false;
    }

    @Override
    public BlockPos getControllerPos() {
        return worldPosition;
    }

    @Override
    public List<BlockPos> getAssemblyOffsets() {
        return REACTOR_OFFSETS; // Relative offsets from controller
    }

    @Override
    public int getWeldLaserColor() {
        return 0xFFFF6D00; // Solar Plasma orange laser welds!
    }
}
```

## 2. Automatic Wrench & Network Handling
- `SubspaceWrenchItem` automatically detects any `IMultiblockController` on right-click and invokes `tryAssembleWithWrench(...)`.
- `MultiblockAssemblyHelper` broadcasts `MultiblockAssemblyPayload` (S2C) to all players within 48 blocks.
- `SubspaceCinematicEngine` renders the 3-phase sequence (levitation lock-cages → sequential laser welds + sparks → expanding neon shockwave prism) and optional smooth camera framing, respecting all client settings in `subspacelib-client.toml` (`enableMultiblockCinematics`, `enableCinematicCameraOrbit`, `cinematicSpeedMultiplier`, `allowSkipCinematicWithEsc`).
