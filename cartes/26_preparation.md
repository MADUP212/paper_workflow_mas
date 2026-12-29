---
ordre: 26
fichier: "cartes/26_preparation.md"
phase: "05 Données"
tache: "Préparer les données"
livrable: "Script de préparation et jeu de données nettoyé, reconstruit en une exécution."
termine_quand: "Chaque recodage est dans le script avec sa raison ; les clés des jointures sont vérifiées ; les lignes perdues sont expliquées."
validation_requise: false
couverture: "Documentée"
prealables: [21, 22, 25]
section_du_projet: 26
ressources: ["fiches/fiche_23.md", "fiches/fiche_22.md"]
---

# 26. Préparer les données

Phase 05 « Données ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/25_collecte.md`. Carte suivante : `cartes/27_exploration.md`.

## But

Écrire le script qui transforme les données brutes en jeu de données prêt à analyser, en une seule exécution, chaque recodage, chaque jointure et chaque exclusion portant sa raison.

## Ce qu'il faut avoir avant

- La section 25 « Collecte et provenance », validée : les fichiers bruts sont en place, intacts, avec leur documentation.
- Le livre de codes (section 21) et le plan d'analyse figé (section 22).
- Le journal de recherche à jour.

## Où ça va

- Le script : `code/02_preparation.R`.
- Le jeu préparé : `data/propre/`, produit par le script, jamais édité à la main.
- `documentation/projet_de_recherche.md`, section 26 « Préparation des données » : l'unité d'observation, la clé, le compte des lignes à chaque étape.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| R : tidyverse (`dplyr`, `tidyr`, `readr`), `haven` | Recoder, changer de forme, joindre, lire et écrire | Wickham et al., R for Data Science ; Arel-Bundock (2021) |
| R de base | `ifelse`, `saveRDS()`, `nrow()` | Arel-Bundock (2021, p. 336-337) ; Gillespie et Lovelace |
| Git | Versionner le script | Livre d'outils (ch. 4) |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Compter les lignes à chaque étape et vérifier les clés (étapes 2, 6 et 8) | Haiku |
| Conduire la carte, écrire le script par petits pas (étapes 1, 3 à 5, 7, 9 à 12) | Sonnet |
| Relire le script et la section avant validation | Fable |

L'auteur lit et exécute chaque bloc ; l'agent ne lit pas de données sensibles.

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche, la section 25, le livre de codes et le plan d'analyse. Si les fichiers bruts ne sont pas validés, s'arrêter et le dire.
2. **Faire déclarer l'unité d'observation et la clé.** Une ligne représente quoi ? Quelle variable, ou quel ensemble de variables, l'identifie de façon unique ? Vérifier qu'aucune clé n'est en double ni manquante.
3. **Déclarer les codes de valeurs manquantes et les types.** À partir du dictionnaire des codes de la source, pas par déduction : les valeurs comme 99 ou -99 deviennent des manquants, et chaque variable reçoit le bon type.
4. **Mettre les données en forme.** Une variable par colonne, une observation par ligne, une valeur par cellule. Identifier d'abord les variables et les observations, puis changer de forme si nécessaire.
5. **Recoder selon le livre de codes.** Les seuils et les catégories sont ceux fixés à la section 21 ; l'agent n'en invente pas. Partir d'une variable entièrement manquante et ne remplir que ce qui est connu. Chaque recodage porte un commentaire : sa raison, et l'entrée du livre de codes.
6. **Joindre en vérifiant.** Avant : la clé est unique et de même type des deux côtés. Après : comparer le nombre de lignes, et lister les lignes sans correspondance. Toute ligne gagnée ou perdue s'explique.
7. **Traiter les deux sortes de manquants.** Ceux qui sont écrits dans les données, et ceux qui tiennent à l'absence d'une ligne ; rendre les seconds visibles quand l'analyse le demande.
8. **Appliquer les exclusions prévues, et seulement celles-là.** Chaque filtre vient du plan d'analyse ou de la section 11. Compter les lignes avant et après chacun. Une exclusion non prévue est proposée à l'auteur, notée comme écart au plan, et reportée comme nœud de sélection à la section 9.
9. **Corriger par le code.** Une valeur impossible devient manquante, sans supprimer la ligne. Une erreur trouvée dans un fichier brut se corrige dans le script, avec l'explication ; le fichier brut ne change pas.
10. **Écrire le jeu préparé et tester.** Enregistrer dans un format qui garde les types. L'auteur redémarre R et relance le script d'un seul coup, depuis les fichiers bruts ; le résultat doit être identique.
11. **Ne pas analyser.** Aucun recodage ni aucune exclusion ne se décide d'après son effet sur les résultats ; la relation entre la cause et le résultat ne se regarde pas ici.
12. **Écrire et s'arrêter.** Reporter dans la section 26, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Modifier un fichier brut, ou corriger une valeur à la main.
- Supprimer des lignes sans compte ni raison.
- Fixer ou déplacer un seuil : il vient du livre de codes.
- Deviner le sens d'un code : il vient du dictionnaire de la source, sinon la question va à l'auteur.
- Écrire tout le script d'un coup, ou du code que l'auteur ne peut pas lire.

## Fichiers du dépôt à consulter

- `fiches/fiche_23.md`, pour le détail de chaque opération et ses listes de vérification.
- `fiches/fiche_22.md`, pour les règles du code.
- `cartes/21_mesures.md`, pour le livre de codes.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. Les livres en ligne n'ont pas de pages : la référence donne le chapitre et la section.

**But, une préparation qui fait partie de la recherche**

> "data processing is often seen as *dirty work*, an unpleasant necessity that must be endured before the *real*, *fun* and *important* work begins. This perception is wrong." (Gillespie et Lovelace, Efficient R Programming, ch. « Efficient data carpentry »)

**Étape 2, la clé**

> "A **primary key** is a variable or set of variables that uniquely identifies each observation." (Wickham et al., R for Data Science, ch. « Joins »)

**Étape 3, les codes de valeurs manquantes**

> "If possible, handle this when reading in the data, for example, by using the `na` argument to `readr::read_csv()`, e.g., `read_csv(path, na = "99")`." (Wickham et al., ch. « Missing values », section « Fixed values »)

**Étape 4, la forme des données** (liste des auteurs)

> "1. Each variable is a column; each column is a variable. 2. Each observation is a row; each row is an observation. 3. Each value is a cell; each cell is a single value." (Wickham et al., ch. « Data tidying », section « Tidy data »)

> "Getting your data into this format requires some work up front, but that work pays off in the long term." (Wickham et al., ch. « Data tidying », section « Introduction »)

**Étape 5, recoder prudemment**

> « Pour ce faire, nous créons une variable où toutes les [...] observations sont manquantes et nous remplissons graduellement l’information connue » (Arel-Bundock 2021, p. 336-337)

**Étape 7, les deux sortes de manquants**

> "An explicit missing value is the presence of an absence." "An implicit missing value is the absence of a presence." (Wickham et al., ch. « Missing values », section « Implicit missing values »)

**Étape 9, corriger par le code**

> "If you discover an error in a data file, never modify it directly, but instead write code to correct the value." "Explain why you made the fix." (Wickham et al., ch. « Quarto », section « Workflow »)

> "Before reading in a single line of data, it is worth considering a general principle for reproducible data management: never modify raw data files. Raw data should be seen as read-only, and contain information about its provenance." (Gillespie et Lovelace, ch. « Efficient input/output »)

Valeur impossible remplacée par un manquant, sans supprimer la ligne : Wickham et al., ch. « Exploratory data analysis » (résumé, sans citation).

**Étape 10, pouvoir relancer**

> "With your R scripts (and your data files), you can recreate the environment." (Wickham et al., ch. « Workflow: scripts and projects », section « What is the source of truth? »)

**Étape 11, ne pas décider d'après les résultats**

> "we can make the theory less restrictive (so that it covers a broader range of phenomena and is exposed to more opportunities for falsification), but we should not make it more restrictive without collecting new data to test the new version of the theory." (King, Keohane et Verba 1994, p. 22)

King, Keohane et Verba parlent de la théorie ; le workflow l'étend aux recodages et aux exclusions décidés après coup (extension du workflow).

**Sans source dans la documentation (choix à confirmer)**

- Le compte des lignes avant et après chaque exclusion (les sources le demandent pour les jointures).
- Le report d'une exclusion non prévue comme écart au plan et comme nœud de sélection.
- Le renvoi de chaque recodage à une entrée du livre de codes.

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Gillespie, Colin et Robin Lovelace. *Efficient R Programming*. [https://csgillespie.github.io/efficientR/](https://csgillespie.github.io/efficientR/)
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e éd. [https://r4ds.hadley.nz/](https://r4ds.hadley.nz/)

## Gabarit : section 26 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 25.

```markdown
## 26. Préparation des données

Script :            Jeu préparé (fichier, format) :
Unité d'observation (une ligne représente) :
Clé :            Unique et sans manquant (vérifié le) :

### Codes de valeurs manquantes déclarés
| Variable | Code dans le brut | Source (dictionnaire des codes, page) |
| --- | --- | --- |

### Recodages
| Variable créée | À partir de | Règle (entrée du livre de codes) | Raison |
| --- | --- | --- | --- |

### Jointures
| Tables jointes | Clé | Lignes avant | Lignes après | Lignes sans correspondance, et explication |
| --- | --- | --- | --- | --- |

### Compte des lignes
| Étape | Lignes avant | Lignes après | Prévue au plan ou à la section 11 ? | Raison |
| --- | --- | --- | --- | --- |

Exclusions non prévues (écart au plan, nœud de sélection reporté à la section 9) :
Corrections d'erreurs du brut faites par le code, et pourquoi :

### Test
Session R neuve, script relancé d'un coup depuis le brut par l'auteur le :
Résultat identique (oui / non) :
```
