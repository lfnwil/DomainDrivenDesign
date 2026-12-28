# 3. Ubiquitous language

Les termes ci-dessous sont ceux des échanges avec le métier **et** ceux du modèle. La colonne « Nom dans le modèle » donne le nom exact employé dans le diagramme UML : personne n'a de traduction à faire entre les deux.

## Carnet olfactif (core domain)

| Terme | Définition | Nom dans le modèle |
|---|---|---|
| **Fiche parfum** | Page du carnet consacrée à un parfum. Elle appartient à l'amateur : ce n'est pas une description officielle. | `FicheParfum` |
| **Essai** | Moment où l'amateur sent un parfum, sur un support donné. Une fiche en compte autant que de rencontres avec le parfum. | `Essai` |
| **Consigner un essai** | Ajouter un essai à la fiche, sans toucher aux précédents. | `consignerEssai()` |
| **Corriger un essai** | Préciser le dernier essai. Ce n'est pas un nouvel essai. | `corrigerDernierEssai()` |
| **Support de test** | Ce sur quoi le parfum est senti : peau, mouillette, échantillon, décant, flacon, autre. | `SupportDeTest` |
| **Impression** | Ce que l'amateur retient d'un essai : note globale, sillage, tenue, évolution. | `Impression` |
| **Note globale** | Appréciation personnelle, de 0 à 10. | `NoteGlobale` |
| **Sillage** | Trace que le parfum laisse autour de soi, de discret à très puissant. | `Sillage` |
| **Tenue** | Durée pendant laquelle le parfum reste perceptible, de faible à très longue. | `Tenue` |
| **Évolution** | Récit d'un essai en trois temps : ouverture, après 30 minutes, fond. | `Evolution` |
| **Pyramide olfactive** | Répartition des notes olfactives en tête, cœur et fond. Certaines notes restent libres, sans étage connu. | `PyramideOlfactive` |
| **Statut** | Où en est l'amateur avec ce parfum : à tester, testé, à retester, possédé, achat prévu, décevant, trop cher. Un seul à la fois. | `Statut` |
| **Coup de cœur** | Marque d'attachement, indépendante du statut et de la note. | `coupDeCoeur` |
| **Offre** | Prix et contenance relevés dans une boutique, d'où se déduit le prix aux 100 ml. | `Offre`, `prixAu100ml` |
| **Parfum acquis** | Fait : l'amateur possède désormais le parfum. | `ParfumAcquis` |
| **Maison** | Marque qui édite le parfum. Le Carnet n'en garde que la référence. | `maisonId` |

## Profil olfactif (core domain)

| Terme | Définition | Nom dans le modèle |
|---|---|---|
| **Profil olfactif** | Portrait des goûts de l'amateur, déduit de ses essais. Il se calcule et ne se saisit jamais. | `ProfilOlfactif` |
| **Parfum essayé** | Parfum dont la fiche contient au moins un essai. Les autres ne disent rien des goûts. | `parfumsEssayes` |
| **Famille préférée** | Famille olfactive bien placée parmi les parfums essayés et non décevants. | `famillesPreferees` |
| **Note dominante** | Note *olfactive* la plus présente parmi ces mêmes parfums. | `notesDominantes` |
| **Score** | Poids d'une famille ou d'une note : 1 par parfum, 2 si c'est un coup de cœur. | `score` |
| **Mieux notés** | Les cinq parfums dont la *note globale* est la plus haute. | `mieuxNotes` |

## Wishlist (supporting), pour mémoire

| Terme | Définition | Nom dans le modèle |
|---|---|---|
| **Envie** | Souhait d'acheter un parfum que l'on ne possède pas. | `Envie` |
| **Priorité** | Urgence de l'envie : basse, moyenne, haute. | `Priorite` |

## Les mots pièges

| Mot | Sens possibles | Règle adoptée |
|---|---|---|
| **Note** | 1. appréciation sur 10 ; 2. ingrédient perçu (vanille, musc) ; 3. texte libre de l'amateur | Toujours préciser : *note globale*, *note olfactive*, *notes personnelles* |
| **Fond** | 1. étage de la pyramide ; 2. dernier temps de l'évolution | Le premier décrit la composition, le second ce que l'amateur a ressenti |
| **Parfum** | 1. le jus ; 2. la fiche ; 3. une concentration | On dit *fiche parfum* pour l'objet du carnet |
| **Avis** | 1. impression personnelle ; 2. critique publiée pour d'autres | On dit *impression*. Les avis publics sont hors du périmètre MVP |
| **Testé** | 1. le statut de la fiche ; 2. ce sur quoi on a testé | *Statut « testé »* d'un côté, *support de test* de l'autre |
| **Achat prévu / Envie** | Un statut du Carnet et un objet de la Wishlist, très proches | Question ouverte (hot spot) |
