# Principes de l'analyse (13 à 19)

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

Version du 28 décembre 2026. Suite de `fiches/principes.md` (principes 1 à 12) et de `fiches/fiche_01.md` à `fiches/fiche_15.md`.

## Sources de ce document

- **Arel-Bundock (2021)** : Vincent Arel-Bundock, *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*, Presses de l'Université de Montréal. Les pages sont les pages imprimées (page PDF + 2). Citations en français, retrouvées par script à la page indiquée ; le script ignore les espaces, car l'extraction du PDF colle certains mots.
- **marginaleffects**, en trois niveaux qu'il ne faut pas confondre :
  - **JSS** : Arel-Bundock, Greifer et Heiss (2024), « How to Interpret Statistical Models Using marginaleffects for R and Python », *Journal of Statistical Software* 111(9). Les pages citées sont celles du manuscrit avant mise en page, pas celles de l'article publié.
  - **Site** : documentation de marginaleffects.com (sources du dépôt, décembre 2026).
  - **Brouillon** : chapitres du livre *Model to Meaning* avant publication (octobre 2024). Le texte publié peut différer : à vérifier sur marginaleffects.com ou dans le livre avant de citer.
- **KKV** : King, Keohane et Verba (1994), déjà utilisé dans `fiches/principes.md` ; cité ici seulement pour signaler ce qu'Arel-Bundock ajoute.

Les phrases en français hors citation sont la synthèse du workflow. La mention « Remarque (non tirée du livre) » signale un ajout du workflow qui ne vient pas de l'ouvrage cité. Les fiches sur les figures, le projet R, les données et le texte sont `fiches/fiche_21.md` à `fiches/fiche_24.md`.

## 13. La causalité ne sort pas du calcul

> "L’association n’implique pas la causalité." (Arel-Bundock 2021, p. 7)

> "Malheureusement, les résultats produits par ces techniques ne peuvent pas automatiquement être interprétés de façon causale, puisque la causalité n’est pas une propriété purement statistique ou mathématique. Pour déterminer si une relation est causale, nous devons complémenter l’analyse statistique par une analyse théorique." (Arel-Bundock 2021, p. 115)

La question causale est une question contre-factuelle, qu'il faut poser avant d'estimer :

> "Identifier la cause d’un effet, c’est poser une question hypothétique : que se serait-il passé dans un monde contre-factuel exactement identique au nôtre, mais où la cause aurait assumé une valeur différente?" (Arel-Bundock 2021, p. 9)

Aucun outil d'interprétation ne répare un devis faible :

> "If the model, estimator, or data chosen by the analyst are not fit for purpose, none of the quantities described below will be of much interest." (JSS, p. 3)

C'est le principe 7 (« le devis passe avant l'analyse ») vu du côté de l'analyse.

## 14. Rendre ses postulats visibles

> "D’abord, toute analyse causale repose nécessairement sur des postulats théoriques, et pas seulement sur des relations mathématiques ou statistiques. Dessiner un GOA force l’analyste à révéler ses postulats et ses hypothèses de recherche de façon explicite et transparente." (Arel-Bundock 2021, p. 116)

Le graphe orienté acyclique (GOA) se construit à partir de ce qu'on sait du domaine :

> "Pour dessiner un GOA, une analyste doit d’abord mobiliser ses connaissances du domaine d’étude. Celles-ci pourraient être dérivées logiquement d’une théorie, être informées par une analyse empirique ou tirées d’études scientifiques antérieures." (Arel-Bundock 2021, p. 115)

Pour un pipeline qui cite ses choix, chaque flèche du graphe peut donc porter sa source.

## 15. Contrôler n'est pas neutre

Ajouter une variable de contrôle peut fermer un chemin trompeur, ou en ouvrir un :

> "(1) les chaînes et les fourchettes sont ouvertes, mais les collisions sont fermées ; (2) lorsqu’un modèle de régression contrôle le maillon central d’un chemin, il renverse le flot d’information : un chemin fermé devient ouvert, et un chemin ouvert devient fermé." (Arel-Bundock 2021, p. 120)

> "Comme prévu, le modèle avec un seul contrôle sur la variable Z1 est juste (coefficient de 1 pour la variable X). Par contre, les sept autres modèles produisent des résultats erronés. Choisir les bonnes variables à inclure et à exclure de notre modèle statistique est crucial." (Arel-Bundock 2021, p. 136)

Le choix des contrôles relève donc de la théorie, pas d'un test :

> "Comme nous le verrons dans le chapitre 6, le choix des variables à inclure dans un modèle doit surtout être guidé par des considérations théoriques." (Arel-Bundock 2021, p. 93)

Et les coefficients des contrôles ne se commentent pas :

> "En général, il est donc prudent de ne pas interpréter les coefficients associés aux variables de contrôle d’un modèle de régression multiple. Idéalement, chaque question de recherche devrait être testée à l’aide d’un modèle propre." (Arel-Bundock 2021, p. 131)

Ce que cela ajoute à KKV. KKV disait déjà de ne pas contrôler une conséquence de la cause (p. 173) et de contrôler ce qui influence le résultat et covarie avec la cause (p. 170). Arel-Bundock ajoute le cas de la collision : une variable peut être liée à la cause et à l'effet et ne pas devoir être contrôlée. Cette comparaison est un ajout du workflow.

## 16. Nommer la quantité qu'on estime

On ne peut pas observer un effet causal individuel :

