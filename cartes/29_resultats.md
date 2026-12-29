---
ordre: 29
fichier: "cartes/29_resultats.md"
phase: "06 Analyse"
tache: "Interpréter et rapporter les résultats"
livrable: "Quantités interprétables (prédictions, comparaisons, pentes) avec leur intervalle, et les tableaux."
termine_quand: "Pour chaque résultat, les cinq questions ont une réponse écrite ; aucun coefficient de logit ou d'interaction n'est commenté brut."
validation_requise: false
couverture: "Documentée"
prealables: [10, 22, 28]
section_du_projet: 29
ressources: ["fiches/fiche_20.md", "fiches/principes_analyse.md"]
---

# 29. Interpréter et rapporter les résultats

Phase 06 « Analyse ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/28_estimation.md`. Carte suivante : `cartes/30_figures.md`.

## But

Passer des coefficients à des quantités qu'un lecteur comprend (prédictions, comparaisons, pentes), chacune avec son intervalle, et produire par le code les tableaux et les phrases d'interprétation.

## Ce qu'il faut avoir avant

- La section 28 « Estimation », validée, et les modèles enregistrés.
- Le plan d'analyse, où les cinq questions ont déjà leur réponse pour chaque hypothèse.
- La section 10, qui dit si un langage causal est permis.
- Le journal de recherche à jour.

## Où ça va

- Le script : `code/05_resultats.R`. Les tableaux : `resultats/tableaux/`.
- `documentation/projet_de_recherche.md`, section 29 « Résultats ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| `marginaleffects` | Prédictions, comparaisons, pentes, tests | Arel-Bundock, Greifer et Heiss (2024) ; retenu à la place de `margins`, que le livre de 2021 utilise |
| `modelsummary` | Tableaux de régression et de quantités | Nommé par le livre d'outils (ch. 8) et compatible avec `marginaleffects` (JSS, p. 25) |
| `renv` | Consigner la version de `marginaleffects` | `cartes/24_projet_r.md` ; plusieurs comportements du paquet dépendent de sa version |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Vérifier que chaque chiffre des tableaux et des phrases sort du code (étape 10) | Haiku |
| Conduire la carte, écrire le script par petits pas, produire les tableaux (étapes 1 à 3, 6 à 8, 11 et 12) | Sonnet |
| Raisonner l'interprétation avec l'auteur : effet moyen ou à la moyenne, interactions, taille, langage causal (étapes 4, 5 et 9) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche, la section 28 et le plan d'analyse. Si l'estimation n'est pas validée, s'arrêter et le dire.
2. **Calculer, pour chaque test, la quantité que le plan a prévue.** Une prédiction pour un profil, une comparaison entre deux valeurs de la cause, ou une pente. Reprendre les cinq réponses du plan ; garder les mêmes erreurs types qu'à l'estimation.
3. **Vérifier l'échelle.** Pour un modèle logit ou probit, rapporter des probabilités prédites et leurs différences, pas des coefficients ni des rapports de cotes. Préciser l'échelle dans le code plutôt que de se fier à la valeur par défaut.
4. **Dire s'il s'agit d'un effet moyen ou d'un effet à la moyenne.** Ce sont deux nombres différents. Écrire à quelles valeurs les autres variables sont fixées ; elles iront dans la note du tableau. Un effet moyen ne vaut que si l'échantillon représente la population visée.
5. **Traiter les interactions à part.** Ne pas commenter leurs coefficients bruts. Calculer la comparaison à plusieurs valeurs du modérateur. Regarder si une moyenne proche de zéro cache des effets de sens opposés.
6. **Donner l'incertitude de chaque estimation.** Un intervalle pour chaque quantité, calculé avec les erreurs types du plan.
7. **Faire les tests prévus sur ces quantités.** L'hypothèse nulle n'est pas toujours zéro : reprendre celle du plan. Le test d'équivalence, s'il est prévu, se fait avec la marge fixée d'avance.
8. **Produire les tableaux par le code.** Le tableau de régression, plutôt en annexe, et le tableau des quantités interprétables, dans le texte. Chaque note dit : les valeurs fixées, le type d'erreurs types, le nombre d'observations. Les coefficients des contrôles n'y sont pas commentés.
9. **Écrire une phrase d'interprétation par résultat.** Par l'auteur, ou par l'agent selon la règle de rédaction de `CLAUDE.md`. Elle donne la taille dans une unité qui a un sens pour le domaine, la compare à ce que le plan a dit qui compterait, et donne l'intervalle. Elle n'emploie « cause » ou « effet » que si la section 10 le permet ; sinon « est associé à ». Significatif ne veut pas dire important.
10. **Vérifier chaque chiffre.** Aucun nombre n'est recopié à la main : chaque chiffre d'une phrase ou d'un tableau se retrouve dans une sortie du script. Dresser la liste des écarts.
11. **Consigner la version du paquet et les pièges vérifiés.** Les comportements par défaut de `marginaleffects` se vérifient sur la version installée, pas de mémoire.
12. **Écrire et s'arrêter.** Reporter dans la section 29, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Commenter le coefficient brut d'un logit, d'un probit ou d'une interaction.
- Rapporter une estimation sans son intervalle.
- Choisir après coup la quantité, le profil ou la comparaison qui donne le résultat le plus flatteur.
- Écrire un chiffre qui ne sort pas du code.
- Employer un langage causal que la stratégie d'identification ne permet pas.

## Fichiers du dépôt à consulter

- `fiches/fiche_20.md`, pour les trois quantités, le tableau « quelle fonction pour quelle question » et les pièges.
- `fiches/principes_analyse.md`, principes 16, 18 et 19.
- `cartes/22_plan_analyse.md`, pour les cinq réponses fixées au plan.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. « JSS » : Arel-Bundock, Greifer et Heiss (2024), pages du manuscrit avant mise en page. « Site » : documentation de marginaleffects, sources du dépôt de décembre 2026.

**But, des quantités interprétables**

> "The parameters of a statistical model can sometimes be difficult to interpret substantively, especially when that model includes non-linear components, interactions, or transformations." (JSS, p. 1)

> "For instance, after fitting a probit model, analysts are often interested in the change in predicted probability associated with a change in treatment, but this statistical quantity is not given directly by the coefficients of the model." (JSS, p. 2)

**Étape 2, les trois quantités**

> "Predictions are the outcomes predicted by a fitted model on a specified scale for a given combination of values of the predictor variables, such as their observed values, their means, or factor levels." (JSS, p. 6)

> "Comparisons are functions of two or more predictions. Examples of comparisons include contrasts, differences, risk ratios, odds, lift, etc." (JSS, p. 6)

> "A slope is the partial derivative of the regression equation with respect to a predictor of interest." (JSS, p. 7)

**Étape 3, l'échelle**

> "Par contre, dans un GLM non linéaire, les coefficients de régression ne correspondent pas directement à l’effet marginal. Ces coefficients ne peuvent pas être interprétés directement, comme s’ils mesuraient la force de l’association entre X et Y." (Arel-Bundock 2021, p. 260)

> "Deuxièmement, puisque le rapport des cotes est une mesure des chances relatives, il ne communique pas toute l’information pertinente sur le changement absolu du risque." (Arel-Bundock 2021, p. 264)

> "When the model is a GLM and the type argument is left unspecified, the predictions() function makes predictions on the link scale, and then backtransforms the results using the inverse link function. Calling avg_predictions(m) is thus equivalent to plogis(mean(predict(m,type="link")))." (JSS, p. 14, note 6)

**Étape 4, effet moyen ou effet à la moyenne**

> "The former is an average of unit-level partial derivatives evaluated at each point in the empirical distribution of the data. The latter is the partial derivative of the outcome equation evaluated with all predictors are held at their means." (JSS, p. 4, note 2)

> "Pour que l’effet marginal moyen soit une quantité pertinente, il faut que les observations de l’échantillon soient représentatives de la population qui nous intéresse." (Arel-Bundock 2021, p. 261, note 10)

> "Contrasts specified as differences between (average) predictions are collapsible; most other contrasts, including ratios and ratios of odds, are noncollapsible. Averages of noncollapsible comparisons rarely have useful interpretations." (JSS, p. 8)

**Étape 5, les interactions**

> "βx mesure la force de l’association entre X et Y lorsque M est égale à 0." (Arel-Bundock 2021, p. 271)

> "For example, if the effect of a treatment is heterogeneous, the average slope computed across a grid might be close to 0 even if all unit-level slopes are large, because the positive and negative estimates cancel out." (JSS, p. 8)

> "Average estimates are typically easier to interpret, and they are estimated with greater precision than individual-level quantities. The downside of reporting aggregated estimates is that they can mask interesting variation across the sample." (JSS, p. 8)

**Étape 6, l'incertitude**

> "By default, marginaleffects uses the delta method to compute standard errors, t statistics, p values, s values, and confidence intervals. The delta method is a fast and flexible approach to uncertainty estimation. It often performs well in large samples." (JSS, p. 9)

**Étape 7, les tests**

> "Note that the default null hypothesis is always zero, which may not be appropriate in this case. Users can posit a different null using the hypothesis argument." (JSS, p. 12)

> "The equivalence argument implements the Two One-Sided Tests (TOST) procedure, a method designed to establish statistical equivalence or to show that a meaningful difference does not exist (Lakens, Scheel, and Isager 2018)." (JSS, p. 9)

**Étape 9, la taille et le langage causal**

> "Il faut donc être très prudent pour ne pas confondre statistiquement significatif et important pour le domaine." (Arel-Bundock 2021, p. 76)

> "Comme nous le verrons dans la prochaine partie du livre, un effet marginal pourrait ne pas être un effet causal." (Arel-Bundock 2021, p. 108, note 23)

> "When certain assumptions are met (Hernán and Robins 2020; Imbens and Rubin 2015), a comparison can help answer counterfactual queries" (JSS, p. 6)

**Étape 11, un piège à vérifier sur la version installée**

> "To avoid this, keep the original data object unchanged between model fitting and `marginaleffects` calls. If you must change it, use a new object name, refit the model, or pass an explicit dataset via `newdata`/`modeldata` when possible." (Site, FAQ)

**Sans source dans la documentation (choix à confirmer)**

- Le partage entre tableau de régression en annexe et tableau des quantités dans le texte.
- La phrase d'interprétation par résultat et ses trois éléments (taille, seuil du plan, intervalle).
- La vérification que chaque chiffre sort du code (elle découle de la règle « aucun résultat recopié à la main » de `cartes/24_projet_r.md`).

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Arel-Bundock, Vincent, Noah Greifer et Andrew Heiss. 2024. « How to Interpret Statistical Models Using marginaleffects for R and Python ». *Journal of Statistical Software* 111 (9).
- Documentation de marginaleffects. [https://marginaleffects.com/](https://marginaleffects.com/)

## Gabarit : section 29 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 28.

```markdown
## 29. Résultats

