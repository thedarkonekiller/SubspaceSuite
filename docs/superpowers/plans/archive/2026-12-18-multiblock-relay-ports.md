# Multiblocs : clic relayé et ports typés — Plan d'implémentation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal :** dans une structure formée, tout bloc membre relaie les clics vers le contrôleur. Quatre ports typés (Energy / Fluid / Item / Thermo) exposent ses capabilities selon un mode `INPUT`/`OUTPUT` basculé à la clé, et un bouton Auto-output pilote les poussées. Ce comportement s'applique aux 5 multiblocs de la suite.

**Architecture :**
- Le mécanisme générique vit dans subspace-lib, package `com.thedarkonekiller.subspacelib.multiblock` : blocs et BE membre/port, liaison, relais, capabilities et poussées des ports, règles pures testées.
- foundation enregistre les 4 ports et convertit ses 4 blocs partagés en membres. power, logistics et storage enregistrent leur propre `BlockEntityType` membre pour leurs blocs dédiés.
- Chaque contrôleur implémente l'interface `IMultiblockController` étendue.

**Tech Stack :** Java 21+, NeoForge 26.2.0.95 (Mojang mappings), API transfer 26.2 (`ResourceHandler`, `EnergyHandler`, `Transaction`), JUnit 5.11.4 + Mockito 5.20.0.

**Spec :** `docs/superpowers/specs/2026-12-18-multiblock-relay-ports-design.md`

## Global Constraints
- Branche `dev/26.2` uniquement. Pas de push, commits locaux.
- API moderne uniquement : `DeferredRegister`, `BlockCapability`, `CustomPacketPayload` + `StreamCodec`. Jamais `SimpleChannel` ni `LazyOptional`.
- Ne jamais lire `.gradle/`, `build/`, `run/`, `src/generated/`, `*.jar`, `*.png`, `*.nbt`.
- Vérification par module : `./gradlew :subspace-<m>:compileJava` (et `:subspace-<m>:test` là où il y a des tests). Jamais `build` complet ni `runClient`.
- Pas de compatibilité avec des mondes existants (suite en dev) : aucune migration de sauvegarde.
- Le partage est interdit : un bloc n'appartient qu'à une seule structure formée.
- **Assets foundation écrits à la main** (blockstates, modèles, items, lang, loot tables, recettes, tags). foundation n'a pas de datagen : un `ModelProvider` exigerait les modèles de tous ses blocs, et un `LanguageProvider` écraserait le `en_us.json` manuel. Dérogation assumée à la règle « datagen prioritaire » du CLAUDE.md.
- Toute chaîne visible a une clé en `en_us.json` **et** en `fr_fr.json` du module concerné.

## Review Focus
1. **Casser un port ou un membre d'une structure formée.** Les conduits voisins doivent perdre la capability tout de suite (invalidation), et la structure se déforme au plus tard à la validation suivante. Le test est porté par la Task 3 (garde « lien valide » dans `MultiblockRelay.resolveController`) et la vérification en jeu par la Task 11.
2. **Déchargement de chunk.** Un membre ou un contrôleur déchargé ne doit jamais forcer le chargement d'un chunk ni délier quoi que ce soit. Chaque lecture de `controllerPos` passe par `level.isLoaded(pos)` (Task 3).
3. **Basculer le mode d'un port avec un conduit branché.** Le conduit doit voir le changement : `level.invalidateCapabilities(portPos)` est appelé à chaque bascule (Task 5).
4. **Deux structures voisines qui se disputent un bloc.** La seconde échoue à l'assemblage avec le message `shared`. Couvert par `MembershipRulesTest` (Task 1).
5. **Clic relayé avec un item en main** (seau sur un membre de la Matrix, pattern sur un membre). L'interaction doit se comporter comme sur le contrôleur : relais `useItemOn` avec `hit.withPosition(controllerPos)` (Task 3) et résolution dans `PrintPatternItem` (Task 7).

---

## Structure des fichiers

**subspace-lib** (`src/main/java/com/thedarkonekiller/subspacelib/`)
- `multiblock/PortType.java` : enum `ENERGY, FLUID, ITEM, THERMO`.
- `multiblock/PortMode.java` : enum `INPUT, OUTPUT` + propriété de blockstate.
- `multiblock/MultiblockGeometry.java` : direction sortante d'un port (pur).
- `multiblock/MembershipRules.java` : règle « un bloc est-il réclamable » (pur).
- `multiblock/PortHandlers.java` : wrappers à sens unique Energy/Resource/Heat.
- `multiblock/MultiblockMemberBlockEntity.java` : BE léger (`controllerPos`).
- `multiblock/MultiblockMemberBlock.java` : bloc membre (`EntityBlock`), relais des clics et signalement du retrait.
- `multiblock/MultiblockPortBlock.java` : bloc port (type + mode).
- `multiblock/MultiblockLinker.java` : `claim` / `release`.
- `multiblock/MultiblockRelay.java` : résolution membre → contrôleur, recherche du candidat pour la clé.
- `multiblock/MultiblockPorts.java` : enregistrement des capabilities des ports, test de motif, poussées.
- `api/IMultiblockController.java` (modifié) : méthodes de ports.
- `api/IAutoOutputController.java`, `multiblock/AutoOutputPayload.java`, `client/screen/AutoOutputButton.java`, `network/SubspaceLibNetworking.java` (modifié).
- `src/test/java/com/thedarkonekiller/subspacelib/multiblock/*Test.java`, `build.gradle` (modifié : tests).

**subspace-foundation** : `registry/FoundationBlocks|FoundationBlockEntities|FoundationItems|FoundationCreativeTabs.java`, `platform/FoundationCapabilityBridge.java`, `item/SubspaceWrenchItem.java`, `blockentity/SubspaceResonanceNexusBlockEntity.java`, ressources des ports.

