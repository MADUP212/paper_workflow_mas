---
ordre: 30
fichier: "cartes/30_figures.md"
phase: "06 Analyse"
tache: "Faire les figures"
livrable: "Figures de l'article, produites par script avec leurs dimensions."
termine_quand: "Chaque figure se lit sans le texte et la liste de contrôle est cochée."
validation_requise: false
couverture: "Documentée"
prealables: [29]
section_du_projet: 30
ressources: ["fiches/fiche_21.md", "fiches/fiche_20.md"]
---

# 30. Faire les figures

Phase 06 « Analyse ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/29_resultats.md`. Carte suivante : `cartes/31_robustesse_limites.md`.

## But

Produire par script les figures de l'article : chacune porte un message, montre les données ou les estimations avec fidélité, et se comprend sans le texte.

## Ce qu'il faut avoir avant

- La section 29 « Résultats », validée, avec les quantités, leurs intervalles et les valeurs fixées.
- Les consignes de la revue visée sur les figures (nombre, formats, couleur), si elles sont connues.
- Le journal de recherche à jour.

## Où ça va

- Le script : `code/06_figures.R`. Les figures : `resultats/figures/`, avec leurs dimensions écrites dans le code.
- `documentation/projet_de_recherche.md`, section 30 « Figures ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| `ggplot2` | Toutes les figures | Choix du livre d'outils (ch. 7) ; Chang, R Graphics Cookbook |
| `marginaleffects` : `plot_predictions()`, `plot_comparisons()`, `plot_slopes()` | Figures des résultats d'un modèle | Arel-Bundock, Greifer et Heiss (2024) ; la sortie est un objet `ggplot2` |
| Palette viridis (dans `ggplot2`) | Couleurs lisibles en gris et par les daltoniens | Chang, ch. 12 |
| `plotly`, `shiny` | Aucun pour l'article | Le livre d'outils les réserve à l'interactif, qui ne passe pas à l'imprimé |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Passer la liste de contrôle sur chaque fichier produit ; vérifier les chiffres affichés (étapes 10 et 11) | Haiku |
| Conduire la carte, écrire le code de chaque figure par ajouts successifs (étapes 1 à 9, 12) | Sonnet |
| Regarder chaque figure finale, à sa taille réelle, avant validation | Fable |

L'auteur exécute le script ; l'agent regarde les fichiers produits.

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche et la section 29. Si les résultats ne sont pas validés, s'arrêter et le dire.
2. **Faire la liste des figures, un message chacune.** Pour chaque figure : ce qu'elle doit faire comprendre, en une phrase, et le résultat de la section 29 ou la description qu'elle montre. Décider avec l'auteur si un tableau ne ferait pas mieux. Une figure sans message est retirée.
3. **Choisir le type selon la tâche.** Suivre le tableau de `fiches/fiche_21.md` : distribution, comparaison entre groupes, relation entre deux variables, évolution, estimations avec leur incertitude. La variable qui compte va sur un axe, pas dans la couleur ou la taille.
4. **Construire au minimum, puis ajouter.** D'abord les données et un seul objet géométrique ; ensuite, un élément à la fois, seulement s'il aide la lecture. Montrer les données elles-mêmes quand c'est possible.
5. **Pour les résultats d'un modèle.** Tracer les quantités de la section 29, pas les coefficients bruts. Dire dans la note à quelles valeurs les autres variables sont fixées, et ce que représentent les barres ou la bande (intervalle, et son niveau).
6. **Garder l'intégrité.** Pas d'axe tronqué sans le contexte qui évite de grossir l'effet ; pour zoomer, limiter la vue et non l'échelle, qui retire des données. Pas de troisième dimension pour des données à deux dimensions ; pas de droite prolongée au-delà des données ; la méthode de lissage est écrite, jamais laissée par défaut.
7. **Étiqueter.** Un titre qui dit le résultat ; des axes nommés, avec leurs unités ; une légende ; la source des données. Tout est dans la langue de l'article.
8. **Choisir les couleurs.** Peu de couleurs ; pas de rouge à côté du vert ; doubler la couleur par la forme ou le type de trait. Si des partis ou des groupes reviennent d'une figure à l'autre, fixer leurs couleurs une seule fois.
9. **Exporter.** Le format que demande la revue ; à défaut, vectoriel pour l'imprimé, ou une image à 300 points par pouce au moins. La largeur et la hauteur sont écrites dans le code.
10. **Vérifier chaque figure produite.** La regarder à sa taille réelle, puis en noir et blanc : se comprend-elle sans le texte ? Passer la liste de contrôle. Lire les avertissements de `ggplot2`, qui signalent souvent des données retirées.
11. **Vérifier les chiffres.** Toute valeur affichée sur une figure concorde avec la section 29.
12. **Écrire et s'arrêter.** Reporter dans la section 30, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Choisir une échelle, un axe ou un type de graphique qui grossit le résultat.
- Retoucher une figure hors du script.
- Tracer une relation que le plan ne prévoit pas sans la marquer « exploratoire ».
- Recopier du code ancien sans vérifier qu'il vaut pour la version installée de `ggplot2`.
- Soigner l'esthétique au détriment de la fidélité.

## Fichiers du dépôt à consulter

- `fiches/fiche_21.md`, pour le tableau « choisir selon la tâche », les règles de décision, l'export et le code à vérifier.
- `fiches/fiche_20.md`, pour les quantités à tracer.
- `cartes/29_resultats.md`, pour les valeurs fixées et les intervalles.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. Les livres en ligne n'ont pas de pages : la référence donne le chapitre et la section.

**But, la fidélité d'abord**

> "L’objectif de la visualisation est de rendre compte de la nature et des caractéristiques d’une banque de données. Ces caractéristiques doivent être relatées fidèlement, avec intégrité." (Arel-Bundock 2021, p. 24)

> « Les mêmes données admettent plusieurs représentations honnêtes, et le choix entre elles revient au chercheur. C'est là que les quatre principes présentés plus haut gardent leur valeur, l'intégrité d'abord, puis la simplicité, le contexte et l'esthétisme. » (Bouillon et Cadieux 2026, ch. 7)

> « Le meilleur graphique est celui dont le lecteur saisit le message sans avoir à le déchiffrer. » (Bouillon et Cadieux 2026, ch. 7)

**Étape 3, la variable qui compte sur un axe**

> "Humans can easily perceive small differences in spatial position, so we can interpret the variables mapped to *x* and *y* coordinates with high precision. Humans aren't as good at perceiving small differences in `size` and `color` though" (Chang, R Graphics Cookbook, ch. 5, « Mapping a Continuous Variable to Color or Size »)

**Étape 4, construire par ajouts**

> "Sur cette base, nous pouvons ensuite introduire de nouveaux éléments de façon graduelle et intentionnelle, si ces éléments aident la lecture." (Arel-Bundock 2021, p. 24)

> "Pour préserver l’intégrité de l’analyse, il est souvent utile de privilégier les graphiques qui montrent les données elles-mêmes, plutôt qu’une transformation de ces données." (Arel-Bundock 2021, p. 24)

**Étape 5, les résultats d'un modèle**

> "All variables whose values are not specified explicitly are treated as usual by datagrid(), that is, they are held at their mean or mode (or rounded mean for integers)." (Site de marginaleffects, documentation de `plot_predictions`)

**Étape 6, les axes**

> « Un axe des ordonnées tronqué, par exemple, peut donner l'impression d'une variation bien plus marquée qu'elle ne l'est réellement. » (Bouillon et Cadieux 2026, ch. 7)

> "Il doit donner suffisamment de contexte à son graphique pour ne pas dénaturer l’analyse." (Arel-Bundock 2021, p. 35)

> "any data outside of the limits is removed" (Chang, ch. 8, « Setting the Range of a Continuous Axis »)

**Étape 7, les étiquettes** (liste de l'auteur du livre)

> "Règle générale, un bon graphique aura ces caractéristiques : • Un titre détaillé et informatif. • Des axes bien étiquetés. • Des variables clairement identifiées et mesurées sur une échelle standardisée (p. ex., dollars réels, ajustés pour l’inflation). • Une légende descriptive." (Arel-Bundock 2021, p. 25)

> "The purpose of a plot title is to summarize the main finding." (Wickham et al., R for Data Science, ch. « Communication », section « Labels »)

> "Idéalement, un graphique devrait être autosuffisant, c’est-à-dire qu’un lecteur devrait pouvoir comprendre la figure sans avoir à lire le texte." (Arel-Bundock 2021, p. 25)

**Étape 8, la couleur**

> "designed to be perceptually uniform, printable in grey scale, and easier to read by those with colorblindness." (Chang, ch. 12, « Using a Colorblind-Friendly Palette », à propos des échelles viridis)

> "This will also help ensure your plot is interpretable in black and white." (Wickham et al., ch. « Communication », section « Replacing a scale »)

**Étape 9, l'export**

> "For reproducible code, you'll want to specify them." (Wickham et al., ch. « Data visualization », section « Saving your plots », à propos de la largeur et de la hauteur)

**Étape 10, les règles admettent des écarts, l'intégrité non**

> "Les recommandations offertes précédemment sont utiles, mais elles ne doivent pas être traitées comme des lois rigides." (Arel-Bundock 2021, p. 25)

> "Dans ce genre d’exercice, ce qui importe c’est que l’analyste fasse preuve d’intégrité et de transparence." (Arel-Bundock 2021, p. 25)

**Remarque sur le code des sources** : le code du R Graphics Cookbook vise une ancienne version de `ggplot2` ; plusieurs noms de fonctions et d'arguments ont changé depuis (liste dans `fiches/fiche_21.md`). Cette remarque vient du relevé, pas du livre.

**Sans source dans la documentation (choix à confirmer)**

- « Une figure, un message », et le retrait d'une figure sans message.
- La relecture en noir et blanc et à taille réelle par l'agent, sur le fichier produit.
- La vérification des chiffres affichés contre la section 29.
- La langue des étiquettes : les sources écrivent en anglais et ne traitent pas des normes en français ni de celles d'une revue.

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Bouillon, Alexandre et Hubert Cadieux. 2026. « Outils de visualisation graphique : de l'exploration à la communication scientifique » (ch. 7). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Chang, Winston. *R Graphics Cookbook*, 2e éd. [https://r-graphics.org/](https://r-graphics.org/)
- Documentation de marginaleffects. [https://marginaleffects.com/](https://marginaleffects.com/)
- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e éd. [https://r4ds.hadley.nz/](https://r4ds.hadley.nz/)

## Gabarit : section 30 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 29.

```markdown
## 30. Figures

Script :            Consignes de la revue (nombre, format, couleur) :

### Liste des figures
| N° | Message, en une phrase | Résultat montré (section 29) ou description | Type de graphique, et pourquoi | Fichier, format, largeur et hauteur |
| --- | --- | --- | --- | --- |

### Liste de contrôle (une ligne par figure)
| N° | Titre qui dit le résultat | Axes nommés, avec unités | Légende | Source des données | Barres ou bande expliquées (niveau) | Valeurs fixées en note | Axes sans troncature trompeuse | Lisible en noir et blanc | Lisible à taille réelle, sans le texte | Chiffres conformes à la section 29 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Avertissements de ggplot2 lus (données retirées ?) :
Figures retirées, et pourquoi :
Figures exploratoires, marquées comme telles :
```
