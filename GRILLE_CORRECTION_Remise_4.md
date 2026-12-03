# Grille de correction : exercice de synthèse du cours

**Patrons de conception : une journée complète à la bibliothèque**
Pondération : 15 % de la note finale du cours.

### Description de la tâche
Cet exercice vous plonge dans un projet qui existe déjà, comme à votre arrivée dans une nouvelle entreprise. On vous remet une partie du code : un programme principal, un utilitaire de chargement et les données. Vous devez écrire tout le reste, sans toucher à ce qu'on vous a remis. Vous pouvez utiliser le PDF du cours sur les patrons de conception ainsi que les exceptions afin de vous aider.

**Fichiers fournis (à ne jamais modifier)** :
- `main.cpp` : une journée complète à la bibliothèque, en six phases. Il vérifie lui-même chaque situation et affiche `[OK]` ou `[ECHEC]` ;
- `Public/Loading/CsvLoader.h` et `Private/Loading/CsvLoader.cpp` : la lecture des fichiers CSV ;
- `books.csv` et `members.csv` : les données, lignes valides **et** invalides ;
- `library_attendu.log` : le journal que votre programme doit produire, à l'identique.
- `CMakeLists.txt`

`main.cpp` et `CsvLoader` existent en **deux versions** : pointeurs bruts ou pointeurs intelligents. Choisissez-en une et tenez-vous-y d'un bout à l'autre du projet.

**Lire avant d'écrire.** Les `#include` et les appels des fichiers fournis imposent les noms de vos fichiers, de vos classes, de vos méthodes et de leurs paramètres. Le journal attendu impose le texte exact de chaque ligne journalisée. Avant d'écrire une ligne de code, lisez ces fichiers et comprenez pourquoi chaque chose s'y trouve : c'est le cœur de l'exercice.

**Attention** : certaines diapositives ne comprennent pas les éléments évalués, et plusieurs ne montrent qu'un exemple sur plusieurs. Leur utilisation telle quelle, sans modification, sera pénalisée dans la note finale.

`Les acquis des cours 3 et 4 restent exigés : à la fin du programme, la console doit afficher 0 livre et 0 membre vivants, sans fuite ni double libération. Book reste abstraite, ses trois types et les deux types de membres gardent chacun leurs propres règles.`

**Les six patrons.** Le projet doit mettre en œuvre les six patrons vus au cours :
- **Factory Method** : une fabrique par type de livre et de membre, réunies dans des registres génériques. `CsvLoader` ne connaît aucune classe concrète.
- **Observer** : un membre dont l'emprunt est refusé est inscrit sur la liste d'attente du livre, puis prévenu à son retour.
- **Singleton** : un journal unique, `LibraryLogger`, qui numérote chaque ligne ; les états de livre sont eux aussi des Singletons.
- **State** : chaque état d'un livre est une classe. L'interface d'état est pure : un état répond par l'état suivant, ou refuse ; c'est le livre qui fait la transition et la journalise.
- **Strategy** : trois critères de tri interchangeables (titre, auteur, état) que `Library` utilise sans les posséder.
- **Command** : chaque emprunt et chaque retour est un objet. Chaque membre possède son panier : ajouter, retirer, valider, emprunter maintenant et défaire une commande déjà validée.

**L'historique du panier.** Le panier garde ses commandes en attente **et** l'historique des ordres validés. Défaire un ordre défait toutes ses opérations, de la dernière à la première. Si un autre membre a pris le livre entre-temps, l'annulation échoue, et le membre est mis en attente s'il souhaite être prévenu.

**Des données validées.** Une ligne invalide des fichiers CSV ne crée jamais d'objet et n'arrête jamais le programme : elle est journalisée `[IGNORE]`. Un fichier absent est journalisé `[ERREUR]`. Aucune exception ne doit s'échapper : une conversion de nombre qui peut lever une exception doit être protégée, ou remplacée par une vérification.

**Chaque classe explique ses propres résultats.** Toute méthode qui réussit ou échoue écrit dans le paramètre `output` ce qui s'est passé. `main.cpp` affiche ce texte, mais ne l'écrit jamais lui-même.

**La propriété.** Chaque objet a un seul propriétaire clairement identifié, et une classe n'inclut l'en-tête d'une autre que si elle en hérite ou la contient ; sinon, une déclaration anticipée suffit.

**La qualité du code.** La qualité générale de votre C++ est évaluée dans son ensemble.

`Piège à anticiper : le journal doit être identique au caractère près, y compris le nom des états (le nom de leur classe), l'ordre des lignes et leur numérotation. Un [RETOUR] doit être journalisé AVANT les [NOTIFICATION] qu'il provoque.`

