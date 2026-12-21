# Checklist des tests en jeu — SubspaceSuite

Version testée : 26.2 / 26.1.2 / 1.21.1 (cocher une colonne par version : `[ ]` = à faire, `[x]` = OK, `[!]` = KO, noter le détail dans « Notes »).
Pour chaque KO : copier `logs/latest.log` (ou le crash report) et la manip exacte.

## 0. Préparation

| Élément | 26.2 | 26.1.2 | 1.21.1 |
| :--- | :--- | :--- | :--- |
| NeoForge | 26.2.0.95 | 26.1.2.130 | 21.1.268 |
| JEI | 30.48.0.244 | 29.54.0.123 | (voir `gradle.properties`) |
| EMI | 2.0.0+26.2 | 2.0.0+26.1.2 | (voir `gradle.properties`) |
| AE2 | 26.2.1-alpha | 26.1.15-beta | 19.2.20 |
| GuideME | 26.2.2-alpha | 26.1.17-beta | 21.1.22 |

- [ ] Jars reconstruits depuis le dernier commit de la branche (voir « Versions des jars »), anciens jars supprimés du dossier `mods/`.
- [ ] **Nouveau monde** (worldgen et datagen changés), mode créatif, commandes activées.
- [ ] Mods installés : les 5 jars Subspace (Lib est embarqué dans Foundation), JEI **et** EMI (deux sessions séparées), AE2, GuideME.
- [ ] Au lancement : aucun crash, aucune erreur de modèle/texture dans le log (`Missing model`, `Unable to load model`, `Failed to load recipe`).

Jars attendus (un par module) : `subspacefoundation`, `subspaceprint`, `subspacepower`, `subspacelogistics`, `subspacestorage`.

## 1. Foundation (datagen lang / tags / loot / recettes / worldgen)

| # | Test | 26.2 | 26.1 | 1.21 |
| :--- | :--- | :---: | :---: | :---: |
| 1.1 | Langue EN puis FR : noms des blocs, items, fluides, messages de la clé, GUI. Aucune clé brute (`block.subspacefoundation.…`). | [ ] | [ ] | [ ] |
| 1.2 | Casser chaque machine / minerai à la pioche en bois (rien ne drop) puis en fer (drop correct) : liquéfieurs, relay, cadres, noyau de conduit, bloc d'alliage, minerais, coquille de géode, Nexus. | [ ] | [ ] | [ ] |
| 1.3 | Minerais : Fortune augmente le drop, Silk Touch donne le bloc. | [ ] | [ ] | [ ] |
| 1.4 | Recettes (voir JEI/EMI) : lingots, nuggets, blocs d'alliage, cadres, Liquéfieur, Relay, Nexus, Wrench, augments ; four et haut-fourneau sur les minerais. Le livre de recettes débloque les recettes au craft d'un ingrédient. | [ ] | [ ] | [ ] |
| 1.5 | Worldgen : explorer 3 dimensions, trouver Phasite (Overworld), Plasmarite, Singulite et les géodes. | [ ] | [ ] | [ ] |
| 1.6 | Fluides : placer chaque fluide, animation visible, seau récupérable, pas de texture violette/noire. | [ ] | [ ] | [ ] |
| 1.7 | Liquéfieurs (Subspace et Quantum) : mettre minerai + énergie, un fluide sort ; Speed Coil et Matter Catalyst effectifs ; sortie pleine = arrêt propre. | [ ] | [ ] | [ ] |
| 1.8 | Subspace Relay : lier deux machines à la clé, transfert d'énergie. | [ ] | [ ] | [ ] |

## 2. Multiblocs : ports typés, clic relayé, Auto-output

À faire sur chacun des multiblocs : Resonance Nexus (Foundation), Print Matrix (Print), Reactor (Power), Routing Nexus (Logistics), Quantum Archive (Storage).

