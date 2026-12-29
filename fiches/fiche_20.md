# Fiche 20 : Interpréter et rapporter les résultats d'un modèle

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

Niveaux de source pour `marginaleffects` : SITE (documentation et pages du dépôt), JSS (manuscrit de l'article), BROUILLON (chapitres avant publication ; à vérifier avant de citer).
« Remarque (non tirée du livre) » signale un ajout qui ne vient pas de l'ouvrage cité ; voir `fiches/principes_analyse.md`.

**Sert à** : passer des coefficients à des quantités qu'un lecteur comprend, avec le paquet `marginaleffects`. Étape du workflow : analyse et rédaction.

## Pourquoi

Voir le principe 18. Pour un logit ou un probit, la quantité qui intéresse n'est pas dans le tableau des coefficients :

> "For instance, after fitting a probit model, analysts are often interested in the change in predicted probability associated with a change in treatment, but this statistical quantity is not given directly by the coefficients of the model." (JSS, p. 2)

Le rapport de cotes ne règle pas le problème :

> "Deuxièmement, puisque le rapport des cotes est une mesure des chances relatives, il ne communique pas toute l’information pertinente sur le changement absolu du risque." (Arel-Bundock 2021, p. 264)

## Les cinq questions à trancher pour chaque résultat (JSS, p. 5 ; texte au principe 16)

Quelle quantité ; pour quelles valeurs des prédicteurs ; résumé ou valeurs individuelles ; quelle mesure d'incertitude ; quel test.

## Trois quantités

> "Predictions are the outcomes predicted by a fitted model on a specified scale for a given combination of values of the predictor variables, such as their observed values, their means, or factor levels." (JSS, p. 6)

> "Comparisons are functions of two or more predictions. Examples of comparisons include contrasts, differences, risk ratios, odds, lift, etc." (JSS, p. 6)

> "A slope is the partial derivative of the regression equation with respect to a predictor of interest." (JSS, p. 7)

## Quelle fonction pour quelle question (tableau établi par le workflow, d'après la table 1 du JSS, p. 3)

| Question | Fonction | Version moyenne | Graphique |
| --- | --- | --- | --- |
| Que prédit le modèle pour tel profil ? | `predictions()` | `avg_predictions()` | `plot_predictions()` |
| De combien le résultat change-t-il quand X passe d'une valeur à une autre ? | `comparisons()` | `avg_comparisons()` | `plot_comparisons()` |
| Quelle est la pente par rapport à une variable continue ? | `slopes()` | `avg_slopes()` | `plot_slopes()` |
| Pour quels profils ? | `datagrid()` | | |
| Cet écart diffère-t-il d'une valeur de référence ? | `hypotheses()`, ou l'argument `hypothesis` | | |

Les versions `avg_` n'ajoutent rien de nouveau : "The avg_*() functions do not expose new functionality; their purpose is solely to save keystrokes and improve code readability." (JSS, p. 4)

## Décisions à consigner

- **Effet moyen ou effet à la moyenne.** Ce sont deux nombres différents :
  > "The former is an average of unit-level partial derivatives evaluated at each point in the empirical distribution of the data. The latter is the partial derivative of the outcome equation evaluated with all predictors are held at their means." (JSS, p. 4, note 2)
- **Condition de pertinence de l'effet moyen.**
  > "Pour que l’effet marginal moyen soit une quantité pertinente, il faut que les observations de l’échantillon soient représentatives de la population qui nous intéresse." (Arel-Bundock 2021, p. 261, note 10)
- **La moyenne peut masquer.**
  > "Average estimates are typically easier to interpret, and they are estimated with greater precision than individual-level quantities. The downside of reporting aggregated estimates is that they can mask interesting variation across the sample." (JSS, p. 8)
- **Différences plutôt que ratios, pour une moyenne.**
  > "Contrasts specified as differences between (average) predictions are collapsible; most other contrasts, including ratios and ratios of odds, are noncollapsible. Averages of noncollapsible comparisons rarely have useful interpretations." (JSS, p. 8)
- **Variable binaire** : comparer des probabilités prédites (Arel-Bundock 2021, p. 262).
- **Valeurs fixées par défaut.** "All the variables not mentioned explicitly in `datagrid()` are fixed to their mean or mode" (Site, Quick start). Ces valeurs doivent figurer dans la note du tableau ou de la figure.

## Incertitude

> "By default, marginaleffects uses the delta method to compute standard errors, t statistics, p values, s values, and confidence intervals. The delta method is a fast and flexible approach to uncertainty estimation. It often performs well in large samples." (JSS, p. 9)

Erreurs robustes ou groupées : l'argument `vcov`, le même dans toutes les fonctions (JSS, p. 9). Autres méthodes : `inferences()`, que la documentation marque comme expérimentale ; fixer la version du paquet.

## Tests

L'hypothèse nulle par défaut est zéro, ce qui n'a pas toujours de sens :

> "Note that the default null hypothesis is always zero, which may not be appropriate in this case. Users can posit a different null using the hypothesis argument." (JSS, p. 12)

Pour soutenir qu'un effet est négligeable, le test d'équivalence :

> "The equivalence argument implements the Two One-Sided Tests (TOST) procedure, a method designed to establish statistical equivalence or to show that a meaningful difference does not exist (Lakens, Scheel, and Isager 2018)." (JSS, p. 9)

La marge d'équivalence vient de la connaissance du domaine, pas de la statistique (Brouillon, chapitre sur les tests ; à vérifier dans le livre publié). La fixer dans le devis, avant l'analyse : cette précaution est un ajout du workflow.

## Interactions

Lecture des coefficients d'un modèle avec interaction (Arel-Bundock 2021, p. 271) :

> "βx mesure la force de l’association entre X et Y lorsque M est égale à 0."

> "βxm mesure l’effet de modération de la variable M sur la relation entre X et Y."

Un effet moyen proche de zéro peut cacher des effets opposés :

> "For example, if the effect of a treatment is heterogeneous, the average slope computed across a grid might be close to 0 even if all unit-level slopes are large, because the positive and negative estimates cancel out." (JSS, p. 8)

Les interactions d'ordre élevé se justifient mal : "Dans la plupart des cas, la gymnastique intellectuelle nécessaire pour justifier de tels modèles est olympienne." (Arel-Bundock 2021, p. 277)

## Pièges (à vérifier sur la version installée du paquet)

- **Logit et moyenne des prédictions.**
  > "When the model is a GLM and the type argument is left unspecified, the predictions() function makes predictions on the link scale, and then backtransforms the results using the inverse link function. Calling avg_predictions(m) is thus equivalent to plogis(mean(predict(m,type=\"link\")))." (JSS, p. 14, note 6)
  Pour une moyenne de probabilités prédites, préciser `type = "response"`.
- **Variables catégorielles.** "Slopes and elasticities can only be calculated for continuous numeric variables. The slopes() functions will automatically revert to comparisons() for binary or categorical variables." (Site, documentation de `slopes`). Le libellé du tableau doit suivre.
- **Données modifiées après l'ajustement.**
  > "To avoid this, keep the original data object unchanged between model fitting and `marginaleffects` calls. If you must change it, use a new object name, refit the model, or pass an explicit dataset via `newdata`/`modeldata` when possible." (Site, FAQ)
- **Vocabulaire.** "On this website and in this package, we reserve the expression \"marginal effect\" to mean a \"slope\" or \"partial derivative\"." (Site, Quick start). Définir le terme dans l'article.

## Tableaux

Les sorties suivent les conventions de `broom` et se branchent sur `modelsummary` (JSS, p. 25).

## Langage causal

Une comparaison calculée par le paquet n'est causale que si le devis le permet :

> "When certain assumptions are met (Hernán and Robins 2020; Imbens and Rubin 2015), a comparison can help answer counterfactual queries" (JSS, p. 6)

## Écart entre les deux sources

Le livre de 2021 utilise les paquets `margins` et `prediction` ; marginaleffects, du même auteur, est plus récent. Proposition du workflow : marginaleffects par défaut pour le workflow ; ce choix reste à confirmer.

## Terminé quand

Pour chaque résultat rapporté, les cinq questions ont une réponse écrite ; aucun coefficient de logit ou d'interaction n'est commenté brut ; chaque estimation a son intervalle ; les valeurs auxquelles les autres variables sont fixées sont indiquées.

## Références

- Arel-Bundock, Vincent, Noah Greifer et Andrew Heiss. 2024. « How to Interpret Statistical Models Using marginaleffects for R and Python ». *Journal of Statistical Software* 111 (9). Pagination citée : manuscrit avant mise en page, à revérifier dans la version publiée. (JSS.)
- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Les Presses de l'Université de Montréal. ISBN 978-2-7606-4321-5.
- Brouillon de chapitres du livre *Model to Meaning* (Chapman and Hall/CRC, 2025) avant publication ; commit `e5c5132` (2024-10-19). Le texte publié peut différer. (BROUILLON.)
- Documentation de `marginaleffects`, https://marginaleffects.com/ ; dépôt vincentarelbundock/marginaleffects, commit `f4d573b` (2026-12-25). (SITE.)