### Résultat de l'exécution du .exe
Le journal attendu complet vous est fourni (`library_attendu.log`, 156 lignes). Dans la console, chaque ligne du journal est suivie du résultat de la vérification correspondante, avec le texte que **votre** méthode a écrit dans `output`. Voici le début de la phase 3 et la fin de l'exécution :

`=== Phase 3 - Matinee : emprunts (Command, State, Observer) ===`\
`[47] [ETAT] Dune : AvailableState -> CheckedOutState`\
`[48] [EMPRUNT] Marie Tremblay -> Dune`\
`  [OK] [EMPRUNT] Marie Tremblay -> Dune`\
`[49] [REFUS] Marie Tremblay -> Dune (deja emprunte par ce membre)`\
`  [OK] [REFUS] Marie Tremblay -> Dune (deja emprunte par ce membre)`\
`[50] [REFUS] Hugo Lambert -> Dune (CheckedOutState, en attente)`\
`  [OK] [REFUS] Hugo Lambert -> Dune (CheckedOutState, en attente)`\
`...`\
`[55] [EMPRUNT] Hugo Lambert -> Fondation`\
`  [OK] [EMPRUNT] Hugo Lambert -> Fondation`\
`[56] [EMPRUNT] Lea Gagnon -> Fondation`\
`  [OK] [EMPRUNT] Lea Gagnon -> Fondation`\
`[57] [REFUS] Hugo Lambert -> Fondation (deja emprunte par ce membre)`\
`  [OK] [REFUS] Hugo Lambert -> Fondation (deja emprunte par ce membre)`\
`  [OK] Fondation est disponible`\
`...`\
\
`=== Verification de l'equilibre ===`\
`Livres vivants : 0`\
`Membres vivants : 0`\
\
`Verifications reussies : 102 / 102`

Les lignes numérotées doivent être identiques à `library_attendu.log`. Les textes qui suivent `[OK]` sans aller au journal (par exemple `Fondation est disponible`) sont libres dans leur formulation, mais doivent expliquer le résultat.

### Structure du dossier de remise
Il sera important de fournir un exécutable (.exe). Aucun autre format ne sera accepté et toutes les sections nécessitant l'exécution du programme se verront attribuer la note de 0.
Vous pouvez utiliser CMake afin de produire un build .exe depuis un système d'exploitation autre que Windows.
Tous les en-têtes attendus sont listés ci-dessous. Ceux que `main.cpp` ou `CsvLoader` incluent ne peuvent pas changer de nom ; les autres reprennent les noms de la solution de référence. Les fichiers `.cpp` ne sont pas listés : à vous de déterminer lesquels sont nécessaires.
```text
Project
├── build.exe
├── CMakeLists.txt                   (fourni)
├── main.cpp                         (fourni)
├── books.csv                        (fourni)
├── members.csv                      (fourni)
├── library_attendu.log              (fourni)
└── Public
    ├── Books
    │   ├── Book.h
    │   ├── PhysicalBook.h
    │   ├── EBook.h
    │   └── AudioBook.h
    ├── Members
    │   ├── Member.h
    │   ├── Student.h
    │   └── Teacher.h
    ├── Interfaces
    │   ├── IDisplayable.h
    │   ├── IFactory.h
    │   ├── IBookObserver.h
    │   ├── IBookState.h
    │   ├── ISortStrategy.h
    │   └── ICommand.h
    ├── Factories
    │   ├── FactoryRegistry.h
    │   ├── BookFactoryRegistry.h
    │   ├── MemberFactoryRegistry.h
    │   ├── PhysicalBookFactory.h
    │   ├── EBookFactory.h
    │   ├── AudioBookFactory.h
    │   ├── StudentFactory.h
    │   └── TeacherFactory.h
    ├── States
    │   ├── AvailableState.h
    │   ├── CheckedOutState.h
    │   ├── ReservedState.h
    │   └── DamagedState.h
    ├── Strategies
    │   ├── SortByTitle.h
    │   ├── SortByAuthor.h
    │   └── SortByState.h
    ├── Commands
    │   ├── Cart.h
    │   ├── BorrowCommand.h
    │   └── ReturnCommand.h
    ├── Loading
    │   └── CsvLoader.h              (fourni)
    ├── Catalog.h
    ├── Library.h
    └── LibraryLogger.h
```
Un template s'écrit entièrement dans le `.h` (`Catalog<T>`, `FactoryRegistry<T>`, et votre interface de fabrique `IFactory<T>`) : vous pourriez ne pas avoir de `.cpp` pour chaques `.h`. Vous devez pouvoir l'expliquer.

---

## A. Structure, lecture du code fourni et compilation (10 points)