> "Malheureusement, nous ne pouvons jamais observer les deux résultats potentiels pour un seul et même individu. Par conséquent, l’effet de traitement individuel dans l’équation 7.1 est toujours impossible à mesurer. C’est ce qu’on appelle le problème fondamental de l’inférence causale." (Arel-Bundock 2021, p. 139)

On estime donc une moyenne, et il faut dire laquelle, pour qui. Certaines stratégies ne donnent qu'un effet local :

> "En effet, Imbens et Angrist (1994) expliquent que l’estimé produit par une analyse par variable instrumentale est « local » au sens où il mesure l’effet causal moyen dans le sous-échantillon des individus chez qui l’instrument affecte la variable explicative." (Arel-Bundock 2021, p. 215)

Cinq décisions définissent toute quantité rapportée (liste des auteurs) :

> "1. Quantity: What is the quantity of interest? Do we want to report a prediction or a function of predictions (average, difference, ratio, derivative, etc.)? 2. Grid: What predictor values are we interested in? Do we want to report estimates for the units in our dataset, or for hypothetical or representative individuals? 3. Aggregation: Do we report estimates for every observation in the grid or a global summary? 4. Uncertainty: How do we quantify uncertainty about our estimates? 5. Test: Which (non-)linear hypothesis or equivalence tests do we conduct?" (JSS, p. 5)

## 17. Un postulat se défend, il ne se teste pas

Chaque stratégie d'identification repose sur un postulat que les données ne peuvent pas démontrer.

> "De plus, contrairement à la condition d’inclusion, la condition d’exclusion est une propriété essentiellement théorique; les tests empiriques ne peuvent habituellement pas démontrer qu’elle est satisfaite. [...] Justifier l’utilisation d’une variable instrumentale est un exercice théorique et rhétorique : le chercheur doit faire appel à sa connaissance substantive de l’objet de recherche pour convaincre son interlocuteur que l’exclusion est raisonnable." (Arel-Bundock 2021, p. 214)

> "Ceci dit, il est important de souligner que la méthode des doubles différences ne nous permet pas d’échapper au problème fondamental de l’inférence causale. En effet, le postulat des tendances communes fait appel à une hypothèse contre-factuelle impossible à démontrer." (Arel-Bundock 2021, p. 237)

> "Si ce postulat n’est pas crédible, la stratégie d’identification causale ne l’est pas non plus." (Arel-Bundock 2021, p. 210)

Même l'expérience a ses limites : "En somme, l’expérience aléatoire est une approche extrêmement puissante, mais elle n’est pas une panacée." (Arel-Bundock 2021, p. 195)

## 18. Rapporter des quantités interprétables, pas des coefficients bruts

> "The parameters of a statistical model can sometimes be difficult to interpret substantively, especially when that model includes non-linear components, interactions, or transformations." (JSS, p. 1)

> "Par contre, dans un GLM non linéaire, les coefficients de régression ne correspondent pas directement à l’effet marginal. Ces coefficients ne peuvent pas être interprétés directement, comme s’ils mesuraient la force de l’association entre X et Y." (Arel-Bundock 2021, p. 260)

> "Pour ces raisons, je recommande de mettre l’accent sur les effets marginaux et les prédictions dans l’interprétation les résultats d’un modèle de régression logistique." (Arel-Bundock 2021, p. 264 ; « interprétation les résultats » est la graphie du livre)

Un « effet » marginal n'est pas pour autant causal :

> "Comme nous le verrons dans la prochaine partie du livre, un effet marginal pourrait ne pas être un effet causal." (Arel-Bundock 2021, p. 108, note 23)

## 19. Significatif n'est pas important, et ne pas rejeter n'est pas accepter

> "Il faut donc être très prudent pour ne pas confondre statistiquement significatif et important pour le domaine." (Arel-Bundock 2021, p. 76)

> "Les tests d’hypothèse nulle sont donc fondamentalement asymétriques : nous pouvons rejeter l’hypothèse nulle, mais jamais l’accepter." (Arel-Bundock 2021, p. 75)

> "Cette convention est répandue, mais il est important de noter que p = 0,05 est un seuil arbitraire et subjectif, qui ne nous vient pas d’un argumentaire théorique" (Arel-Bundock 2021, p. 71, note 9)

> "D’abord, il est important de mentionner que la valeur p est juste seulement si notre modèle statistique est juste." (Arel-Bundock 2021, p. 75)

Pour soutenir qu'un effet est négligeable, il faut un test d'équivalence, pas un résultat non significatif (`fiches/fiche_20.md`).

## Références

- Arel-Bundock, Vincent, Noah Greifer et Andrew Heiss. 2024. « How to Interpret Statistical Models Using marginaleffects for R and Python ». *Journal of Statistical Software* 111 (9). Pagination citée : manuscrit avant mise en page, à revérifier dans la version publiée. (JSS.)
- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Les Presses de l'Université de Montréal. ISBN 978-2-7606-4321-5.
- Brouillon de chapitres du livre *Model to Meaning* (Chapman and Hall/CRC, 2025) avant publication ; commit `e5c5132` (2024-10-19). Le texte publié peut différer. (BROUILLON.)
- Documentation de `marginaleffects`, https://marginaleffects.com/ ; dépôt vincentarelbundock/marginaleffects, commit `f4d573b` (2026-12-25). (SITE.)
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton, NJ : Princeton University Press. ISBN 978-0-691-03471-3. (Abrégé KKV.)