**subspace-print** : `blockentity/SubspacePrintMatrixBlockEntity.java`, `platform/PrintCapabilityBridge.java`, `client/screen/SubspacePrintMatrixScreen.java`, `item/PrintPatternItem.java`.

**subspace-power** : `blockentity/SingularityReactorBlockEntity.java`, `platform/PowerCapabilityBridge.java`, `client/screen/SingularityReactorScreen.java`, `registry/PowerBlocks|PowerBlockEntities.java`.

**subspace-logistics** : `blockentity/RoutingNexusBlockEntity.java`, `registry/LogisticsBlocks|LogisticsBlockEntities.java`.

**subspace-storage** : `archive/ArchivePattern.java` (+ test), `blockentity/QuantumArchiveBlockEntity.java`, `block/ArchiveCasingBlock.java`, `registry/StorageBlockEntities.java`, `client/screen/QuantumArchiveScreen.java`.

---

### Task 1 : lib — infrastructure de test et règles pures

**Files :**
- Modify : `subspace-lib/build.gradle`
- Create : `subspace-lib/src/main/java/com/thedarkonekiller/subspacelib/multiblock/PortType.java`, `PortMode.java`, `MultiblockGeometry.java`, `MembershipRules.java`
- Test : `subspace-lib/src/test/java/com/thedarkonekiller/subspacelib/multiblock/PortModeTest.java`, `MultiblockGeometryTest.java`, `MembershipRulesTest.java`

**Interfaces :**
- Produces :
  - `enum PortType { ENERGY, FLUID, ITEM, THERMO; boolean hasMode() }` : `false` uniquement pour `THERMO`.
  - `enum PortMode implements StringRepresentable { INPUT, OUTPUT; PortMode toggle(); String getSerializedName(); static final EnumProperty<PortMode> PROPERTY }`. Le nom sérialisé est `"input"` / `"output"`, et la propriété s'appelle `"mode"`.
  - `final class MultiblockGeometry { static @Nullable Direction outward(BlockPos portPos, BlockPos structureCenter) }` : renvoie la `Direction` dont le vecteur unitaire vaut `portPos - structureCenter`, ou `null` si la différence n'est pas un vecteur unitaire d'axe.
  - `final class MembershipRules { static boolean isClaimable(@Nullable BlockPos currentLink, BlockPos claimant, Predicate<BlockPos> linkStillValid) }` : vrai si `currentLink == null`, si `currentLink.equals(claimant)` ou si `!linkStillValid.test(currentLink)`.

- [x] **Step 1 : activer les tests dans lib.** Ajouter à `subspace-lib/build.gradle`, sur le modèle de `subspace-storage/build.gradle` :
  - le bloc `unitTest { enable(); testedMod = mods.subspacelib }` dans `neoForge { }` ;
  - `testImplementation 'org.junit.jupiter:junit-jupiter:5.11.4'`, `testImplementation 'org.mockito:mockito-core:5.20.0'` et `testRuntimeOnly 'org.junit.platform:junit-platform-launcher'` ;
  - `test { useJUnitPlatform() }`.
- [x] **Step 2 : écrire les tests qui échouent.**

```java
// PortModeTest
@Test void toggleSwaps() { assertEquals(PortMode.OUTPUT, PortMode.INPUT.toggle()); assertEquals(PortMode.INPUT, PortMode.OUTPUT.toggle()); }
@Test void serializedNames() { assertEquals("input", PortMode.INPUT.getSerializedName()); assertEquals("output", PortMode.OUTPUT.getSerializedName()); }
@Test void thermoHasNoMode() { assertFalse(PortType.THERMO.hasMode()); assertTrue(PortType.ENERGY.hasMode()); assertTrue(PortType.FLUID.hasMode()); assertTrue(PortType.ITEM.hasMode()); }

// MultiblockGeometryTest
@Test void cardinalAndBottom() {
    BlockPos c = new BlockPos(10, 64, 10);
    assertEquals(Direction.EAST, MultiblockGeometry.outward(c.offset(1, 0, 0), c));
    assertEquals(Direction.NORTH, MultiblockGeometry.outward(c.offset(0, 0, -1), c));
    assertEquals(Direction.DOWN, MultiblockGeometry.outward(c.offset(0, -1, 0), c));
}
@Test void nonUnitIsNull() { BlockPos c = BlockPos.ZERO; assertNull(MultiblockGeometry.outward(new BlockPos(1, 1, 0), c)); assertNull(MultiblockGeometry.outward(c, c)); assertNull(MultiblockGeometry.outward(new BlockPos(2, 0, 0), c)); }

// MembershipRulesTest
BlockPos a = new BlockPos(0, 0, 0), b = new BlockPos(5, 0, 0);
@Test void freeIsClaimable() { assertTrue(MembershipRules.isClaimable(null, a, p -> true)); }
@Test void ownLinkIsClaimable() { assertTrue(MembershipRules.isClaimable(a, a, p -> true)); }
@Test void validForeignLinkBlocks() { assertFalse(MembershipRules.isClaimable(b, a, p -> true)); }
@Test void staleForeignLinkIsClaimable() { assertTrue(MembershipRules.isClaimable(b, a, p -> false)); }
```

- [x] **Step 3 : lancer les tests.** `./gradlew :subspace-lib:test`. Attendu : FAIL à la compilation (classes absentes).
- [x] **Step 4 : implémenter** les 4 classes selon les signatures ci-dessus. `PortMode.PROPERTY = EnumProperty.create("mode", PortMode.class)`.
- [x] **Step 5 : relancer.** `./gradlew :subspace-lib:test`. Attendu : PASS.
- [x] **Step 6 : commit.** `git commit -m "feat(lib): multiblock port types, modes and pure membership rules"` (fichiers de la task uniquement).

