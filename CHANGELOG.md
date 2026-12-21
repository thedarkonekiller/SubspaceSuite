# Changelog

All notable changes to **SubspaceSuite** (Minecraft 26.2 / NeoForge) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Generated from git history.

## [Unreleased]

### Added
- feat: add subspace-fishing module and update docs/config (`fc5285c`)
- feat(datagen): generate foundation worldgen and biome modifiers (`1b2a86a`)
- feat(datagen): generate all foundation recipes (`ee355ba`)
- feat(datagen): generate loot tables of all foundation blocks (`38db758`)
- feat(datagen): generate foundation tags (needs_iron_tool, c: ores, gems, alloy, fluids) (`517a12c`)
- feat(datagen): generate foundation and lib lang files (`cfb2049`)
- feat(storage): add drawer block textures (`a683e22`)

### Fixed
- fix(print): ARGB hologram colour with alpha >= 0x80 no longer falls back to cyan (`0957982`)
- fix(logistics): Item Conduit batch never spans several source slots (`0abbf1f`)
- fix(storage): create lock icon ItemStack lazily in DrawerRenderer (`5c905d1`)

### Changed
- docs: add SubspaceFishing chapter to FR user manual (`ea1f959`)
- ci: fetch CHANGELOG.md via GitHub API to support SHA-256 repos (`9dc3c7e`)
- ci: checkout by ref with full depth in sync-changelog (`06ce4b3`)
- ci: split changelog sync per sub-mod (`4e2ca70`)
- ci: add changelog sync workflow for thedok-projects (`8fa9ce7`)
- subspace-foundation: animate subspace alloy ingot, nugget, and block textures (`b08417b`)
- subspace-storage: align drawer fluid, item, text, and lock rendering to inner frames (`630a04f`)
- subspace-storage: replace drawer lock icon with phasite crystal padlock (`0064ef3`)
- docs(qa): checklist Word file with native clickable checkboxes (175) (`bf8bf8d`)
- docs: manual - form multiblocks from any member block, explicit Resonance Nexus steps (`a31fdf1`)
- docs: user manual v2, detailed Relay section and worked examples for every feature (`b914260`)
- docs: French user manual and in-game test checklist (Word) (`0f90cbf`)
- chore: bump lib 1.3.1, foundation 1.3.2, print 1.1.2, storage 1.1.2 before in-game tests (`16872ba`)
- docs(qa): in-game test checklist for the 3 MC versions (`6268eba`)
- docs: STATUS after Foundation, Print and Logistics unit tests (`0167216`)
- test(print): printing recipe codecs/matching, recipe lookup, lens tiers, projector tick maths (`19deb8c`)
- test(foundation): augment formulas, liquefying recipe codecs/matching, liquefier tick maths (`770fea1`)
- test(logistics): HeatConduitTicker and untested buffer losses (truncation at rebuild, heat rounding) (`28109d8`)
- docs: STATUS after Foundation + Lib datagen (lang, tags, loot, recipes, worldgen) (`64f1f92`)
- docs: STATUS after Logistics 1.2.2 single-slot Item Conduit batch (`e3efc97`)
- docs: archive completed plans (`ebe181a`)
- docs: archive storage 1.21.1 port plan, rewrite STATUS to-do list (`a04712f`)
- docs: STATUS after pushing and tagging 26.1.2 / 1.21.1 multiblock releases (`d18a605`)
- docs: sync STATUS with multiblock ports on 26.1 / 1.21.1; manifest lib 1.3.0 (`3e1daf4`)
- docs: sync README versions, tick completed plans, update STATUS (`f961ed5`)
- chore: add CLAUDE.md, Claude settings, user manual; ignore Word lock files (`7ddcdb4`)

## [subspace-suite 2026-12-18 (06b0332)] - 2026-12-18

Included releases: `foundation-v1.3.1`, `lib-v1.3.0`, `logistics-v1.2.1`, `power-v1.2.1`, `print-v1.1.1`, `storage-v1.1.1`

