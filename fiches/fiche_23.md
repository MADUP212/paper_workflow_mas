# Fiche 23 : Préparer les données

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

Principes de cette fiche : voir `fiches/fiche_22.md`.

## 1. Importer sans toucher au brut

- Noter l'origine : "simply providing a comment relating to the data's origin" (Gillespie et Lovelace, « Efficient input/output », https://csgillespie.github.io/efficientR/input-output.html). Remarque (non tirée du livre) : ajouter la date de consultation et la version.
- Format : `read_csv()` pour un CSV ; `haven` pour Stata, SPSS, SAS, ou `import()` de `rio` (Arel-Bundock 2021, p. 318 et 331 ; Gillespie et Lovelace conseillent aussi `rio`).
- Lire les identifiants numériques comme du texte (Wickham et al., « Data import », https://r4ds.hadley.nz/data-import.html).
- Fichiers intermédiaires en RDS ou parquet : un CSV perd les types (même chapitre ; Gillespie et Lovelace recommandent `saveRDS()`).

## 2. Consulter le dictionnaire des codes avant de recoder, et déclarer les codes manquants dès la lecture

> "If possible, handle this when reading in the data, for example, by using the `na` argument to `readr::read_csv()`, e.g., `read_csv(path, na = "99")`." (Wickham et al., « Missing values », section Fixed values, https://r4ds.hadley.nz/missing-values.html)

Sinon, `na_if()`. Vérifier aussi les types : une classe erronée "will lead to incorrect results" (Gillespie et Lovelace, « Efficient data carpentry », https://csgillespie.github.io/efficientR/data-carpentry.html).

## 3. Les trois règles des données tidy (liste des auteurs)

> 1.  Each variable is a column; each column is a variable.
> 2.  Each observation is a row; each row is an observation.
> 3.  Each value is a cell; each cell is a single value.

(Wickham et al., « Data tidying », section Tidy data, https://r4ds.hadley.nz/data-tidy.html)

Gillespie et Lovelace reprennent la formulation de Wickham (2014), dont la troisième règle diffère : "Each type of observational unit forms a table." Retenir par défaut la plus récente, celle de *R for Data Science*.

## 4. Changer de forme

Identifier d'abord variables et observations. `pivot_longer()` quand des valeurs sont cachées dans les noms de colonnes ; `pivot_wider()` quand une observation est répartie sur plusieurs lignes.

## 5. Joindre, clés vérifiées

> "A **primary key** is a variable or set of variables that uniquely identifies each observation." (Wickham et al., « Joins », https://r4ds.hadley.nz/joins.html)

- [ ] Unicité : `count()` sur la clé, aucun `n` supérieur à un ; aucune clé manquante.
- [ ] Même classe des deux côtés (Gillespie et Lovelace, « Efficient data carpentry »).
- [ ] Clés écrites avec `join_by()` ; `left_join()` pour ajouter des métadonnées.
- [ ] `nrow()` avant et après ; `anti_join()` pour les non-appariés (Wickham et al., « Joins »).

## 6. Distinguer les deux types de manquants

> "An explicit missing value is the presence of an absence." "An implicit missing value is the absence of a presence." (Wickham et al., « Missing values », section Implicit missing values)

`complete()` rend les absences explicites (panel pays-année, par exemple).

## 7. Recoder prudemment

Partir de `NA` et ne remplir que le connu.
> « Pour ce faire, nous créons une variable où toutes les [...] observations sont manquantes et nous remplissons graduellement l’information connue » (Arel-Bundock 2021, p. 336-337)

L'auteur utilise `ifelse` ; Wickham et al. emploient `if_else()` et `case_when()`.

## 8. Inspecter à l'œil et aux chiffres

- Effectifs, distributions, plusieurs largeurs de classe.
- Ce que l'œil attrape :

> « Une inspection visuelle des données permet souvent de découvrir certaines erreurs survenues au moment de la collecte ou du nettoyage des données. » (Arel-Bundock 2021, p. 20)

- Chercher les codes déguisés (-99, 0) : `is.na()` ne les voit pas.
- Valeur impossible : la remplacer par `NA`, sans supprimer la ligne. Valeur extrême influente : analyser avec et sans, et le déclarer (Wickham et al., « Exploratory data analysis », https://r4ds.hadley.nz/EDA.html).

## 9. Consigner pour pouvoir relancer

> "If you discover an error in a data file, never modify it directly, but instead write code to correct the value." "Explain why you made the fix." (Wickham et al., « Quarto », section Workflow, https://r4ds.hadley.nz/quarto.html)

Un script de préparation exécuté en premier (`0-cleanup.R`, « Iteration », https://r4ds.hadley.nz/iteration.html), qui écrit le jeu nettoyé.

## Terminé quand

- le brut est intact et sa provenance notée ;
- chaque code manquant et recodage est dans le script, avec sa raison ;
- l'unité d'observation est déclarée et la clé unique, sans manquant ;
- les lignes perdues ou créées par les jointures sont expliquées ;
- le jeu nettoyé se reconstruit en une exécution.

## Références

- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e édition, https://r4ds.hadley.nz/. Dépôt https://github.com/hadley/r4ds, commit `6c72633840568649c0a597f82b648a5eba65f3f5` (2026-12-23). Licence CC BY-NC-ND 3.0 United States. Réserves : année et éditeur de l'imprimé non vérifiés ; URL déduites, non testées ; modélisation et mégadonnées exclues ; certains chapitres (visualisation, transformation, import) repérés seulement.
- Gillespie, Colin et Robin Lovelace. *Efficient R Programming*, O'Reilly ; version en ligne https://csgillespie.github.io/efficientR/. Dépôt https://github.com/csgillespie/efficientR, commit `5e80d32421848c44e243c8c8edcd601081c762cd` (2025-02-27). Licence CC BY-NC-ND 3.0 US. Réserves : année de l'imprimé à vérifier avant la bibliographie ; pas de pagination ; URL déduites, non testées ; conseils sur les paquets et sur R en partie datés (`packrat`, `data_frame()`, `%>%`, R Markdown).
- Arel-Bundock, Vincent (2021). *Analyse causale*. Chapitre 1 (détection d'erreurs, exploration et test) et chapitre 21, annexe R. Pages imprimées. Réserve : le chapitre 21 montre `setwd` avec un chemin absolu, à remplacer par des chemins relatifs (remarque non tirée du livre).

Les deux licences NC-ND limitent la réutilisation : citations courtes attribuées, pas de redistribution adaptée des textes.
