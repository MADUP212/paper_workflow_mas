---
ordre: 11
fichier: "cartes/11_cas_echantillon.md"
phase: "02 Devis"
tache: "Sélectionner les cas ou l'échantillon"
livrable: "L'univers des cas, la règle de sélection, la liste des cas et la raison de chaque choix."
termine_quand: "La règle de sélection n'est pas liée au résultat, ou l'écart est justifié par le but ; la section sur la sélection est écrite."
validation_requise: false
couverture: "Documentée"
prealables: [6, 7, 8, 9, 10]
section_du_projet: 11
ressources: ["fiches/fiche_06.md", "fiches/fiche_07.md", "fiches/fiche_17.md"]
---

# 11. Sélectionner les cas ou l'échantillon

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/10_identification.md`. Carte suivante : `cartes/12_menaces.md`.

## But

Définir l'univers des cas, écrire la règle de sélection avant de choisir, retenir les cas ou l'échantillon, et donner la raison de chaque choix, de façon que la sélection ne décide pas d'avance du résultat.

## Ce qu'il faut avoir avant

- Les sections 6 à 10 de `documentation/projet_de_recherche.md`, validées : type de devis, hypothèses et leur domaine d'application, concepts, graphe et stratégie d'identification s'il y a lieu.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

`documentation/projet_de_recherche.md`, section 11 « Cas ou échantillon ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Fichier `documentation/projet_de_recherche.md` | Tableau de l'univers, règle de sélection, liste des cas | Document du projet, versionné dans le dépôt |
| Zotero (API) | Source de chaque valeur inscrite au tableau de l'univers | `CLAUDE.md` : aucune valeur sans source |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Remplir le tableau de l'univers à partir de sources nommées (étape 3) | Haiku |
| Conduire la carte, faire écrire la règle, dresser la liste des cas (étapes 1, 2, 4, 6 à 8, 10 et 11) | Sonnet |
| Chercher un lien entre la règle et le résultat, et les cas qui contrediraient (étapes 5 et 9) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 6 à 10. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Faire définir l'univers.** À partir du domaine d'application des hypothèses (section 7) et des définitions (section 8) : tous les cas auxquels l'hypothèse devrait s'appliquer. Dire aussi ce qui en est exclu, et pourquoi.
3. **Survoler tout l'univers.** Dresser le tableau : un cas par ligne, la valeur de la cause, et celle du résultat si elle est connue. Chaque valeur porte sa source ; une valeur sans source reste vide. Si l'univers est trop grand pour être listé, le décrire et dire d'où viendrait une liste.
4. **Faire écrire la règle de sélection, avant de retenir un seul cas.**
   - Pour tester une hypothèse : faire varier la cause, sans regarder le résultat.
   - Pour explorer : une sélection sur le résultat peut se défendre, à condition de le dire et de prévoir un test ailleurs.
   - Avec peu de cas : des cas comparables, semblables sur ce qu'on veut tenir constant et différents sur ce qu'on veut relier.
5. **Vérifier que la règle n'est pas liée au résultat.** Quatre questions : la région ou la période sert-elle de substitut au résultat ? Des cas ont-ils disparu avant d'être observables ? La date de fin coïncide-t-elle avec un sommet ou un creux du résultat ? L'accès aux données ou l'importance historique est-il le seul motif ?
6. **Appliquer la règle et dresser la liste.** Pour chaque cas retenu : la raison, par rapport à la règle. Prévoir des issues contrastées, et des cas négatifs où le résultat était possible. Signaler un cas où la théorie devrait le moins bien tenir, ou le mieux, s'il y en a un.
7. **Si le devis repose sur peu de cas.** Dire d'où viendra la variation : dans le temps, entre sous-unités, ou les deux. Compter les observations, pas seulement les cas. Si l'auteur raisonne par comparaison à la manière de Mill, lui faire justifier les six postulats de Lieberson.
8. **Si le devis repose sur un échantillon.** Décrire la population, la source de la liste, le mode de sélection et la non-réponse attendue ; reporter chaque filtre comme nœud de sélection à la section 9. La taille de l'échantillon et la puissance statistique ne sont pas couvertes par la documentation : écrire « à sourcer ».
9. **Chercher ce qui contredirait.** Proposer à l'auteur, un à la fois, les cas de l'univers qui semblent aller contre l'hypothèse et qui ne sont pas retenus. Pour chacun, l'auteur dit pourquoi il est écarté, ou le retient.
10. **Faire écrire la section sur la sélection.** Par l'auteur, ou par l'agent selon la règle de rédaction de `CLAUDE.md`, à partir de la règle et du tableau des cas : comment et pourquoi les cas ont été choisis, ce qu'ils permettent de conclure, et à quel ensemble plus large les conclusions s'étendent ou ne s'étendent pas.
11. **Écrire et s'arrêter.** Reporter dans la section 11, noter au journal des décisions la règle et les cas écartés, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Choisir les cas à la place de l'auteur.
- Inscrire au tableau une valeur tirée de sa mémoire.
- Retenir un cas parce qu'il confirme l'hypothèse, ou en écarter un parce qu'il la gêne.
- Donner de mémoire une règle de taille d'échantillon ou de puissance.

## Fichiers du dépôt à consulter

- `fiches/fiche_06.md`, pour la liste de contrôle et les pièges.
- `fiches/fiche_07.md`, pour le travail avec peu de cas.
- `fiches/fiche_17.md`, pour le biais de sélection dans un échantillon.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. « rec. » : page du recueil de textes.

**Étape 2, l'univers**

> "The two tasks crucial to testing any hypothesis are to identify the universe of cases to which the hypothesis should apply, and to find or develop measures of the variables." (Geddes 1990, p. 134)

**Étape 3, survoler tout l'univers**

King, Keohane et Verba 1994, p. 146, à propos de Kohli (résumé, sans citation).

**Étape 4, la règle de sélection**

> "As just noted, the best “intentional” design selects observations to ensure variation in the explanatory variable (and any control variables) without regard to the values of the dependent variables." (King, Keohane et Verba 1994, p. 140)

> "One can, however, make valid inferences from any sample selected by some rule not correlated with the dependent variable." (Geddes 1990, p. 135)

> "In addition, in the early stages of a research program, selection on the dependent variable can serve the heuristic purpose of identifying the potential causal paths and variables leading to the dependent variable of interest. Later, the resulting causal model can be tested against cases in which there is variation on the dependent variable." (George et Bennett 2005, p. 283 rec.)

> "In this context, “comparable” means: similar in a large number of important characteristics (variables) which one wants to treat as constants, but dissimilar as far as those variables are concerned which one wants to relate to each other." (Lijphart 1971, p. 687)

Avec peu de cas, choisir de façon raisonnée plutôt qu'au hasard : King, Keohane et Verba 1994, p. 125-126 (résumé, sans citation).

**Étape 5, la règle et le résultat**

> "Geographical area is correlated with growth, and consequently the selection of cases by geographical location amounts, in effect, to selection on the dependent variable." (Geddes 1990, p. 138)

> "The selection problem in this instance is that the analyst chooses as the endpoint for the study a year in which the variable to be explained has attained some high or low point." (Geddes 1990, p. 146)

Biais de survie : Geddes 1990, p. 135 ; King, Keohane et Verba 1994, p. 135-136. Importance historique ou facilité d'accès comme seuls motifs : George et Bennett 2005, p. 284 rec. (résumés, sans citation).

**Étape 6, quels cas retenir**

> "In general, it is productive to build in a comparison of contrasting outcomes." (Collier 1995, p. 465)

> "But the (0,0,0) cases provide less leverage for causal inference (Braumoeller and Goertz 2000). In fact, in most of these cases, the outcome of interest is not even possible and thus the cases are regarded as irrelevant (Mahoney and Goertz 2004)." (Mahoney et Goertz 2006, p. 240)

> "A crucial case is one in which a theory that passes empirical testing is strongly supported and one that fails is strongly impugned. Since cases suitable for such doubly discriminating tests are rare, Eckstein emphasized the inferential value of instances where a theory fails to fit a case in which it is most likely to be true, and hence the theory is strongly undermined, or fits a case in which it is least likely to be true, and thus is convincingly supported." (George et Bennett 2005, p. 270 rec.)

**Étape 7, peu de cas**

> "Type I case studies examine variation in a single unit over time, thus preserving the primary unit of analysis. Other case studies break down this primary unit into subunits, which are then subjected to covariational analysis—either synchronically (type II) or synchronically and diachronically (type III)." (Gerring 2004, p. 343)

> "A single unit observed at a single point in time without the addition of within-unit cases offers no evidence whatsoever of a causal proposition." (Gerring 2004, p. 344)

> "To dispel the confusion surrounding these issues, a sharp distinction must be drawn between the concept of a *case* understood as a single unit where the outcome being investigated is unit-level variation and the concept of an *observation* understood as a piece of data drawn from that unit and pertinent to the theories being examined." (Hall 2003, p. 396)

> "If we want more observations in order to test the theory or hypothesis, we can obtain them in one of three ways: we can observe more units, make new and different measures of the same units, or do both—observe more units while using new measures." (King, Keohane et Verba 1994, p. 218)

> "The methods require very strong assumptions: a deterministic set of forces, the existence of only one cause, the absence of interaction effects, confidence that all possible causes are measured, the absence of measurement errors, and the assumption that the same clean pattern would occur if data were obtained for all relevant cases." (Lieberson 1991, p. 315-316)

**Étape 9, ne pas choisir ce qui confirme**

> "The most damaging consequences arise from selecting only cases whose independent *and* dependent variables vary as the favored hypothesis suggests, ignoring cases that appear to contradict the theory, and overgeneralizing from these cases to wider populations." (George et Bennett 2005, p. 284 rec.)

**Étape 10, écrire la sélection et sa portée**

Dire comment et pourquoi les cas ont été choisis : King, Keohane et Verba 1994, p. 199 (résumé, sans citation).

> "Writers should be clear about which propositions are intended to describe the unit under study and which are intended to apply to a broader set of units." (Gerring 2004, p. 345)

> "It is often more appropriate to settle for a defensible claim that the presence of a variable “favors” an outcome, or is what historians often term a “contributing cause,” which may or may not be a necessary condition." (George et Bennett 2005, p. 286 rec.)

**Sans source dans la documentation**

- L'étape 8 : la documentation ne couvre ni l'échantillonnage probabiliste, ni la taille d'échantillon, ni la puissance. La description demandée (population, liste, mode de sélection, non-réponse) est un choix du workflow, à confirmer et à sourcer.
- Écrire la règle avant de retenir un cas (étape 4) : ordre choisi par le workflow, dans l'esprit des sources.

**Références complètes**

- Collier, David. 1995. « Translating Quantitative Methods for Qualitative Researchers: The Case of Selection Bias ». *American Political Science Review* 89 (2) : 461-466.
- Geddes, Barbara. 1990. « How the Cases You Choose Affect the Answers You Get: Selection Bias in Comparative Politics ». *Political Analysis* 2 : 131-150.
- George, Alexander L. et Andrew Bennett. 2005. *Case Studies and Theory Development in the Social Sciences*, ch. 1. Cambridge, MA : MIT Press.
- Gerring, John. 2004. « What Is a Case Study and What Is It Good for? ». *American Political Science Review* 98 (2) : 341-354.
- Hall, Peter A. 2003. « Aligning Ontology and Methodology in Comparative Research ». Dans James Mahoney et Dietrich Rueschemeyer (dir.), *Comparative Historical Analysis in the Social Sciences*. Cambridge : Cambridge University Press, 373-404.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Lieberson, Stanley. 1991. « Small N's and Big Conclusions: An Examination of the Reasoning in Comparative Studies Based on a Small Number of Cases ». *Social Forces* 70 (2) : 307-320.
- Lijphart, Arend. 1971. « Comparative Politics and the Comparative Method ». *American Political Science Review* 65 (3) : 682-693.
- Mahoney, James et Gary Goertz. 2006. « A Tale of Two Cultures: Contrasting Quantitative and Qualitative Research ». *Political Analysis* 14 (3) : 227-249.

## Gabarit : section 11 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 10.

```markdown
## 11. Cas ou échantillon

