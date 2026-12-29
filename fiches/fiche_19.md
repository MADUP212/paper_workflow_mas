# Fiche 19 : Estimer, tester et vérifier un modèle

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

Niveaux de source pour `marginaleffects` : SITE (documentation et pages du dépôt), JSS (manuscrit de l'article), BROUILLON (chapitres avant publication ; à vérifier avant de citer).
« Remarque (non tirée du livre) » signale un ajout qui ne vient pas de l'ouvrage cité ; voir `fiches/principes_analyse.md`.

**Sert à** : mener l'estimation et les vérifications de base d'une régression. Étape du workflow : analyse.

## Avant d'estimer : regarder les données

> "plusieurs auteurs ont montré que toute analyse descriptive ou causale devrait débuter par une inspection visuelle des données." (Arel-Bundock 2021, p. 19)

Chercher les codes de valeurs manquantes déguisés, comme -99 (p. 20). Séparer exploration et test :

> "Lorsque l’analyse exploratoire suscite une nouvelle hypothèse, il faudra généralement tester cette hypothèse dans une banque de données différente." (Arel-Bundock 2021, p. 20, note 1)

## Le test d'hypothèse nulle en huit étapes (liste de l'auteur, p. 74-75)

> "1. Choisir une hypothèse nulle que nous allons tenter de rejeter. 2. Choisir un seuil de signification statistique au-dessous duquel nous sommes prêts à rejeter l’hypothèse nulle. 3. Tirer un échantillon aléatoire."

> "4. Estimer une statistique dans l’échantillon. 5. Calculer l’erreur type de cette statistique. 6. Combiner l’estimé, l’hypothèse nulle et l’erreur type pour calculer la statistique t. 7. Calculer la valeur p, soit la probabilité d’obtenir une statistique t au moins aussi extrême que la nôtre si l’hypothèse nulle était vraie. 8. Comparer la valeur p au seuil de signification statistique choisi à l’étape 1 pour décider si nous rejetons l’hypothèse nulle."

Le livre renvoie à « l'étape 1 » pour le seuil, alors que sa propre liste le fixe à l'étape 2.

- Test bilatéral par défaut (p. 71, note 8).
- Formulation correcte : "La valeur p permet de mesurer à quel point les données observées sont compatibles avec l’hypothèse nulle." (p. 71)
- Rapporter des intervalles : "En général, l’analyste rejette une hypothèse nulle si celle-ci se situe hors de l’intervalle de confiance." (p. 72)
- Ne pas reprendre la formulation de l'intervalle de confiance de la p. 73, qui contient une coquille probable.

## Lire un coefficient

Gabarit de phrase : "est associée à", pas « cause » (p. 82). Juger la taille en contexte :

> "L’importance ou la magnitude d’un coefficient doit toujours être jugée en se référant à ces éléments contextuels." (Arel-Bundock 2021, p. 83)

Condition pour une lecture causale : "Il est généralement impossible de tirer des conclusions causales d’un modèle de régression, à moins que X soit indépendant de ε." (p. 84). Cette condition ne se vérifie pas avec les résidus estimés (p. 84, note 5).

## Quand les erreurs types sont grandes (liste de l'auteur)

> "L’incertitude est plus grande lorsque : 1. L’échantillon est petit (n). 2. Le modèle fait de grandes erreurs de prédiction (σε). 3. La variable explicative contient peu de variation, et donc peu d’information (σX)." (Arel-Bundock 2021, p. 85)

La multicollinéarité agit comme un petit échantillon (p. 93).

## Choisir les erreurs types

Les erreurs types classiques supposent des erreurs de même variance et non corrélées entre elles (p. 103-104). Sinon :

> "Les erreurs robustes Huber-White tiennent compte de motifs arbitraires d’hétéroscédasticité; la procédure HAC produit des erreurs types consistantes en présence d’hétéroscédasticité et d’autocorrélation; et les erreurs en « clusters » permettent aux erreurs d’être corrélées au sein de groupes spécifiés par l’analyste" (Arel-Bundock 2021, p. 104, note 17)

Paquets nommés par l'auteur : `sandwich` et `estimatr` (p. 104).

## Observations influentes

> "On dit qu’une observation est « influente » si exclure cette observation de la banque de données a un effet important sur le coefficient de régression estimé par notre modèle." (Arel-Bundock 2021, p. 105)

Visualiser d'abord (p. 105) ; mesures : DFBETA, DFFITS, D de Cook (p. 106) ; puis réestimer sans les cas influents. Attention à l'influence conjointe :

> "Il est intéressant de noter qu’omettre plusieurs observations peut avoir une influence beaucoup plus importante que l’influence individuelle de chacune des observations." (Arel-Bundock 2021, p. 107, note 21)

## Types de variables (Arel-Bundock 2021, p. 96-100)

- Variable dépendante binaire dans un modèle linéaire : le coefficient se lit en points de pourcentage (p. 96). Le modèle de probabilité linéaire est courant, avec deux désavantages (p. 251).
- Variable catégorielle : une indicatrice par catégorie, sauf une ; nommer la catégorie de référence (p. 98).
- Comparer des variables d'échelles différentes : normaliser de 0 à 1 ou en écarts types (p. 100).

## Choisir le modèle selon la variable dépendante

> "Par exemple, les variables binaires peuvent être analysées à l’aide d’un GLM probit; [...] les variables ordinales peuvent être analysées à l’aide d’un modèle probit ou logit ordinal; les variables nominales peuvent être analysées à l’aide d’un modèle multinomial probit ou logit; les variables de durée avec censure peuvent être analysées à l’aide d’un modèle de survie comme la régression de Cox; et les variables censurées peuvent être analysées à l’aide d’un modèle Tobit." (Arel-Bundock 2021, p. 267)

Garder une régression linéaire reste défendable :

> "Finalement, même si la relation qui intéresse le chercheur n’est pas fondamentalement linéaire, les coefficients estimés par le modèle de régression par les moindres carrés s’interprètent tout de même comme une approximation linéaire de cette relation (Angrist et Pischke, 2008)." (Arel-Bundock 2021, p. 250)

## Transformations logarithmiques (Arel-Bundock 2021, p. 112)

Les règles de lecture Lin-Log, Log-Lin et Log-Log valent pour de très petits changements (note 25).

## Ajustement

Le R² augmente dès qu'on ajoute des variables (p. 103) ; un bon ajustement dans l'échantillon ne garantit pas de bonnes prédictions ailleurs (p. 103).

## Risques à mentionner dans les limites

Erreurs de type 1 et 2 (p. 75), de magnitude et de signe (p. 76, note 13).

## Terminé quand

Les données ont été regardées ; le type d'erreurs types est choisi et justifié ; les observations influentes ont été cherchées ; chaque résultat est rapporté avec sa taille, son intervalle et sa lecture en contexte.

## Références

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Les Presses de l'Université de Montréal. ISBN 978-2-7606-4321-5.
