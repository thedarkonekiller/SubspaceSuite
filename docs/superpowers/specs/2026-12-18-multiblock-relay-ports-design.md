# Multiblocs : clic relayé et ports typés — Design

Branche : `dev/26.2` uniquement (MC 26.2, NeoForge 26.2.0.95). Le report sur `dev/26.1` et `dev/1.21.1` se fera plus tard, hors périmètre.

## Contexte et pourquoi
- **Resonance Nexus** (foundation) et **Print Matrix** (print) : le contrôleur est au centre d'un cube 3×3×3. Ses 6 faces sont couvertes (ou en air obligatoire au-dessus pour la Matrix et le Reactor). On ne peut donc ni cliquer dessus, ni l'atteindre avec la clé, ni le brancher.
- **Print Matrix** : impossible à alimenter en RF, parce que `PrintCapabilityBridge` n'enregistre Energy/Fluid/Item que sur le BE contrôleur, qu'aucun câble n'atteint.
- Plus généralement, devoir viser le contrôleur est pénible. L'utilisateur veut le comportement d'Immersive Engineering : cliquer **n'importe quel bloc** d'une structure formée ouvre le GUI, et les échanges passent par des **ports dédiés**.

## Multiblocs concernés (tous, sur 26.2)
| Multibloc | Module | Capabilities du contrôleur aujourd'hui | Config de faces |
| :--- | :--- | :--- | :--- |
| Subspace Resonance Nexus | foundation | Energy (formé) | non |
| Subspace Print Matrix | print | Energy, Fluid, Item (catalyseur in / sortie out), formé | `SideIoConfig` |
| Living Singularity Reactor | power | Energy, Fluid, Item (catalyseur), `subspacelib:heat`, formé | `SideIoConfig` |
| Quantum Archive | storage | Item, Fluid, Energy (toujours exposées, liables non formée) | non |
| Quantum Routing Nexus | logistics | Energy | non |

