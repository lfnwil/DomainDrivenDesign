# Dossier DDD : Scentsopedia

**William Lafon, M1 Fullstack**

Projet fil rouge du cours Domain Driven Design (Bordeaux Ynov Campus, 2026/2027).

**Domaine choisi** : le carnet olfactif personnel. Un amateur de parfums y consigne ce qu'il sent, suit ce qu'il désire et comprend peu à peu ses goûts.

**Scénario suivi dans tout le dossier** : *du premier essai en boutique à l'achat*. L'amateur sent Tubéreuse Astrale sur mouillette, la reteste sur peau, en fait un coup de cœur, l'ajoute à sa wishlist, l'achète, puis consulte son profil.

## Où trouver chaque livrable

**Le dossier complet, avec tous les diagrammes, est dans [Dossier-DDD-Scentsopedia.pdf](Dossier-DDD-Scentsopedia.pdf).** Les fichiers ci-dessous en reprennent le texte.

| Compétence évaluée | Livrable | Fichier |
|---|---|---|
| Explorer et modéliser le domaine (5) | Domain Storytelling, Example Mapping (2 petites US), Event Storming | [01-exploration.md](livrables/01-exploration.md) |
| Découper les frontières (5) | Bounded contexts, context distillation, context mapping | [02-strategie.md](livrables/02-strategie.md) |
| Traduire le langage métier (5) | Ubiquitous language des deux contextes core | [03-ubiquitous-language.md](livrables/03-ubiquitous-language.md) |
| Concevoir le code (5) | Entities et value objects du core, avec leurs invariants | [04-tactique.md](livrables/04-tactique.md) |
| Bonus (1) | Diagramme UML complet | [04-tactique.md](livrables/04-tactique.md#diagramme-uml-bonus) |

## Ce qui reste une hypothèse

Le modèle part du cadrage MVP de Scentsopedia. Celui-ci fixe les listes de valeurs (sillage, tenue, support, statut, priorité) et le calcul du prix aux 100 ml. Les règles suivantes n'y figurent pas : ce sont des choix de modélisation, à confirmer avec des utilisateurs.

- Un parfum possédé ne peut pas être dans la wishlist.
- Une envie sans priorité explicite est de priorité moyenne.
- Un essai précise au moins un support ou une impression.
- Les statuts « testé », « à retester » et « décevant » supposent un essai.
- La fiche affiche l'impression du dernier essai, pas une moyenne.
- Dans le profil, un coup de cœur compte double et un parfum décevant ne compte pas.