### Task 2 : lib — wrappers à sens unique des ports

**Files :**
- Create : `subspace-lib/src/main/java/com/thedarkonekiller/subspacelib/multiblock/PortHandlers.java`
- Test : `subspace-lib/src/test/java/com/thedarkonekiller/subspacelib/multiblock/PortHandlersTest.java`

**Interfaces :**
- Consumes : `PortMode` (Task 1), `ISubspaceHeatHandler` (existant).
- Produces :
  - `static EnergyHandler energy(EnergyHandler delegate, PortMode mode)` : en `INPUT`, `extract` renvoie 0 ; en `OUTPUT`, `insert` renvoie 0. Le reste est délégué.
  - `static <T extends Resource> ResourceHandler<T> resources(ResourceHandler<T> delegate, PortMode mode)` : même règle. En `OUTPUT`, `isValid` renvoie `false`.
  - Le chaleur (`ISubspaceHeatHandler`) n'a pas de wrapper : un Thermo Port relaie le handler tel quel.

- [x] **Step 1 : écrire les tests qui échouent** (Mockito : `EnergyHandler`, `ResourceHandler<ItemResource>` et `TransactionContext` mockés).

```java
@Test void energyInputRefusesExtract() {
    EnergyHandler d = mock(EnergyHandler.class); TransactionContext tx = mock(TransactionContext.class);
    when(d.insert(100, tx)).thenReturn(60);
    EnergyHandler w = PortHandlers.energy(d, PortMode.INPUT);
    assertEquals(60, w.insert(100, tx)); assertEquals(0, w.extract(100, tx)); verify(d, never()).extract(anyInt(), any());
}
@Test void energyOutputRefusesInsert() { /* symétrique : insert -> 0 sans appel au délégué, extract délégué */ }
@Test void resourcesInputRefusesExtract() { /* insert(index, res, amount, tx) délégué ; extract -> 0, jamais délégué */ }
@Test void resourcesOutputRefusesInsertAndIsInvalid() { /* insert -> 0 ; isValid -> false ; extract délégué */ }
@Test void resourcesDelegateReads() { /* size/getResource/getAmountAsLong/getCapacityAsLong délégués quel que soit le mode */ }
```

- [x] **Step 2 : lancer les tests.** `./gradlew :subspace-lib:test --tests '*PortHandlersTest'`. Attendu : FAIL (classe absente).
- [x] **Step 3 : implémenter `PortHandlers`.** Deux classes internes privées. Lire les interfaces `EnergyHandler` et `ResourceHandler` de 26.2 pour la liste exacte des méthodes à déléguer ; `ScalableEnergyHandler` et `SidedMachineItemView` (`PrintCapabilityBridge`) servent d'exemples.
- [x] **Step 4 : relancer.** Attendu : PASS.
- [x] **Step 5 : commit.** `feat(lib): one-way port handler wrappers`.

### Task 3 : lib — blocs, BE, liaison, relais, capabilities et poussées des ports

**Files :**
- Modify : `subspace-lib/src/main/java/com/thedarkonekiller/subspacelib/api/IMultiblockController.java`
- Create : `multiblock/MultiblockMemberBlockEntity.java`, `MultiblockMemberBlock.java`, `MultiblockPortBlock.java`, `MultiblockLinker.java`, `MultiblockRelay.java`, `MultiblockPorts.java`
- Modify : `subspace-lib/src/main/resources/assets/subspacelib/lang/en_us.json`, `fr_fr.json`

**Interfaces :**
- Consumes : Tasks 1 et 2.
- Produces (ajouté à `IMultiblockController`, les signatures existantes restent) :
  - `BlockPos getControllerPos();` (même signature que dans `IMultiblockCinematic`, donc compatible)
  - `default BlockPos getStructureCenter() { return getControllerPos(); }`
  - `List<BlockPos> getStructureOffsets();` : toutes les positions relatives au contrôleur, membres et ports, hors contrôleur. Les contrôleurs renvoient leur liste d'assemblage.
  - `Set<BlockPos> getPortOffsets();` : positions relatives où un port est permis.
  - `Set<PortType> getAcceptedPortTypes();`
  - `default @Nullable EnergyHandler getPortEnergy(PortMode mode) { return null; }`
  - `default @Nullable ResourceHandler<FluidResource> getPortFluid(PortMode mode) { return null; }`
  - `default @Nullable ResourceHandler<ItemResource> getPortItems(PortMode mode) { return null; }`
  - `default @Nullable ISubspaceHeatHandler getPortHeat() { return null; }`
  - `void requestValidation();` : revalider au prochain tick serveur.