| # | Test | 26.2 | 26.1 | 1.21 |
| :--- | :--- | :---: | :---: | :---: |
| 2.1 | **Nexus** : former la structure en cliquant à la clé un bloc **extérieur** (pas le contrôleur) : cinématique, structure formée. | [ ] | [ ] | [ ] |
| 2.2 | Clic droit **à main vide** sur un membre de la Matrix (cadre, noyau) : le GUI du contrôleur s'ouvre. | [ ] | [ ] | [ ] |
| 2.3 | Poser les 4 ports (Energy, Fluid, Item, Thermo) : modèle correct, `_input` (côtés châssis, extrémités lumineuses) ; **Shift + clé** → `_output` (inversé), message « mode » affiché ; Thermo reste un cube violet. | [ ] | [ ] | [ ] |
| 2.4 | Craft des 4 ports (recette identique à avant) ; chacun se casse à la pioche et drop. | [ ] | [ ] | [ ] |
| 2.5 | **Matrix alimentée** par un Energy Port en `INPUT`, câble posé **avant** la formation, puis après : elle charge. | [ ] | [ ] | [ ] |
| 2.6 | **Item Port en `OUTPUT`** : les sorties sortent seulement si **Auto-output** (bouton à droite du GUI) est actif ; coupé = rien ne sort ; tooltip du bouton correct. Idem fluides (Archive, Reactor). | [ ] | [ ] | [ ] |
| 2.7 | **Reactor** : Thermo Port relié à un Thermo Conduit, la chaleur est échangée ; Energy Port `OUTPUT` sort l'énergie. | [ ] | [ ] | [ ] |
| 2.8 | Port `INPUT` : impossible d'en extraire ; port `OUTPUT` : impossible d'y insérer (essayer avec une trémie / un conduit). | [ ] | [ ] | [ ] |
| 2.9 | **Deux Nexus qui partagent un coin** : le second refuse avec le message « appartient déjà à un autre multibloc ». | [ ] | [ ] | [ ] |
| 2.10 | **Casser un port** : le câble se déconnecte, la structure se déforme (non formée). | [ ] | [ ] | [ ] |
| 2.11 | **Casser le contrôleur** (Matrix avec items en sortie) : les ports se délient, aucun item n'est extractible par un port après la casse ; les items tombent au sol. | [ ] | [ ] | [ ] |
| 2.12 | **Archive** : ports sur les 5 centres de faces autorisés ; un port sur une arête ou un coin est refusé ; contenu intact après déformation / reformation. | [ ] | [ ] | [ ] |
| 2.13 | Quitter / recharger le monde avec les structures formées : tout reste formé, états de ports et Auto-output conservés. | [ ] | [ ] | [ ] |
| 2.14 | Ancien monde (si disponible) : une Matrix / un Reactor formé avant la mise à jour s'ouvre sans erreur (`SideIoConfig` retiré). | [ ] | [ ] | [ ] |

## 3. Print

| # | Test | 26.2 | 26.1 | 1.21 |
| :--- | :--- | :---: | :---: | :---: |
| 3.1 | Projecteur (Subspace / Quantum) : modes In-World et Buffer, lentilles des 4 niveaux, recette d'impression. | [ ] | [ ] | [ ] |
| 3.2 | **Print Pattern Card avec couleur d'hologramme à 8 chiffres ARGB, alpha ≥ 0x80** (ex. `0xCC00FF88`) : l'hologramme prend la bonne couleur (et non cyan). Corrigé dans cette version. | [ ] | [ ] | [ ] |
| 3.3 | Print Matrix : GUI, liste de recettes paginée, impression terminée, sorties par Item Port. | [ ] | [ ] | [ ] |
| 3.4 | Wireless Laser Harvester : récolte, drops. | [ ] | [ ] | [ ] |
| 3.5 | Print Pattern Card utilisée sur un **membre** de la Matrix : le contrôleur la reçoit. | [ ] | [ ] | [ ] |

## 4. Power

| # | Test | 26.2 | 26.1 | 1.21 |
| :--- | :--- | :---: | :---: | :---: |
| 4.1 | Fluid Dynamo : carburant → RF/t. | [ ] | [ ] | [ ] |
| 4.2 | Quantum Energy Cell : charge / décharge, rendu du cœur 3D. | [ ] | [ ] | [ ] |
| 4.3 | **Reactor, chaleur ≈ 0 %** : à froid avec carburant, le liquide de refroidissement n'est **pas** consommé (corrigé). | [ ] | [ ] | [ ] |
| 4.4 | **Reactor, rendement** : maximum à froid, décroît linéairement jusqu'à 0 à 100 % de chaleur. | [ ] | [ ] | [ ] |
| 4.5 | **SCRAM** : 0 RF/t pendant le SCRAM, la production reprend au retour sous le seuil. Pause (redstone) et sortie pleine : pas de consommation de coolant. | [ ] | [ ] | [ ] |
| 4.6 | Catalyseur Overdrive, 5 coolants, 11 carburants : effets cohérents avec `docs/players/subspacepower-guide.md`. | [ ] | [ ] | [ ] |

## 5. Logistics

