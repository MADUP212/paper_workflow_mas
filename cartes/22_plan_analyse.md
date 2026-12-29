---
ordre: 22
fichier: "cartes/22_plan_analyse.md"
phase: "04 Méthode"
tache: "Écrire le plan d'analyse avant de voir les résultats"
livrable: "Modèle, quantité estimée (les cinq questions), erreurs types, tests et marge d'équivalence, analyses de robustesse prévues."
termine_quand: "Le plan est daté et ce qui est exploratoire est séparé de ce qui est un test."
validation_requise: false
couverture: "Partielle"
prealables: [7, 9, 10, 11, 12, 21]
section_du_projet: 22
ressources: ["fiches/fiche_19.md", "fiches/fiche_20.md", "fiches/principes_analyse.md", "fiches/outils.md"]
---

# 22. Écrire le plan d'analyse avant de voir les résultats

Phase 04 « Méthode ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/21_mesures.md`. Carte suivante : `cartes/23_ethique_donnees.md`.

Non documenté : préinscription, puissance statistique.

## But

Écrire, dater et figer le plan d'analyse avant de voir les résultats : pour chaque hypothèse, le modèle, la quantité estimée, les erreurs types, les tests et les analyses de robustesse, en séparant ce qui est un test de ce qui est exploratoire.

## Quand cette carte s'applique

En entier pour une étude quantitative qui teste des hypothèses. Pour une étude qualitative ou exploratoire, la préinscription est moins courante (livre d'outils, ch. 4) ; l'agent fait alors une version courte : pour chaque hypothèse ou attente, les observations qu'on ira chercher et ce qui la contredirait (section 7), datées de la même façon. Cette version courte est un choix du workflow, à confirmer.

## Ce qu'il faut avoir avant

- Les sections 7 (hypothèses), 9 (graphe et contrôles), 10 (stratégie d'identification), 11 (cas ou échantillon), 12 (menaces) et 21 (mesures) de `documentation/projet_de_recherche.md`, validées.
- Aucun résultat : les données n'ont pas encore été analysées. Si elles l'ont été, le dire en tête du plan.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- Le plan : `documentation/plan_analyse.md`, daté et versionné avec Git.
- `documentation/projet_de_recherche.md`, section 22 « Plan d'analyse » : le résumé, la date, et le registre de préinscription s'il y en a un.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Git | Dater et figer le plan par un dépôt de version | Le livre d'outils (ch. 4) ; la date du dépôt prouve que le plan précède l'analyse |
| OSF, ou AsPredicted pour un devis expérimental simple | Préinscription publique, si l'auteur le décide | Registres nommés par le livre d'outils (ch. 1 et 4). L'auteur dépose lui-même ; l'agent prépare le texte |
| R de base, `marginaleffects`, `sandwich`, `estimatr` | Nommer d'avance les fonctions prévues | Paquets des sources : Arel-Bundock (2021, p. 104) et marginaleffects |
| Fichier `documentation/projet_de_recherche.md` | Section 22 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Conduire la carte, reprendre les sections validées, tenir le plan (étapes 1, 2, 9, 11 et 12) | Sonnet |
| Raisonner les choix de méthode avec l'auteur : modèle, quantité, erreurs types, tests, robustesse (étapes 3 à 8, 10) | Opus |
| Relire le plan avant qu'il soit figé | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et les sections 7, 9 à 12 et 21. Demander à l'auteur s'il a déjà regardé des résultats ; si oui, l'écrire en tête du plan.
2. **Poser un test par hypothèse.** Pour chacune : les données, l'unité d'analyse, l'échantillon et ses filtres, la variable dépendante, la cause, les contrôles (ceux de la section 9, sans en ajouter), et le résultat qui la contredirait (section 7).
3. **Choisir le modèle selon la variable dépendante.** Continue, binaire, ordinale, nominale, de durée, censurée. Dire pourquoi, et nommer la fonction prévue. Garder une régression linéaire reste défendable, si la raison est écrite.
4. **Répondre aux cinq questions pour chaque quantité rapportée.** Quelle quantité ; pour quelles valeurs des variables ; pour chaque observation ou en moyenne ; quelle mesure d'incertitude ; quel test.
5. **Choisir les erreurs types.** Classiques, robustes, ou groupées, avec la raison tirée de la structure des données. Le choix du niveau de regroupement n'est pas couvert par la documentation : écrire « à sourcer ».
6. **Fixer les tests.** L'hypothèse nulle, le seuil, le test bilatéral par défaut. Si l'auteur veut pouvoir soutenir qu'un effet est négligeable, fixer maintenant la marge d'équivalence, à partir de sa connaissance du domaine.
7. **Dire quelle taille d'effet compterait.** En unités qui ont un sens pour le domaine. Un effet significatif mais minuscule sera rapporté comme tel.
8. **Lister les analyses de robustesse, et seulement celles-là.** Les reprendre des vérifications annoncées à la section 10 et des menaces de la section 12 ; y ajouter la recherche des observations influentes. Chaque analyse dit ce qu'elle vérifie.
9. **Séparer le confirmatoire de l'exploratoire.** Tout ce qui n'est pas au plan sera exploratoire, et présenté ainsi dans l'article. Une hypothèse née de l'exploration se teste sur d'autres données.
10. **Signaler ce qui manque.** La puissance statistique et la taille d'échantillon nécessaire ne sont pas couvertes par la documentation : écrire « à sourcer », sans donner de règle de mémoire.
11. **Dater et figer.** Faire relire, puis déposer le plan dans Git ; noter l'identifiant et la date du dépôt. Demander à l'auteur s'il veut une préinscription publique ; si oui, préparer le texte, que l'auteur dépose. À partir de là, tout écart au plan s'écrit avec sa raison.
12. **Écrire et s'arrêter.** Reporter le résumé dans la section 22, noter au journal des décisions les choix de méthode, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Lancer une analyse sur les vraies données pour « aider à choisir » le modèle.
- Ajouter un contrôle absent de la section 9, ou une analyse de robustesse après coup sans la marquer exploratoire.
- Modifier le plan figé : un changement est un écart daté, pas une réécriture.
- Donner de mémoire une règle de puissance, de taille d'échantillon ou de regroupement des erreurs types.
- Déposer une préinscription à la place de l'auteur.

## Fichiers du dépôt à consulter

- `fiches/fiche_19.md`, pour le modèle, les tests, les erreurs types et les observations influentes.
- `fiches/fiche_20.md`, pour les cinq questions et le test d'équivalence.
- `fiches/principes_analyse.md`, principes 16, 18 et 19.
- `fiches/outils.md`, pour la préinscription et Git.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. « JSS » : Arel-Bundock, Greifer et Heiss (2024) ; les pages sont celles du manuscrit avant mise en page.

**But, se lier les mains avant de voir les résultats**

> « Une fois le plan de recherche établi, il peut le préinscrire sur l'*Open Science Framework*. Le principe est simple. On dépose ses hypothèses, sa méthode et son plan d'analyse avant de collecter et d'analyser les données. On se lie ainsi les mains, dans le bon sens du terme. On ne peut plus ajuster ses hypothèses après coup pour qu'elles collent aux résultats, ni laisser tomber en silence ceux qui déçoivent. Un résultat négatif annoncé d'avance reste un résultat, et il épargne à d'autres de refaire le même chemin. » (Rivest et Ouellet 2026, ch. 1 ; les appels de note du livre sont retirés)

> "we can make the theory less restrictive (so that it covers a broader range of phenomena and is exposed to more opportunities for falsification), but we should not make it more restrictive without collecting new data to test the new version of the theory." (King, Keohane et Verba 1994, p. 22)

**Quand cette carte s'applique**

> « Cette pratique est de plus en plus répandue en recherche quantitative et expérimentale, où les hypothèses et les analyses statistiques peuvent être spécifiées à l'avance. En recherche qualitative ou exploratoire, la préinscription est moins courante, car la démarche repose souvent sur une approche itérative où les questions de recherche évoluent au contact des données. » (Cloutier et Gilbert 2026, ch. 4)

**Étape 3, le modèle selon la variable dépendante**

> "Par exemple, les variables binaires peuvent être analysées à l’aide d’un GLM probit; [...] les variables ordinales peuvent être analysées à l’aide d’un modèle probit ou logit ordinal; les variables nominales peuvent être analysées à l’aide d’un modèle multinomial probit ou logit; les variables de durée avec censure peuvent être analysées à l’aide d’un modèle de survie comme la régression de Cox; et les variables censurées peuvent être analysées à l’aide d’un modèle Tobit." (Arel-Bundock 2021, p. 267)

> "Finalement, même si la relation qui intéresse le chercheur n’est pas fondamentalement linéaire, les coefficients estimés par le modèle de régression par les moindres carrés s’interprètent tout de même comme une approximation linéaire de cette relation (Angrist et Pischke, 2008)." (Arel-Bundock 2021, p. 250)

**Étape 4, les cinq questions**

> "1. Quantity: What is the quantity of interest? Do we want to report a prediction or a function of predictions (average, difference, ratio, derivative, etc.)? 2. Grid: What predictor values are we interested in? Do we want to report estimates for the units in our dataset, or for hypothetical or representative individuals? 3. Aggregation: Do we report estimates for every observation in the grid or a global summary? 4. Uncertainty: How do we quantify uncertainty about our estimates? 5. Test: Which (non-)linear hypothesis or equivalence tests do we conduct?" (JSS, p. 5)

**Étape 5, les erreurs types**

> "Les erreurs robustes Huber-White tiennent compte de motifs arbitraires d’hétéroscédasticité; la procédure HAC produit des erreurs types consistantes en présence d’hétéroscédasticité et d’autocorrélation; et les erreurs en « clusters » permettent aux erreurs d’être corrélées au sein de groupes spécifiés par l’analyste" (Arel-Bundock 2021, p. 104, note 17)

**Étape 6, les tests**

> "Cette convention est répandue, mais il est important de noter que p = 0,05 est un seuil arbitraire et subjectif, qui ne nous vient pas d’un argumentaire théorique" (Arel-Bundock 2021, p. 71, note 9)

> "Les tests d’hypothèse nulle sont donc fondamentalement asymétriques : nous pouvons rejeter l’hypothèse nulle, mais jamais l’accepter." (Arel-Bundock 2021, p. 75)

> "The equivalence argument implements the Two One-Sided Tests (TOST) procedure, a method designed to establish statistical equivalence or to show that a meaningful difference does not exist (Lakens, Scheel, and Isager 2018)." (JSS, p. 9)

Fixer la marge d'équivalence avant l'analyse : précaution du workflow, dans l'esprit de la préinscription.

**Étape 7, la taille qui compte**

> "Il faut donc être très prudent pour ne pas confondre statistiquement significatif et important pour le domaine." (Arel-Bundock 2021, p. 76)

> "L’importance ou la magnitude d’un coefficient doit toujours être jugée en se référant à ces éléments contextuels." (Arel-Bundock 2021, p. 83)

**Étape 9, confirmatoire et exploratoire**

> "Lorsque l’analyse exploratoire suscite une nouvelle hypothèse, il faudra généralement tester cette hypothèse dans une banque de données différente." (Arel-Bundock 2021, p. 20, note 1)

> « Cette pratique améliore la qualité et la transparence des recherches, renforce la crédibilité des résultats, et facilite la reproductibilité. Elle permet également de revendiquer ses idées plus tôt et de distinguer clairement la recherche exploratoire (générer des hypothèses) de la recherche confirmatoire (tester des hypothèses). » (Cloutier et Gilbert 2026, ch. 4)

**Étape 11, la préinscription**

> « La préinscription consiste à planifier sa recherche avant de commencer et à soumettre ce plan à un registre public. Les hypothèses de départ, dérivées de la littérature, sont enregistrées sur la plateforme, et toute modification au devis initial peut être retracée. » (Cloutier et Gilbert 2026, ch. 4)

> « Outre *OSF*, d'autres registres accueillent la préinscription, comme *AsPredicted*, dont le formulaire court convient bien aux devis expérimentaux simples. » (Cloutier et Gilbert 2026, ch. 4 ; le lien du livre est retiré)

Le livre ne donne pas de marche à suivre pour remplir une préinscription.

**Passages à ne pas reprendre** : Arel-Bundock 2021, p. 73 (formulation de l'intervalle de confiance, coquille probable ; voir `fiches/fiche_19.md`).

**Sans source dans la documentation (choix à confirmer)**

- Le dépôt Git comme preuve de date, quand il n'y a pas de préinscription publique.
- La version courte pour une étude qualitative.
- « Un test par hypothèse » et la règle « seulement ces analyses de robustesse ».
- Non couverts, à sourcer : la puissance statistique, la taille d'échantillon, le niveau de regroupement des erreurs types.

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Arel-Bundock, Vincent, Noah Greifer et Andrew Heiss. 2024. « How to Interpret Statistical Models Using marginaleffects for R and Python ». *Journal of Statistical Software* 111 (9).
- Cloutier, Adrien et Jérémy Gilbert. 2026. « Outils de gestion de données : de l'entreposage personnel à la science ouverte » (ch. 4). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Rivest, Jozef et Catherine Ouellet. 2026. « Choisir ses outils de recherche à l'ère du numérique » (ch. 1). Dans le même ouvrage.

## Gabarit : `documentation/plan_analyse.md`

Le résumé et la date vont aussi dans la section 22 de `documentation/projet_de_recherche.md`.

```markdown
# Plan d'analyse : [titre de travail]

