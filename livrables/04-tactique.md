# 4. Concevoir le domaine

Le modèle traduit les règles découvertes pendant l'exploration en briques tactiques. Il ne dépend d'aucun choix technique : ni base de données, ni framework, ni format d'échange.

## Entities du core domain

| Entity | Identité | Ce qui change dans le temps |
|---|---|---|
| **FicheParfum** (aggregate root) | `id`, attribué une seule fois | Nom, statut, essais, coup de cœur, offre, pyramide |
| **Essai** (enfant) | `numero`, valable au sein de sa fiche | Date, support, impression, tant que c'est le dernier |

**Pourquoi l'essai est une entity.** Deux essais sur peau notés 9 restent deux moments distincts. On doit pouvoir corriger l'un sans toucher à l'autre.

**Pourquoi la fiche est la racine.** Consigner un essai peut changer le statut, et certains statuts exigent un essai. Seule la fiche voit les deux. Elle ne donne donc à lire que des copies de ses essais : pour en modifier un, il faut passer par elle.

## Value objects du core domain

Tous sont immuables et comparés par valeur : pour en changer un, on le remplace.

| Value object | Contenu | Règle garantie dès la création |
|---|---|---|
| **NoteGlobale** | Un nombre | Entre 0 et 10 |
| **Sillage** | Un libellé | Parmi 5 valeurs |
| **Tenue** | Un libellé | Parmi 4 valeurs |
| **SupportDeTest** | Un libellé | Parmi 6 valeurs |
| **Statut** | Un libellé | Parmi 7 valeurs ; sait s'il suppose un essai |
| **Evolution** | Ouverture, après 30 min, fond | Aucune, texte libre |
| **Impression** | Note, sillage, tenue, évolution | Composée de value objects valides ; sait si elle est vide |
| **PyramideOlfactive** | Tête, cœur, fond, notes libres | Sans doublon ; la liste complète contient toujours les trois étages |
| **Offre** | Prix, contenance, boutique, lien | Prix positif ou nul, contenance positive ; prix aux 100 ml calculé |

**Pourquoi l'offre est un value object.** Si le prix change, ce n'est pas la même offre qui évolue : on en relève une autre, qui remplace la première.

## Invariants de l'agrégat FicheParfum

| Invariant | Moment où il est garanti | Règle d'origine |
|---|---|---|
| Une fiche a toujours un nom (« Parfum sans nom » par défaut) | Création, renommage | Cadrage MVP |
| « Testé », « à retester », « décevant » supposent au moins un essai | Création, changement de statut | US1-R4 |
| Un parfum essayé n'est plus « à tester » | Changement de statut, consignation d'un essai | US1-R4 |
| Un essai n'est jamais vide | Consignation et correction d'un essai | US1-R3 |
| Un nouvel essai n'efface pas les précédents | Consignation d'un essai | US1-R5 |

Exemple, la règle US1-R4. Quand l'amateur consigne un essai, la fiche :

1. ajoute l'essai à la suite des précédents, avec le numéro suivant ;
2. passe à « testé » si elle n'avait pas de statut, ou si elle était « à tester » ou « à retester » ;
3. garde son statut dans tous les autres cas, par exemple « possédé ».

## Autres briques tactiques

| Brique | Dans le modèle | Rôle |
|---|---|---|
| Factory method | `FicheParfum.creer`, `Envie.formuler` | Appliquent les règles de naissance : nom par défaut, premier essai éventuel, refus d'une envie pour un parfum possédé. L'objet créé vérifie quand même ses propres invariants. |
| Domain service | `CalculateurDeProfil` | Sans état. Le profil porte sur plusieurs fiches, il n'appartient donc à aucune. |
| Domain event | `ParfumAcquis` | Publié après l'enregistrement de la fiche. La Wishlist réagit. |
| Repository | `FicheParfumRepository`, `EnvieRepository` | Un par agrégat. Chacun retrouve et enregistre son agrégat en entier. |

`ParfumAcquis` est le seul évènement qui franchit une frontière. Les autres évènements de l'Event Storming (essai consigné, envie formulée...) restent internes à leur contexte.

## Diagramme UML (bonus)

**Diagramme** : Diagramme de classes du domaine, [page 18 du PDF](../Dossier-DDD-Scentsopedia.pdf#page=18).

## Ce que le modèle permet à l'amateur

| Fonctionnalité | Brique qui la porte |
|---|---|
| Créer une fiche en quelques secondes, même sans connaître le nom du parfum | `FicheParfum.creer` |
| Garder l'historique de tous ses essais et comparer mouillette et peau | `FicheParfum` et ses `Essai` |
| Corriger son dernier essai sans perdre les précédents | `corrigerDernierEssai` |
| Compléter un étage de la pyramide sans effacer les autres notes | `PyramideOlfactive` |
| Comparer les prix, quelle que soit la taille du flacon | `Offre` |
| Donner une priorité à chaque envie | `Envie`, `Priorite` |
| Voir un parfum acheté quitter seul la wishlist | `ParfumAcquis` |
| Découvrir ses familles préférées, ses notes dominantes et ses parfums les mieux notés | `CalculateurDeProfil` |

## Points de vigilance

- **Cohérence entre la fiche et l'envie.** Ce sont deux agrégats, donc deux transactions. L'envie quitte la wishlist juste après l'acquisition, pas au même instant.
- **Une seule offre par fiche.** Suivre plusieurs boutiques demanderait une collection d'offres datées.
- **Un seul amateur par carnet.** Partager un carnet ferait apparaître un nouveau contexte, celui des comptes.