### Added
- feat(foundation): generate port recipes (`0f2d0f2`)
- feat(foundation): generate port loot tables and pickaxe tag (`68d9ac2`)
- feat(foundation): generate port models, blockstates and item models (`c5af746`)
- feat(storage): quantum archive ports and auto-output (`32afb29`)
- feat(power): reactor ports incl. thermo, auto-output, drop side config (`8845415`)
- feat(print): print matrix ports, auto-output, drop side config (`24383d7`)
- feat(logistics): routing nexus energy ports (`f8ba2fd`)
- feat(foundation): resonance nexus energy ports (`996e24f`)
- feat(foundation): typed multiblock ports, member blocks and wrench port toggle (`f496b67`)
- feat(lib): auto-output toggle payload and button (`10e7783`)
- feat(lib): multiblock member/port blocks, linking, click relay and port capabilities (`f28aecd`)
- feat(lib): one-way port handler wrappers (`32f70e8`)
- feat(lib): multiblock port types, modes and pure membership rules (`9a880d7`)

### Fixed
- fix: register GuideME guides for all gameplay modules (MC 26.2) - optional guideme compileOnly dep, patch version bump (`06b0332`)
- fix(multiblock): invalidate port capabilities on any in-place mode change (`64a8a4e`)
- fix(multiblock): auto-output button position, port rendering, docs (`762fe9e`)
- fix(lib): validate auto-output payload sender like an in-world interaction (`0b0202f`)
- fix(multiblock): release ports on controller removal and every deformation (`5742068`)
- fix(power): reactor coolant idle at 0% heat, output decreases with heat (`2aaa822`)

### Changed
- docs: record foundation ports datagen (`b4cb7ce`)
- build(foundation): add data runs and port definitions (`dc9aac9`)
- test(multiblock): cover port exposure and output port filtering (`4bc5753`)
- perf(multiblock): push port resources by slot index (`5cb3184`)
- refactor(multiblock): cache port sets and factor out claim failure handling (`786c50b`)
- chore: bump versions for multiblock ports, update STATUS.md (`d5e3b69`)
- docs(plan): multiblock click relay and typed ports implementation plan (`6044f4b`)
- docs(spec): archive energy is upkeep only (`0e0aaa2`)
- docs(spec): auto-output toggle, per-structure port types, drop legacy pushes (`ad44d69`)
- docs(spec): add Thermo Port and wrench-toggled port modes (`7d50f4c`)
- docs(spec): multiblock click relay and typed ports design (`32ac1bc`)

## [subspace-logistics 1.1.9] - 2026-12-18

### Fixed
- fix(logistics): Shift-click with a wrench removes the targeted conduit (`34fd906`)
- fix(logistics): item round-robin respects priority bands (`c4bfb3c`)

### Changed
- chore(logistics): bump to 1.1.9 (`ebdb1b4`)
- chore: remove @OnlyIn(Dist.CLIENT), no-op since NeoForge 26.x (`8f64c5c`)
- docs: list MC 26.1.2 as a supported version (`ae15434`)
- test(logistics): add unit tests for conduit networks (`d5bda83`)
- docs(storage): list MC 1.21.1 in README (`259087c`)
- docs(storage): list MC 1.21.1 in SubspaceStorage docs (`3455271`)
- docs: revise non-transactional transfer rule in 1.21.1 port plan (`fdea6a9`)
- docs: add SubspaceStorage 1.21.1 port plan (`1324340`)

## [subspace-logistics 1.1.8] - 2026-12-18

### Added
- feat(logistics): redesign 2-column Subspace conduit GUI and 3D colored I/O arrows (v1.1.7) (`61351fc`)

### Fixed
- fix(logistics): independent insert/extract channels, dual 3D arrows, and brighter GUI labels (v1.1.8) (`bc19beb`)
- fix(logistics): use fixed 3D conduit slots for seamless alignment without zigzags (v1.1.4) (`5d5ef14`)
- fix(logistics): align single-conduit to multi-bundle elbow transitions (v1.1.3) (`f33238e`)

### Changed
- style(logistics): use tight EnderIO-style dark metallic junction sleeve (v1.1.6) (`16a9df0`)
- style(logistics): add discreet multi-axis junction box to prevent crossing z-fighting (v1.1.5) (`c2ab2ff`)
- style(logistics): replace bulky shared core with per-conduit junction nodes (v1.1.2) (`722a41f`)
- chore(logistics): bump subspacelogistics to 1.1.1 (`cf2c258`)
- style(logistics): overhaul conduit geometry, UV mapping, and 16x16 textures (`845b36a`)

## [subspace-storage 1.0.0] - 2026-12-17

