# Datagen des ports multiblocs (Foundation) : plan d'implémentation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal :** Remplacer les 23 JSON écrits à la main des 4 ports (Energy, Fluid, Item, Thermo) et la liste « pioche » de `subspace-foundation` par des `DataProvider` NeoForge, sans changer le rendu ni les recettes.

**Architecture :** Foundation n'a aucun datagen aujourd'hui. On ajoute les runs `clientData` / `serverData` calqués sur `subspace-storage/build.gradle`, un point d'entrée `FoundationDataGen` et quatre providers (modèles, loot, tags, recettes) pilotés par une liste unique `PortDefinition`. Les fichiers générés sont commités (`src/generated/resources` et `src/generated/server`), comme pour Storage.

**Tech Stack :** NeoForge (Mojang Mappings), Minecraft 26.2 sur `dev/26.2`, ModDevGradle, `ModelProvider`, `BlockLootSubProvider`, `BlockTagsProvider`, `RecipeProvider`.

**Spec :** `docs/superpowers/specs/2026-12-18-multiblock-relay-ports-design.md` (décision 6 : modèles, blockstates, loot tables, recettes, tags et langue passent par le datagen) ; règle 5 du `CLAUDE.md`. Ce plan lève la dérogation « fichiers écrits à la main » du plan `2026-12-18-multiblock-relay-ports.md`.

## Global Constraints

