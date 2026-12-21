# SubspaceStorage v1.0.0 — Port MC 1.21.1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Porter le module `:subspace-storage` (v1.0.0, livré sur MC 26.2) vers MC 1.21.1, sur la branche `dev/1.21.1`, avec un comportement identique.

**Architecture:** Le moteur 26.2 dépend de l'API transfer de NeoForge 26.2, qui n'existe pas en 1.21.1. On la remplace par un **shim local** (`com.thedarkonekiller.subspacestorage.transfer`) qui reproduit exactement le sous-ensemble utilisé, avec les mêmes noms simples. Le moteur et ses tests se portent donc par simple changement d'imports. Des adaptateurs exposent ensuite le moteur au monde 1.21.1 (`IItemHandler`, `IFluidHandler`). Tout le reste (blocs, BE, menus, réseau, rendu, datagen) est réécrit ligne à ligne vers les API 1.21.1, sans changement de comportement.

**Tech Stack:** Java 21, NeoForge 21.1.268, ModDevGradle 2.0.150, Mojang mappings, `IItemHandler` / `IFluidHandler` / `IEnergyStorage`, JUnit 5 via `neoForge.unitTest`, JEI 19.76 / EMI 1.1.24 (compileOnly).

**Spec:** `docs/superpowers/specs/2026-12-17-subspacestorage-design.md` (section « Versions » : port sur `dev/1.21.1`, même workflow que Print, Power et Logistics). Plan 26.2 de référence : `docs/superpowers/plans/2026-12-17-subspacestorage.md` (ses Global Constraints de valeurs restent valables).

## Global Constraints
- **Worktree `G:/MODS/SubspaceSuite-1.21.1`, branche `dev/1.21.1`.** Ne rien modifier dans `G:/MODS/SubspaceSuite` (dev/26.2), sauf à l'étape finale de la Task 13.
- **Source de vérité : `subspace-storage/` de `dev/26.2` au commit `298b64e`.** Lire un fichier avec `git -C G:/MODS/SubspaceSuite show 298b64e:subspace-storage/<chemin>`, pas dans l'arbre de travail. Ne jamais copier `src/generated/` (format 26.2) : tout est régénéré.
- **Comportement identique au 26.2**, y compris les correctifs de la relecture finale : mod id `subspacestorage`, package `com.thedarkonekiller.subspacestorage`, `subspacestorage_version=1.0.0`, identifiants de registre, clés et valeurs par défaut de config, clés de langue (en_us et fr_fr), recettes, tags, loot. Si une API 1.21.1 impose un écart visible, le signaler dans le rapport, sans l'inventer.
- **Anti-goal inchangé** : aucune perte, aucune duplication, aucune désync de compteur, aucun contenu perdu au cassage.
- Ne modifier ni `subspace-lib` ni `subspace-foundation` du worktree 1.21.1.
- **Correspondance des API (26.2 → 1.21.1)** :
  - `net.neoforged.neoforge.transfer.*` → shim `com.thedarkonekiller.subspacestorage.transfer.*` (Task 2).
  - Capabilities : `Item.BLOCK` / `Fluid.BLOCK` / `Fluid.ITEM` / `Energy.BLOCK` → `ItemHandler.BLOCK` / `FluidHandler.BLOCK` / `FluidHandler.ITEM` / `EnergyStorage.BLOCK`.
  - Persistance BE `ValueOutput` / `ValueInput` → `saveAdditional(CompoundTag, HolderLookup.Provider)` / `loadAdditional(...)`, avec les codecs via `RegistryOps` (`registries.createSerializationContext(NbtOps.INSTANCE)`).
  - Composants : `applyImplicitComponents(BlockEntity.DataComponentInput)`, `removeComponentsFromTag(CompoundTag)`.
  - `Identifier` → `ResourceLocation.fromNamespaceAndPath`.
  - `SavedDataType` → `SavedData.Factory` + `DimensionDataStorage.computeIfAbsent`.
  - BER à RenderState → `BlockEntityRenderer.render(be, partialTick, PoseStack, MultiBufferSource, light, overlay)`.
  - `GuiGraphicsExtractor` → `GuiGraphics`.
  - `ClientPacketDistributor.sendToServer` → `PacketDistributor.sendToServer`.
  - `useItemOn` → `ItemInteractionResult`. Tooltips d'item → `appendHoverText(ItemStack, TooltipContext, List<Component>, TooltipFlag)`. Pas de `setId(ResourceKey)` dans les `Properties`.
  - `ItemAccess` → `IFluidHandlerItem` (`Capabilities.FluidHandler.ITEM`, `getContainer()`). `PlayerInventoryWrapper` → `PlayerMainInvWrapper` / `ItemHandlerHelper`.
  - `EnergyHandler` → `IEnergyStorage` (`ScalableEnergyHandler` 1.21.1 étend `EnergyStorage`, avec `save()` / `load(CompoundTag)`).
  - Datagen : `GatherDataEvent` unique, `BlockStateProvider` + `ItemModelProvider` (pas de `ModelProvider` ni de définitions `assets/*/items/`), `RecipeProvider(PackOutput, CompletableFuture<HolderLookup.Provider>)` + `buildRecipes(RecipeOutput)`, `LootTableProvider` avec registries.