- Produces (lib) :
  - `class MultiblockMemberBlockEntity extends BlockEntity`, avec le constructeur `(BlockEntityType<?> type, BlockPos pos, BlockState state)` et les méthodes `@Nullable BlockPos getControllerPos()`, `void link(BlockPos controllerPos)` et `void unlink()`. La sauvegarde se fait sous la clé `"controller"` (`ValueOutput` / `ValueInput`, comme les BE existants).
  - `class MultiblockMemberBlock extends Block implements EntityBlock`, avec le constructeur `(Properties, Supplier<? extends BlockEntityType<? extends MultiblockMemberBlockEntity>>)`. Son rendu reste `RenderShape.MODEL`.
  - `class MultiblockPortBlock extends MultiblockMemberBlock`, avec le constructeur `(Properties, Supplier<...> beType, PortType type)` et la méthode `PortType getPortType()`. Il porte la propriété `PortMode.PROPERTY` si `type.hasMode()`, avec `INPUT` par défaut.
  - `final class MultiblockRelay` :
    - `static @Nullable IMultiblockController resolveController(Level, BlockPos memberPos)` ;
    - `static @Nullable IMultiblockController findCandidateController(Level, BlockPos memberPos)` ;
    - `static boolean isLinkValid(Level, BlockPos memberPos, BlockPos controllerPos)`.
  - `final class MultiblockLinker` :
    - `static boolean claim(Level, IMultiblockController)` : faux en cas de conflit, sans rien lier ;
    - `static void release(Level, IMultiblockController)`.
  - `final class MultiblockPorts` :
    - `static void registerCapabilities(RegisterCapabilitiesEvent, Block... ports)` ;
    - `static boolean isPortOf(BlockState, Set<PortType>)` ;
    - `static void forEachOutputPort(Level, IMultiblockController, PortType, BiConsumer<BlockPos, Direction>)` ;
    - `static void pushEnergy(ServerLevel, BlockPos portPos, Direction out, ScalableEnergyHandler source, int max)` ;
    - `static void pushItems(ServerLevel, BlockPos portPos, Direction out, ResourceHandler<ItemResource> source, int maxPerSlot)` ;
    - `static void pushFluids(ServerLevel, BlockPos portPos, Direction out, ResourceHandler<FluidResource> source, int max)`.

Règles à respecter :
- [x] **Step 1 : `isLinkValid`.** Vrai si `level.isLoaded(controllerPos)`, si le BE à `controllerPos` est un `IMultiblockController` formé, et si `getStructureOffsets()` contient `memberPos - controllerPos`. **Ne jamais** appeler `getBlockEntity` sur une position non chargée.
- [x] **Step 2 : `resolveController`.** Lit le `MultiblockMemberBlockEntity` à `memberPos`, puis renvoie le contrôleur si `isLinkValid`, sinon `null`. `findCandidateController` parcourt les BE `IMultiblockController` chargés à distance de Chebyshev ≤ 2 dont `getStructureOffsets()` contient la position, et renvoie le plus proche (`distSqr`).
- [x] **Step 3 : `MultiblockMemberBlock`.**
  - `useItemOn` : si `resolveController` ≠ `null`, renvoyer `controllerState.useItemOn(stack, level, player, hand, hit.withPosition(ctrlPos))`, sinon `TRY_WITH_EMPTY_HAND`. Les blocs contrôleurs renvoient déjà `PASS` pour la clé et le pattern : le membre renvoie alors `PASS`, et c'est `Item#useOn` (position du membre) qui gère, voir Tasks 5 et 7.
  - `useWithoutItem` : relaie `controllerState.useWithoutItem(level, player, hit.withPosition(ctrlPos))` si le contrôleur est résolu, sinon `PASS`.
  - Retrait : dans le hook de retrait de BE de 26.2 (`preRemoveSideEffects`, à défaut `affectNeighborsAfterRemoval` du bloc), si le lien est valide, appeler `controller.requestValidation()`. Jamais déclenché au déchargement de chunk.
- [x] **Step 4 : `MultiblockLinker.claim`.**
  - Pour chaque offset de `getStructureOffsets()`, si la position contient un `MultiblockMemberBlockEntity` et que `MembershipRules.isClaimable(be.getControllerPos(), ctrlPos, p -> isLinkValid(level, pos, p))` est faux, renvoyer `false` sans rien lier.
  - Sinon, `link(ctrlPos)` sur chaque BE et `level.invalidateCapabilities(pos)` sur chaque port. Renvoyer `true`.
  - `release` : `unlink()` des BE qui pointent sur ce contrôleur, puis `invalidateCapabilities` des ports.
- [x] **Step 5 : `MultiblockPorts.registerCapabilities`.** Via `event.registerBlock(cap, provider, ports)` pour `Capabilities.Energy.BLOCK`, `Fluid.BLOCK`, `Item.BLOCK` et `SubspaceCapabilities.HEAT`.
  - Le provider vérifie que le bloc du port est du type de la cap, que le port est résolu (`resolveController`), que `getAcceptedPortTypes()` contient le type et que l'offset est dans `getPortOffsets()`. Sinon `null`.
  - Il lit le mode du blockstate, puis renvoie `PortHandlers.energy(ctrl.getPortEnergy(mode), mode)` (de même pour fluid et items), ou `ctrl.getPortHeat()` pour THERMO. Un handler `null` du contrôleur donne `null`. Le `side` demandé est ignoré.
- [x] **Step 6 : `isPortOf` et `forEachOutputPort`.**
  - `isPortOf` est vrai si le bloc est un `MultiblockPortBlock` dont le type est dans l'ensemble.
  - `forEachOutputPort` parcourt `getPortOffsets()` et retient les ports chargés du bon type, en mode `OUTPUT` et résolus vers ce contrôleur. Il appelle le consumer avec `portPos` et `MultiblockGeometry.outward(portPos, getStructureCenter())`, en ignorant un résultat `null`.
- [x] **Step 7 : les trois `push*`.**
  - La cible est `level.getCapability(cap, portPos.relative(out), out.getOpposite())`.
  - Énergie : même transaction que `SubspaceResonanceNexusBlockEntity#pushEnergyTo`.
  - Items et fluides : `ResourceHandlerUtil.move` sous `Transaction.openRoot()`, comme dans `SubspacePrintMatrixBlockEntity`.
- [x] **Step 8 : clé de lang `message.subspacelib.multiblock.shared`.**
  - en : `"A block of this structure already belongs to another multiblock."`
  - fr : `"Un bloc de cette structure appartient déjà à un autre multibloc."`
- [x] **Step 9 : vérifier.** `./gradlew :subspace-lib:compileJava :subspace-lib:test`. Attendu : BUILD SUCCESSFUL, tests PASS.
- [x] **Step 10 : commit.** `feat(lib): multiblock member/port blocks, linking, click relay and port capabilities`.