- 26.2 uniquement. Les multiblocs ne sont pas portés sur `dev/26.1` ni `dev/1.21.1` : le portage de ces providers viendra avec celui des ports (l'API de génération de modèles diffère en 1.21.1 ; isoler uniquement les lignes qui changent, règle 4 du `CLAUDE.md`).
- Aucun comportement ne change : mêmes ids, mêmes modèles, mêmes recettes, mêmes drops.
- Ne jamais lire `src/generated/` (règle du `CLAUDE.md`) : la vérification passe par les noms de fichiers (`git status`), le succès des runs et un test en jeu, pas par la relecture du contenu généré.
- Ne pas lancer `runClient` ni un `build` complet. Les runs `runClientData` / `runServerData` demandent l'accord de l'utilisateur avant d'être lancés.
- Un chemin de ressource ne doit exister qu'une fois : tout JSON généré est supprimé de `src/main/resources` dans la même tâche.
- Hors périmètre, restent à la main : `lang/en_us.json` et `lang/fr_fr.json` de foundation et de lib (réécriture complète de ~90 clés FR/EN, risque de perte), `needs_iron_tool.json`, tags `c:`, recettes et loot tables des autres blocs, worldgen.

## Review Focus

1. **Chemin en double (manuel + généré).** Le chargeur ne fusionne pas deux fichiers de même chemin : l'un masque l'autre sans erreur. Chaque tâche supprime les JSON manuels qu'elle remplace ; la Task 5 vérifie qu'aucun chemin n'existe des deux côtés.
2. **Entrée perdue dans `mineable/pickaxe`.** Le provider écrit tout le fichier, pas un ajout : un bloc oublié devient incassable à la pioche. Les 17 ids actuels sont listés Task 3 et comptés.
3. **Textures `side` / `end` inversées entre `_input` et `_output`.** Le seul signe visuel du mode est cette inversion ; la table de la Task 2 la fixe.
4. **Run `clientData` qui purge `serverData` (ou l'inverse).** Storage sépare les dossiers pour cette raison (commentaire de son `build.gradle`) ; Task 1 reprend les deux dossiers et la ligne `srcDir`.
5. **Item du port à mode qui pointe sur un modèle inexistant.** L'item utilise le modèle `_input` ; Thermo (sans mode) utilise `thermo_port`.

---

## Structure des fichiers

**subspace-foundation** (`src/main/java/com/thedarkonekiller/subspacefoundation/datagen/`) :
- `FoundationDataGen.java` : `@EventBusSubscriber`, enregistre les providers client et serveur.
- `PortDefinition.java` : une entrée par port (bloc, texture, recette), source unique des trois providers.
- `FoundationModelProvider.java`, `FoundationBlockLootProvider.java`, `FoundationBlockTagsProvider.java`, `FoundationRecipeProvider.java`.
- `build.gradle` (modifié) : runs `clientData` / `serverData`, `srcDir 'src/generated/server'`.
- `src/generated/resources/**` et `src/generated/server/**` : sortie commitée.

**À supprimer de `src/main/resources`** (23 + 1 fichiers, détail par tâche) : blockstates, models/block, items, loot_table/blocks, recipe des 4 ports, et `data/minecraft/tags/block/mineable/pickaxe.json`.

---

### Task 1 : Runs de datagen et définition des ports

**Files :**
- Modify : `subspace-foundation/build.gradle`
- Create : `.../datagen/PortDefinition.java`, `.../datagen/FoundationDataGen.java`

**Interfaces :**
- Produces : `record PortDefinition(DeferredBlock<MultiblockPortBlock> block, PortType type, String glowTexture, String recipeIngredientId)` ; `static List<PortDefinition> PortDefinition.ALL` dans l'ordre Energy, Fluid, Item, Thermo. Valeurs :

| Port | `glowTexture` | Ingrédient `C` | Motif |
|---|---|---|---|
| `ENERGY_PORT` | `glow_gold` | `subspacefoundation:energy_capacitor` | `" C "`, `"AFA"`, `" C "` |
| `FLUID_PORT` | `glow_cyan` | `minecraft:bucket` | `"C"`, `"AFA"`, `"C"` |
| `ITEM_PORT` | `glow_emerald` | `minecraft:chest` | `"C"`, `"AFA"`, `"C"` |
| `THERMO_PORT` | `glow_violet` | `minecraft:magma_block` | `" C "`, `"AFA"`, `" C "` |

  `A` = `subspace_alloy_ingot`, `F` = `subspace_machine_frame` pour les quatre.

- [x] **Step 1 : Ajouter les runs.** Dans `subspace-foundation/build.gradle`, reprendre de `subspace-storage/build.gradle` : la ligne `sourceSets.main.resources.srcDir 'src/generated/server'` (avec son commentaire) et les runs `clientData` / `serverData` (sorties `src/generated/resources` et `src/generated/server`, `--existing src/main/resources`, `--mod subspacefoundation`). Le bloc `mods` contient déjà `subspacelib`.
- [x] **Step 2 : Créer `PortDefinition`** avec le record et la liste `ALL` du tableau ci-dessus (blocs lus dans `FoundationBlocks`).
- [x] **Step 3 : Créer `FoundationDataGen`** (`@EventBusSubscriber(modid = SubspaceFoundation.MOD_ID)`) avec `gatherClientData(GatherDataEvent.Client)` et `gatherServerData(GatherDataEvent.Server)`, vides pour l'instant, sur le modèle de `StorageDataGen`.
- [x] **Step 4 : Vérifier.** Run : `./gradlew :subspace-foundation:tasks --all` ; Expected : `runClientData` et `runServerData` listés. Puis `./gradlew :subspace-foundation:compileJava` ; Expected : BUILD SUCCESSFUL.
- [x] **Step 5 : Commit** `build(foundation): add data runs and port definitions`.

### Task 2 : Modèles, blockstates et modèles d'items

**Files :**
- Create : `.../datagen/FoundationModelProvider.java` (étend `ModelProvider`, `modId = subspacefoundation`)
- Modify : `FoundationDataGen.java` (`event.createProvider(FoundationModelProvider::new)`)
- Delete : `assets/subspacefoundation/blockstates/{energy,fluid,item,thermo}_port.json`, `items/{energy,fluid,item,thermo}_port.json`, `models/block/{energy,fluid,item}_port_{input,output}.json`, `models/block/thermo_port.json`

**Interfaces :**
- Consumes : `PortDefinition.ALL`.
- Produces : ids de modèles `subspacefoundation:block/<port>_input`, `…_output` (Energy, Fluid, Item), `subspacefoundation:block/thermo_port` (Thermo), identiques aux fichiers supprimés.

Table à respecter (parent `minecraft:block/cube_column`) :

| Modèle | `side` | `end` |
|---|---|---|
| `<port>_input` | `subspacefoundation:block/subspace_machine_frame` | `subspacefoundation:block/<glowTexture>` |
| `<port>_output` | `subspacefoundation:block/<glowTexture>` | `subspacefoundation:block/subspace_machine_frame` |
| `thermo_port` (parent `cube_all`) | `all` = `subspacefoundation:block/glow_violet` | |

- [x] **Step 1 : Implémenter `registerModels(BlockModelGenerators, ItemModelGenerators)`.** Pour les ports avec mode (`type.hasMode()`) : deux modèles suffixés `_input` / `_output` à partir de `ModelTemplates.CUBE_COLUMN` (slots `TextureSlot.SIDE` / `TextureSlot.END`), blockstate dispatché sur `PortMode.PROPERTY` (`input` → modèle `_input`, `output` → modèle `_output`). Pour Thermo : `createTrivialBlock` avec `ModelTemplates.CUBE_ALL`. Item de chaque port : `ItemModelUtils.plainModel(...)` vers `_input` (ou `thermo_port`), comme `StorageModelProvider`. Les noms exacts de l'API de dispatch de blockstate à propriétés sont à relever dans `BlockModelGenerators` (26.2) depuis l'IDE.
- [x] **Step 2 : Enregistrer le provider** dans `gatherClientData`.
- [x] **Step 3 : Supprimer** les 15 JSON listés (`git rm`).
- [x] **Step 4 : Demander l'accord de l'utilisateur, puis lancer** `./gradlew :subspace-foundation:runClientData`. Expected : BUILD SUCCESSFUL, aucune erreur « missing texture » (les textures `glow_*` et `subspace_machine_frame` existent côté `--existing`).
- [x] **Step 5 : Vérifier les noms** : `git status --short subspace-foundation/src/generated` doit lister 4 blockstates, 4 items et 7 modèles pour les ports (noms seulement ; le contenu n'est pas lu). Ils couvrent exactement les 15 fichiers supprimés.
- [x] **Step 6 : Commit** `feat(foundation): generate port models, blockstates and item models`.

### Task 3 : Loot tables et tag pioche

**Files :**
- Create : `.../datagen/FoundationBlockLootProvider.java` (étend `BlockLootSubProvider`, méthode statique `create(PackOutput, CompletableFuture<HolderLookup.Provider>)` comme `StorageBlockLootProvider`), `.../datagen/FoundationBlockTagsProvider.java` (étend `BlockTagsProvider`)
- Modify : `FoundationDataGen.java` (`gatherServerData`)
- Delete : `data/subspacefoundation/loot_table/blocks/{energy,fluid,item,thermo}_port.json`, `data/minecraft/tags/block/mineable/pickaxe.json`

**Interfaces :**
- Consumes : `PortDefinition.ALL`, `FoundationBlocks.*`.
- Produces : `FoundationBlockLootProvider` expose `getKnownBlocks()` limité aux 4 ports (les loot tables des autres blocs restent manuelles, donc ils ne doivent pas être déclarés connus).

Les 17 entrées de `mineable/pickaxe` à reproduire à l'identique (ordre sans importance) : `subspace_liquefier`, `quantum_liquefier`, `subspace_relay`, `subspace_machine_frame`, `hyper_machine_frame`, `subspace_conduit_core`, `subspace_alloy_block`, `phasite_ore`, `deepslate_phasite_ore`, `plasmarite_ore`, `singulite_ore`, `subspace_geode_shell`, `subspace_resonance_nexus`, `energy_port`, `fluid_port`, `item_port`, `thermo_port` (tous sous `subspacefoundation:`).

- [x] **Step 1 : Loot.** `generate()` : `dropSelf(def.block().get())` pour chaque `PortDefinition` (le drop-soi-même avec `survives_explosion` est le résultat actuel).
- [x] **Step 2 : Tags.** `addTags` : `tag(BlockTags.MINEABLE_WITH_PICKAXE).add(...)` avec les 17 clés (`FoundationBlocks.X.getKey()`).
- [x] **Step 3 : Vérifier le compte.** Dans `FoundationBlockTagsProvider`, compter les 17 `add` et comparer avec `git show HEAD:subspace-foundation/src/main/resources/data/minecraft/tags/block/mineable/pickaxe.json` (17 valeurs). Expected : 17 des deux côtés.
- [x] **Step 4 : Enregistrer** les deux providers dans `gatherServerData`, supprimer les 5 JSON (`git rm`).
- [x] **Step 5 : Demander l'accord, puis lancer** `./gradlew :subspace-foundation:runServerData`. Expected : BUILD SUCCESSFUL ; `git status --short subspace-foundation/src/generated/server` liste 4 loot tables et `data/minecraft/tags/block/mineable/pickaxe.json`.
- [x] **Step 6 : Commit** `feat(foundation): generate port loot tables and pickaxe tag`.

### Task 4 : Recettes

**Files :**
- Create : `.../datagen/FoundationRecipeProvider.java` (étend `RecipeProvider`, classe interne `Runner` comme `StorageRecipeProvider`)
- Modify : `FoundationDataGen.java`
- Delete : `data/subspacefoundation/recipe/{energy,fluid,item,thermo}_port.json`

**Interfaces :**
- Consumes : `PortDefinition.ALL` (motif, ingrédient `C`).

- [x] **Step 1 : Implémenter `buildRecipes()`.** Pour chaque port : `shaped(RecipeCategory.MISC, block)` avec le motif et l'ingrédient du tableau de la Task 1, `A` / `F` fixes, `.unlockedBy("has_subspace_machine_frame", has(FoundationItems.SUBSPACE_MACHINE_FRAME.get()))`, `.save(output)`. Résultat : 1 exemplaire, comme aujourd'hui.
- [x] **Step 2 : Enregistrer** `FoundationRecipeProvider.Runner::new` dans `gatherServerData`, supprimer les 4 JSON.
- [x] **Step 3 : Demander l'accord, puis lancer** `./gradlew :subspace-foundation:runServerData`. Expected : BUILD SUCCESSFUL ; `git status` liste 4 recettes (et leurs advancements de déblocage, nouveauté voulue : c'est le comportement de Storage).
- [x] **Step 4 : Commit** `feat(foundation): generate port recipes`.

### Task 5 : Vérification croisée et documentation

**Files :**
- Modify : `STATUS.md`, `docs/superpowers/plans/2026-12-18-multiblock-relay-ports.md` (note sur la dérogation levée)

- [x] **Step 1 : Aucun chemin en double.** Run : `git ls-files subspace-foundation/src/main/resources | grep -E "(energy|fluid|item|thermo)_port|mineable/pickaxe"` ; Expected : aucune ligne.
- [x] **Step 2 : Compilation et tests.** Run : `./gradlew :subspace-foundation:compileJava :subspace-lib:test` ; Expected : BUILD SUCCESSFUL.
- [x] **Step 3 : Test en jeu (par l'utilisateur).** Le client charge sans erreur de modèle ; chaque port s'affiche, `_input` (côtés châssis, extrémités lumineuses) devient `_output` (inversé) à la bascule Shift + clé ; Thermo reste un cube violet ; les 4 ports se craftent comme avant ; chacun se casse à la pioche et se drop ; un bloc de la liste (par ex. `subspace_relay`) se casse toujours à la pioche.
- [x] **Step 4 : Documenter.** `STATUS.md` : décision datagen appliquée, périmètre (ports + tag pioche), ce qui reste à la main (lang, autres ressources de foundation), tests en jeu à faire. Note en tête de la Task « ressources » du plan multiblocs : dérogation levée par ce plan.
- [x] **Step 5 : Commit** `docs: record foundation ports datagen`.

---

## Auto-revue

- **Couverture de la spec :** modèles, blockstates, loot, recettes et tag pioche couverts (Tasks 2 à 4) ; la langue reste manuelle, écart assumé et listé en contraintes (à valider).
- **Cohérence des types :** `PortDefinition` (Task 1) est le seul contrat partagé ; les Tasks 2 à 4 n'utilisent que ses quatre champs.
- **Review Focus :** 1 → Task 5 step 1 ; 2 → Task 3 step 3 ; 3 → table Task 2 + Task 5 step 3 ; 4 → Task 1 step 1 ; 5 → Task 2 step 1 + Task 5 step 3.
- **Limite connue :** le contenu généré n'est pas relu (règle du `CLAUDE.md`) ; seuls les noms de fichiers, les runs et le test en jeu valident le résultat.
