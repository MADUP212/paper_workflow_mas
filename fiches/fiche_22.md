# Fiche 22 : Organiser le projet R et le rendre reproductible

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

## Principes

**1. La source de vérité, ce sont les scripts et les données**, pas ce qui reste en mémoire dans R.

> "With your R scripts (and your data files), you can recreate the environment." (Wickham et al., « Workflow: scripts and projects », section What is the source of truth?, https://r4ds.hadley.nz/workflow-scripts.html)

> « L’avantage de l’éditeur de texte est qu’il nous permet de sauvegarder nos commandes et de reproduire facilement des analyses complexes. » (Arel-Bundock 2021, p. 317)

**2. Les données brutes sont en lecture seule** : toute correction passe par du code.

> "Before reading in a single line of data, it is worth considering a general principle for reproducible data management: never modify raw data files. Raw data should be seen as read-only, and contain information about its provenance." (Gillespie et Lovelace, « Efficient input/output », section Efficient input/output, https://csgillespie.github.io/efficientR/input-output.html)

**3. Un travail n'est efficace que si on peut le refaire vite.**

> "*nothing* is efficient unless you can quickly redo it. Documenting your code inside dynamic documents in this way ensures that analysis can be quickly re-run." (Gillespie et Lovelace, « Efficient workflow », section Dynamic documents with R Markdown, https://csgillespie.github.io/efficientR/workflow.html)

**4. Préparer les données est une partie de la recherche**, pas une corvée préalable.

> "data processing is often seen as *dirty work*, an unpleasant necessity that must be endured before the *real*, *fun* and *important* work begins. This perception is wrong." (Gillespie et Lovelace, « Efficient data carpentry », section Efficient data carpentry, https://csgillespie.github.io/efficientR/data-carpentry.html)

> "Getting your data into this format requires some work up front, but that work pays off in the long term." (Wickham et al., « Data tidying », section Introduction, https://r4ds.hadley.nz/data-tidy.html)

**5. Explorer n'est pas tester.**

> « Lorsque l’analyse exploratoire suscite une nouvelle hypothèse, il faudra généralement tester cette hypothèse dans une banque de données différente. » (Arel-Bundock 2021, p. 20, note 1)

**Limite à respecter dans le workflow** : *R for Data Science* laisse explicitement la modélisation de côté. Ne pas le citer pour justifier un choix de modèle.

> "Modeling is super important for data science, but it's a big topic, and unfortunately, we just don't have the space to give it the coverage it deserves here." (Wickham et al., « Introduction », section Modeling, https://r4ds.hadley.nz/intro.html)

## 1. Un projet, un dossier, des chemins relatifs (liste des auteurs)

> "Create one RStudio project for each data analysis project." "Only ever use relative paths, not absolute paths." (Wickham et al., « Workflow: scripts and projects », section Summary, https://r4ds.hadley.nz/workflow-scripts.html)

Donc pas de `setwd()` (Gillespie et Lovelace, « Efficient set-up », section Project management, https://csgillespie.github.io/efficientR/set-up.html).

## 2. Ranger chaque chose à sa place

Tableau établi par le workflow d'après l'arborescence de la même section et les règles de nommage des deux livres.

| Emplacement | Contenu |
| --- | --- |
| `README.Rmd` | Présentation du projet |
| `set-up.R`, `R/` | Mise en place et code |
| `input` | Données d'entrée, jamais modifiées |
| `graphics/`, `output/` | Figures et résultats produits par le code |

Remarque (non tirée du livre) : Quarto est aujourd'hui le successeur proposé de R Markdown.

## 3. Des scripts, pas la console

- Ne pas conserver l'espace de travail, redémarrer R et tout réexécuter souvent (Wickham et al., même chapitre).
- Charger les paquets en tête de script, mais "you should never include `install.packages()` in a script you share" (Wickham et al., section Running code).

## 4. Nommer et mettre en forme

- Fichiers (liste des auteurs) : lisibles par la machine, par l'humain, et bien triés.
  > "start file names with numbers so that alphabetical sorting puts them in the order they get used." (Wickham et al., section Saving and naming)
- Objets : "We recommend **snake_case**, where you separate lowercase words with `_`." (Wickham et al., « Workflow: basics », https://r4ds.hadley.nz/workflow-basics.html)
- Longueur, les sources divergent : "prefer long, descriptive names" (Wickham et al., « Workflow: code style », https://r4ds.hadley.nz/workflow-style.html) ; "Names should be concise yet meaningful." (Gillespie et Lovelace, « Efficient collaboration », https://csgillespie.github.io/efficientR/collaboration.html)
- Commentaires : "Use comments to explain the *why* of your code, not the *how* or the *what*." (Wickham et al., « Workflow: basics ») Y placer la source de chaque choix de méthode.
- Un seul style : "There is no single 'correct' style, but using multiple styles in the same project is wrong" (Gillespie et Lovelace, « Efficient collaboration »). Ces auteurs affectent avec `=`. Remarque (non tirée du livre) : le guide tidyverse recommande `<-`.

## 5. Versionner et collaborer

> "Keep your commits 'atomic': each one should only do one thing. Document your work with clear and concise commit messages, use the present tense, e.g.: 'Add analysis functions'." (Gillespie et Lovelace, « Efficient collaboration », section Commits)

- Une branche pour essayer sans risque ; "**never impose git**" à un collaborateur (même chapitre).
- Clés d'API dans `.Renviron`, jamais dans le code (« Efficient set-up »).

## 6. Écrire le papier dans un document dynamique

Quarto par défaut ; R Markdown (Gillespie et Lovelace) est plus ancien.
> "Quarto provides a unified authoring framework for data science, combining your code, its results, and your prose." (Wickham et al., « Quarto », https://r4ds.hadley.nz/quarto.html)

Aucun résultat recopié à la main. Citations : fichier `.bib` et style CSL (même chapitre).

## 7. Figer l'environnement

> "A rigorous approach is to use **renv**" (Wickham et al., « Quarto », section Workflow)

Gillespie et Lovelace conseillent des paquets à jour, mais admettent des versions fixes en équipe ou en production. Ce qu'ils citent pour cela date : remarque (non tirée du livre), `renv` remplace `packrat` et est aujourd'hui plus courant que le fichier `DESCRIPTION` pour déclarer les dépendances.

## 8. Demander de l'aide avec un exemple reproductible minimal

- "There are three things you need to include to make your example reproducible: required packages, data, and code." (Wickham et al., « Workflow: getting help », https://r4ds.hadley.nz/workflow-help.html)
- Le plus petit jeu de données possible (`dput`), testé dans une session propre (Gillespie et Lovelace, « Efficient learning », https://csgillespie.github.io/efficientR/learning.html).
- Remarque (non tirée du livre) : le paquet `reprex` aide ; ne pas diffuser de données confidentielles par `dput()`.

## Terminé quand

- le projet se réexécute depuis une session R neuve ;
- aucun chemin absolu, `setwd()`, `install.packages()` ni secret dans le code ;
- le document se compile et les versions des paquets sont consignées.

## Références

- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e édition, https://r4ds.hadley.nz/. Dépôt https://github.com/hadley/r4ds, commit `6c72633840568649c0a597f82b648a5eba65f3f5` (2026-12-23). Licence CC BY-NC-ND 3.0 United States. Réserves : année et éditeur de l'imprimé non vérifiés ; URL déduites, non testées ; modélisation et mégadonnées exclues ; certains chapitres (visualisation, transformation, import) repérés seulement.
- Gillespie, Colin et Robin Lovelace. *Efficient R Programming*, O'Reilly ; version en ligne https://csgillespie.github.io/efficientR/. Dépôt https://github.com/csgillespie/efficientR, commit `5e80d32421848c44e243c8c8edcd601081c762cd` (2025-02-27). Licence CC BY-NC-ND 3.0 US. Réserves : année de l'imprimé à vérifier avant la bibliographie ; pas de pagination ; URL déduites, non testées ; conseils sur les paquets et sur R en partie datés (`packrat`, `data_frame()`, `%>%`, R Markdown).
- Arel-Bundock, Vincent (2021). *Analyse causale*. Chapitre 1 (détection d'erreurs, exploration et test) et chapitre 21, annexe R. Pages imprimées. Réserve : le chapitre 21 montre `setwd` avec un chemin absolu, à remplacer par des chemins relatifs (remarque non tirée du livre).

Les deux licences NC-ND limitent la réutilisation : citations courtes attribuées, pas de redistribution adaptée des textes.