### Task 4 : lib — Auto-output (interface, payload, bouton)

**Files :**
- Create : `subspace-lib/src/main/java/com/thedarkonekiller/subspacelib/api/IAutoOutputController.java`, `multiblock/AutoOutputPayload.java`, `client/screen/AutoOutputButton.java`
- Modify : `network/SubspaceLibNetworking.java`, `lang/en_us.json`, `lang/fr_fr.json`

**Interfaces :**
- Produces :
  - `interface IAutoOutputController { boolean isAutoOutput(); void toggleAutoOutput(); }`
  - `record AutoOutputPayload(BlockPos pos) implements CustomPacketPayload` : `TYPE = new Type<>(SubspaceLib.id("auto_output"))`, `STREAM_CODEC` sur `BlockPos.STREAM_CODEC`.
  - `final class AutoOutputButton` (client), sur le modèle de `SideConfigPanel` et au même emplacement (à droite du GUI : `leftPos + imageWidth + 2`, `topPos + 6`). Constructeur `(BlockPos pos, BooleanSupplier state)`, avec les méthodes `render(GuiGraphicsExtractor, Font, int leftPos, int topPos, int imageWidth)`, `boolean mouseClicked(double mx, double my, int button, int leftPos, int topPos, int imageWidth)` et `renderTooltip(...)`. Un clic gauche envoie `AutoOutputPayload` via `ClientPacketDistributor.sendToServer`.

- [x] **Step 1 : enregistrer le payload.** Dans `SubspaceLibNetworking.onRegisterPayloads`, `playToServer(AutoOutputPayload.TYPE, ...)`. Le handler reprend la garde de distance de `handleSideConfig` (64.0), puis, si le BE est un `IAutoOutputController`, appelle `toggleAutoOutput()`. Passer `PROTOCOL_VERSION` à `"3"`.
- [x] **Step 2 : écrire `AutoOutputButton`.** Une case 38×16 libellée `gui.subspacelib.auto_output` et colorée selon l'état : vert `0xFF2E7D32` si actif, gris `0xFF424242` sinon. Tooltip `gui.subspacelib.auto_output.on` ou `.off`.
- [x] **Step 3 : clés de lang.**
  - en : `"Auto"`, `"Auto-output: ON (pushes through output ports)"`, `"Auto-output: OFF"`.
  - fr : `"Auto"`, `"Sortie auto : ACTIVÉE (pousse par les ports de sortie)"`, `"Sortie auto : DÉSACTIVÉE"`.
- [x] **Step 4 : vérifier.** `./gradlew :subspace-lib:compileJava`. Attendu : BUILD SUCCESSFUL.
- [x] **Step 5 : commit.** `feat(lib): auto-output toggle payload and button`.

### Task 5 : foundation — blocs membres, 4 ports, clé

> **Note :** la dérogation « ressources écrites à la main » des ports est levée par `2026-12-18-foundation-ports-datagen.md` : blockstates, modèles, items, loot tables, recettes et tag `mineable/pickaxe` sont désormais générés (`src/generated/`).

**Files :**
- Modify : `registry/FoundationBlocks.java`, `FoundationBlockEntities.java`, `FoundationItems.java`, `FoundationCreativeTabs.java`, `platform/FoundationCapabilityBridge.java`, `item/SubspaceWrenchItem.java`
- Create (ressources `subspace-foundation/src/main/resources/`), pour chaque `<p>` parmi `energy_port`, `fluid_port`, `item_port`, `thermo_port` :
  - `assets/subspacefoundation/blockstates/<p>.json`
  - `models/block/<p>_input.json` et `<p>_output.json` (thermo : `models/block/thermo_port.json`)
  - `items/<p>.json`
  - `data/subspacefoundation/loot_table/blocks/<p>.json`
  - `data/subspacefoundation/recipe/<p>.json`
- Modify : `data/minecraft/tags/block/mineable/pickaxe.json`, `lang/en_us.json`, `lang/fr_fr.json`.

**Interfaces :**
- Consumes : Task 3 (`MultiblockMemberBlock`, `MultiblockPortBlock`, `MultiblockPorts.registerCapabilities`, `MultiblockRelay`), Task 1 (`PortMode`).
- Produces :
  - `FoundationBlockEntities.MULTIBLOCK_MEMBER : DeferredHolder<BlockEntityType<?>, BlockEntityType<MultiblockMemberBlockEntity>>`, enregistré sous `"multiblock_member"`. Il couvre les 4 blocs membres et les 4 ports.
  - `FoundationBlocks.ENERGY_PORT`, `FLUID_PORT`, `ITEM_PORT`, `THERMO_PORT : DeferredBlock<MultiblockPortBlock>`.

- [x] **Step 1 : convertir les membres.** `SUBSPACE_MACHINE_FRAME`, `HYPER_MACHINE_FRAME`, `SUBSPACE_CONDUIT_CORE` et `SUBSPACE_ALLOY_BLOCK` passent de `registerSimpleBlock` à `registerBlock(name, p -> new MultiblockMemberBlock(p, FoundationBlockEntities.MULTIBLOCK_MEMBER), <mêmes props>)`. Leurs ids et propriétés ne changent pas.
- [x] **Step 2 : enregistrer les 4 ports.** Les ids sont `energy_port`, `fluid_port`, `item_port` et `thermo_port`, avec les props `machineProperties(props)`, puis les `BlockItem` et l'onglet créatif (après `SUBSPACE_RESONANCE_NEXUS`). Ensuite, `MULTIBLOCK_MEMBER` avec les 8 blocs, et `MultiblockPorts.registerCapabilities(event, ENERGY_PORT.get(), FLUID_PORT.get(), ITEM_PORT.get(), THERMO_PORT.get())` dans `FoundationCapabilityBridge`.
- [x] **Step 3 : modèles** (textures existantes uniquement), avec le parent `minecraft:block/cube_column`. Port en `_input` : `side = subspacefoundation:block/subspace_machine_frame`, `end = glow_X`. Port en `_output` : `side = glow_X`, `end = subspace_machine_frame`. Les teintes sont :
  - energy → `glow_gold` ;
  - fluid → `glow_cyan` ;
  - item → `glow_emerald` ;
  - thermo → `cube_all` en `glow_violet`, sans mode.

  Blockstates : `"mode=input"` / `"mode=output"`, et `""` pour thermo. Les modèles d'item pointent vers `_input` (ou `thermo_port`).