- **Interactions avec du code non transactionnel** (coffres vanilla, autres mods, inventaire du joueur via `IItemHandler`, contenants `IFluidHandlerItem`). Règle révisée en Task 6 : **ne jamais réinsérer dans notre stockage**, parce qu'il peut refuser (dépassement de capacité, limite de types, Void).
  - Ordre : simuler le côté externe, sonder notre côté dans une transaction imbriquée annulée, **exécuter le côté externe d'abord**, puis déplacer chez nous **exactement** ce qui a réellement bougé.
  - La racine est **toujours** commitée après une exécution externe réelle.
  - Les helpers qui exécutent un côté externe ouvrent et commitent **leur propre racine**. Ils ne prennent pas de transaction appelante et ne sont jamais appelés à l'intérieur d'une de nos transactions.
  - Ne jamais commiter un montant demandé : seulement le montant réellement déplacé.
  - Nos propres adaptateurs s'imbriquent (`Transaction.openRootOrNested()`) : un déplacement entre deux de nos tiroirs reste entièrement transactionnel.
- Dépendances 1.21.1 : `compileOnly "mezz.jei:jei-1.21.1-neoforge-api:${jei_version}"`, `compileOnly "dev.emi:emi-neoforge:${emi_version}:api"`.
- Datagen : une seule exécution `data` (MDG `data()`), sortie `subspace-storage/src/generated/resources` (déjà ajoutée par le `build.gradle` racine). Pas de dossier `src/generated/server` sur 1.21.1. Fichiers générés commités, `.cache` exclus.
- Ne lancer ni `./gradlew build` ni `runClient`. Vérifications ciblées depuis le worktree 1.21.1 : `:subspace-storage:compileJava`, `:subspace-storage:test`, `:subspace-storage:runData`.
- Ne jamais lire `build/`, `run/`, `src/generated/`, `.gradle/` ni les binaires. Ne jamais indexer `build/` ni `run/`. Commits par chemins explicites.
- Commits avec la ligne `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus
1. **`simulate = true` sur un adaptateur** (les trémies et conduits simulent en continu) : rien ne change, ni compteur, ni prototype, ni verrou, et `onRootCommit` ne se déclenche pas. *Test en Task 2.*
2. **Voisin non transactionnel qui accepte moins à l'exécution qu'en simulation** (coffre modifié entre les deux, mod tiers) : le reste revient dans le tiroir, sans perte ni duplication. *Test en Task 7 (Pusher/Puller) et Task 6 (clic de l'Archive vers l'inventaire).*
3. **Stock supérieur à `Integer.MAX_VALUE`** derrière `IItemHandler` (API en `int`) : `getStackInSlot`, `getSlotLimit` et `extractItem` saturent sans déborder, et l'extraction ne dépasse jamais le stock réel. *Test en Task 2.*
4. **Item à composants** (livre enchanté, outil endommagé) persisté via `CompoundTag` + `HolderLookup.Provider` : l'aller-retour conserve les composants, et deux composants différents ne fusionnent pas. *Test en Task 3.*
5. **Extraction par index sur les slots virtuels** (Compacting à 3 paliers, Controller agrégé) via `IItemHandler.extractItem(slot, n, simulate)` : bornée par le stock réel en unités de base. *Test en Task 9.*

---

### Task 1: Squelette du module 1.21.1 et infrastructure de test

**Files:**
- Modify: `settings.gradle` (`include(':subspace-storage')`), `gradle.properties` (`subspacestorage_version=1.0.0`)
- Create: `subspace-storage/build.gradle` (calqué sur `subspace-logistics/build.gradle` 1.21.1, plus la run `data`, `unitTest { enable(); testedMod = mods.subspacestorage }`, JUnit 5.11.4 et JEI/EMI 1.21.1), `subspace-storage/src/main/templates/META-INF/neoforge.mods.toml` (repris du 26.2, plages de versions 1.21.1 comme Logistics), `SubspaceStorage.java`, `config/SubspaceStorageConfig.java` (copie à l'identique)
- Test: `src/test/.../TestBootstrap.java` (port), `BootstrapTest.java`

**Interfaces:**
- Produces : `TestBootstrap.init()` et `TestBootstrap.vanillaRecipes()`, mêmes signatures et même rôle qu'en 26.2 (rejouer le chargement des données vanilla réelles, sans mock). Tous les tests suivants les appellent en `@BeforeAll`.

- [x] **Step 1 :** Porter `BootstrapTest` (création d'un `ItemStack` de fer avec composant et d'un `FluidStack` d'eau, après `TestBootstrap.init()`).
- [x] **Step 2 :** `./gradlew :subspace-storage:test --tests "*BootstrapTest"` : échec attendu (module absent).
- [x] **Step 3 :** Créer le squelette et porter `TestBootstrap` vers les API 1.21.1 (`WorldLoader`, `ReloadableServerResources`, `RecipeManager` 1.21.1).
- [x] **Step 4 :** Relancer le test : PASS. **Condition d'arrêt :** si `unitTest` ne démarre pas Minecraft 1.21.1, s'arrêter et rapporter BLOCKED. Toute la stratégie de test du plan en dépend.
- [x] **Step 5 :** `./gradlew :subspace-storage:compileJava` OK. Commit `feat(storage): scaffold subspace-storage module for MC 1.21.1`.

### Task 2: Shim transfer et adaptateurs 1.21.1

**Files:**
- Create: `.../transfer/` — `Transaction`, `TransactionContext`, `SnapshotJournal`, `Resource`, `ResourceHandler`, `ItemResource`, `FluidResource`, `ResourceHandlerUtil`, `TransferPreconditions`
- Create: `.../platform/ResourceItemHandler.java` (`implements IItemHandler`), `.../platform/ResourceFluidHandler.java` (`implements IFluidHandler`)
- Test: `.../transfer/TransactionTest.java`, `.../platform/ResourceItemHandlerTest.java`, `.../platform/ResourceFluidHandlerTest.java`

**Interfaces:**
- Produces :
  - Le shim expose **exactement** les membres que le code 26.2 référence. Inventaire : `git -C G:/MODS/SubspaceSuite grep -n "<nom>" 298b64e -- subspace-storage/src`. Les noms simples, signatures et sémantiques sont les mêmes qu'en NeoForge 26.2. Pas de membre en plus.
  - Sémantique imposée :
    - `Transaction.openRoot()` lève une exception si une racine est déjà ouverte sur le thread. `openNested(ctx)` est possible.
    - `close()` sans `commit()` revient à un abort.
    - `SnapshotJournal.updateSnapshots(tx)` prend au plus un snapshot par profondeur. Un abort restaure ce snapshot ; un commit imbriqué le propage au parent.
    - `onRootCommit()` est appelé une seule fois, après le commit de la racine, jamais lors d'un abort.
  - `ItemResource` : record (`Item`, `DataComponentPatch`), avec `EMPTY`, `of(ItemStack)`, `toStack(int)`, `matches(ItemStack)` et les codecs (`CODEC`, `OPTIONAL_CODEC`, `STREAM_CODEC`, et `OPTIONAL_STREAM_CODEC` si le 26.2 l'utilise). `FluidResource` est l'équivalent pour `Fluid` et `FluidStack`.
  - `ResourceItemHandler(ResourceHandler<ItemResource>)` :
    - `insertItem(slot, stack, simulate)` et `extractItem(slot, n, simulate)` ouvrent une racine, puis commitent seulement si `!simulate`.
    - `extractItem` extrait la ressource présente au slot (`getResource(slot)`).
    - `getStackInSlot` renvoie une copie dont le compte est saturé à `Integer.MAX_VALUE`. `getSlotLimit` sature aussi. `isItemValid` délègue à `isValid`.
  - `ResourceFluidHandler(ResourceHandler<FluidResource>)` : `fill` / `drain(FluidStack)` / `drain(int)` sur le même principe, avec `FluidAction.SIMULATE` = abort.

- [x] **Step 1 :** Écrire les tests :
  - `abortRestoresSnapshot`, `nestedCommitPropagatesThenRootAbortRestores`, `onRootCommitOnceOnlyOnRootCommit`, `secondRootThrows` (sur un `SnapshotJournal<Long>` de test).
  - Les tests d'adaptateurs utilisent un handler de test journalisé, dans les sources de test : `TestSlotHandler extends SnapshotJournal<…> implements ResourceHandler<ItemResource>`, une ressource et un compteur `long` par slot, plus son équivalent fluide. Le moteur réel n'est porté qu'en Task 3.
  - `simulateNeverMutates` (Review Focus 1) : insertion et extraction simulées → ressource et compteur inchangés, aucun appel à `onRootCommit`.
  - `countsSaturateAtIntMax` (Review Focus 3) : stock de `3L * Integer.MAX_VALUE` → `getStackInSlot(0).getCount() == Integer.MAX_VALUE`, et `extractItem(0, 64, false)` retire 64 du `long`.
  - `extractUsesSlotResource`, ainsi que `fluidDrainByStackRefusesOtherFluid` et `fluidSimulateNeverMutates`.
- [x] **Step 2 :** `./gradlew :subspace-storage:test --tests "*TransactionTest"` : échec attendu.
- [x] **Step 3 :** Implémenter le shim et les adaptateurs.
- [x] **Step 4 :** Relancer : PASS.
- [x] **Step 5 :** Commit `feat(storage): local transfer API shim and IItemHandler/IFluidHandler adapters`.

### Task 3: Port du moteur de compartiments

**Files:**
- Create (port depuis 298b64e) : `storage/` (sauf `RecipeCompactingResolver`) et `upgrade/` (`UpgradeKind`, `DrawerUpgrades`, `DrawerSettings`, `StorageUpgradeItem`), `registry/StorageDataComponents.java` (composants uniquement)
- Test (port) : `ItemCompartmentStorageTest`, `FluidCompartmentStorageTest`, `StorageContentsTest`, `AggregatedItemHandlerTest` (sauf les cas Compacting, qui vont en Task 4), `DrawerUpgradesTest`, `DrawerSettingsTest`

**Interfaces:**
- Consumes : le shim de la Task 2.
- Produces : les mêmes classes et signatures qu'en 26.2. Seuls les imports `net.neoforged.neoforge.transfer.*` → `...subspacestorage.transfer.*` et `Identifier` → `ResourceLocation` changent.

- [x] **Step 1 :** Porter les tests. Ajouter `componentsSurviveNbtRoundTrip` (Review Focus 4) : un compartiment contenant un livre enchanté et une épée endommagée passe par l'aller-retour `StorageContents` (encodage `RegistryOps` sur `NbtOps` avec le `HolderLookup.Provider` de `TestBootstrap`). Les composants sont conservés, et une épée neuve n'est pas fusionnée avec l'endommagée.
- [x] **Step 2 :** Lancer les tests portés : échec attendu (classes absentes).
- [x] **Step 3 :** Porter les classes. Ajouter à `ResourceItemHandlerTest` un cas `simulateNeverMutatesRealDrawer` sur un `ItemCompartmentStorage` réel (compteur, prototype et verrou inchangés).
- [x] **Step 4 :** `./gradlew :subspace-storage:test` : PASS, avec le même nombre de tests que les fichiers 26.2 correspondants, plus les nouveaux.
- [x] **Step 5 :** Commit `feat(storage): port compartment engine and upgrades to 1.21.1`.

### Task 4: Compacting (moteur et résolveur de recettes)

**Files:**
- Create (port) : `storage/RecipeCompactingResolver.java`. Le reste du Compacting est déjà porté en Task 3, à compléter si besoin.
- Test (port) : `CompactingResolverTest`, `CompactingStorageTest`, cas Compacting d'`AggregatedItemHandlerTest`

**Interfaces:**
- Produces : `RecipeCompactingResolver`, même contrat qu'en 26.2. Recherche via `RecipeManager.getRecipeFor(RecipeType.CRAFTING, CraftingInput.of(w, h, items), level)` (API 1.21.1). Mêmes règles : inverse vérifié et aucune création par aller-retour (quartz : un seul palier).

- [x] **Step 1 :** Porter les tests (fer → 3 paliers 1/9/81, quartz → palier unique, absence de duplication par aller-retour).
- [x] **Step 2 :** Lancer : échec attendu.
- [x] **Step 3 :** Porter le résolveur vers l'API de recettes 1.21.1.
- [x] **Step 4 :** `./gradlew :subspace-storage:test` : PASS.
- [x] **Step 5 :** Commit `feat(storage): port compacting resolver to 1.21.1 recipes`.

### Task 5: Quantum (SavedData, accès, liaison)

**Files:**
- Create (port) : `quantum/` (`FrequencyKey`, `QuantumBinding`, `QuantumAccess`, `QuantumDrawerSavedData`)
- Test (port) : `QuantumAccessTest`, `QuantumDrawerSavedDataTest`

**Interfaces:**
- Produces : `QuantumDrawerSavedData` sur `SavedData.Factory`, avec `save(CompoundTag, HolderLookup.Provider)` et un `load` statique, et accès via `overworld().getDataStorage().computeIfAbsent(FACTORY, NAME)`. Sémantique 26.2 conservée : stock et upgrades de capacité par clé, re-rattachement d'une fréquence privée au poseur, refus du Void, tolérance d'un stock supérieur à la capacité.

- [x] **Step 1 :** Porter les tests, et remplacer l'aller-retour `SavedDataType` par un aller-retour `save` → `load` sur `CompoundTag`.
- [x] **Step 2 :** Lancer : échec attendu.
- [x] **Step 3 :** Porter.
- [x] **Step 4 :** `./gradlew :subspace-storage:test` : PASS.
- [x] **Step 5 :** Commit `feat(storage): port quantum frequency storage to 1.21.1 SavedData`.

### Task 6: Archive et logique pure liée au joueur

**Files:**
- Create (port) : `archive/` (`ArchiveResourceStorage`, `ArchiveStorage`, `ArchiveFluidStorage`, `ArchivePattern`, `ArchiveUpkeep`, `ArchiveDisplay`, `ArchiveClickHandler`), `block/FluidContainerTransfer.java`, `block/LeftClickDebounce.java`, `block/DrawerHit.java`, `client/CountFormat.java`, `client/DrawerFaceLayout.java`
- Test (port) : `ArchiveStorageTest`, `ArchivePatternTest`, `ArchiveUpkeepTest`, `ArchiveDisplayTest`, `ArchiveClickHandlerTest`, `FluidContainerTransferTest`, `LeftClickDebounceTest`, `DrawerHitTest`, `CountFormatTest`, `DrawerFaceLayoutTest`, `CompactingLayoutTest`

**Interfaces:**
- Produces :
  - `ArchiveClickHandler` garde les mêmes signatures de cœur pur. TAKE_TO_INVENTORY passe par `PlayerMainInvWrapper` (36 slots principaux).
  - `FluidContainerTransfer` passe par `IFluidHandlerItem` (`Capabilities.FluidHandler.ITEM`). Le contenant résultant vient de `getContainer()`.
  - Les deux respectent la règle « non transactionnel » des Global Constraints.

- [x] **Step 1 :** Porter les tests. Ajouter :
  - `takeToInventoryRemainderReturnsToArchive` (Review Focus 2) : un faux `IItemHandler` accepte 64 en simulation mais 10 à l'exécution → l'Archive perd exactement 10, et l'inventaire gagne 10.
  - `bucketPartialRefusalVoidsNothing` : un contenant qui refuse un montant partiel → rien ne bouge.
- [x] **Step 2 :** Lancer : échec attendu.
- [x] **Step 3 :** Porter. Le cœur pur reste identique, seuls les accès inventaire et contenant changent.
- [x] **Step 4 :** `./gradlew :subspace-storage:test` : PASS.
- [x] **Step 5 :** Commit `feat(storage): port archive engine and player transfer logic to 1.21.1`.

### Task 7: Tiroirs (blocs, BE, items, capabilities, menus, utilitaires, réseau)

**Files:**
- Create (port) : `block/` (`AbstractDrawerBlock`, `ItemDrawerBlock`, `FluidDrawerBlock`, `CompactingDrawerBlock`, `DrawerType`, `DrawerBlockItem`, `DrawerEvents`), `blockentity/` (`AbstractDrawerBlockEntity`, `ItemDrawerBlockEntity`, `FluidDrawerBlockEntity`, `CompactingDrawerBlockEntity`), `item/ConfigurationToolItem.java`, `menu/DrawerMenu.java`, `upgrade/UtilityTicker.java`, `network/` (`DrawerTogglePayload`, `DrawerToggles`, `StorageNetworking`), `platform/StorageCapabilityBridge.java`, registres (`StorageBlocks`, `StorageItems`, `StorageBlockEntities`, `StorageMenuTypes`, `StorageCreativeTabs`, `StorageTags`)
- Test (port) : `DrawerExtractTest`, `UtilityTickerTest`, `DrawerTogglesTest`

**Interfaces:**
- Consumes : moteur (Task 3), Compacting (Task 4), logique pure (Task 6).
- Produces :
  - Les capabilities `ItemHandler.BLOCK` / `FluidHandler.BLOCK` renvoient un `ResourceItemHandler` / `ResourceFluidHandler` **stable par BE** (même instance à chaque appel, pour la déduplication du Controller).
  - Les BE persistent via `CompoundTag` et gardent les mêmes composants (contenu, upgrades, réglages) au cassage et à la repose.
  - `UtilityTicker` : Pusher/Puller vers un voisin `IItemHandler` / `IFluidHandler`, en appliquant la règle « non transactionnel ».

- [x] **Step 1 :** Porter les tests. Ajouter `pushToNeighborAcceptingLessOnExecute` (Review Focus 2) : un faux voisin `IItemHandler` accepte 64 en simulation mais 10 à l'exécution → le tiroir perd 10, le voisin gagne 10, rien n'est perdu.
- [x] **Step 2 :** Lancer : échec attendu.
- [x] **Step 3 :** Porter. Les écarts d'API sont listés dans les Global Constraints : `useItemOn`, persistance, composants, `PlayerInteractEvent.LeftClickBlock`, `PacketDistributor`.
- [x] **Step 4 :** `./gradlew :subspace-storage:test` puis `:subspace-storage:compileJava` : PASS.
- [x] **Step 5 :** Commit `feat(storage): port drawers, upgrades menu and utility upgrades to 1.21.1`.

### Task 8: Quantum Drawer (bloc, BE, menu, payload)

**Files:**
- Create (port) : `block/QuantumDrawerBlock.java`, `blockentity/QuantumDrawerBlockEntity.java`, `menu/QuantumDrawerMenu.java`, `network/SetFrequencyPayload.java`, plus les ajouts aux registres et au bridge

**Interfaces:**
- Consumes : Task 5 (SavedData) et Task 7 (base des tiroirs).
- Produces : le handler d'un Quantum Drawer est **le même `ResourceItemHandler` pour une même `FrequencyKey`** (mis en cache à côté du stockage partagé), de sorte que deux tiroirs d'une même fréquence se dédupliquent par identité dans le Controller.

- [x] **Step 1 :** Ajouter `sameKeySameItemHandler` (test pur sur la SavedData et le cache d'adaptateurs : deux résolutions de la même clé → même instance).
- [x] **Step 2 :** Lancer : échec attendu.
- [x] **Step 3 :** Porter.
- [x] **Step 4 :** `./gradlew :subspace-storage:test` puis `compileJava` : PASS.
- [x] **Step 5 :** Commit `feat(storage): port quantum drawer to 1.21.1`.

### Task 9: Storage Controller

**Files:**
- Create (port) : `block/StorageControllerBlock.java`, `blockentity/StorageControllerBlockEntity.java`, `menu/StorageControllerMenu.java`, `network/LinkConnectedPayload.java`, plus registres et bridge
- Test : port des cas Controller d'`AggregatedItemHandlerTest` (si non portés en Task 3)

**Interfaces:**
- Produces :
  - Le Controller résout les liens via `BlockCapabilityCache` (1.21.1). Il n'accepte que `AbstractDrawerBlockEntity` et `QuantumArchiveBlockEntity`.
  - Pour agréger, il récupère le `ResourceHandler` interne des BE liés (accesseur du BE, pas la capability 1.21.1), déduplique par identité du stockage, et expose un `ResourceItemHandler` / `ResourceFluidHandler` sur l'agrégat.
  - Ordre de passes, arming du cache et invalidation : identiques au 26.2.

- [x] **Step 1 :** Ajouter :
  - `compactingTierExtractBoundedViaItemHandler` (Review Focus 5) : un Compacting contenant 81 pépites, exposé à travers l'agrégat puis `ResourceItemHandler` → extraire tous les slots en série retire au total ≤ 81 unités de base.
  - `twoQuantumDrawersSameKeyCountedOnce` (via `ResourceItemHandler`).
- [x] **Step 2 :** Lancer : échec attendu.
- [x] **Step 3 :** Porter.
- [x] **Step 4 :** `./gradlew :subspace-storage:test` puis `compileJava` : PASS.
- [x] **Step 5 :** Commit `feat(storage): port storage controller to 1.21.1`.

### Task 10: Quantum Archive (multibloc, BE, menu, payloads)

**Files:**
- Create (port) : `block/QuantumArchiveBlock.java`, `block/ArchiveCasingBlock.java`, `block/ArchiveBlockItem.java`, `blockentity/QuantumArchiveBlockEntity.java`, `menu/QuantumArchiveMenu.java`, `network/ArchiveSnapshotPayload.java`, `network/ArchiveClickPayload.java`, plus registres et bridge (Item, Fluid, Energy)

**Interfaces:**
- Produces : comportement 26.2 inchangé :
  - dureté -1 et `getDestroyProgress` sur mesure ;
  - refus de la casse tant que l'Archive n'est pas vide ;
  - `onExplosionHit` sans drop quand elle contient quelque chose (vérifier la signature 1.21.1) ;
  - tags d'immunité au wither et au dragon ;
  - entrées/sorties coupées jusqu'à la première validation ;
  - affichage synchronisé avec limitation.

  Énergie via `IEnergyStorage` (`ScalableEnergyHandler` 1.21.1, persisté par `save()` / `load()`).

- [x] **Step 1 :** Implémenter (les tests de logique pure ont été portés en Task 6).
- [x] **Step 2 :** `./gradlew :subspace-storage:test` puis `compileJava` : PASS.
- [x] **Step 3 :** Commit `feat(storage): port quantum archive multiblock to 1.21.1`.

### Task 11: Client (rendu, écrans, entrées)

**Files:**
- Create (port) : `client/SubspaceStorageClient.java`, `client/render/DrawerRenderer.java`, `client/render/ArchiveRenderer.java` (sans les classes `*RenderState`, qui n'existent pas en 1.21.1 : le rendu lit le BE dans `render()`), `client/screen/` (`DrawerScreen`, `QuantumDrawerScreen`, `StorageControllerScreen`, `QuantumArchiveScreen`)

**Interfaces:**
- Produces :
  - Le rendu de face suit le même placement (`DrawerFaceLayout`, plan de face à 0,5 + offset), la même lumière (échantillonnée devant la face) et respecte les drapeaux de masquage.
  - L'hologramme utilise `SubspaceRenderGeometry` 1.21.1.
  - Écrans `GuiGraphics`, enregistrés par `RegisterMenuScreensEvent`.
  - Aucune classe client référencée depuis le code commun.

- [x] **Step 1 :** Porter.
- [x] **Step 2 :** `./gradlew :subspace-storage:compileJava` et `:subspace-storage:test` : PASS.
- [x] **Step 3 :** Commit `feat(storage): port drawer/archive renderers and screens to 1.21.1`.

### Task 12: Datagen 1.21.1

**Files:**
- Create (port) : `datagen/` (`StorageDataGen`, `StorageRecipeProvider`, `StorageBlockLootProvider`, `StorageBlockTagsProvider`, `StorageItemTagsProvider`, `StorageLanguageProvider`, `StorageModelProvider` → `StorageBlockStateProvider` + `StorageItemModelProvider`)
- Generated : `subspace-storage/src/generated/resources/**` (commité, sans `.cache`)

**Interfaces:**
- Produces : mêmes recettes, loot (`copy_components` pour les tiroirs, `dropSelf` sans contenu pour l'Archive), tags (pioche, `WITHER_IMMUNE` / `DRAGON_IMMUNE`), modèles et langues qu'en 26.2, au format 1.21.1. Les textures référencées restent celles du 26.2, toujours absentes et signalées.

- [x] **Step 1 :** Porter les providers vers les API 1.21.1.
- [x] **Step 2 :** `./gradlew :subspace-storage:runData` : BUILD SUCCESSFUL. Vérifier le diff des fichiers générés sans les ouvrir un par un (`git status`, nombre de fichiers par dossier : recettes, loot, tags, blockstates, modèles bloc et item, lang en/fr).
- [x] **Step 3 :** Comparer l'ensemble des identifiants générés à celui du 26.2 : `git -C G:/MODS/SubspaceSuite ls-tree -r --name-only 298b64e -- subspace-storage/src/generated` contre `git ls-files` local. Seuls les chemins propres au format peuvent différer : définitions `items/` en 26.2, et `models/item` / `data/.../recipe(s)` selon la version. Les écarts restants doivent être expliqués dans le rapport.
- [x] **Step 4 :** `:subspace-storage:test` : PASS. Commit `feat(storage): 1.21.1 datagen providers and generated resources`.

### Task 13: JEI/EMI, GuideMe, documentation, version

**Files:**
- Create (port) : `compat/StorageInfoPages.java`, `compat/jei/StorageJeiPlugin.java`, `compat/emi/StorageEmiPlugin.java` (API JEI 19 / EMI 1.1), pages GuideMe (`src/main/resources/assets/subspacestorage/guides/...`, copiées du 26.2, liens adaptés si besoin)
- Modify (worktree 1.21.1) : `docs/manifest.json`, `docs/players|modpacks|developers/subspacestorage-*.md` (copiés du 26.2, `mc_versions: ["1.21.1", "26.2"]`, avec une section du doc développeur sur le shim transfer et les adaptateurs 1.21.1), `README.md` (ligne SubspaceStorage), `docs/diagrams/subspacesuite_architecture.drawio` (bloc Storage actif)
- Modify (worktree 26.2, **commit séparé sur `dev/26.2`**) : `mc_versions: ["1.21.1", "26.2"]` dans les trois docs et dans `docs/manifest.json`

- [x] **Step 1 :** Porter les plugins et les pages.
- [x] **Step 2 :** Rédiger et ajuster les docs. Vérifier chaque valeur contre le code.
- [x] **Step 3 :** `./gradlew :subspace-storage:compileJava` et `:subspace-storage:test` : PASS (tous les tests).
- [x] **Step 4 :** Commit sur `dev/1.21.1` : `feat: add SubspaceStorage v1.0.0 module (MC 1.21.1) - drawers, compacting, quantum drawer, controller, 3x3x3 Quantum Archive, JEI/EMI & docs`.
- [x] **Step 5 :** Dans `G:/MODS/SubspaceSuite` (dev/26.2), commit `docs(storage): list MC 1.21.1 in SubspaceStorage docs`, uniquement sur les fichiers de docs concernés. Ne rien pousser.
