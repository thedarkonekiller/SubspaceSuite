---
id: developers-subspaceprint-api
slug: subspaceprint-api
audience: developers
module: subspaceprint
title: SubspacePrint Developer & Addon API
summary: Extending SubspacePrint with custom Optical Print Lenses, querying subspaceprint:printing recipes, and integrating with Projectors and Laser Harvesters.
order: 35
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["developers", "api", "subspaceprint", "lenses", "recipes"]
---

# SubspacePrint Developer API (`com.thedarkonekiller.subspaceprint`)

## 1. Custom Optical Print Lenses
Extend `PrintLensItem` to introduce custom tier lenses with bespoke laser speeds and RGB colors:
```java
new PrintLensItem(
    3,                      // tier (1..4)
    2.0,                    // laser focusing speed multiplier
    0x06D6A0,               // 3D laser beam RGB tint
    ChatFormatting.GREEN,   // tooltip tier color
    props.stacksTo(1)
)
```
Projectors and Print Matrices automatically accept any `PrintLensItem` within their configured maximum tier!

## 2. Querying `subspaceprint:printing` Recipes
Use `PrintRecipeLookup` on both server and client:
```java
List<RecipeHolder<SubspacePrintingRecipe>> all = PrintRecipeLookup.getAllPrintingRecipes(level);
Optional<RecipeHolder<SubspacePrintingRecipe>> match = PrintRecipeLookup.findById(level, recipeId);
```

## 3. Interoperability Contracts
- `SubspaceProjectorBlockEntity` & `SubspacePrintMatrixBlockEntity` implement `ILinkTarget`, `IConfigurableSideMachine`, and `IAugmentableMachine` — fully compatible with `Subspace Relay` wireless RF/Fluid/Item routing (`side == null`).
- `LaserHarvesterBlockEntity` implements `ILinkableMachine` — any custom machine implementing `ILinkTarget` can be linked to a Harvester via `SubspaceWrenchItem` to automatically harvest blocks at `targetPos.above()`.
- `SubspacePrintMatrixBlockEntity` implements `IMultiblockController` and `IMultiblockCinematic` using `SubspaceCinematicEngine`.