Écrit le : AAAA-MM-JJ        Figé par le dépôt Git : [identifiant, date]
Résultats déjà vus avant ce plan (non / oui, lesquels) :
Préinscription publique (non / oui : registre, lien, date) :

## Tests (un bloc par hypothèse)
### H1 : [énoncé, section 7]
Données et unité d'analyse :
Échantillon et filtres :
Variable dépendante (mesure, section 21) :
Cause (mesure) :
Contrôles (section 9, sans ajout) :
Modèle et fonction prévue, et pourquoi :
Quantité rapportée (les cinq questions) :
- Quantité :
- Valeurs des variables :
- Par observation ou en moyenne :
- Incertitude (type d'erreurs types, et pourquoi) :
- Test (hypothèse nulle, seuil, bilatéral ; marge d'équivalence s'il y a lieu) :
Taille d'effet qui compterait pour le domaine :
Résultat qui contredirait l'hypothèse :

## Analyses de robustesse prévues (et seulement celles-ci)
| Analyse | Ce qu'elle vérifie | Vient de (section 10, section 12, observations influentes) |
| --- | --- | --- |

## Exploratoire
Tout ce qui n'est pas ci-dessus sera présenté comme exploratoire.

## À sourcer
Puissance et taille d'échantillon :
Niveau de regroupement des erreurs types :

## Écarts au plan (après la date ci-dessus)
| Date | Écart | Raison |
| --- | --- | --- |
```
