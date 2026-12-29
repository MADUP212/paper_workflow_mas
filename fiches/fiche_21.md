# Fiche 21 : Faire les figures

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

## Principes

**1. Regarder les données avant de modéliser.** Une figure sert d'abord à découvrir, ensuite à communiquer.

> "Cet exemple illustre pourquoi les statistiques descriptives ne suffisent pas toujours. Si on veut comprendre nos données, il faut les visualiser." (Arel-Bundock 2021, p. 20)

> "Broadly speaking, visualizations of data serve two purposes: discovery and communication." (Chang, « Output for Presentation », ch. 14, https://r-graphics.org/CHAPTER-OUTPUT.html)

**2. L'intégrité d'abord.** C'est le premier des quatre principes de l'auteur (intégrité, simplicité, contexte, esthétique).

> "L’objectif de la visualisation est de rendre compte de la nature et des caractéristiques d’une banque de données. Ces caractéristiques doivent être relatées fidèlement, avec intégrité." (Arel-Bundock 2021, p. 24)

> "Pour préserver l’intégrité de l’analyse, il est souvent utile de privilégier les graphiques qui montrent les données elles-mêmes, plutôt qu’une transformation de ces données." (Arel-Bundock 2021, p. 24)

**3. Concevoir pour l'œil du lecteur.** La variable qui compte va sur l'axe x ou y.

> "Humans can easily perceive small differences in spatial position, so we can interpret the variables mapped to *x* and *y* coordinates with high precision. Humans aren't as good at perceiving small differences in `size` and `color` though" (Chang, « Mapping a Continuous Variable to Color or Size », ch. 5, https://r-graphics.org/RECIPE-SCATTER-CONTINUOUS-SCATTER.html)

**4. La figure se comprend seule.**

> "Idéalement, un graphique devrait être autosuffisant, c’est-à-dire qu’un lecteur devrait pouvoir comprendre la figure sans avoir à lire le texte." (Arel-Bundock 2021, p. 25)

**5. Les règles admettent des écarts, l'intégrité non.**

> "Les recommandations offertes précédemment sont utiles, mais elles ne doivent pas être traitées comme des lois rigides." (Arel-Bundock 2021, p. 25)

> "Dans ce genre d’exercice, ce qui importe c’est que l’analyste fasse preuve d’intégrité et de transparence." (Arel-Bundock 2021, p. 25)

## Choisir selon la tâche

Tableau établi par le workflow à partir des recettes de Chang, *R Graphics Cookbook*, https://r-graphics.org/ ; les numéros sont ceux des recettes.

| Je veux montrer | Graphique | Où regarder |
| --- | --- | --- |
| La distribution d'une variable continue | Histogramme, densité | [6.1](https://r-graphics.org/RECIPE-DISTRIBUTION-BASIC-HIST.html), [6.3](https://r-graphics.org/RECIPE-DISTRIBUTION-BASIC-DENSITY.html) |
| Des effectifs par catégorie | Barres | [3.3](https://r-graphics.org/RECIPE-BAR-GRAPH-COUNTS.html) |
| Des parts à l'intérieur de groupes | Barres empilées à 100 % | [3.8](https://r-graphics.org/RECIPE-BAR-GRAPH-PROPORTIONAL-STACKED-BAR.html) |
| Des distributions entre groupes | Boîtes, violons | [6.6](https://r-graphics.org/RECIPE-DISTRIBUTION-BASIC-BOXPLOT.html), [6.9](https://r-graphics.org/RECIPE-DISTRIBUTION-VIOLIN.html) |
| Un classement de pays ou de partis | Points (dot plot de Cleveland), triés | [3.10](https://r-graphics.org/RECIPE-BAR-GRAPH-DOT-PLOT.html) |
| La relation entre deux variables numériques | Nuage de points | [5.1](https://r-graphics.org/RECIPE-SCATTER-BASIC-SCATTER.html), [5.5 si trop dense](https://r-graphics.org/RECIPE-SCATTER-OVERPLOT.html) |
| Une évolution dans le temps | Lignes | [4.1](https://r-graphics.org/RECIPE-LINE-GRAPH-BASIC-LINE.html), [4.3](https://r-graphics.org/RECIPE-LINE-GRAPH-MULTIPLE-LINE.html) |
| Des estimations et leur incertitude | Points et barres d'erreur, bande | [7.7](https://r-graphics.org/RECIPE-ANNOTATE-ERROR-BAR.html), [4.9](https://r-graphics.org/RECIPE-LINE-GRAPH-REGION.html) |
| Les mêmes relations par sous-groupe | Petits multiples | [11.1](https://r-graphics.org/RECIPE-FACET-BASIC.html) |
| Une géographie | Carte choroplèthe | [13.18](https://r-graphics.org/RECIPE-MISCGRAPH-CHOROPLETH.html) |

Remarque (non tirée du livre) : Chang n'a pas de recette repérée pour un graphique de coefficients ; combiner 3.10 et 7.7.

## Règles de décision

- Barres : `geom_bar()` pour des effectifs, `geom_col()` pour des valeurs déjà présentes dans les données.
- Ligne sur un axe discret : seulement si la variable est ordonnée (Chang, « Line Graphs », ch. 4, https://r-graphics.org/CHAPTER-LINE-GRAPH.html).
- Histogramme : essayer plusieurs `binwidth`, la valeur par défaut de 30 classes étant arbitraire (Chang, « Making a Basic Histogram », ch. 6).
- Camembert : "notamment lorsqu’un analyste veut vérifier si une ou plusieurs catégories composent une majorité de l’ensemble." (Arel-Bundock 2021, p. 22, note 3). Chang, plus nuancé, demande d'envisager d'abord des barres (ch. 13).
- Carte : "lorsqu’une aire géographique est grande, son poids visuel dans la présentation peut être exagéré." (Arel-Bundock 2021, p. 36)

## Construire, dans l'ordre

1. Préparer les données : format long, une colonne par variable représentée ; vérifier les codes manquants comme -99 (Arel-Bundock 2021, p. 20) et les avertissements de `ggplot2`.
2. Commencer au minimum (données, `aes()`, un `geom_*()`), puis ajouter :
   > "Sur cette base, nous pouvons ensuite introduire de nouveaux éléments de façon graduelle et intentionnelle, si ces éléments aident la lecture." (Arel-Bundock 2021, p. 24)
3. Varier selon la donnée dans `aes()`, fixer une valeur constante hors de `aes()`.
4. Nommer les axes avec leurs unités (`labs()`), ordonner les catégories (`reorder()`).
5. Titrer par le résultat :
   > "The purpose of a plot title is to summarize the main finding." (Wickham et al., « Communication », section Labels, https://r4ds.hadley.nz/communication.html)

## Liste de contrôle avant remise (liste de l'auteur)

> "Règle générale, un bon graphique aura ces caractéristiques : • Un titre détaillé et informatif. • Des axes bien étiquetés. • Des variables clairement identifiées et mesurées sur une échelle standardisée (p. ex., dollars réels, ajustés pour l’inflation). • Une légende descriptive." (Arel-Bundock 2021, p. 25)

Ajouter la source des données (`caption`) et dire ce que représentent les barres d'erreur ou la bande (erreur type ou intervalle, et son niveau).

## Couleur et accessibilité

- Peu de couleurs, et pas de rouge à côté du vert (Arel-Bundock 2021, p. 23).
- Palette viridis, pour des échelles "designed to be perceptually uniform, printable in grey scale, and easier to read by those with colorblindness." (Chang, « Using a Colorblind-Friendly Palette », ch. 12)
- Doubler la couleur par la forme :
  > "This will also help ensure your plot is interpretable in black and white." (Wickham et al., « Communication », section Replacing a scale)
- Couleurs des partis : les fixer une fois (`scale_color_manual()`).

## Axes et troncature

- Il n'y a pas, dans Chang, de règle générale imposant de partir de zéro, même pour les barres. Il dit des lignes : "For some kinds of data, it's better to have the *y* range start from zero." (« Making a Basic Line Graph », ch. 4)
- Axe tronqué : "Il doit donner suffisamment de contexte à son graphique pour ne pas dénaturer l’analyse." (Arel-Bundock 2021, p. 35)
- Zoomer avec `coord_cartesian()`, jamais avec les limites d'échelle : "any data outside of the limits is removed" (Chang, « Setting the Range of a Continuous Axis », ch. 8).

## Résultats d'un modèle

Paquet `marginaleffects` ; SITE : documentation et pages du dépôt ; JSS : manuscrit de l'article ; BROUILLON : chapitre avant publication.

- `by`, des moyennes sur les données observées : "The by argument is used to plot marginal predictions, that is, predictions made on the original data, but averaged by subgroups." (SITE, `plot_predictions`, https://marginaleffects.com/man/r/plot_predictions.html)
- `condition`, une grille choisie : "All variables whose values are not specified explicitly are treated as usual by datagrid(), that is, they are held at their mean or mode (or rounded mean for integers)." (SITE, même page)
- Donc : écrire les valeurs fixées dans la note de figure. Le graphique conditionnel est utile avec un prédicteur continu, beaucoup de prédicteurs ou une forte hétérogénéité (BROUILLON, Predictions, https://marginaleffects.com/chapters/predictions.html, à vérifier).
- Pour des comparaisons ou des pentes : `plot_comparisons()`, `plot_slopes()`.
- Figure sur mesure : `draw = FALSE` renvoie les données à tracer avec `ggplot2` (SITE, « Plots », https://marginaleffects.com/bonus/plot.html).
- La sortie "is a standard ggplot2 object" (JSS, §4.1, p. 15 du manuscrit) : appliquer le thème du papier.

## Exporter

Selon Chang (ch. 14) : [PDF](https://r-graphics.org/RECIPE-OUTPUT-VECTOR.html) pour l'imprimé et LaTeX (incorporer les polices non standard), [SVG](https://r-graphics.org/RECIPE-OUTPUT-VECTOR-SVG.html) pour le web, [PNG](https://r-graphics.org/RECIPE-OUTPUT-BITMAP.html) à 300 ppi ou plus pour une image matricielle imprimée ou un nuage de dizaines de milliers de points. Word importe mal le PDF : Chang propose [WMF](https://r-graphics.org/RECIPE-OUTPUT-VECTOR-WMF.html), sans transparence (Remarque (non tirée du livre) : à vérifier avec la version actuelle de Word).

Toujours écrire `width` et `height` dans `ggsave()` : "For reproducible code, you'll want to specify them." (Wickham et al., « Data visualization », section Saving your plots, https://r4ds.hadley.nz/data-visualize.html)

## À éviter

- La 3D pour des données à deux dimensions, et trop de séries temporelles sur une figure (Arel-Bundock 2021, p. 24 et 34).
- Une droite prolongée au-delà des données sans le justifier (Chang, ch. 5).
- `stat_smooth()` sans `method` : le défaut est LOESS, pas la droite.
- Remarque (non tirée du livre) : le code de Chang vise `ggplot2` 3.0.0. Vérifier avant de copier : `gather()` (`pivot_longer()`), `..density..` (`after_stat(density)`), `size` pour les lignes (`linewidth`), `fun.y` (`fun`), `guide = FALSE` (`guide = "none"`), `legend.position = c(x, y)` (`legend.position.inside`). `geom_bar()` utilise aujourd'hui `stat = "count"`, et non `"bin"`.

## Terminé quand

Le type correspond à la tâche ; la liste de contrôle est cochée ; la figure se lit sans le texte, à sa taille réelle et en noir et blanc ; le script la régénère avec ses dimensions.

## Références

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Les Presses de l'Université de Montréal. ISBN 978-2-7606-4321-5. Publié en libre accès, © PUM 2021 ; aucune licence Creative Commons repérée. Chapitre 1.
- Chang, Winston. *R Graphics Cookbook*, 2e édition, https://r-graphics.org/. Dépôt wch/rgcookbook, commit `9dc1d1c` (2025-03-04). Aucune licence trouvée : citer brièvement, ne pas redistribuer. Code daté (`ggplot2` 3.0.0) ; principes rares et dispersés, ce n'est pas une théorie de la visualisation. Site non consulté directement ; certaines URL sont déduites.
- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e édition, https://r4ds.hadley.nz/. Dépôt hadley/r4ds, commit `6c72633` (2026-12-23). CC BY-NC-ND 3.0 US. URL déduites, non testées. Les auteurs renvoient à un autre ouvrage (Cairo) pour la conception.
- Arel-Bundock, Vincent, Noah Greifer et Andrew Heiss. 2024. « How to Interpret Statistical Models Using marginaleffects for R and Python ». *Journal of Statistical Software* 111(9). Pagination citée : manuscrit avant mise en page, à revérifier dans la version publiée.
- Documentation et pages de `marginaleffects`, dépôt vincentarelbundock/marginaleffects, commit `f4d573b` (2026-12-25) ; brouillon du chapitre Predictions, commit `e5c5132` (2024-10-19), qui peut différer du livre *Model to Meaning* (CRC Press, 2026). Code GPL-3 ; le site et le livre sont protégés (la compétence du dépôt déclare CC BY 4.0, contradiction apparente). Pages non consultées en ligne.
- Limite de langue : Chang, R4DS et `marginaleffects` écrivent en anglais ; les normes de présentation en français ou celles d'une revue ne sont pas couvertes.