## Goals
1. **Clic relayé.** Tout bloc membre d'une structure **formée** relaie `useItemOn`/`useWithoutItem` vers le bloc contrôleur, ce qui ouvre le même GUI ou déclenche la même action que le clic direct.
2. **Clé sur un membre.**
   - Clic droit sans Shift sur un membre lié : `tryAssembleWithWrench` du contrôleur (reformation).
   - Sur un membre non lié : recherche d'un `IMultiblockController` à portée de Chebyshev 2 dont la structure contient ce bloc, puis tentative d'assemblage. Cela permet de former le Nexus et la Matrix sans atteindre le contrôleur.
   - Les fonctions de lien de la clé (sélection d'un `ILinkTarget`) traitent un membre lié comme son contrôleur.
3. **Quatre ports typés**, enregistrés dans foundation : **Energy Port**, **Fluid Port**, **Item Port** et **Thermo Port** (`subspacelib:heat`). Seuls les ports exposent les capabilities du contrôleur. Les autres membres n'exposent rien.
4. **Mode entrée/sortie** sur les ports Energy, Fluid et Item. Shift + clic droit à la clé fait basculer le mode, avec un message à l'écran. Le Thermo Port n'a pas de mode.
5. **Mécanisme commun dans subspace-lib**, à côté de `IMultiblockController` / `MultiblockAssemblyHelper` : BE membre léger, BE port, logique de relais, liaison et déliaison.
6. **Nettoyage.** Quand une structure se déforme ou qu'un membre ou le contrôleur est cassé, tous les liens sont effacés et les ports cessent d'exposer quoi que ce soit.

## Non-goals / anti-goals
- **Pas de capabilities sur les membres ordinaires** : c'est le choix explicite de l'utilisateur (option C plutôt que « tous les blocs »).
- **Pas de port universel** : quatre ports typés.
- **Pas d'interface graphique de port** : le mode se règle uniquement à la clé.
- **Pas de générateur de chaleur dans cette tâche.** Le récepteur de chaleur qui produira du RF (générateur thermoélectrique ou turbine) fera l'objet d'un brainstorming séparé. Le Thermo Port est livré ici, et son débouché actuel reste les Thermo Conduits et le pont Mekanism.
- **Anti-goal : boucle sur soi-même.** Un contrôleur ne doit jamais pousser de l'énergie ou des items dans ses propres ports (sinon la sortie de la Matrix serait réinjectée dans son catalyseur, ou le Reactor s'alimenterait lui-même).
- **Pas de compatibilité avec des mondes existants** : la suite est en développement, sans installation à préserver (confirmé par l'utilisateur). Les anciennes poussées hors ports et `SideIoConfig` de la Matrix et du Reactor sont supprimés sans migration.
- Pas de protection contre les boucles **indirectes** créées par le joueur (deux ports d'une même structure reliés par ses propres conduits). Bloquer ces boucles demanderait d'identifier l'origine des transferts jusque dans le code des conduits de logistics. *Choix de l'assistant.*
- Pas de report sur les autres branches dans cette tâche.

## Contraintes constatées
- Les membres sont des `Block` simples (`registerSimpleBlock`) **partagés** entre structures et utilisés ailleurs, en déco ou en stockage. C'est le cas de `SUBSPACE_ALLOY_BLOCK`, `SUBSPACE_MACHINE_FRAME`, `HYPER_MACHINE_FRAME` et `SUBSPACE_CONDUIT_CORE` (foundation). Les membres dédiés sont `REACTOR_CASING` et `STABILIZER_COIL` (power), `ROUTING_CASING` et `ROUTING_CORE` (logistics), et `ArchiveCasingBlock` (storage, classe déjà dédiée). Ces blocs deviennent des `EntityBlock`, ce qui touche tous les exemplaires posés.
- Tous les modules dépendent de foundation, qui embarque lib (`jarJar`). subspace-lib est un `@Mod` (`subspacelib`).
- `IMultiblockCinematic.getAssemblyOffsets()` liste déjà les offsets de chaque structure. Toutes les structures sont des 3×3×3 et le contrôleur est à portée de Chebyshev 2 de chaque membre (`ArchivePattern.REACH = 2`).
- Pas de `SimpleChannel` ni de `LazyOptional` : `BlockCapability` uniquement, plus la nouvelle API transfer de 26.2 (`ResourceHandler`, `EnergyHandler`).

## Approches envisagées
- **A. Tous les membres exposent les capabilities** (une face `dir` applique la config de faces `dir`). Zéro asset, mais les conduits se connectent partout. Rejetée par l'utilisateur.
- **B. Positions existantes désignées comme ports** (sans nouveau bloc). Lisible pour le code, mais arbitraire pour le joueur. Non retenue.
- **C. Blocs port dédiés** (style IE/Mekanism). **Retenue.** C'est l'option qui donne le plus de contrôle au joueur, au prix de nouveaux blocs, recettes et modèles, et de motifs de structure modifiés.
- Variante de C : **port universel** contre **ports typés**. **Ports typés retenus** par l'utilisateur, pour voir tout de suite le rôle de chaque port. Un Thermo Port s'ajoute ensuite à la demande de l'utilisateur, pour récupérer la chaleur du Reactor.
- Sens des échanges : correspondance avec la config de faces du contrôleur (première version), ou **mode propre au port, basculé à la clé**. **Mode du port retenu** par l'utilisateur.
- Stockage du lien membre → contrôleur : **BE léger** (non tickant, ne stocke que `controllerPos`) plutôt que blockstate + recherche. Une recherche serait ambiguë entre deux structures voisines qui partagent des positions. Choix de l'assistant, validé par l'utilisateur.

## Décisions (validées par l'utilisateur)
1. **Option C, quatre ports typés** (Energy / Fluid / Item / Thermo), enregistrés dans foundation, logique de base dans lib.
2. **Clic relayé sur tous les membres** d'une structure formée, ports compris. Clé sur un membre : voir Goal 2.
3. **Positions autorisées pour un port** : les **centres de face** de la structure. Chaque contrôleur déclare sa liste :
   - Resonance Nexus, Print Matrix, Reactor : les 4 cardinaux du milieu `(±1,0,0)`, `(0,0,±1)` et le dessous `(0,-1,0)`.
   - Quantum Archive : les 5 centres de face du cube autres que la face du contrôleur (avant).
   - Routing Nexus : les 4 cardinaux du milieu seulement. Le Routing Core du dessous reste obligatoire.
   - À une position autorisée, le motif accepte **soit le bloc d'origine, soit un port d'un type accepté par cette structure**. Le nombre de ports n'est pas limité au-delà des positions autorisées.
   - **Types de port acceptés** (déclarés par chaque contrôleur ; un port d'un autre type empêche la formation) :

     | Structure | Energy | Fluid | Item | Thermo |
     | :--- | :---: | :---: | :---: | :---: |
     | Resonance Nexus | oui | | | |
     | Print Matrix | oui | oui | oui | |
     | Living Singularity Reactor | oui | oui | oui | oui |
     | Quantum Archive | oui | oui | oui | |
     | Routing Nexus | oui | | | |
4. **Sens des échanges : mode du port** (Energy, Fluid, Item).
   - Le mode est `INPUT` ou `OUTPUT`, stocké en propriété de blockstate (un modèle par mode). Défaut : `INPUT`, le mode à la pose.
   - Shift + clic droit à la clé sur un port bascule le mode et affiche un message (`message.subspacefoundation.port.mode`). Cette action a priorité sur le relais de clé vers le contrôleur et ne déforme pas la structure.
   - `INPUT` : le port n'accepte que l'insertion (extraction refusée).
   - `OUTPUT` : le port n'autorise que l'extraction (insertion refusée), et le contrôleur pousse activement à travers lui (voir « Poussées automatiques »).
   - Côté Matrix, l'Item Port en `INPUT` insère dans les slots catalyseur et l'Item Port en `OUTPUT` extrait des slots de sortie. C'est la séparation de `SidedMachineItemView`, réutilisée. Les autres capabilities suivent la même règle, appliquée au handler du contrôleur.
   - **Le mode remplace la config de faces.** `SideIoConfig` est **supprimé** de la Matrix et du Reactor (champ, sauvegarde, `IConfigurableSideMachine`, panneau du GUI). Les faces du contrôleur sont enfermées, il ne servirait plus à rien. Les capabilities directes du contrôleur ne restent que pour `side == null` (accès sans fil du Subspace Relay). Elles restent inchangées pour l'Archive, dont le contrôleur est sur une face accessible.
   - **Thermo Port** : pas de mode, il relaie le handler de chaleur dans les deux sens, puisque la chaleur va toujours du chaud vers le froid. Accepté **uniquement sur le Reactor**, la seule structure qui produit de la chaleur.
5. **Bouton Auto-output** dans le GUI du contrôleur.
   - Allumé : le contrôleur pousse activement à travers ses ports `OUTPUT`. Éteint : ces ports restent passifs (extraction possible, aucune poussée).
   - Présent dans les GUI de la **Print Matrix**, du **Reactor** et de l'**Archive**. Par défaut : allumé pour la Matrix et le Reactor, éteint pour l'Archive.
   - Le **Resonance Nexus** n'a pas de GUI : comme générateur, il pousse toujours à travers ses Energy Ports `OUTPUT`. Le **Routing Nexus** ne fait que consommer, donc il n'a ni bouton ni poussée.
   - Côté technique : état sauvegardé dans le BE, synchronisé au menu (`ContainerData` ou équivalent), bascule envoyée par un `CustomPacketPayload` (lib a déjà le modèle `SideConfigPayload`, réutilisable ou généralisable).
6. **Assets.** Les modèles réutilisent des textures existantes, une par type de port, pour les distinguer, en attendant les vraies textures de l'utilisateur. Modèles, blockstates, loot tables (le port se drop lui-même), recettes, tags (pioche) et langue passent par le **datagen**.

## Comportement détaillé
- **Liaison.** Quand l'assemblage réussit et à chaque validation périodique réussie, le contrôleur écrit sa position dans le BE de chaque membre et de chaque port (idempotent, ce qui répare aussi un lien perdu).
- **Partage interdit** (décision de l'utilisateur). Un bloc (membre ou port) n'appartient qu'à une seule structure, et le BE membre ne stocke qu'un seul `controllerPos`.
  - **À l'assemblage à la clé** : si un bloc est déjà lié à **un autre** contrôleur formé (lien valide : le contrôleur existe, est formé et sa structure contient ce bloc), l'assemblage échoue avec un message dédié (`message.<mod>.<multibloc>.shared` ou une clé commune de lib).
  - **À la revalidation périodique** : la même règle s'applique, et la structure fautive se déforme.
  - **Lien périmé** : un lien vers un contrôleur absent, non formé, ou dont la structure ne contient plus ce bloc compte comme libre et est écrasé.
- **Déformation.** Quand la validation échoue ou que le contrôleur est cassé, le contrôleur efface `controllerPos` de tous les membres qui pointent vers lui. Les ports invalident leurs capabilities (`level.invalidateCapabilities(pos)`) pour que les caches des conduits se mettent à jour. Quand un membre ou un port est retiré, la revalidation du contrôleur lié est demandée tout de suite, sans attendre le tick périodique.
- **Exposition par les ports.** Un port n'expose sa capability que s'il est lié **et** que son contrôleur est formé. Les capabilities directes du contrôleur restent enregistrées comme aujourd'hui (accès sans fil `side == null` du Subspace Relay, liaison du Storage Controller à l'Archive non formée).
- **Poussées automatiques.**
  - Les poussées actuelles hors ports sont **supprimées** : Reactor (voisins de la base), Resonance Nexus (voisins du Conduit Core du haut et de la base), Matrix (sorties vers ses 6 voisins).
  - Toute sortie active passe **à travers les ports `OUTPUT` du type correspondant**, vers le voisin extérieur du port (dans la direction centre du cube → port), si Auto-output est allumé : énergie pour le Reactor et le Resonance Nexus, items de sortie pour la Matrix, items et fluides stockés pour l'Archive (son énergie sert à l'entretien : un Energy Port `OUTPUT` sur l'Archive n'expose rien).
  - Une poussée ne vise jamais une position de sa propre structure.
- **Chaleur du Reactor** (`subspacelib:heat`) : relayée par le **Thermo Port**.
- **Archive.** `ArchivePattern` reste indépendant du `Level` et testé unitairement. Il apprend qu'un centre de face peut aussi être un port, et ses tests existants doivent continuer de passer.
- **Cinématique.** Les ports font partie des offsets d'assemblage, comme le bloc qu'ils remplacent.

## Petits choix de l'assistant
- **Faces exposées.** Un port expose sa capability (filtrée par son mode) sur toutes ses faces, et aussi pour `side == null`.
- **Clic relayé avec un item en main.** Même comportement que sur le contrôleur. Le membre délègue `useItemOn` au bloc contrôleur, avec la position du contrôleur et le hit d'origine.
- **Clé sur un membre non lié, plusieurs contrôleurs candidats.** On prend le plus proche dont la structure contient le bloc.

## Laissé au constructeur
- Découpage exact des classes lib : interface membre, BE membre, BE port, helper de liaison ou de relais. Façon de rendre les blocs simples existants « membres » : sous-classe lib ou interface.
- Enregistrement des `BlockEntityType` : un type par module, ou un type foundation étendu via `BlockEntityTypeAddBlocksEvent` s'il existe en 26.2.0.95.
- Hook de retrait adapté à l'API 26.2 (`affectNeighborsAfterRemoval`, `setRemoved`, etc.).
- Ingrédients des recettes de ports : à rapprocher de l'existant, par exemple Machine Frame + Redstone / Bucket / Chest / composant thermo existant.
- Textures existantes réutilisées par type de port et par mode (entrée et sortie distinguables).
- Montée des versions des modules touchés, mise à jour de `STATUS.md`. Compilation `compileJava` (et tests existants storage et logistics) des seuls modules touchés, sans `build` complet ni `runClient`. Commit local, **pas de push**.