Script :            Version de marginaleffects :            Exécuté par l'auteur le :
Langage causal permis par la section 10 (oui / non) :

### Un bloc par hypothèse
#### H1
Quantité (prédiction / comparaison / pente) :
Valeurs des variables (profil ou comparaison) :
Effet moyen ou effet à la moyenne ; valeurs fixées des autres variables :
Échelle (probabilité, unité de la variable) :
Estimation :            Intervalle :            Erreurs types :
Test (hypothèse nulle du plan ; équivalence si prévue) :
Taille comparée à ce qui compterait selon le plan :
Phrase d'interprétation (écrite par : auteur / agent, acceptée le) :

### Interactions
| Modérateur | Valeurs examinées | Comparaison à chaque valeur, avec intervalle | Effets de sens opposés ? |
| --- | --- | --- | --- |

### Tableaux produits par le code
| Tableau | Fichier | Note (valeurs fixées, erreurs types, n) |
| --- | --- | --- |

### Vérification des chiffres
Chiffres du texte et des tableaux retrouvés dans les sorties du script :      sur :
Écarts :

- [ ] Aucun coefficient brut de logit, de probit ou d'interaction n'est commenté
- [ ] Chaque estimation a son intervalle
- [ ] Les valeurs fixées figurent dans les notes
```
