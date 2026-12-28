# 2. Découper les frontières du métier

Même scénario : *du premier essai en boutique à l'achat*.

## Bounded contexts

Les frontières viennent de deux indices : les mots qui changent de sens, et les moments où l'histoire passe d'une préoccupation à une autre.

| Bounded context | Question à laquelle il répond | Ce qu'il possède | Sous-domaine |
|---|---|---|---|
| **Carnet olfactif** | Qu'ai-je senti, et qu'en ai-je pensé ? | Fiche parfum, essais, impressions, statut, coup de cœur, offre relevée | Core |
| **Profil olfactif** | Qu'est-ce que j'aime ? | Familles préférées, notes dominantes, parfums les mieux notés | Core |
| **Wishlist** | Que vais-je acheter, et dans quel ordre ? | Envies et priorités | Supporting |
| **Catalogue** | Comment s'appellent les maisons et les notes ? | Liste des maisons et des notes olfactives | Supporting |
| **Médias** | Où est rangée la photo du flacon ? | Images | Generic |

Un même parfum traverse ces contextes sans y être la même chose :

- dans le **Carnet**, c'est une fiche qui s'enrichit à chaque essai ;
- dans la **Wishlist**, c'est une envie, réduite à une référence de fiche et une priorité ;
- dans le **Profil**, c'est un indice parmi d'autres sur les goûts de l'amateur.

La boutique et le conseiller restent hors du système : le cadrage exclut l'achat dans l'application. Le compte utilisateur est lui aussi hors MVP. Ce serait un second sous-domaine générique.

## Context distillation

**Diagramme** : Context distillation, [page 10 du PDF](../Dossier-DDD-Scentsopedia.pdf#page=10).

| Contexte | Pourquoi ce classement | Conséquence sur la conception |
|---|---|---|
| Carnet olfactif | C'est la promesse du produit et la plus forte densité de règles. | Agrégat riche, invariants, des exemples pour chaque règle |
| Profil olfactif | Peu de carnets savent dire à quelqu'un ce qu'il aime. Le modèle est encore simple, mais c'est lui qui évoluera le plus. | Domain service isolé, facile à faire évoluer |
| Wishlist | Utile, mais toutes les boutiques en ont une. | Petit agrégat, une règle et une policy |
| Catalogue | Nécessaire pour nommer les choses, sans valeur propre. | Simple liste à tenir à jour, sans modélisation poussée |
| Médias | Stocker une image est un problème déjà résolu. | Garder l'adresse de l'image suffit ; un service du marché fera le reste |

## Context Mapping

**Diagramme** : Context Map, [page 12 du PDF](../Dossier-DDD-Scentsopedia.pdf#page=12).

| Amont (U) | Aval (D) | Relation | Pourquoi | Ce qui passe la frontière |
|---|---|---|---|---|
| Catalogue | Carnet | Customer / Supplier | Le Carnet a besoin de références, et le Catalogue s'adapte à ce besoin en créant les noms inconnus. | Un nom à l'aller, une référence de maison ou de note au retour |
| Carnet | Wishlist | Published Language | La Wishlist ne lit pas l'intérieur d'une fiche. Elle apprend qu'un parfum est possédé par un fait publié. | L'évènement `ParfumAcquis`, avec la référence de la fiche |
| Carnet | Profil | Conformist | Même équipe et même vocabulaire : traduire coûterait sans rien protéger. | La `FicheParfum` telle quelle, en lecture seule |
| Carnet | Application mobile | Open Host Service et Published Language | L'application dépend d'un contrat stable, pas du modèle interne. | Fiches, wishlist et profil, dans un format publié |
| Médias | Carnet | Anticorruption Layer (à venir) | Un futur fournisseur d'images ne doit pas imposer son modèle au Carnet. | Seulement l'adresse de la photo |

**Un couplage assumé.** Au moment de formuler une envie, la Wishlist demande aussi au Carnet si le parfum est déjà possédé. C'est la seule question qu'elle lui pose.