### Univers
Tous les cas auxquels l'hypothèse devrait s'appliquer :
Ce qui en est exclu, et pourquoi :

### Tableau de l'univers
| Cas | Valeur de la cause | Source | Résultat (si connu) | Source |
| --- | --- | --- | --- | --- |

### Règle de sélection (écrite avant de retenir un cas)
But de la sélection (tester / explorer) :
Règle :

### La règle est-elle liée au résultat ?
- [ ] La région ou la période ne sert pas de substitut au résultat
- [ ] Aucun cas disparu avant d'être observable n'est oublié
- [ ] La date de fin ne coïncide pas avec un sommet ou un creux du résultat
- [ ] L'accès ou l'importance historique n'est pas le seul motif

### Cas retenus
| Cas | Raison, par rapport à la règle | Rôle (issue contrastée, cas négatif possible, cas le plus ou le moins probable) |
| --- | --- | --- |

### Cas qui contrediraient, non retenus
| Cas | Pourquoi écarté, ou retenu après examen |
| --- | --- |

### Si peu de cas
D'où vient la variation (dans le temps, entre sous-unités, les deux) :
Nombre de cas / nombre d'observations :
Postulats de Lieberson à justifier, s'il y a lieu :

### Si échantillon
Population :
Source de la liste :
Mode de sélection :
Non-réponse attendue, et nœud de sélection reporté à la section 9 :
Taille et puissance : à sourcer

### Section sur la sélection (écrite par l'auteur)
Comment et pourquoi ces cas :
Ce qu'ils permettent de conclure :
À quel ensemble plus large les conclusions s'étendent, ou non :
```