- [x] **Step 4 : loot tables** (le port se drop lui-même, même forme que `subspace_conduit_core.json`). Ajouter les 4 ids au tag `mineable/pickaxe`.
- [x] **Step 5 : recettes.** `crafting_shaped` `[" C ", "AFA", " C "]` avec `A = subspacefoundation:subspace_alloy_ingot` et `F = subspacefoundation:subspace_machine_frame`. Le `C` vaut :
  - energy → `subspacefoundation:energy_capacitor` ;
  - fluid → `minecraft:bucket` ;
  - item → `minecraft:chest` ;
  - thermo → `minecraft:magma_block`.
- [x] **Step 6 : `SubspaceWrenchItem.useOn`, ajouts avant toute la logique existante.**
  1. Si Shift est enfoncé et que l'état cliqué est un `MultiblockPortBlock` avec `PortMode.PROPERTY` : côté serveur, faire `setBlock(pos, state.cycle(PortMode.PROPERTY), Block.UPDATE_ALL)`, puis `level.invalidateCapabilities(pos)`, et afficher le message `message.subspacefoundation.port.mode` (argument : `gui.subspacefoundation.port.mode.<input|output>`). Renvoyer `SUCCESS`.
  2. Sans Shift, si le BE cliqué est un `MultiblockMemberBlockEntity` : `ctrl = MultiblockRelay.resolveController(level, pos)`, sinon `MultiblockRelay.findCandidateController(level, pos)`. Si `ctrl` ≠ `null`, remplacer `pos` par `ctrl.getControllerPos()` et `be` par le BE du contrôleur, puis continuer la logique existante.
- [x] **Step 7 : lang.**
  - Les 4 noms de blocs : en `"Energy Port"`, `"Fluid Port"`, `"Item Port"`, `"Thermo Port"` ; fr `"Port d'énergie"`, `"Port de fluide"`, `"Port d'items"`, `"Port thermique"`.
  - `message.subspacefoundation.port.mode` : en `"Port mode: %s"`, fr `"Mode du port : %s"`.
  - `gui.subspacefoundation.port.mode.input` / `.output` : en `"Input"` / `"Output"`, fr `"Entrée"` / `"Sortie"`.
- [x] **Step 8 : vérifier.** `./gradlew :subspace-foundation:compileJava`. Attendu : BUILD SUCCESSFUL.
- [x] **Step 9 : commit.** `feat(foundation): typed multiblock ports, member blocks and wrench port toggle`.

### Task 6 : foundation — Resonance Nexus

**Files :** Modify `blockentity/SubspaceResonanceNexusBlockEntity.java`, `platform/FoundationCapabilityBridge.java`.

**Interfaces :** Consumes Task 3 (`IMultiblockController` étendu, `MultiblockLinker`, `MultiblockPorts`).

- [x] **Step 1 : ports.**
  - `getPortOffsets()` = `(±1,0,0)`, `(0,0,±1)`, `(0,-1,0)`, et `getAcceptedPortTypes()` = `{ENERGY}`.
  - `getStructureOffsets()` = `ALL_ASSEMBLY_OFFSETS`.
  - `getPortEnergy(INPUT|OUTPUT)` = `energyHandler`.
  - `requestValidation()` met `validationTicker = 20`.
- [x] **Step 2 : `checkStructure`.** Aux offsets de port (`ALLOY_BLOCKS`), accepter `SUBSPACE_ALLOY_BLOCK` **ou** `MultiblockPorts.isPortOf(state, getAcceptedPortTypes())`.
- [x] **Step 3 : assemblage et validation.**
  - Assemblage réussi : `MultiblockLinker.claim`. En cas d'échec, `formed = false` et message `message.subspacelib.multiblock.shared` en rouge.
  - Validation périodique réussie : `claim`, et déformation s'il échoue.
  - Toute déformation appelle `MultiblockLinker.release`.
- [x] **Step 4 : poussées.** Supprimer la boucle de poussée existante (Conduit Core du haut et base). La remplacer par `MultiblockPorts.forEachOutputPort(level, this, ENERGY, (p, d) -> MultiblockPorts.pushEnergy(level, p, d, energyHandler, maxPush))`, qui tourne toujours (pas de GUI).
- [x] **Step 5 : vérifier.** `./gradlew :subspace-foundation:compileJava`. Attendu : BUILD SUCCESSFUL.
- [x] **Step 6 : commit.** `feat(foundation): resonance nexus energy ports`.

### Task 7 : print — Print Matrix

**Files :** Modify `blockentity/SubspacePrintMatrixBlockEntity.java`, `platform/PrintCapabilityBridge.java`, `client/screen/SubspacePrintMatrixScreen.java`, `item/PrintPatternItem.java`.

**Interfaces :** Consumes Tasks 3 et 4 (`IAutoOutputController`, `AutoOutputButton`).

- [x] **Step 1 : ports.**
  - `getPortOffsets()` = `CONDUIT_EMITTERS` + `BASE_ALLOY`, et `getAcceptedPortTypes()` = `{ENERGY, FLUID, ITEM}`.
  - Handlers par mode : énergie `INPUT` → `energyHandler`, `OUTPUT` → `null` ; fluide `INPUT` → `fluidHandler`, `OUTPUT` → `null` ; items `INPUT` → `catalystHandler`, `OUTPUT` → `outputHandler`.
  - `requestValidation()`.
