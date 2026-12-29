---
ordre: 27
fichier: "cartes/27_exploration.md"
phase: "05 Données"
tache: "Regarder les données avant de modéliser"
livrable: "Figures et statistiques descriptives de chaque variable clé."
termine_quand: "Les valeurs impossibles et les codes manquants déguisés ont été cherchés ; ce qui a été découvert en explorant est noté comme exploratoire."
validation_requise: false
couverture: "Documentée"
prealables: [21, 22, 26]
section_du_projet: 27
ressources: ["fiches/fiche_21.md", "fiches/fiche_19.md", "fiches/fiche_23.md"]
---

# 27. Regarder les données avant de modéliser

Phase 05 « Données ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/26_preparation.md`. Carte suivante : `cartes/28_estimation.md`.

## But

Regarder chaque variable clé, par une figure et par quelques chiffres, pour trouver les erreurs de données avant d'estimer quoi que ce soit, et noter comme exploratoire tout ce qu'on découvre en chemin.

## Ce qu'il faut avoir avant

- La section 26 « Préparation des données », validée, et le jeu préparé.
- Le plan d'analyse figé (section 22) et le livre de codes (section 21).
- Le journal de recherche à jour.

## Où ça va

- Le script : `code/03_exploration.R`. Ses figures et tableaux : `resultats/exploration/`.
- `documentation/projet_de_recherche.md`, section 27 « Exploration » : anomalies trouvées, corrections demandées, idées notées comme exploratoires.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| R : `ggplot2` | Figures de distribution | Choix du livre d'outils (ch. 7) ; Chang, R Graphics Cookbook |
| R : `dplyr` (tidyverse) et R de base | Effectifs, manquants, étendue, moyenne et médiane | Wickham et al., R for Data Science |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Écrire le bloc de figures et de statistiques de chaque variable (étape 3) | Haiku |
| Conduire la carte, lire les sorties avec l'auteur, chercher les anomalies (étapes 1, 2, 4 à 11) | Sonnet |
| Relire la section avant validation | Fable |

L'auteur exécute le script. L'agent ne voit que des sorties sans donnée sensible.

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche, la section 26 et le plan d'analyse. Si la préparation n'est pas validée, s'arrêter et le dire.
2. **Lister les variables clés.** Celles du plan d'analyse : la variable dépendante, la cause, les contrôles, les variables qui servent aux filtres, les identifiants.
3. **Regarder chaque variable, une à la fois.** Une figure de sa distribution, qui montre les données elles-mêmes : histogramme avec plusieurs largeurs de classe pour une variable continue, barres pour une variable catégorielle. Puis les chiffres : effectif, manquants, minimum, maximum, moyenne et médiane.
4. **Chercher ce qui cloche.** Valeurs impossibles ; codes de valeurs manquantes déguisés, comme -99 ou 0 ; pics suspects ; catégories presque vides ; doublons. Comparer aux chiffres que publie la source, quand il y en a.
5. **Regarder les manquants.** Combien par variable, et dans quels groupes. Si les manquants se concentrent quelque part, le reporter comme menace de sélection à la section 12.
6. **Vérifier qu'il y a de quoi estimer.** La cause varie-t-elle assez ? Y a-t-il des combinaisons de la cause et des contrôles sans aucune observation ? Le dire maintenant, plutôt que de le découvrir dans les erreurs types.
7. **Faire les vérifications de validité prévues** à la section 21 : par exemple, deux indicateurs du même concept vont-ils ensemble ?
8. **Tracer la relation entre la cause et la variable dépendante, sans rien estimer.** Un nuage de points, ou des distributions par groupe, pour voir la forme de la relation et les observations qui s'écartent. Le plan d'analyse reste figé : si ce que l'on voit donne envie de changer le modèle, une transformation ou une exclusion, c'est un écart au plan, écrit avec sa raison avant d'estimer.
9. **Corriger à la bonne place.** Une anomalie se corrige dans `code/02_preparation.R`, avec sa raison, puis tout est relancé ; rien ne se corrige dans le script d'exploration ni à la main.
10. **Noter ce qui est exploratoire.** Toute idée, relation ou hypothèse née en regardant les données est écrite dans la section 27 avec la mention « exploratoire » ; elle ne rejoint pas les tests du plan.
11. **Écrire et s'arrêter.** Reporter dans la section 27, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Estimer un modèle.
- Changer le modèle prévu d'après une figure sans l'écrire comme écart au plan.
- Supprimer une valeur extrême parce qu'elle gêne.
- Corriger une donnée ailleurs que dans le script de préparation.
- Faire entrer dans le plan d'analyse une hypothèse née de l'exploration.
- Soigner l'apparence des figures : celles de l'article ont leur propre carte, `cartes/30_figures.md`.

## Fichiers du dépôt à consulter

- `fiches/fiche_21.md`, pour choisir le graphique selon la tâche.
- `fiches/fiche_19.md`, section « Avant d'estimer : regarder les données ».
- `fiches/fiche_23.md`, section « Inspecter à l'œil et aux chiffres ».
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés.

**But, regarder avant de modéliser**

> "plusieurs auteurs ont montré que toute analyse descriptive ou causale devrait débuter par une inspection visuelle des données." (Arel-Bundock 2021, p. 19)

> "Cet exemple illustre pourquoi les statistiques descriptives ne suffisent pas toujours. Si on veut comprendre nos données, il faut les visualiser." (Arel-Bundock 2021, p. 20)

> "EDA is an important part of any data analysis, even if the primary research questions are handed to you on a platter, because you always need to investigate the quality of your data." (Wickham et al., R for Data Science, ch. « Exploratory data analysis », section « Introduction »)

> « La visualisation permet de valider les données, de déceler des anomalies, de découvrir des motifs et de formuler des hypothèses. » (Bouillon et Cadieux 2026, ch. 7)

**Étape 3, montrer les données elles-mêmes**

> "Pour préserver l’intégrité de l’analyse, il est souvent utile de privilégier les graphiques qui montrent les données elles-mêmes, plutôt qu’une transformation de ces données." (Arel-Bundock 2021, p. 24)

Essayer plusieurs largeurs de classe, la valeur par défaut étant arbitraire : Chang, R Graphics Cookbook, ch. 6, « Making a Basic Histogram » (résumé, sans citation).

**Étape 4, ce que l'œil attrape**

> « Une inspection visuelle des données permet souvent de découvrir certaines erreurs survenues au moment de la collecte ou du nettoyage des données. » (Arel-Bundock 2021, p. 20)

> "The key to asking good follow-up questions will be to rely on your curiosity (What do you want to learn more about?) as well as your skepticism (How could this be misleading?)." (Wickham et al., ch. « Exploratory data analysis », section « Variation »)

Codes de valeurs manquantes déguisés, comme -99 : Arel-Bundock 2021, p. 20 (résumé, sans citation).

**Étape 6, assez de variation**

> "L’incertitude est plus grande lorsque : 1. L’échantillon est petit (n). 2. Le modèle fait de grandes erreurs de prédiction (σε). 3. La variable explicative contient peu de variation, et donc peu d’information (σX)." (Arel-Bundock 2021, p. 85)

**Étapes 8 et 10, explorer n'est pas tester**

> "Lorsque l’analyse exploratoire suscite une nouvelle hypothèse, il faudra généralement tester cette hypothèse dans une banque de données différente." (Arel-Bundock 2021, p. 20, note 1)

> "If two variables covary, you can use the values of one variable to make better predictions about the values of the second. If the covariation is due to a causal relationship (a special case), then you can use the value of one variable to control the value of the second." (Wickham et al., ch. « Exploratory data analysis », section « Patterns and models »)

**Étape 9, corriger par le code**

> "If you discover an error in a data file, never modify it directly, but instead write code to correct the value." "Explain why you made the fix." (Wickham et al., ch. « Quarto », section « Workflow »)

**Sans source dans la documentation (choix à confirmer)**

- L'étape 8 : les sources disent de regarder les données avant de modéliser, et de séparer l'exploration du test ; elles ne disent pas où tracer la relation testée. Lecture courante retenue : on la trace ici, et tout changement qui en découle est un écart au plan.
- La comparaison avec les chiffres publiés par la source (étape 4).
- La recherche des combinaisons sans observation (étape 6).

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Bouillon, Alexandre et Hubert Cadieux. 2026. « Outils de visualisation graphique : de l'exploration à la communication scientifique » (ch. 7). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Chang, Winston. *R Graphics Cookbook*, 2e éd. [https://r-graphics.org/](https://r-graphics.org/)
- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e éd. [https://r4ds.hadley.nz/](https://r4ds.hadley.nz/)

## Gabarit : section 27 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 26.

```markdown
## 27. Exploration

Script :            Sorties :            Exécuté par l'auteur le :

### Variables clés
| Variable | Rôle (dépendante, cause, contrôle, filtre) | Figure | Effectif | Manquants | Min | Max | Moyenne / médiane | Concorde avec la source ? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

### Anomalies
| Variable | Anomalie (valeur impossible, code déguisé, pic, doublon, catégorie presque vide) | Correction demandée dans 02_preparation.R, et raison | Faite le |
| --- | --- | --- | --- |

### Manquants
Où ils se concentrent :            Reporté à la section 12 (oui / non) :

### De quoi estimer
La cause varie-t-elle assez ? :
Combinaisons de la cause et des contrôles sans observation :

### Vérifications de validité (section 21)
| Mesure | Vérification | Résultat |
| --- | --- | --- |

### Exploratoire (ne rejoint pas les tests du plan)
-

### Relation entre la cause et la variable dépendante (tracée, non estimée)
Figure :            Forme observée :            Observations qui s'écartent :
Écarts au plan qui en découlent (écrits avant d'estimer, avec leur raison) :
```
