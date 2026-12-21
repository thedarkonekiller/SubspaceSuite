# SubspaceStorage v1.0.0 — Design

## Context
Les modules restants de la suite (diagramme d'architecture : « Storage / Gear / Dimensions ») n'ont pas encore de code. Storage a été choisi comme le plus rapide à faire, parce qu'il réutilise presque toute la base existante. L'utilisateur veut un **stockage de masse façon Functional Storage (FS)**, aux couleurs de Subspace, livré complet en v1.0.0 (pas de phasage). Le module **contient**. Le **transport** reste à SubspaceLogistics (conduits) et aux tuyaux des autres mods. Le module ne concurrence pas AE2/RS : il n'y a pas de terminal ni de crafting réseau.


## Goals
- Tiroirs à items **1×1 / 1×2 / 2×2** (affichage de l'item et du compteur sur la face, clic sur la face).
- Tiroirs à fluides **1 / 2 / 4**.
- **Compacting Drawer** (3 niveaux liés : pépite / lingot / bloc, ratios tirés des recettes 3×3 et 2×2).
- **Quantum Drawer** (équivalent de l'Ender Drawer) : contenu partagé par fréquence, toutes dimensions.
- **Storage Controller** : agrège les tiroirs liés en un seul `IItemHandler` / `IFluidHandler`.
- **Upgrades de capacité** : Downgrade (1 pile par compartiment) + 5 tiers jusqu'à ×64.
- **Upgrades utilitaires** : Void, Redstone (comparateur), Collector/Magnet, Pusher, Puller.
- **Outil de configuration** : verrouiller l'item, masquer le compteur ou l'item, basculer le void.
- **Quantum Archive** : multibloc 3×3×3 cinématique, stockage massif multi-types, hologramme du contenu, consommation de RF.
- JEI/EMI, GuideMe, docs (`docs/` + `manifest.json`), README.

## Non-goals / Anti-goals
- Pas de terminal, de recherche ni d'autocraft (ce serait un doublon d'AE2/RS).
- Pas de variantes de bois ni de Framed Drawers, pas d'Armory Cabinet.
- Pas de stockage RF (la Quantum Energy Cell de Power s'en charge).
- **Anti-goal** : perte d'items. Une désync du compteur, une duplication via Controller + Quantum, ou un contenu perdu au cassage constitueraient un échec, même si tout le reste fonctionne.
- Ne pas toucher `subspace-lib` ni `subspace-foundation` (pas de bump de version pour ce module).

## Approaches (choisie : 1)
1. **Moteur de compartiment commun** *(retenu)*. Il est réutilisé par tous les blocs, avec un Controller qui agrège et un rendu de face en BER. La logique des upgrades n'est écrite qu'une fois, et le contenu est conservé au cassage.
2. Une implémentation par type de bloc : écartée, car la logique serait dupliquée environ six fois.
3. Réseau centralisé à la RS (les tiroirs ne seraient que des vues d'une SavedData) : écarté, car le contenu ne serait pas conservé au cassage et le design s'éloignerait de FS.

## Décisions de l'utilisateur
- Type de stockage : stockage de masse façon Functional Storage.
- Tout en v1.0.0 : tiroirs 1/2/4, tiroirs à fluides, Controller, Compacting, Quantum Drawer, upgrades utilitaires, **Pusher/Puller**, **Downgrade**, **5 tiers d'upgrade jusqu'à ×64**, multibloc.
- Multibloc : **Quantum Archive**, incassable tant qu'elle n'est pas vide, avec un GUI de contenu paginé.
- Tiers d'upgrade cumulables.
- Architecture : moteur commun.
- Assets par datagen (`DataProvider`), et non en JSON à la main.

## Design

### Module
- `:subspace-storage`, mod id `subspacestorage`, package `com.thedarkonekiller.subspacestorage`, version `subspacestorage_version=1.0.0`.
- `api project(':subspace-foundation')` ; JEI/EMI en `compileOnly`. Le `build.gradle` est calqué sur `subspace-logistics/build.gradle` (runs, `mods {}`, `generateModMetadata`).
- Ajouts : `include(':subspace-storage')` dans `settings.gradle`, et la version dans `gradle.properties`.
- Structure calquée sur Logistics et Power : `registry/` (Blocks, Items, BlockEntities, MenuTypes, DataComponents, CreativeTabs), `block/`, `blockentity/`, `storage/` (moteur), `upgrade/`, `menu/`, `client/{render,screen}`, `network/`, `config/`, `compat/{jei,emi}`, `platform/` (pont de capabilities, comme `PowerCapabilityBridge`).

### Moteur (`storage/`)
- `ItemCompartment` : `ItemStack prototype` (copie à 1), `long count`, `boolean locked`. La capacité est calculée par le conteneur parent. Si `locked`, le prototype est conservé à 0.
- `FluidCompartment` : idem avec `FluidStack` et une quantité en mB.
- `CompartmentStorage` (base abstraite) : liste de compartiments, `baseStacks` par compartiment, `multiplier` issu des upgrades, `voidExcess`, `onChanged`. Méthodes : `insert(stack, simulate)`, `extract(slot, amount, simulate)`, `capacity(slot)`, sérialisation par `Codec`.
- `CompartmentItemHandler` / `CompartmentFluidHandler` : adaptateurs vers `IItemHandler` / `IFluidHandler`, avec un compteur clampé à `Integer.MAX_VALUE` vers l'extérieur.
- `CompactingStorage` : 3 compartiments virtuels sur un seul `long` stocké en unité de base. Les ratios sont résolus côté serveur via `RecipeManager` (crafting 3×3 puis 2×2, inverse vérifié) au premier insert, puis mis en cache dans le BE.
- Capacités : 1×1 = 32 piles, 1×2 = 16 par compartiment, 2×2 = 8 par compartiment. Fluides : 32 / 16 / 8 seaux. Compacting = 32 piles de l'unité supérieure. Quantum = 1×1. Toutes ces valeurs sont configurables.

### Upgrades
- Chaque tiroir a 4 slots de capacité et 3 slots utilitaires (comme FS), dans un petit menu ouvert à vide ou avec l'outil de configuration.
- Tiers **cumulables** (décision de l'utilisateur) : multiplicateur total = somme des multiplicateurs installés (1 si aucun). Exemple : 4× Quantum Singularity = ×256, soit 1×1 = 32 × 256 = 8 192 piles. Le Downgrade prime sur tout (1 pile par compartiment). Les calculs se font en `long`, saturés.

| Item | Recette (matériau) | Effet |
|---|---|---|
| Downgrade | — | 1 pile par compartiment |
| Subspace Alloy Upgrade | `SUBSPACE_ALLOY_INGOT` | ×4 |
| Phasite Upgrade | `PHASITE_CRYSTAL` | ×8 |
| Plasmarite Upgrade | `PLASMARITE_SHARD` | ×16 |
| Singulite Upgrade | `SINGULITE_CRYSTAL` | ×32 |
| Quantum Singularity Upgrade | nouvel item `quantum_singularity` (Singulite + Nether Star) | ×64 |

- Retirer un upgrade est refusé si la capacité résultante est inférieure au contenu.
- Utilitaires : **Void** (le surplus inséré est détruit), **Redstone** (sortie comparateur = taux de remplissage), **Collector** (aspire les items correspondants dans un rayon de 3, toutes les 20 ticks), **Pusher** / **Puller** (déplacent vers ou depuis le bloc adjacent en face arrière, 1 pile toutes les 10 ticks). Les filtres reprennent le prototype des compartiments.

### Blocs
- **Drawers** (`QuantumDrawerBlock` horizontal, `facing`) : clic droit = insérer la main ; double clic droit (< 10 ticks) = insérer tous les items du même type de l'inventaire ; clic gauche = extraire 1 ; sneak + clic gauche = extraire une pile. Le compartiment visé est calculé depuis `BlockHitResult` (UV sur la face).
- **Contenu au cassage** : `DataComponentType<StorageContents>` (+ upgrades) appliqué via `collectImplicitComponents` / `applyImplicitComponents`, avec tooltip et loot table `copy_components`.
- **Quantum Drawer** : `QuantumDrawerSavedData` (overworld `DimensionDataStorage`) ; map `FrequencyKey(owner, freq)` → `CompartmentStorage`. Un record `FrequencyKey` local est copié de Logistics. Le contenu vit dans la SavedData, donc rien n'est stocké dans l'item au cassage. La fréquence est réglée dans le GUI (public ou privé).
- **Storage Controller** : `ILinkableMachine` de lib. On lie les tiroirs avec la Subspace Wrench (rayon configurable, 8 par défaut). Un bouton « lier les tiroirs connectés » dans son GUI lie tout le groupe contigu dans la portée *(mon choix : sneak + Wrench efface déjà les liens dans `SubspaceWrenchItem`)*. Il expose `ItemHandler` / `FluidHandler` agrégés (insertion d'abord dans les compartiments déjà occupés par l'item, puis dans les vides). Le contrôleur met en cache la liste des handlers et l'invalide quand un tiroir lié est cassé ou chargé.
- **Quantum Archive** : contrôleur 3×3×3 suivant le pattern des autres multiblocs (`IMultiblockController` + `IMultiblockCinematic`, `MultiblockAssemblyHelper`, référence `SubspaceResonanceNexusBlockEntity`). Le moteur propose N types d'items (64 par défaut) et M types de fluides (16 par défaut), à capacité énorme par type, avec un tampon RF (`ScalableEnergyHandler`) et une upkeep RF/t (si le RF manque, le contenu est conservé mais les I/O sont bloquées). Il est linkable par un Controller et exposé aux conduits. Il affiche un hologramme des types les plus stockés (réutiliser `SubspaceRenderGeometry`).
  - **Cassage** (décision de l'utilisateur) : le contrôleur est incassable tant que l'Archive n'est pas vide (`playerWillDestroy` / `getDestroyProgress` = 0, avec un message). Retirer un bloc de la structure la fait passer en « non formée » : le contenu est conservé dans le BE du contrôleur, et les I/O sont coupées jusqu'à la reformation. Les explosions sont ignorées pour le contrôleur (résistance maximale).
  - **GUI de contenu** (décision de l'utilisateur) : une grille paginée de slots virtuels (item + compteur `long` abrégé), avec un onglet fluides. Le clic gauche extrait une pile vers le curseur ou l'inventaire, le shift-clic l'envoie directement dans l'inventaire. Déposer un item tenu sur la grille l'insère. Le serveur fait autorité : `ArchiveSnapshotPayload` (S→C, contenu de la page envoyé à l'ouverture et à chaque changement, avec throttle) et `ArchiveClickPayload` (C→S : index, type de clic). Ce n'est pas un terminal : pas de recherche ni de tri avancé (tri par quantité seulement), et uniquement le contenu de cette Archive.

### Rendu client
- `DrawerRenderer` : BER avec `RenderState` (pattern `LiquefierRenderer` / `LiquefierRenderState` de Foundation). Il dessine l'item (ou le fluide) en 2D sur la face, le compteur abrégé (`12.4k`), une barre de remplissage optionnelle et une icône de verrou. Il est culled au-delà d'une distance configurable.
- Modèles de blocs statiques en JSON : un modèle par variante et une texture par type.

### Réseau et config
- Payloads `CustomPacketPayload` : changement de fréquence, toggles de l'outil de configuration.
- `SubspaceStorageConfig` (modèle `SubspacePowerConfig`) : capacités de base, multiplicateurs, rayon du Controller, paramètres de l'Archive, cadence des Pusher/Puller/Collector, distance de rendu.

### Assets et données
- **Datagen** (décision de l'utilisateur, conforme à CLAUDE.md, et première du repo) : des `DataProvider` dans `subspace-storage/src/main/java/.../datagen/`, abonnés à `GatherDataEvent` (sur 26.2, `GatherDataEvent.Client` / `.Server` séparés ; sur 1.21.1, un `GatherDataEvent` unique). Couverture : `RecipeProvider`, `BlockTagsProvider` / `ItemTagsProvider`, `LootTableProvider` (avec `copy_components` pour les tiroirs), modèles et blockstates (`ModelProvider` sur 26.2, `BlockStateProvider` / `ItemModelProvider` sur 1.21.1), `LanguageProvider` `en_us` + `fr_fr`.
- Runs `clientData` / `serverData` dans `subspace-storage/build.gradle`, avec la sortie dans `subspace-storage/src/generated/resources` ajoutée à `sourceSets.main.resources`. Les fichiers générés sont commités, comme le veut la pratique NeoForge.
- Restent à la main : les textures, les pages GuideMe, et le `neoforge.mods.toml` (template existant).

### Versions
- Implémentation d'abord sur MC 26.2 (`dev/26.2`), puis port 1.21.1 sur `dev/1.21.1` (même workflow que Print, Power et Logistics). Les écarts d'API entre versions sont traités sur la branche concernée (par exemple `Identifier` / `ResourceLocation`, RenderState BER sur 26.2 contre `render()` classique sur 1.21.1).

## Fichiers clés à réutiliser
- `subspace-lib/.../api/ILinkableMachine.java`, `ILinkTarget.java`, `IMultiblockController.java`, `IMultiblockCinematic.java`
- `subspace-lib/.../cinematic/MultiblockAssemblyHelper.java`, `client/cinematic/SubspaceCinematicEngine.java`, `client/render/SubspaceRenderGeometry.java`
- `subspace-lib/.../energy/ScalableEnergyHandler.java`, `menu/BaseMachineMenu.java`, `client/screen/SubspaceGuiHelper.java`
- `subspace-foundation/.../registry/FoundationItems.java` (matériaux, `SUBSPACE_WRENCH`)
- `subspace-foundation/.../client/render/LiquefierRenderer.java` (+ `RenderState`), `blockentity/SubspaceResonanceNexusBlockEntity.java`
- `subspace-logistics/build.gradle`, `subspace-logistics/.../transport/FrequencyKey.java`, `platform/` (pont de capabilities)

## Laissé au builder
- Rendu exact de la face (taille et police du compteur), formes des modèles, textures.
- Détails de l'UI des menus (via `SubspaceGuiHelper`).
- Forme du pattern 3×3×3 de l'Archive et chiffres exacts d'upkeep (valeurs par défaut raisonnables, en config).

## Vérification
- `./gradlew :subspace-storage:compileJava` (compilation ciblée, sans build complet ni runClient sauf demande).
- `./gradlew :subspace-storage:runClientData :subspace-storage:runServerData` (sur 1.21.1, `runData`), puis contrôle du diff de `src/generated/`.
- GameTests (namespace `subspacestorage`, déjà activé dans les runs) : insert / extract / capacity avec tiers et downgrade, void, verrouillage, ratios du compacting (fer), absence de duplication via Controller + Quantum Drawer, contenu conservé au cassage et à la repose.
- Test manuel par l'utilisateur en jeu : rendu des faces, clics, Wrench → Controller, conduits Logistics branchés sur le Controller et sur l'Archive, cinématique d'assemblage.
