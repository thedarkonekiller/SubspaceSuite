# SubspaceSuite

> **Modular futuristic Minecraft NeoForge ecosystem** (`MC 26.2`, `MC 26.1.2` & `MC 1.21.1`) built around a pure technical library (**SubspaceLib**), a shared gameplay foundation (**SubspaceFoundation**), and independent plug-and-play gameplay modules.

## Documentation Portals (Symfony-Ready)
All documentation in [`docs/`](docs/) includes standardized YAML frontmatter and a machine-readable index in [`docs/manifest.json`](docs/manifest.json) for automated import into web portals (Symfony, etc.):

- **Players** → [`docs/players/getting-started.md`](docs/players/getting-started.md)
- **Modpack Developers** → [`docs/modpacks/config-reference.md`](docs/modpacks/config-reference.md)
- **Mod Developers (API)** → [`docs/developers/subspacelib-api.md`](docs/developers/subspacelib-api.md)

## Active Modules
| Module | Mod ID | Version | Role | Distribution |
| :--- | :--- | :---: | :--- | :--- |
| **SubspaceLib** | `subspacelib` | `1.3.1` | Pure technical core (RF, multi-tanks, smart buckets, SideConfig I/O, augments, Wrench linking, 3D laser/hologram renderer, **`SubspaceCinematicEngine`** multiblock assembly cinematics, native `subspacelib:heat` capability) | Bundled via NeoForge **Jar-in-Jar** inside `SubspaceFoundation` |
| **SubspaceFoundation** | `subspacefoundation` | `1.3.2` | Shared foundation: 11 animated Subspace fluids, Phasite / Plasmarite / Singulite materials & dimensional ores, sealed underground fluid geodes, shared machine frames, Subspace & Quantum Liquefiers, Subspace Relay, **Subspace Resonance Nexus (3×3×3 cinematic multiblock)**, Wrench, Hardware Augments | Standalone JAR (`subspacefoundation-<mc>-1.3.2.jar`) |
| **SubspacePrint** | `subspaceprint` | `1.1.2` | **3D Laser Printing & Wireless Harvesting**: Subspace & Quantum Projectors (hybrid In-World/Buffer), 4-tier Optical Print Lenses, Print Pattern Cards, Wireless Laser Harvester, **Subspace Print Matrix (3×3×3 cinematic multiblock)**, 28 data-driven printing recipes, JEI/EMI & GuideMe | Standalone JAR (`subspaceprint-<mc>-1.1.2.jar`) |
| **SubspacePower** | `subspacepower` | `1.2.1` | **Living Singularity Reactor & Subspace Power Generation**: Subspace Fluid Dynamo, **Quantum Energy Cell (5M–25M+ RF)** with 3D glowing core, **Living Singularity Reactor (3×3×3 cinematic multiblock)** with dynamic 4× resonance, 11 data-driven fluid fuels, 5 coolants, Overdrive catalysts, safe SCRAM, native heat exchange (Thermo Conduits), JEI/EMI & GuideMe | Standalone JAR (`subspacepower-<mc>-1.2.1.jar`) |
| **SubspaceLogistics** | `subspacelogistics` | `1.2.2` | **Combined Conduits & Quantum Routing**: EnderIO-style Energy / Fluid / Item / Redstone conduit bundles in 3 tiers (Phasite / Plasmarite / Singulite), per-connection modes, channels, priorities, augments & filters, **Quantum Link Nodes**, **Quantum Routing Nexus (3×3×3 cinematic multiblock)** for unlimited-range & cross-dimension links, **Thermo** conduits + optional **ME (AE2) / Refined Storage / Gas (Mekanism)** conduits, JEI/EMI & GuideMe | Standalone JAR (`subspacelogistics-<mc>-1.2.2.jar`) |
| **SubspaceStorage** | `subspacestorage` | `1.1.2` | **Mass Storage**: Functional-Storage-style item & fluid drawers (1×1, 1×2, 2×2), compacting and quantum drawers, capacity upgrades (Alloy ×4 → Quantum ×64) and utility upgrades, Configuration Tool, **Storage Controller**, **Quantum Archive (3×3×3 multiblock)** with 64 item / 16 fluid types and RF upkeep, JEI/EMI & GuideMe (MC 1.21.1, 26.1.2 & 26.2) | Standalone JAR (`subspacestorage-<mc>-1.1.2.jar`) |

## Aide / Support

- **Question** : [Discord](https://thedok-projects.com/discord), en français ou en anglais. / *Ask on Discord, in French or English.*
- **Bug** : ouvrez une [issue](../../issues/new/choose). / *Open an issue.*