| # | Test | 26.2 | 26.1 | 1.21 |
| :--- | :--- | :---: | :---: | :---: |
| 5.1 | Conduits Energy / Fluid / Item / Redstone (3 tiers) : connexions, géométrie, manchons de jonction, flèches 3D I/O, canaux insert/extract indépendants. | [ ] | [ ] | [ ] |
| 5.2 | **Shift + clic droit avec la clé** : retire le conduit ciblé (pas le bloc voisin). | [ ] | [ ] | [ ] |
| 5.3 | **Lot d'Item Conduit (1.2.2)** : source avec plusieurs slots du même item (ex. 3 slots de 20) : un lot ne prend jamais plus qu'**un** slot source ; débit par tier et augments (Stack, Throughput) respectés. | [ ] | [ ] | [ ] |
| 5.4 | Priorités : un conduit à priorité haute sert avant ; à priorité égale, round-robin. | [ ] | [ ] | [ ] |
| 5.5 | Thermo Conduit : transfert de chaleur entre deux machines (Reactor via Thermo Port). | [ ] | [ ] | [ ] |
| 5.6 | Quantum Link Nodes : lien à la clé, transfert sans conduit. | [ ] | [ ] | [ ] |
| 5.7 | Routing Nexus (3×3×3) : formation, ports énergie, portée illimitée et inter-dimensions. | [ ] | [ ] | [ ] |
| 5.8 | Conduit ME (AE2) : connexion à un réseau, accès à un Drive / interface. | [ ] | [ ] | [ ] |
| 5.9 | Absence de crash sans AE2 / RS / Mekanism installés (mods optionnels). | [ ] | [ ] | [ ] |
| 5.10 | 1.21.1 seulement : conduits Refined Storage et Gas (Mekanism), pont Mekanism `IHeatHandler`. | — | — | [ ] |

## 6. Storage

| # | Test | 26.2 | 26.1 | 1.21 |
| :--- | :--- | :---: | :---: | :---: |
| 6.1 | **Tiroirs** (item 1×1, 1×2, 2×2, fluide, compactant) : textures de face présentes, rotation selon la pose, stockage, retrait, Shift-clic. | [ ] | [ ] | [ ] |
| 6.2 | **Icône de verrou** (cadenas) : verrouiller un tiroir → l'icône s'affiche, **sans crash au chargement des ressources** (corrigé). Recharger les ressources (F3 + T) : toujours OK. | [ ] | [ ] | [ ] |
| 6.3 | Améliorations : multiplicateurs ×4 à ×64, Downgrade, 5 améliorations utilitaires. | [ ] | [ ] | [ ] |
| 6.4 | Tiroir Quantum : liaison par fréquence, contenu partagé ; casser le tiroir conserve la liaison. | [ ] | [ ] | [ ] |
| 6.5 | Storage Controller : liaison à la clé (Configuration Tool), agrégation des tiroirs liés. | [ ] | [ ] | [ ] |
| 6.6 | Quantum Archive : formation, 64 types d'items / 16 fluides, coût RF d'entretien, impossible à casser s'il n'est pas vide, explosion sans duplication. | [ ] | [ ] | [ ] |
| 6.7 | Pas de perte / duplication d'items dans les tiroirs avec trémie, conduit et port. | [ ] | [ ] | [ ] |

## 7. Intégrations et transversal

| # | Test | 26.2 | 26.1 | 1.21 |
| :--- | :--- | :---: | :---: | :---: |
| 7.1 | JEI : catégories Liquefying et Printing, recettes affichées, transfert de recette. | [ ] | [ ] | [ ] |
| 7.2 | EMI (session séparée) : mêmes catégories. | [ ] | [ ] | [ ] |
| 7.3 | **GuideME** : touche **[G]** sur un item de chaque module ouvre son guide (5 modules) ; sans GuideME installé, aucun crash. | [ ] | [ ] | [ ] |
| 7.4 | Écran de config / fichiers de config générés, valeurs par défaut cohérentes. | [ ] | [ ] | [ ] |
| 7.5 | Multijoueur (serveur dédié + 1 client) : formation d'un multibloc, bouton Auto-output, ports ; pas d'erreur de réseau (protocole lib « 3 »). | [ ] | [ ] | [ ] |
| 7.6 | Serveur dédié seul : démarre sans classe client (`@OnlyIn` retiré en 26.x), génération du monde OK. | [ ] | [ ] | [ ] |
| 7.7 | Performance : 50+ conduits et plusieurs multiblocs actifs, pas de chute de TPS visible (`/forge tps` ou F3). | [ ] | [ ] | [ ] |

## 8. Notes

| # | Version | Observation / log |
| :--- | :--- | :--- |
|  |  |  |