### Added
- feat: add SubspaceStorage v1.0.0 module (MC 26.2) - drawers, compacting, quantum drawer, controller, 3x3x3 Quantum Archive, JEI/EMI & docs (`891f53d`)
- feat(storage): quantum archive content GUI (`8384755`)
- feat(storage): quantum archive multiblock (`ac5a636`)
- feat(storage): archive pattern, upkeep and display logic (`c7f9385`)
- feat(storage): quantum archive storage engine (`385757f`)
- feat(storage): storage controller with deduplicated aggregation (`0633821`)
- feat(storage): quantum drawer with frequency-shared storage (`dc7cc23`)
- feat(storage): compacting drawer (`71c75f8`)
- feat(storage): compacting engine and recipe resolver (`5477917`)
- feat(storage): drawer face renderer (`bab295a`)
- feat(storage): void/redstone/collector/pusher/puller upgrades (`6ffa50b`)
- feat(storage): drawer upgrade menu & configuration tool (`ba00d00`)
- feat(storage): fluid drawers (`650aa7a`)
- feat(storage): item drawers 1x1/1x2/2x2 with keep-on-break (`207a7d3`)
- feat(storage): capacity & utility upgrades with datagen (`0e05a45`)
- feat(storage): transactional fluid compartment engine (`551d2c4`)
- feat(storage): transactional item compartment engine (`1ac35d5`)
- feat(storage): scaffold subspace-storage module with unit tests and datagen (`9a5348c`)
- feat: SubspaceLogistics v1.1.0 phase 2 (MC 26.2) - Thermo conduits, native heat capability, AE2 ME conduits (`eac4930`)
- feat: add SubspaceLogistics v1.0.0 module (MC 26.2) - Combined conduit bundles, Quantum Link Nodes, 3x3x3 Quantum Routing Nexus, JEI/EMI & docs (`46c7422`)
- feat: add SubspacePower v1.0.0 module (MC 26.2) - Dynamo, Quantum Energy Cell, 3x3x3 Living Singularity Reactor, JEI/EMI & docs (`ca551d1`)
- feat: add SubspacePrint v1.0.0 module (MC 26.2) - Projectors, 4-tier Lenses, Laser Harvester, 3x3x3 Print Matrix, JEI/EMI & docs (`22dd202`)
- feat: SubspaceSuite Core v1.1.0 (MC 26.2) - SubspaceCinematicEngine, dimensional ores, sealed fluid geodes & Resonance Nexus (`090f62c`)
- feat: SubspaceSuite Core v1.0.0 (MC 26.2) - SubspaceLib (Jar-in-Jar) + SubspaceFoundation + 3-audience Symfony docs (`603b1dd`)

### Fixed
- fix(storage): validate payload senders and refuse the Quantum void toggle (`7eedb69`)
- fix(storage): close item loss/duplication paths from final review (`9269f84`)
- fix(storage): archive explosion loot, client online flag and break resync (`584aa3f`)
- fix(storage): lenient archive reads beyond a shrunk size (`7d410cc`)
- fix(storage): controller arms every link's capability cache before filtering (`b92e2a2`)
- fix(storage): quantum keys own their capacity upgrades, private bindings re-scoped on placement (`695ebcb`)
- fix(storage): draw drawer face outside the block, light sampled in front (`7881d64`)
- fix(storage): collector/puller never claim empty compartments or void (`7a091a9`)
- fix(storage): keep drawer void/hide settings on break (`6011d41`)
- fix(storage): drawer recipes from raw materials, extract via LeftClickBlock (`e53c664`)
- fix(storage): general capacity for EMPTY resource, normalise loaded compartments (`e0ec5e1`)

### Changed
- docs(storage): fix stale javadoc, baseQuantum wording and controller info text (`298b64e`)
- chore(storage): untrack ignored datagen .cache files (`448fa98`)
- refactor(storage): AbstractDrawerBlock base, CompartmentDisplay view, handler-based utility ticker (`6ba145b`)
- docs: add SubspaceStorage v1.0.0 implementation plan (`53bbcf9`)
- docs: add SubspaceStorage v1.0.0 design spec (`ec7e605`)
- docs: fix SubspaceLib native heat persistence API per MC version (`78e986d`)
- chore: clean unused fields/imports and document worktree workflow (`466cd65`)
- chore: document dev/26.2 and dev/1.21.1 branch workflow (`c8c9cab`)
