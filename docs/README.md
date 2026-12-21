---
id: overview
slug: overview
audience: players
module: subspacesuite
title: SubspaceSuite Overview
summary: Modular futuristic NeoForge ecosystem powered by SubspaceLib and SubspaceFoundation.
order: 0
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.2.0"
tags: ["overview", "architecture", "subspacesuite"]
---

# SubspaceSuite Ecosystem

**SubspaceSuite** follows the proven **CoFH Core + Thermal Foundation** modular architecture:

```mermaid
flowchart LR
    LIB["SubspaceLib<br/>(Pure Technical Engine — Jar-in-Jar)"] --> FOUND["SubspaceFoundation<br/>(Shared Fluids, Materials, Frames & Core Machines)"]
    FOUND --> MODS["Gameplay Modules<br/>(SubspacePrint, SubspacePower, SubspaceLogistics, SubspaceBio, SubspaceEcho, SubspaceRift...)"]
```

- **Players** only need to install **SubspaceFoundation** (which automatically embeds **SubspaceLib** via NeoForge Jar-in-Jar) plus whichever gameplay modules they want!
- **Modpack Developers** get exhaustively commented `.toml` configs, flat JSON DataPack recipes, KubeJS, CraftTweaker, JEI, EMI, and Skyblock fallback support.
- **Mod Developers** can build custom modules cleanly against `SubspaceLib` and `SubspaceFoundation` across both **MC 26.2** and **MC 1.21.1**.
