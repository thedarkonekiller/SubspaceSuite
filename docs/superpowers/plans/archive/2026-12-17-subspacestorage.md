# SubspaceStorage v1.0.0 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** Nouveau module `:subspace-storage` (MC 26.2) : stockage de masse façon Functional Storage (tiroirs items/fluides, compacting, quantum, controller, upgrades) et multibloc Quantum Archive.

**Architecture:** Un moteur de compartiments commun (`storage/`), transactionnel (`SnapshotJournal`), est exposé via l'API transfer NeoForge (`ResourceHandler<ItemResource|FluidResource>`). Tous les blocs l'utilisent : tiroirs, compacting, quantum, archive. Le Controller agrège des handlers. Le rendu de face passe par un BER à RenderState, et les assets par datagen.

**Tech Stack:** Java 25, NeoForge 26.2.0.95 (ModDevGradle 2.0.150), Mojang mappings, transfer API (`net.neoforged.neoforge.transfer.*`), JUnit 5 via `neoForge.unitTest`, JEI 30.48 / EMI 2.0 (compileOnly).

**Spec:** `docs/superpowers/specs/2026-12-17-subspacestorage-design.md`

## Global Constraints
- Branche `dev/26.2`. Le port 1.21.1 fait l'objet d'un plan séparé (Task 17).
- Mod id `subspacestorage`, package `com.thedarkonekiller.subspacestorage`, `subspacestorage_version=1.0.0`, dépendance `api project(':subspace-foundation')`.
- Ne modifier ni `subspace-lib` ni `subspace-foundation`.
- **API 26.2** : capabilities `Capabilities.Item.BLOCK` / `Capabilities.Fluid.BLOCK` / `Capabilities.Energy.BLOCK` exposant `ResourceHandler<ItemResource>` / `ResourceHandler<FluidResource>` / `EnergyHandler`. Pas d'`IItemHandler` (ce n'est pas l'API 26.2 ; la spec le nomme ainsi à tort). Persistance BE via `saveAdditional(ValueOutput)` / `loadAdditional(ValueInput)`. Identifiants en `Identifier`.
- Toute mutation passe par `SnapshotJournal.updateSnapshots(tx)`. `setChanged()` et la sync client ont lieu dans `onRootCommit`.
- Capacité d'un compartiment item = `baseStacks × multiplier × prototype.getMaxStackSize()`. Fluide = `baseBuckets × multiplier × 1000` mB. Les calculs se font en `long`, avec saturation (`Math.multiplyHigh` ou un clamp à `Long.MAX_VALUE`).
- Bases par défaut (config) : 1×1 = 32, 1×2 = 16, 2×2 = 8 (piles ou seaux par compartiment) ; compacting = 32 piles de l'unité supérieure ; quantum = 32.
- Multiplicateurs : Alloy ×4, Phasite ×8, Plasmarite ×16, Singulite ×32, Quantum Singularity ×64, **cumulés par somme** (1 si aucun). Downgrade : 1 pile par compartiment et prime sur tout.
- 4 slots de capacité et 3 slots utilitaires par tiroir.
- Utilitaires : Collector rayon 3, période 20 ticks ; Pusher et Puller sur la face arrière, 1 pile toutes les 10 ticks.
- Controller : portée de liaison 8 par défaut. Archive : 64 types d'items et 16 types de fluides par défaut.
- Assets en datagen uniquement (aucun JSON écrit à la main sous `src/main/resources/data` ou `assets/*/models`). Textures, pages GuideMe et `neoforge.mods.toml` restent à la main.
- Langues `en_us` et `fr_fr` (LanguageProvider).
- Ne pas lancer `./gradlew build` ni `runClient`. Vérifications ciblées : `:subspace-storage:compileJava`, `:subspace-storage:test`, `:subspace-storage:runClientData`, `:subspace-storage:runServerData`.
- Commits avec la ligne `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus
1. **Transaction annulée** (insert/extract dans un `Transaction` non commité, comme pour les simulations des conduits) : le compteur, le prototype et le verrou reviennent exactement à l'état initial. *Test dans Task 2.*
2. **Item à composants** (outil endommagé, livre enchanté) : un autre composant n'est pas fusionné, et le prototype survit au cassage et à la repose avec ses composants. *Tests dans Task 2 et Task 5.*
3. **Deux Quantum Drawers de même fréquence liés au même Controller** : le stock n'est compté qu'une fois, et l'extraction ne peut pas dépasser le stock réel. *Test dans Task 12.*
4. **Retrait d'un upgrade ou ajout d'un Downgrade sur un tiroir plein** : l'opération est refusée et le contenu reste intact. *Test dans Task 4.*
5. **Compacting d'un item à recette non réversible** (quartz : 4 quartz → bloc, mais le bloc ne redonne pas 4 quartz par craft) : seul le palier valide est créé, sans duplication par aller-retour. *Test dans Task 10.*

---

### Task 1: Scaffold du module, tests et squelette datagen

**Files:**
- Modify: `settings.gradle` (`include(':subspace-storage')`), `gradle.properties` (`subspacestorage_version=1.0.0`)
- Create: `subspace-storage/build.gradle` (copie de `subspace-logistics/build.gradle` sans AE2 ; ajout de `unitTest` et des runs data)
- Create: `subspace-storage/src/main/templates/META-INF/neoforge.mods.toml` (sur le modèle de Logistics, dépendance `subspacefoundation` requise, sans AE2)
- Create: `.../subspacestorage/SubspaceStorage.java`, `config/SubspaceStorageConfig.java`, `registry/{StorageBlocks,StorageItems,StorageBlockEntities,StorageMenuTypes,StorageDataComponents,StorageCreativeTabs}.java`, `network/StorageNetworking.java`, `platform/StorageCapabilityBridge.java`, `datagen/StorageDataGen.java`
- Test: `subspace-storage/src/test/java/com/thedarkonekiller/subspacestorage/BootstrapTest.java`

**Interfaces:**
- Produces : `SubspaceStorage.MOD_ID = "subspacestorage"`, `SubspaceStorage.id(String): Identifier` ; chaque registre expose `register(IEventBus)` ; `SubspaceStorageConfig.SPEC` (SERVER), avec les valeurs des Global Constraints en `IntValue` (`BASE_1X1`, `BASE_1X2`, `BASE_2X2`, `BASE_COMPACTING`, `BASE_QUANTUM`, `MULT_ALLOY` … `MULT_QUANTUM`, `COLLECTOR_RADIUS`, `COLLECTOR_PERIOD`, `PUSH_PULL_PERIOD`, `CONTROLLER_RANGE`, `ARCHIVE_ITEM_TYPES`, `ARCHIVE_FLUID_TYPES`, `ARCHIVE_UPKEEP_RF`, `RENDER_DISTANCE`) ; `StorageDataGen` abonné à `GatherDataEvent.Client` et `GatherDataEvent.Server`, où les tâches suivantes ajoutent leurs providers.

- [x] **Step 1 :** Créer `build.gradle`. En plus du modèle Logistics : `neoForge { unitTest { enable(); testedMod = mods.subspacestorage } ; runs { clientData { clientData() ; programArguments.addAll '--mod', mod_id, '--all', '--output', file('src/generated/resources').absolutePath, '--existing', file('src/main/resources').absolutePath } ; serverData { serverData() ; même liste d'arguments } } }`, `testImplementation 'org.junit.jupiter:junit-jupiter:5.11.4'`, `testRuntimeOnly 'org.junit.platform:junit-platform-launcher'` et `test { useJUnitPlatform() }`. Le root `build.gradle` ajoute déjà `src/generated/resources` aux ressources.
- [x] **Step 2 :** Écrire `BootstrapTest.ironIngotResourceIsNotEmpty()` : `assertFalse(ItemResource.of(Items.IRON_INGOT).isEmpty())` et `assertEquals(64, ItemResource.of(Items.IRON_INGOT).getMaxStackSize())`.
- [x] **Step 3 :** Lancer `./gradlew :subspace-storage:test` : échec attendu (module absent).
- [x] **Step 4 :** Créer la classe `@Mod`, les registres vides, la config, `StorageNetworking`, le bridge et `StorageDataGen` (calqués sur `SubspaceLogistics.java`, `LogisticsDataComponents.java` et `LogisticsCapabilityBridge.java`). Ajouter un onglet créatif `subspacestorage` vide.
- [x] **Step 5 :** `./gradlew :subspace-storage:test` doit passer, ainsi que `./gradlew :subspace-storage:runServerData` (sortie quasi vide). Si `unitTest` ne bootstrappe pas le jeu sur 26.2, **s'arrêter et le signaler** : ce point conditionne la stratégie de test de tout le plan.
- [x] **Step 6 :** Commit `feat(storage): scaffold subspace-storage module with unit tests and datagen`.

### Task 2: Moteur item transactionnel

**Files:**
- Create: `.../storage/ItemCompartment.java`, `.../storage/CompartmentStorage.java`, `.../storage/ItemCompartmentStorage.java`, `.../storage/CapacityRules.java`
- Test: `src/test/java/.../storage/ItemCompartmentStorageTest.java`

**Interfaces:**
- Produces :
  - `final class ItemCompartment { ItemResource prototype; long count; boolean locked; }` (mutable, package-private ; codec `ItemCompartment.CODEC` : `prototype` via `ItemResource.OPTIONAL_CODEC`, `count` en `Codec.LONG`, `locked` en `Codec.BOOL`).
  - `final class CapacityRules { static long itemCapacity(long baseStacks, long multiplier, boolean downgrade, int maxStackSize); static long fluidCapacity(long baseBuckets, long multiplier, boolean downgrade) }`. Avec Downgrade, l'item vaut `maxStackSize` et le fluide 1000 mB. Saturation à `Long.MAX_VALUE`.
  - `abstract class CompartmentStorage<C> extends SnapshotJournal<List<C>>` : `size()`, `setMultiplier(long)`, `setDowngrade(boolean)`, `setVoidExcess(boolean)`, `boolean canApplyCapacity(long multiplier, boolean downgrade)` (faux si un compartiment dépasserait la nouvelle capacité), un callback `Runnable onCommit` appelé dans `onRootCommit`.
  - `class ItemCompartmentStorage extends CompartmentStorage<ItemCompartment> implements ResourceHandler<ItemResource>` : constructeur `(int compartments, long baseStacks, Runnable onCommit)` ; `setLocked(int, boolean)` ; `ItemResource getResource(int)` ; `getAmountAsLong(int)` ; `getCapacityAsLong(int, ItemResource)` ; `isValid(int, ItemResource)` ; `insert/extract(int, ItemResource, int, TransactionContext)` ; `static final Codec<List<ItemCompartment>> CONTENTS_CODEC` ; `List<ItemCompartment> snapshotContents()` / `void loadContents(List<ItemCompartment>)`.

Règles : un compartiment vide et non verrouillé accepte n'importe quel item. Un compartiment verrouillé garde son prototype à `count = 0`. La correspondance se fait par `ItemResource.equals` (item et composants). Avec `voidExcess`, `insert` retourne `amount` pour un item correspondant même si le compartiment est plein (le surplus est détruit), mais refuse un item non correspondant. À `count == 0` et non verrouillé, le prototype redevient `ItemResource.EMPTY`.

- [x] **Step 1 :** Écrire les tests (bootstrap via `unitTest`) :
  - `insertIntoEmptySetsPrototype` : 1×1 base 32, insert fer ×100 dans `Transaction.openRoot()` + commit → `getAmountAsLong(0) == 100`, `getResource(0).is(Items.IRON_INGOT)`.
  - `capacityIsBaseTimesStack` : `getCapacityAsLong(0, fer) == 32*64`. Avec `setMultiplier(4+64)` → `32*68*64`. Avec `setDowngrade(true)` → `64`. Pour une perle d'ender (pile de 16) en base : `32*16`.
  - `rejectsDifferentItem` : compartiment contenant du fer, insert d'or → retourne 0.
  - `abortedTransactionRestoresState` (Review Focus 1) : insert 10 commité, puis dans un nouveau tx non commité `insert 50`, `extract 5` et `setLocked(0, true)` (le verrou passe aussi par le journal) → après fermeture, `count == 10`, `locked == false`.
  - `voidAcceptsMatchingOverflow` : 1×1, downgrade, void → insert fer ×100 retourne 100, `count == 64` ; insert or retourne 0.
  - `lockedKeepsPrototypeAtZero` : insert 5, lock, extract 5 → `getResource(0)` reste du fer, `count == 0` ; insert or → 0.
  - `componentsAreDistinct` (Review Focus 2) : `ItemResource.of(diamond_sword)` contre la même épée avec `DataComponents.DAMAGE = 10` → la seconde est refusée dans le compartiment de la première ; `CONTENTS_CODEC` encode puis décode (`JsonOps` sur `RegistryOps` de `RegistryAccess` du bootstrap) en préservant les composants.
  - `canApplyCapacityRefusesShrink` : 100 fers, `canApplyCapacity(1, true)` → false ; `canApplyCapacity(1, false)` → true.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*ItemCompartmentStorageTest"` : échec attendu (classes absentes).
- [x] **Step 3 :** Implémenter. Le snapshot est une copie profonde de la liste de compartiments plus le drapeau `locked`. `ResourceHandler.insert` retourne un `int` : clamper la quantité acceptée à `amount`.
- [x] **Step 4 :** Relancer les tests : ils doivent passer.
- [x] **Step 5 :** Commit `feat(storage): transactional item compartment engine`.

### Task 3: Moteur fluide

**Files:**
- Create: `.../storage/FluidCompartment.java`, `.../storage/FluidCompartmentStorage.java`
- Test: `.../storage/FluidCompartmentStorageTest.java`

**Interfaces:**
- Consumes : `CompartmentStorage`, `CapacityRules.fluidCapacity`.
- Produces : `FluidCompartmentStorage extends CompartmentStorage<FluidCompartment> implements ResourceHandler<FluidResource>`, constructeur `(int compartments, long baseBuckets, Runnable onCommit)`, avec `CONTENTS_CODEC`, `setLocked`, `snapshotContents()` et `loadContents()` symétriques à la version item. `FluidCompartment { FluidResource prototype; long amount; boolean locked; }`.

- [x] **Step 1 :** Écrire les tests :
  - `capacityInMillibuckets` : base 32 → `32_000` ; multiplicateur 8 → `256_000`.
  - `rejectsOtherFluid` : eau, puis lave → 0.
  - `abortedTransactionRestoresState` : même schéma qu'en Task 2.
  - `voidAcceptsMatchingOverflow`.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*FluidCompartmentStorageTest"` : échec attendu.
- [x] **Step 3 :** Implémenter, en factorisant dans `CompartmentStorage` tout ce qui ne dépend pas du type.
- [x] **Step 4 :** Relancer les tests : ils doivent passer.
- [x] **Step 5 :** Commit `feat(storage): transactional fluid compartment engine`.

### Task 4: Items d'upgrade et calcul de capacité

**Files:**
- Create: `.../upgrade/UpgradeKind.java`, `.../upgrade/StorageUpgradeItem.java`, `.../upgrade/DrawerUpgrades.java`
- Modify: `registry/StorageItems.java` (7 upgrades + `quantum_singularity` + `downgrade` + `configuration_tool`), `datagen/` (recettes, modèles d'items, langues)
- Create: `datagen/StorageRecipeProvider.java`, `datagen/StorageModelProvider.java`, `datagen/StorageLanguageProvider.java` (en_us/fr_fr), `datagen/StorageItemTagsProvider.java`
- Test: `.../upgrade/DrawerUpgradesTest.java`

**Interfaces:**
- Produces :
  - `enum UpgradeKind { DOWNGRADE, ALLOY, PHASITE, PLASMARITE, SINGULITE, QUANTUM, VOID, REDSTONE, COLLECTOR, PUSHER, PULLER ; boolean isCapacity(); long multiplier() }`. `multiplier()` lit la config ; DOWNGRADE et les utilitaires renvoient 0.
  - `StorageUpgradeItem(UpgradeKind, Properties)`.
  - `final class DrawerUpgrades` : conteneur de 4 slots capacité et 3 slots utilitaires (`ItemStacksResourceHandler` en interne) ; `long totalMultiplier()` (somme, 1 si aucun) ; `boolean hasDowngrade()` ; `boolean has(UpgradeKind)` ; `boolean tryInsert(int slot, ItemStack, CompartmentStorage<?>)` et `boolean tryRemove(int slot, CompartmentStorage<?>)`, qui appliquent `canApplyCapacity` avant toute mutation puis appellent `setMultiplier` et `setDowngrade` ; `Codec<DrawerUpgrades.Data> CODEC`.
- Item ids : `downgrade_upgrade`, `alloy_upgrade`, `phasite_upgrade`, `plasmarite_upgrade`, `singulite_upgrade`, `quantum_upgrade`, `void_upgrade`, `redstone_upgrade`, `collector_upgrade`, `pusher_upgrade`, `puller_upgrade`, `quantum_singularity`, `configuration_tool`.
- Recettes : upgrade de tier = matériau en anneau autour d'un `SUBSPACE_ALLOY_INGOT` central, et l'upgrade du tier précédent au centre à partir de Phasite. `quantum_singularity` = 4 `SINGULITE_CRYSTAL` + 1 `NETHER_STAR`, sans forme. Le builder choisit les recettes des utilitaires, en Subspace Alloy et ingrédients vanilla.

- [x] **Step 1 :** Écrire les tests :
  - `multipliersSum` : ALLOY + QUANTUM → `totalMultiplier() == 68` ; aucun → 1.
  - `downgradeOverrides` : ALLOY + DOWNGRADE → `hasDowngrade()`, et la capacité du storage vaut 1 pile.
  - `refuseRemovalWhenFull` (Review Focus 4) : storage 1×1 avec QUANTUM rempli à `32*64*64 + 1` fers → `tryRemove` du QUANTUM renvoie false, le slot garde l'upgrade et le compteur ne change pas.
  - `refuseDowngradeWhenOverOneStack` : 65 fers → `tryInsert(DOWNGRADE)` renvoie false.
  - `utilityNotInCapacitySlot` : `tryInsert(slot 0, VOID)` renvoie false.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*DrawerUpgradesTest"` : échec attendu.
- [x] **Step 3 :** Implémenter, enregistrer les items et ajouter les providers.
- [x] **Step 4 :** Relancer les tests : ils doivent passer. Puis `./gradlew :subspace-storage:runClientData :subspace-storage:runServerData`, et vérifier avec `git status` que `src/generated/resources` contient les recettes, les modèles d'items et `lang/en_us.json` / `fr_fr.json`.
- [x] **Step 5 :** Commit (sources et `src/generated`) `feat(storage): capacity & utility upgrades with datagen`.

### Task 5: Tiroirs à items 1×1 / 1×2 / 2×2

**Files:**
- Create: `.../block/DrawerType.java`, `.../block/ItemDrawerBlock.java`, `.../blockentity/ItemDrawerBlockEntity.java`, `.../blockentity/AbstractDrawerBlockEntity.java`, `.../block/DrawerHit.java`, `.../storage/StorageContents.java`
- Modify: `StorageBlocks`, `StorageItems` (BlockItems), `StorageBlockEntities`, `StorageDataComponents` (`STORAGE_CONTENTS`, `DRAWER_UPGRADES`), `StorageCapabilityBridge`, datagen (blockstates et modèles, loot `copy_components`, tags `mineable/pickaxe`, langues, recettes)
- Test: `.../block/DrawerHitTest.java`, `.../storage/StorageContentsTest.java`

**Interfaces:**
- Consumes : `ItemCompartmentStorage`, `DrawerUpgrades`.
- Produces :
  - `enum DrawerType { ONE(1), TWO(2), FOUR(4) ; int compartments(); long baseFromConfig() }`.
  - `final class DrawerHit { static int compartmentAt(DrawerType type, Direction facing, Vec3 hitLocal) }` : -1 hors face avant. Disposition 1×2 = haut (0) / bas (1) ; 2×2 = haut-gauche 0, haut-droite 1, bas-gauche 2, bas-droite 3, vu de face.
  - `record StorageContents(List<ItemCompartment> items, List<FluidCompartment> fluids)`, avec `CODEC` et `STREAM_CODEC`.
  - `abstract class AbstractDrawerBlockEntity extends BlockEntity` : `DrawerUpgrades getUpgrades()`, `CompartmentStorage<?> getStorage()`, `abstract DrawerType type()`, `void syncToClient()` (`level.sendBlockUpdated` + `getUpdateTag` / `getUpdatePacket`), implémentation de `collectImplicitComponents` / `applyImplicitComponents` (`STORAGE_CONTENTS`, `DRAWER_UPGRADES`), `saveAdditional` / `loadAdditional`.
  - `ItemDrawerBlockEntity.getItemHandler(): ResourceHandler<ItemResource>` (la storage elle-même), enregistré pour `Capabilities.Item.BLOCK` sur toutes les faces.
  - `ItemDrawerBlock(DrawerType, Properties)` : `HorizontalDirectionalBlock`, `facing` = opposé du joueur à la pose. `useItemOn` : insère la main (`ItemResource.of(main)`, transaction, `shrink`). Un second clic en moins de 10 ticks par le même joueur insère tous les stacks correspondants de son inventaire. `attack` : extrait 1, ou une pile en sneak, dans l'inventaire via `PlayerInventoryWrapper.of(player).placeItemBackInInventory`. Clic à main vide hors face avant : ouverture du menu d'upgrades (Task 7).
  - Block ids : `item_drawer_1x1`, `item_drawer_1x2`, `item_drawer_2x2`.

- [x] **Step 1 :** Écrire les tests :
  - `DrawerHitTest.oneByTwoTopIsZero` : facing NORTH, hit (0.5, 0.75, 0.0) → 0 ; (0.5, 0.25, 0.0) → 1.
  - `DrawerHitTest.twoByTwoQuadrants` pour NORTH et EAST (le « gauche » vu de face dépend du facing) : 4 assertions par facing.
  - `DrawerHitTest.sideFaceIsMinusOne` : hit sur une face latérale → -1.
  - `StorageContentsTest.roundTripKeepsComponents` (Review Focus 2) : une épée endommagée et 64 fers, encodés et décodés avec `CODEC` et avec `STREAM_CODEC` (`RegistryFriendlyByteBuf`) → égalité des prototypes et des compteurs.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*DrawerHitTest" --tests "*StorageContentsTest"` : échec attendu.
- [x] **Step 3 :** Implémenter les blocs, le BE et la capability. Le loot table de datagen utilise `CopyComponentsFunction` depuis le BE pour `STORAGE_CONTENTS` et `DRAWER_UPGRADES`. Le tooltip de l'item résume le contenu.
- [x] **Step 4 :** Relancer les tests : ils doivent passer. Puis `./gradlew :subspace-storage:compileJava` et les runs data.
- [x] **Step 5 :** Commit `feat(storage): item drawers 1x1/1x2/2x2 with keep-on-break`.

### Task 6: Tiroirs à fluides 1 / 2 / 4

**Files:**
- Create: `.../block/FluidDrawerBlock.java`, `.../blockentity/FluidDrawerBlockEntity.java`
- Modify: registres, bridge (`Capabilities.Fluid.BLOCK`), datagen

**Interfaces:**
- Consumes : `AbstractDrawerBlockEntity`, `FluidCompartmentStorage`, `DrawerHit`.
- Produces : `FluidDrawerBlockEntity.getFluidHandler(): ResourceHandler<FluidResource>`. Block ids : `fluid_drawer_1x1`, `fluid_drawer_1x2`, `fluid_drawer_2x2`. Clic droit avec un contenant (seau ou tank portatif) : transfert via `Capabilities.Fluid.ITEM` de l'item tenu vers le compartiment visé. Clic gauche avec un contenant vide : remplissage depuis le compartiment visé.

- [x] **Step 1 :** Implémenter en réutilisant `DrawerHit` et `StorageContents.fluids`.
- [x] **Step 2 :** Vérifier avec `./gradlew :subspace-storage:compileJava` puis les runs data (blockstates, loot et langues générés).
- [x] **Step 3 :** Commit `feat(storage): fluid drawers`.

### Task 7: Menu d'upgrades, outil de configuration et payloads

**Files:**
- Create: `.../menu/DrawerMenu.java`, `.../client/screen/DrawerScreen.java`, `.../item/ConfigurationToolItem.java`, `.../network/DrawerTogglePayload.java`
- Modify: `StorageMenuTypes`, `StorageNetworking`, `SubspaceStorageClient` (enregistrement de l'écran)

**Interfaces:**
- Consumes : `DrawerUpgrades.tryInsert` / `tryRemove`, `CompartmentStorage.setLocked`.
- Produces :
  - `DrawerMenu extends BaseMachineMenu` (subspace-lib), avec 7 slots d'upgrade adossés à `DrawerUpgrades`. Les slots appellent `tryInsert` / `tryRemove` ; un refus laisse l'item au curseur.
  - `record DrawerTogglePayload(BlockPos pos, Toggle toggle, int compartment) implements CustomPacketPayload`, `enum Toggle { LOCK, HIDE_COUNT, HIDE_ITEM, VOID }`, enregistré en `playToServer`. Le serveur vérifie la distance du joueur (≤ 8 blocs) et que le BE est un `AbstractDrawerBlockEntity`.
  - `ConfigurationToolItem` : clic sur un compartiment = LOCK ; sneak + clic = ouverture du `DrawerMenu`. Le mode HIDE_COUNT / HIDE_ITEM / VOID se règle par molette en sneak (payload) ou dans l'écran.
  - Drapeaux d'affichage `hideCount` et `hideItem` sur `AbstractDrawerBlockEntity`, persistés et synchronisés.

- [x] **Step 1 :** Implémenter.
- [x] **Step 2 :** Vérifier avec `./gradlew :subspace-storage:compileJava` et les runs data (langues des écrans).
- [x] **Step 3 :** Commit `feat(storage): drawer upgrade menu & configuration tool`.

### Task 8: Comportement des upgrades utilitaires

**Files:**
- Create: `.../upgrade/UtilityTicker.java`
- Modify: `AbstractDrawerBlockEntity` (ticker serveur, `getAnalogOutputSignal`), `ItemDrawerBlock` / `FluidDrawerBlock` (`hasAnalogOutputSignal`, `getTicker`)
- Test: `.../upgrade/UtilityTickerTest.java`

**Interfaces:**
- Consumes : `DrawerUpgrades.has(UpgradeKind)`, storages.
- Produces : `final class UtilityTicker { static int comparatorSignal(CompartmentStorage<?> s); static void tick(ServerLevel, BlockPos, AbstractDrawerBlockEntity, long gameTime) }`.
  - Signal du comparateur = `ceil(15 × somme des quantités / somme des capacités)`, 0 si vide (uniquement avec REDSTONE, sinon 0).
  - VOID : `setVoidExcess(has(VOID))`, réévalué à chaque changement d'upgrade.
  - COLLECTOR : tous les `COLLECTOR_PERIOD` ticks, les `ItemEntity` dans une AABB de rayon `COLLECTOR_RADIUS` dont l'item correspond à un prototype existant sont insérées (transaction), puis `shrink`.
  - PUSHER / PULLER : tous les `PUSH_PULL_PERIOD` ticks, `ResourceHandlerUtil.move` d'au plus une pile (`getMaxStackSize`), ou 1000 mB pour les fluides, entre la storage et la capability de `pos.relative(facing.getOpposite())`. Le filtre se limite aux prototypes non vides pour le PULLER.

- [x] **Step 1 :** Écrire les tests :
  - `comparatorEmptyIsZero`.
  - `comparatorHalfIsEight` : 1×1, 16 piles sur 32 → 8.
  - `comparatorFullIsFifteen`.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*UtilityTickerTest"` : échec attendu.
- [x] **Step 3 :** Implémenter.
- [x] **Step 4 :** Relancer les tests : ils doivent passer. Puis `./gradlew :subspace-storage:compileJava`.
- [x] **Step 5 :** Commit `feat(storage): void/redstone/collector/pusher/puller upgrades`.

### Task 9: Rendu des faces de tiroir

**Files:**
- Create: `.../client/render/DrawerRenderer.java`, `.../client/render/DrawerRenderState.java`, `.../client/CountFormat.java`, `.../client/SubspaceStorageClient.java` (si absent)
- Test: `.../client/CountFormatTest.java`

**Interfaces:**
- Consumes : `AbstractDrawerBlockEntity` (contenu synchronisé, `hideCount`, `hideItem`, `locked`).
- Produces : `final class CountFormat { static String abbreviate(long count) }` ; `DrawerRenderer implements BlockEntityRenderer<AbstractDrawerBlockEntity, DrawerRenderState>`, sur le modèle `createRenderState` / `extractRenderState` / `submit` de `subspace-foundation/.../client/render/LiquefierRenderer.java`, enregistré pour les BE de tiroirs item, fluide, compacting et quantum.

- [x] **Step 1 :** Écrire les tests `CountFormatTest` : `abbreviate(999) == "999"`, `abbreviate(12_480) == "12.4k"`, `abbreviate(1_500_000) == "1.5M"`, `abbreviate(2_000_000_000L) == "2G"`, `abbreviate(Long.MAX_VALUE)` sans exception.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*CountFormatTest"` : échec attendu.
- [x] **Step 3 :** Implémenter `CountFormat` et le renderer. Item : rendu 2D centré sur la zone du compartiment. Fluide : quad texturé avec le sprite still du fluide (via `IClientFluidTypeExtensions`). Compteur sous l'item, icône de verrou en coin. Rien n'est dessiné au-delà de `RENDER_DISTANCE`.
- [x] **Step 4 :** Relancer les tests : ils doivent passer. Puis `./gradlew :subspace-storage:compileJava`.
- [x] **Step 5 :** Commit `feat(storage): drawer face renderer`.

### Task 10: Compacting Drawer

**Files:**
- Create: `.../storage/CompactingStorage.java`, `.../storage/CompactingChain.java`, `.../storage/CompactingResolver.java`, `.../block/CompactingDrawerBlock.java`, `.../blockentity/CompactingDrawerBlockEntity.java`
- Modify: registres, bridge, renderer (3 compartiments affichés : haut = supérieur, bas-gauche = base, bas-droite = intermédiaire), datagen
- Test: `.../storage/CompactingStorageTest.java`, `.../storage/CompactingResolverTest.java`

**Interfaces:**
- Consumes : `CompartmentStorage`, `CapacityRules`.
- Produces :
  - `record CompactingChain(List<ItemResource> tiers, List<Integer> ratios)` : `tiers` va du plus petit au plus grand (1 à 3 entrées), `ratios.get(i)` = nombre d'unités de base par unité du tier `i` (`ratios.get(0) == 1`). Codec `CODEC`.
  - `interface CompactingResolver { CompactingChain resolve(ItemResource input) }` ; `final class RecipeCompactingResolver implements CompactingResolver`, constructeur `(RecipeManager, Level)`. Il cherche un craft 3×3 de 9 copies de l'item (puis 2×2 de 4) qui donne Y, et accepte le palier seulement si Y seul craft en exactement 9 (ou 4) X. Il remonte et descend ainsi jusqu'à 3 tiers.
  - `CompactingStorage extends SnapshotJournal<…> implements ResourceHandler<ItemResource>` : constructeur `(long baseStacksOfTop, CompactingResolver, Runnable onCommit)` ; un seul `long baseUnits` ; 3 index virtuels. `getAmountAsLong(i) = baseUnits / ratio(i)` ; insert d'un tier i : `baseUnits += amount × ratio(i)` ; extract : `baseUnits -= n × ratio(i)`. La capacité en unités de base vaut `baseStacksOfTop × multiplier × maxStack(top) × ratio(top)`. La chaîne est résolue au premier insert dans un storage vide (et persistée), puis réinitialisée quand `baseUnits` revient à 0 sans verrou.

- [x] **Step 1 :** Écrire les tests (avec un `CompactingResolver` factice pour le storage ; `RecipeCompactingResolver` testé sur les recettes vanilla si le bootstrap fournit un `RecipeManager`, sinon vérifié en jeu) :
  - `ironChainCounts` : chaîne [pépite, lingot, bloc] avec ratios [1, 9, 81] ; insert 1 bloc → `getAmountAsLong(pépite) == 81`, `lingot == 9`, `bloc == 1`.
  - `extractIngotFromBlock` : insert 1 bloc, extract 1 lingot → `baseUnits == 72`, bloc = 0, lingot = 8.
  - `abortedTransaction` : restauration exacte.
  - `CompactingResolverTest.quartzIsSingleTier` (Review Focus 5) : quartz → chaîne de 2 tiers [quartz, quartz_block] uniquement si le bloc redonne 4 quartz par craft, sinon 1 tier. Assertion : aucun ratio pour lequel `craft(craft(x))` ≠ x.
  - `CompactingResolverTest.ironResolves` : lingot de fer → [pépite, lingot, bloc] avec ratios [1, 9, 81].
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*Compacting*"` : échec attendu.
- [x] **Step 3 :** Implémenter. Le résolveur utilise `CraftingInput.of(3, 3, …)` et `RecipeManager.getRecipeFor(RecipeType.CRAFTING, …)` côté serveur.
- [x] **Step 4 :** Relancer les tests : ils doivent passer. Puis `./gradlew :subspace-storage:compileJava` et les runs data.
- [x] **Step 5 :** Commit `feat(storage): compacting drawer`.

### Task 11: Quantum Drawer

**Files:**
- Create: `.../quantum/FrequencyKey.java` (copie du record de `subspace-logistics/.../transport/FrequencyKey.java`), `.../quantum/QuantumDrawerSavedData.java`, `.../block/QuantumDrawerBlock.java`, `.../blockentity/QuantumDrawerBlockEntity.java`, `.../network/SetFrequencyPayload.java`, `.../menu/QuantumDrawerMenu.java`, `.../client/screen/QuantumDrawerScreen.java`
- Modify: registres, bridge, renderer, datagen
- Test: `.../quantum/QuantumDrawerSavedDataTest.java`

**Interfaces:**
- Consumes : `ItemCompartmentStorage` (1 compartiment, base `BASE_QUANTUM`), `DrawerUpgrades`.
- Produces :
  - `QuantumDrawerSavedData extends SavedData`, stockée dans le `DimensionDataStorage` de l'overworld. `static QuantumDrawerSavedData get(MinecraftServer)` ; `ItemCompartmentStorage storageFor(FrequencyKey)`, créée à la demande et unique par clé (même instance) ; codec `Map<FrequencyKey, List<ItemCompartment>>` plus le multiplicateur partagé ; `setDirty()` dans `onCommit`.
  - `QuantumDrawerBlockEntity` : `owner` (UUID), `frequency` (int), `isPublic` ; `getItemHandler()` délègue à `storageFor(key)` ; pas de `STORAGE_CONTENTS` au cassage (seuls la fréquence et les upgrades passent dans l'item).
  - Upgrades : celles du BE qui consulte. Le multiplicateur effectif de la storage partagée est celui de la SavedData, réglé par le dernier BE qui modifie ses upgrades, et toujours soumis à `canApplyCapacity`.
  - `record SetFrequencyPayload(BlockPos pos, int frequency, boolean isPublic)`, en `playToServer`.

- [x] **Step 1 :** Écrire les tests :
  - `sameKeySameInstance` : `storageFor(k) == storageFor(k)`.
  - `privateKeysScopedByOwner` : `FrequencyKey.of(uuidA, 5, false)` ≠ `FrequencyKey.of(uuidB, 5, false)` ; avec `isPublic` → égales.
  - `codecRoundTrip` : 2 fréquences avec du contenu → encodage, décodage, égalité.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*QuantumDrawerSavedDataTest"` : échec attendu.
- [x] **Step 3 :** Implémenter (SavedData 26.2 via `SavedDataType` avec codec, sur le modèle des `SavedData` existantes de `ConduitNetwork`).
- [x] **Step 4 :** Relancer les tests : ils doivent passer. Puis `./gradlew :subspace-storage:compileJava` et les runs data.
- [x] **Step 5 :** Commit `feat(storage): quantum drawer with frequency-shared storage`.

### Task 12: Storage Controller

**Files:**
- Create: `.../storage/AggregatedItemHandler.java`, `.../storage/AggregatedFluidHandler.java`, `.../block/StorageControllerBlock.java`, `.../blockentity/StorageControllerBlockEntity.java`, `.../menu/StorageControllerMenu.java`, `.../client/screen/StorageControllerScreen.java`, `.../network/LinkConnectedPayload.java`
- Modify: registres, bridge (Item et Fluid), datagen
- Test: `.../storage/AggregatedItemHandlerTest.java`

**Interfaces:**
- Consumes : les handlers des BE de tiroirs (Tasks 5, 6, 10 et 11), `ILinkableMachine` / `ILinkTarget` (subspace-lib).
- Produces :
  - `AggregatedItemHandler implements ResourceHandler<ItemResource>`, constructeur `(Supplier<List<ResourceHandler<ItemResource>>>)`. Il **déduplique par identité** (`IdentityHashMap`) avant d'indexer. `size()` = somme des tailles ; `insert(resource, amount, tx)` remplit d'abord les index dont `getResource` correspond, puis les vides (`ResourceHandlerUtil.insertStacking` par handler). Les index sont mappés vers (handler, index local). `AggregatedFluidHandler` est l'équivalent pour les fluides.
  - `StorageControllerBlockEntity implements ILinkableMachine` : `linkTarget` accepte toute position dont le BE implémente `ILinkTarget` et expose `Capabilities.Item.BLOCK` ou `Capabilities.Fluid.BLOCK` (tiroirs maintenant, Archive en Task 14, sans dépendance de classe), à distance ≤ `CONTROLLER_RANGE` ; les handlers sont récupérés via `level.getCapability(..., pos, null)` ; liens persistés en `List<BlockPos>` ; le cache des handlers est invalidé au chargement du chunk, au cassage d'un lien (vérification paresseuse : un BE absent est ignoré) et à chaque `linkTarget`.
  - Les tiroirs et l'Archive implémentent `ILinkTarget`.
  - `record LinkConnectedPayload(BlockPos controller)` en `playToServer` : flood-fill des blocs-tiroirs contigus, depuis le controller et dans la portée, puis `linkTarget` sur chacun.

- [x] **Step 1 :** Écrire les tests :
  - `insertPrefersMatching` : handler A (vide) et handler B (contenant du fer) → insert fer : B augmente, A reste vide.
  - `dedupesSharedQuantumStorage` (Review Focus 3) : même instance `ItemCompartmentStorage` fournie deux fois (deux Quantum Drawers de même fréquence) avec 100 fers → `size() == 1`, et `extract(fer, 200)` retourne 100.
  - `abortedTransactionAcrossHandlers` : insert réparti sur 2 handlers dans un tx non commité → les deux sont restaurés.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*AggregatedItemHandlerTest"` : échec attendu.
- [x] **Step 3 :** Implémenter le handler, le bloc, le BE, le menu et le payload. Un bouton « Link connected drawers » dans l'écran envoie `LinkConnectedPayload`.
- [x] **Step 4 :** Relancer les tests : ils doivent passer. Puis `./gradlew :subspace-storage:compileJava` et les runs data.
- [x] **Step 5 :** Commit `feat(storage): storage controller with deduplicated aggregation`.

### Task 13: Moteur de la Quantum Archive

**Files:**
- Create: `.../archive/ArchiveStorage.java`, `.../archive/ArchiveFluidStorage.java`
- Test: `.../archive/ArchiveStorageTest.java`

**Interfaces:**
- Produces :
  - `ArchiveStorage extends SnapshotJournal<…> implements ResourceHandler<ItemResource>`, constructeur `(int maxTypes, long capacityPerType, Runnable onCommit)`. Stockage `LinkedHashMap<ItemResource, Long>` ; `size()` = `maxTypes` ; l'index i correspond au i-ème type par ordre d'insertion, `EMPTY` au-delà. Méthodes : `boolean ioEnabled` (piloté par le BE : formé et alimenté) ; si `!ioEnabled`, insert et extract retournent 0 ; `List<Map.Entry<ItemResource, Long>> sortedByAmount()` (pour le GUI) ; `boolean isEmpty()` ; `CODEC`.
  - `ArchiveFluidStorage` : équivalent pour les fluides.
  - La capacité par type par défaut se configure en piles (`ARCHIVE_STACKS_PER_TYPE`, défaut 65 536 piles par type ; une clé de config à ajouter dans `SubspaceStorageConfig`).

- [x] **Step 1 :** Écrire les tests :
  - `newTypeUntilMax` : `maxTypes = 2` ; insert fer puis or OK, diamant → 0.
  - `ioDisabledBlocks` : `ioEnabled = false` → insert et extract retournent 0.
  - `sortedByAmountDescending`.
  - `abortedTransaction` : restauration exacte, y compris le retrait d'un type ajouté dans le tx.
  - `emptyAfterFullExtract` : le type disparaît et `isEmpty()` passe à true.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*Archive*"` : échec attendu.
- [x] **Step 3 :** Implémenter.
- [x] **Step 4 :** Relancer les tests : ils doivent passer.
- [x] **Step 5 :** Commit `feat(storage): quantum archive storage engine`.

### Task 14: Multibloc Quantum Archive

**Files:**
- Create: `.../block/QuantumArchiveBlock.java`, `.../block/ArchiveCasingBlock.java`, `.../blockentity/QuantumArchiveBlockEntity.java`, `.../client/render/ArchiveRenderer.java`, `.../client/render/ArchiveRenderState.java`
- Modify: registres, bridge (Item, Fluid et Energy), datagen (y compris le casing et une recette de contrôleur avec `HYPER_MACHINE_FRAME`)
- Référence : `subspace-foundation/.../blockentity/SubspaceResonanceNexusBlockEntity.java`, `subspace-lib/.../cinematic/MultiblockAssemblyHelper.java`

**Interfaces:**
- Consumes : `ArchiveStorage`, `ArchiveFluidStorage`, `ScalableEnergyHandler`, `IMultiblockController`, `IMultiblockCinematic`, `ILinkTarget`.
- Produces :
  - `QuantumArchiveBlockEntity` : `getItemHandler()`, `getFluidHandler()`, `getEnergyHandler()` ; `isFormed()`. `tryAssembleWithWrench` valide le pattern 3×3×3 (contrôleur au centre d'une face, casings, et `SUBSPACE_ALLOY_BLOCK` aux coins ; forme exacte au choix du builder) puis lance la cinématique comme le Nexus.
  - Tick serveur : consomme `ARCHIVE_UPKEEP_RF` par tick ; `ioEnabled = formed && energy suffisante`. Revalidation de la structure toutes les 40 ticks et au `neighborChanged` d'un casing ; la perte de structure donne `formed = false` sans toucher au contenu.
  - `QuantumArchiveBlock` : `getDestroyProgress` renvoie 0 et `playerWillDestroy` est annulé avec un message `subspacestorage.archive.not_empty` si `!storage.isEmpty() || !fluids.isEmpty()` ; `getExplosionResistance` = 3 600 000. Pas de copie de contenu dans l'item.
  - `ArchiveRenderer` : hologramme des 3 types les plus stockés au-dessus du contrôleur quand la structure est formée (via `SubspaceRenderGeometry`).

- [x] **Step 1 :** Implémenter.
- [x] **Step 2 :** Vérifier avec `./gradlew :subspace-storage:compileJava` et les runs data.
- [x] **Step 3 :** Commit `feat(storage): quantum archive multiblock`.

### Task 15: GUI de contenu de l'Archive

**Files:**
- Create: `.../menu/QuantumArchiveMenu.java`, `.../client/screen/QuantumArchiveScreen.java`, `.../network/ArchiveSnapshotPayload.java`, `.../network/ArchiveClickPayload.java`, `.../archive/ArchiveClickHandler.java`
- Test: `.../archive/ArchiveClickHandlerTest.java`

**Interfaces:**
- Consumes : `ArchiveStorage.sortedByAmount()`, `ArchiveFluidStorage`, `CountFormat`.
- Produces :
  - `record ArchiveSnapshotPayload(int containerId, boolean fluids, int page, int pageCount, List<Entry> entries, int energy, boolean formed)`, avec `record Entry(ItemResource item, FluidResource fluid, long amount)`, en `playToClient`. Envoyé à l'ouverture, au changement de page et au plus une fois toutes les 10 ticks après un commit.
  - `record ArchiveClickPayload(int containerId, boolean fluids, int index, ClickKind kind)`, `enum ClickKind { TAKE_STACK, TAKE_TO_INVENTORY, INSERT_CARRIED, PAGE_NEXT, PAGE_PREV, TAB_TOGGLE }`, en `playToServer`. Le serveur vérifie que `player.containerMenu.containerId` correspond et que le menu est un `QuantumArchiveMenu`.
  - `final class ArchiveClickHandler { static void handle(ServerPlayer, QuantumArchiveMenu, ArchiveClickPayload) }` : l'index désigne la page courante côté serveur et non une liste fournie par le client.
    - TAKE_STACK : extrait `min(maxStack, quantité)` vers le curseur, seulement si celui-ci est vide ou contient le même item.
    - TAKE_TO_INVENTORY : `PlayerInventoryWrapper.insert`, puis extraction du montant effectivement inséré, dans la même transaction.
    - INSERT_CARRIED : insère le curseur.
    - Onglet fluides : TAKE avec un contenant au curseur, sinon rien.
  - 45 entrées par page (9×5), tri par quantité décroissante, sans champ de recherche.

- [x] **Step 1 :** Écrire les tests sur `ArchiveClickHandler` (avec un `ArchiveStorage` réel et un joueur factice, sinon avec une extraction en fonction pure `(storage, carried) -> resultCarried`) :
  - `takeStackLimitedByMaxStack` : 1 000 fers → curseur à 64, storage à 936.
  - `takeToInventoryOnlyRemovesInserted` : inventaire où seuls 10 fers tiennent → storage −10.
  - `staleIndexIsIgnored` : index ≥ nombre d'entrées de la page → aucune mutation.
- [x] **Step 2 :** Lancer `./gradlew :subspace-storage:test --tests "*ArchiveClickHandlerTest"` : échec attendu.
- [x] **Step 3 :** Implémenter. L'écran dessine la grille, les compteurs (`CountFormat`), la barre RF, l'état formé ou non, les boutons de page et l'onglet.
- [x] **Step 4 :** Relancer les tests : ils doivent passer. Puis `./gradlew :subspace-storage:compileJava`.
- [x] **Step 5 :** Commit `feat(storage): quantum archive content GUI`.

### Task 16: JEI/EMI, GuideMe, documentation et version

**Files:**
- Create: `.../compat/jei/StorageJeiPlugin.java`, `.../compat/emi/StorageEmiPlugin.java` (pages d'info : upgrades et multiplicateurs, compacting, Quantum Archive et son pattern), pages GuideMe (dossier du même type que dans les autres modules, à repérer dans `subspace-logistics/src/main/resources/assets/subspacelogistics/`)
- Create: `docs/players/subspacestorage-guide.md`, `docs/modpacks/subspacestorage-config-and-recipes.md`, `docs/developers/subspacestorage-api.md` (frontmatter YAML identique aux docs Logistics)
- Modify: `docs/manifest.json`, `README.md` (ligne SubspaceStorage dans « Active Modules »), `docs/diagrams/subspacesuite_architecture.drawio` (le bloc Storage passe de pointillé à actif)

- [x] **Step 1 :** Écrire les plugins sur le modèle de `subspace-logistics/.../compat/{jei,emi}`.
- [x] **Step 2 :** Rédiger les docs et l'entrée du manifest, en reprenant les valeurs des Global Constraints.
- [x] **Step 3 :** Vérifier avec `./gradlew :subspace-storage:compileJava`, puis `./gradlew :subspace-storage:test` (tous les tests doivent passer).
- [x] **Step 4 :** Commit `feat: add SubspaceStorage v1.0.0 module (MC 26.2) - drawers, compacting, quantum drawer, controller, 3x3x3 Quantum Archive, JEI/EMI & docs`.

### Task 17: Port MC 1.21.1 (plan séparé)
- [x] Après validation en jeu de la version 26.2 par l'utilisateur, rédiger `docs/superpowers/plans/YYYY-MM-DD-subspacestorage-1.21.1.md` pour `dev/1.21.1`. Écarts connus à traiter :
  - `IItemHandler` / `IFluidHandler` à la place de `ResourceHandler` et des transactions : le moteur garde un `long` interne, et les adaptateurs passent en `simulate` booléen ;
  - `ResourceLocation` à la place d'`Identifier` ;
  - persistance via `CompoundTag` / `HolderLookup.Provider` ;
  - BER classique avec `render()` ;
  - `GatherDataEvent` unique, avec `BlockStateProvider` / `ItemModelProvider` ;
  - `SavedData.Factory`.