- [x] **Step 2 : `checkStructure`, assemblage et validation.** Accepter un port aux offsets de port. Même `claim` / `release` et même message de conflit qu'en Task 6.
- [x] **Step 3 : supprimer `SideIoConfig`.** Retirer le champ, `IConfigurableSideMachine`, sa sauvegarde et `getSideConfig()`. Dans `PrintCapabilityBridge`, les trois caps de la Matrix deviennent `be.isFormed() && side == null ? <handler> : null`, avec l'item en vue `SidedMachineItemView(catalyst, output, true, true)`.
- [x] **Step 4 : poussées.** Supprimer la poussée vers les 6 voisins. Avec la même cadence (`pushTicker`) et si `autoOutput`, appeler `forEachOutputPort(level, this, ITEM, (p, d) -> MultiblockPorts.pushItems(level, p, d, outputHandler, 32))`.
- [x] **Step 5 : `IAutoOutputController`.** Champ `autoOutput = true`, sauvegarde `"auto_output"`, `toggleAutoOutput()` → `markDirtyAndSyncNow()`.
- [x] **Step 6 : écran.** Remplacer `SideConfigPanel` par `new AutoOutputButton(menu.getPos(), () -> menu.getMatrix().isAutoOutput())`, avec les mêmes trois appels (render, mouseClicked, renderTooltip).
- [x] **Step 7 : `PrintPatternItem.useOn`.** Avant le test `be instanceof SubspacePrintMatrixBlockEntity`, si le BE cliqué est un `MultiblockMemberBlockEntity` et que `MultiblockRelay.resolveController` renvoie un contrôleur, utiliser le BE du contrôleur.
- [x] **Step 8 : vérifier.** `./gradlew :subspace-print:compileJava`. Attendu : BUILD SUCCESSFUL.
- [x] **Step 9 : commit.** `feat(print): print matrix ports, auto-output, drop side config`.

### Task 8 : power — Living Singularity Reactor

**Files :** Modify `blockentity/SingularityReactorBlockEntity.java`, `platform/PowerCapabilityBridge.java`, `client/screen/SingularityReactorScreen.java`, `registry/PowerBlocks.java`, `registry/PowerBlockEntities.java`.

- [x] **Step 1 : membres.** `REACTOR_CASING` et `STABILIZER_COIL` deviennent des `MultiblockMemberBlock`, avec un nouveau `PowerBlockEntities.MULTIBLOCK_MEMBER` (`"multiblock_member"`, `MultiblockMemberBlockEntity`) qui couvre ces 2 blocs.
- [x] **Step 2 : ports.**
  - `getPortOffsets()` = `STABILIZER_COILS` + `BASE_ALLOY`, et `getAcceptedPortTypes()` = `{ENERGY, FLUID, ITEM, THERMO}`.
  - Énergie : `OUTPUT` → `energyHandler`, `INPUT` → `null`. Fluide : `INPUT` → `fluidHandler`, `OUTPUT` → `null`. Items : `INPUT` → `catalystHandler`, `OUTPUT` → `null`. `getPortHeat()` → `heatHandler`.
  - `checkStructure` accepte un port aux offsets de port. Mêmes `claim` / `release` / `requestValidation` qu'en Task 6.
- [x] **Step 3 : supprimer `SideIoConfig`.** Comme en Task 7 Step 3, dans `PowerCapabilityBridge`, les caps directes du Reactor deviennent `side == null` seulement, et HEAT aussi.
- [x] **Step 4 : poussées.** Supprimer la poussée vers les voisins de `basePos`. Si `autoOutput`, appeler `forEachOutputPort(ENERGY, pushEnergy(..., energyHandler, <débit existant de la poussée supprimée>))`.
- [x] **Step 5 : Auto-output.** `IAutoOutputController` (défaut `true`, `"auto_output"`), et `AutoOutputButton` à la place de `SideConfigPanel` dans `SingularityReactorScreen`.
- [x] **Step 6 : vérifier.** `./gradlew :subspace-power:compileJava :subspace-power:test`. Attendu : BUILD SUCCESSFUL, `ReactorMathTest` PASS.
- [x] **Step 7 : commit.** `feat(power): reactor ports incl. thermo, auto-output, drop side config`.

### Task 9 : logistics — Quantum Routing Nexus

**Files :** Modify `blockentity/RoutingNexusBlockEntity.java`, `registry/LogisticsBlocks.java`, `registry/LogisticsBlockEntities.java`.

- [x] **Step 1 : membres.** `ROUTING_CASING` et `ROUTING_CORE` deviennent des `MultiblockMemberBlock`, avec `LogisticsBlockEntities.MULTIBLOCK_MEMBER` (`"multiblock_member"`). `SUBSPACE_CONDUIT_CORE` est déjà converti par foundation.
- [x] **Step 2 : ports.** `getPortOffsets()` = `(±1,0,0)`, `(0,0,±1)` et `getAcceptedPortTypes()` = `{ENERGY}`. `getPortEnergy(INPUT)` = `energyHandler`, `OUTPUT` → `null`. `getStructureOffsets()` = `ALL_OFFSETS`. `checkStructure` accepte un port à ces 4 offsets à la place de `ROUTING_CASING`. Mêmes `claim` / `release` / `requestValidation` qu'en Task 6. Pas d'auto-output.
- [x] **Step 3 : vérifier.** `./gradlew :subspace-logistics:compileJava :subspace-logistics:test`. Attendu : BUILD SUCCESSFUL, tests PASS.
- [x] **Step 4 : commit.** `feat(logistics): routing nexus energy ports`.