| Critère | Points |
|---|---|
| **Le projet compile avec les fichiers fournis tels quels** : noms de fichiers, de classes, de méthodes et de paramètres déduits de `main.cpp` et de `CsvLoader` | 4 |
| Séparation `.h` / `.cpp`, un fichier par classe (les templates et les interfaces n'ont pas de `.cpp`) | 2 |
| Inclusions qui respectent la propriété : un `.h` n'inclut que ce dont il hérite ou qu'il contient, sinon une déclaration anticipée | 2 |
| CMake valide (il copie aussi les fichiers CSV à côté de l'exécutable) et compilation propre, sans avertissement | 2 |

---

## B. Les six patrons de conception (38 points)

| Critère | Points |
|---|---|
| **Factory Method** : une interface de fabrique générique, une fabrique concrète par type de livre et de membre (5), un registre générique propriétaire de ses fabriques, deux registres concrets ; aucun `if` / `else` sur le type dans le chargement | 6 |
| **Observer** : une interface d'observateur implémentée par `Member` ; une liste d'attente par livre dans `Library` ; inscription au refus seulement quand elle a un sens (livre sorti, pas déjà chez ce membre, limite non atteinte, membre qui veut être prévenu), une seule fois ; chaque inscrit est prévenu une fois, puis retiré ; désinscription possible | 6 |
| **Singleton** : `LibraryLogger` avec constructeur privé, copie interdite et point d'accès statique ; numérotation unique de toutes les lignes ; les états sont des Singletons partagés par tous les livres | 4 |
| **State** : une interface d'état **pure** (uniquement des méthodes virtuelles pures) ; quatre états qui respectent le tableau des transitions ; un état répond par l'état suivant ou refuse, sans modifier le livre ; le livre applique la transition et écrit `[ETAT]` à un seul endroit ; les règles propres à un type (dernière licence d'un livre audio, prêts illimités d'un livre numérique) restent dans ce type | 8 |
| **Strategy** : une interface de critère, trois critères (titre, auteur, état) ; `Library` garde la stratégie choisie sans la posséder ; sans stratégie, aucun tri ; | 5 |
| **Command** : une interface de commande (exécuter, défaire, décrire, membre concerné), deux commandes concrètes ; un panier par membre, créé et détruit avec lui ; ajout, retrait, validation, emprunt immédiat ; refus de la commande d'un autre membre ; **historique des ordres validés**, défaits de la dernière opération à la première ; une annulation impossible met le membre en attente s'il souhaite être prévenu | 9 |

---

## C. Données validées et robustesse (10 points)

| Critère | Points |
|---|---|
| **Chaque ligne invalide des deux CSV est journalisée `[IGNORE]` et ne crée aucun objet** : type inconnu, champ manquant ou vide, nombre invalide, nul, négatif ou trop long, état ou préférence inconnus | 4 |
| Un fichier absent est journalisé `[ERREUR]` et le programme continue | 2 |
| Aucune exception ne s'échappe : conversions protégées ou vérifiées | 2 |
| **Chaque méthode qui réussit ou échoue écrit son explication dans `output`** ; aucun texte de résultat n'est écrit par `main.cpp` | 2 |

---

## D. Mémoire et propriété (10 points)

| Critère | Points |
|---|---|
| Pointeurs bruts **ou** intelligents, choisis une fois et appliqués de façon cohérente dans tout le projet | 2 |
| **Propriété claire** : `Library` possède ses catalogues, `Catalog<T>` ses éléments, `Member` son panier, le panier ses commandes, le registre ses fabriques ; ce qui ne possède pas (emprunts d'un membre, listes d'attente, stratégie, état courant) ne libère jamais | 4 |
| **0 livre et 0 membre vivants à la fin**, aucune fuite ni double libération, quelle que soit l'approche retenue | 4 |

---

## E. Exécution (15 points)

| Critère | Points |
|---|---|
| **`Verifications reussies : 102 / 102`** | 7 |
| **`library.log` identique à `library_attendu.log`**, ligne par ligne et au caractère près | 8 |

---

## F. Qualité du code C++ (15 points)

| Critère | Points |
|---|---|
| Qualité générale du code C++, appréciée dans son ensemble | 15 |

À titre indicatif seulement : noms clairs, références constantes plutôt que copies, absence de copier-coller, absence de code inutilisé, soin et rigueur, démarche réfléchie.

---

## Pénalités

| Motif | Pénalité |
|---|---|
| Programme qui plante à l'exécution | Les sections nécessitant l'exécution sont notées 0 |
| Fichier fourni modifié (`main.cpp`, `CsvLoader`, CSV ou journal attendu), même d'un seul caractère | Section E notée 0 |

---
