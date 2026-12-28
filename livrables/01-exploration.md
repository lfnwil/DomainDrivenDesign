# 1. Explorer et modéliser le domaine métier

Scénario : *du premier essai en boutique à l'achat*.

## Domain Storytelling

**Diagramme** : Domain Storytelling du scénario, [page 2 du PDF](../Dossier-DDD-Scentsopedia.pdf#page=2).

1. Le **conseiller** fait sentir un parfum à l'amateur.
2. L'**amateur** crée une fiche parfum.
3. L'amateur consigne un premier essai, sur mouillette, dans la fiche.
4. L'amateur consigne un second essai, sur peau, dans la fiche.
5. L'amateur marque un coup de cœur sur la fiche.
6. L'amateur formule une envie de priorité haute dans la wishlist.
7. L'amateur achète le flacon auprès du conseiller.
8. L'amateur déclare le statut « possédé » sur la fiche.
9. L'amateur consulte son profil olfactif.

**Ce que l'histoire révèle.** On sent souvent un parfum plusieurs fois, dans des conditions différentes. Une fiche qui ne garderait qu'une note et un support perdrait la première impression au second essai. L'*essai* est donc un concept à part entière, et la fiche en conserve l'historique.

## Example Mapping

Deux petites user stories, issues des étapes 3-4 et 6 à 8 de l'histoire.

### US1 : consigner un essai

**Diagramme** : Example Mapping de l'US1, [page 4 du PDF](../Dossier-DDD-Scentsopedia.pdf#page=4).

Exemples clés au format Given / When / Then :

```gherkin
# US1-R1-E2
Given la fiche de Tubéreuse Astrale contient un essai noté 9
When je consigne un essai noté 11
Then l'essai est refusé
And la fiche contient toujours un seul essai

# US1-R4-E1
Given la fiche est « à retester » après un essai sur mouillette
When je consigne un essai sur peau
Then la fiche passe à « testé »

# US1-R5-E1
Given la fiche contient un essai sur mouillette noté 8
When je consigne un essai sur peau noté 9
Then la fiche contient deux essais
And elle affiche la note 9
```

### US2 : suivre une envie

**Diagramme** : Example Mapping de l'US2, [page 6 du PDF](../Dossier-DDD-Scentsopedia.pdf#page=6).

```gherkin
# US2-R1-E2
Given Oud Satin Mood est « possédé »
When je veux l'ajouter à ma wishlist
Then l'envie est refusée

# US2-R3-E1
Given Tubéreuse Astrale est dans ma wishlist en priorité haute
When je déclare que je la possède
Then son envie quitte la wishlist

# US2-R4-E1
Given Tubéreuse Astrale coûte 200 € pour 50 ml
When je consulte sa fiche
Then le prix affiché est de 400 € aux 100 ml
```

## Event Storming

**Diagramme** : Event Storming du scénario, [page 8 du PDF](../Dossier-DDD-Scentsopedia.pdf#page=8).

La démarche suit les cinq étapes du cours :

1. **Évènements en vrac** : parfum senti, fiche parfum créée, essai consigné, coup de cœur marqué, envie formulée, flacon acheté, parfum acquis, envie retirée.
2. **Ordre chronologique** : la lecture de gauche à droite.
3. **Commandes et acteurs** : l'amateur décide presque tout. Une seule commande n'a pas d'acteur, « Retirer l'envie » : c'est une policy qui la déclenche.
4. **Read models, policies, hot spots** : voir les lignes correspondantes du tableau.
5. **Frontières** : les cadres de couleur, repris dans [02-strategie.md](02-strategie.md).

**Le point le plus instructif** est la policy « dès qu'un parfum est acquis, retirer son envie ». Elle relie deux contextes, et elle est facile à oublier : sans elle, un parfum déjà acheté resterait dans la wishlist.