### Task 10 : storage — Quantum Archive

**Files :** Modify `archive/ArchivePattern.java`, `blockentity/QuantumArchiveBlockEntity.java`, `block/ArchiveCasingBlock.java`, `registry/StorageBlocks.java`, `registry/StorageBlockEntities.java`, `client/screen/QuantumArchiveScreen.java` ; Test `src/test/.../archive/ArchivePatternTest.java`.

**Interfaces :**
- Produces : `ArchivePattern.Part.PORT` et `static Set<BlockPos> portOffsets(Direction facing)`, soit les 5 centres de face du cube (`centre.relative(d)` pour les 6 directions, hors `BlockPos.ZERO`). `matches` accepte `PORT` exactement aux offsets de `portOffsets(facing)`, et nulle part ailleurs.

- [x] **Step 1 : écrire les tests qui échouent** dans `ArchivePatternTest`.

```java
@Test void portOffsetsAreFiveFaceCentres() {
    for (Direction f : Direction.Plane.HORIZONTAL) {
        Set<BlockPos> ports = ArchivePattern.portOffsets(f);
        BlockPos centre = BlockPos.ZERO.relative(f.getOpposite());
        assertEquals(5, ports.size()); assertFalse(ports.contains(BlockPos.ZERO)); assertFalse(ports.contains(centre));
        for (BlockPos p : ports) assertEquals(1, p.distManhattan(centre));
    }
}
@Test void portAcceptedAtFaceCentre() { /* layout complet avec PORT sur un offset de portOffsets(NORTH) -> matches == true */ }
@Test void portRejectedOnEdgeOrCorner() { /* PORT sur une arête puis sur un coin -> matches == false */ }
```

- [x] **Step 2 : lancer les tests.** `./gradlew :subspace-storage:test --tests '*ArchivePatternTest'`. Attendu : FAIL. Puis implémenter, relancer. Attendu : PASS, avec les tests existants toujours verts.
- [x] **Step 3 : membres.** `ArchiveCasingBlock` étend `MultiblockMemberBlock` (et garde son `neighborChanged`). Ajouter `StorageBlockEntities.MULTIBLOCK_MEMBER` (`"multiblock_member"`) qui couvre `ARCHIVE_CASING`.
- [x] **Step 4 : BE.**
  - `checkStructure` renvoie `Part.PORT` si `MultiblockPorts.isPortOf(state, getAcceptedPortTypes())`.
  - `getStructureCenter()` = `worldPosition.relative(facing().getOpposite())`, `getStructureOffsets()` = `ArchivePattern.assemblyOffsets(facing())`, `getPortOffsets()` = `ArchivePattern.portOffsets(facing())`.
  - `getAcceptedPortTypes()` = `{ENERGY, FLUID, ITEM}`. Énergie : `INPUT` → handler, `OUTPUT` → `null`. Fluide et items : les deux modes renvoient le handler existant.
  - `requestValidation()` existe déjà. Mêmes `claim` / `release` qu'en Task 6, appelés dans `tryAssembleWithWrench` et dans `tickServer` (validation) / `setFormed(false)`.
- [x] **Step 5 : Auto-output.** Défaut `false`, `"auto_output"`, synchronisé par `syncNow()`. Si actif, chaque tick : `forEachOutputPort(ITEM, pushItems(..., itemHandler, 64))` et `forEachOutputPort(FLUID, pushFluids(..., fluidHandler, 1000))`. Dans `QuantumArchiveScreen`, ajouter `AutoOutputButton`, avec l'état lu sur le BE client à `menu`'s pos (`Minecraft.getInstance().level.getBlockEntity`).
- [x] **Step 6 : vérifier.** `./gradlew :subspace-storage:compileJava :subspace-storage:test`. Attendu : BUILD SUCCESSFUL, tests PASS.
- [x] **Step 7 : commit.** `feat(storage): quantum archive ports and auto-output`.

### Task 11 : versions, STATUS.md, check-list en jeu

**Files :** Modify `gradle.properties`, `STATUS.md`.

- [x] **Step 1 : versions.** `subspacelib_version=1.3.0`, `subspacefoundation_version=1.3.0`, `subspaceprint_version=1.1.0`, `subspacepower_version=1.2.0`, `subspacelogistics_version=1.2.0`, `subspacestorage_version=1.1.0`.
- [x] **Step 2 : vérification finale.** `./gradlew :subspace-lib:test :subspace-foundation:compileJava :subspace-print:compileJava :subspace-power:test :subspace-logistics:test :subspace-storage:test`. Attendu : BUILD SUCCESSFUL.
- [x] **Step 3 : `STATUS.md`.**
  - Date du jour, versions du tableau Modules, ligne `dev/26.2` (« ports multiblocs, non poussé »).
  - Une section « À tester en jeu » qui reprend la check-list du Step 4.
  - Mention « non reporté sur 26.1 / 1.21.1 ».
- [x] **Step 4 : check-list en jeu** (à faire par l'utilisateur, à copier dans STATUS.md) :
  1. Former le Resonance Nexus en cliquant un bloc extérieur à la clé.
  2. Clic droit à main vide sur un membre de la Matrix : le GUI s'ouvre.
  3. Alimenter la Matrix par un Energy Port en `INPUT`.
  4. Basculer un Item Port en `OUTPUT` (Shift + clé) : les sorties sortent quand Auto-output est actif, et seulement dans ce cas.
  5. Reactor : Thermo Port relié en Thermo Conduit.
  6. Deux Nexus qui partagent un coin : le second refuse avec le message.
  7. Casser un port : le câble se déconnecte et la structure se déforme.
- [x] **Step 5 : commit.** `chore: bump versions for multiblock ports, update STATUS.md`.
