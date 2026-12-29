---
ordre: 3
fichier: "cartes/03_question.md"
phase: "01 Sujet et question"
tache: "Formuler la question de recherche"
livrable: "La question, la comparaison nommée, et la réponse à « de quoi est-ce un cas ? »."
termine_quand: "La question dit si l'on explique des cas précis ou si l'on estime un effet moyen, et elle ne dépend pas des données disponibles."
validation_requise: false
couverture: "Documentée"
prealables: [1, 2]
section_du_projet: 3
ressources: ["fiches/fiche_02.md", "fiches/principes.md"]
---

# 03. Formuler la question de recherche

Phase 01 « Sujet et question ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/02_ecart.md`. Carte suivante : `cartes/04_validation_sujet.md`.

## But

Passer de l'écart à une question de recherche précise : dire ce qu'on cherche à faire, sur quoi, par comparaison avec quoi, et dans quelles limites.

## Ce qu'il faut avoir avant

- Les sections 1 « Problème » et 2 « Écart dans la littérature » de `documentation/projet_de_recherche.md`, validées.

## Où ça va

`documentation/projet_de_recherche.md`, section 3 « Question de recherche ».

## Outil et justification

- Fichier `documentation/projet_de_recherche.md` : document du projet, versionné dans le dépôt.
- Aucun autre outil : cette carte est un travail de formulation. Si une vérification dans la littérature devient nécessaire, revenir à `cartes/02_ecart.md`.

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Conduire la carte et remplir les tableaux avec l'auteur (étapes 1 à 7, 9 et 10) | Sonnet |
| Passer la question aux quatre tests (étape 8) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire les sections 1 et 2. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Partir de l'écart.** Découper le paragraphe d'écart en éléments et demander à l'auteur une première version de la question. Vérifier que chaque élément de l'écart s'y retrouve ; noter ceux qui manquent.
3. **Faire dire le but.** Une phrase : décrire, expliquer ou interpréter. Un but descriptif est légitime. Si l'auteur hésite entre deux buts, les garder tous les deux et dire lequel est principal.
4. **Si le but est d'expliquer, choisir la posture.** Expliquer un résultat dans un ou quelques cas précis, ou estimer l'effet moyen d'une cause dans une population. Reformuler la question selon le gabarit correspondant.
5. **Nommer la comparaison.** Demander : « par rapport à quoi ? » Une question causale compare au moins deux situations ; les écrire. Demander aussi ce qui se serait passé si la cause avait pris une autre valeur.
6. **Demander de quoi c'est un cas.** Nommer la classe de phénomènes à laquelle appartient ce qu'on étudie. La réponse fixe une première portée.
7. **Resserrer.** Remplir le tableau : concept étudié ; population, lieu et période ; résultat à décrire ou à expliquer ; conditions dans lesquelles on s'attend à ce que la réponse change. Vérifier ensuite quatre points : le concept est délimité ; la population et le contexte sont bornés ; le résultat peut être mesuré ou observé ; les données peuvent être obtenues dans les délais (pratique retenue, sans source citée).
8. **Passer la question aux quatre tests.**
   - Verbes : « influence », « améliore », « cause » n'apparaissent que si le but est d'expliquer.
   - Opérations : la question ne se réduit pas à « examiner la relation entre x et y ».
   - Indépendance : la question tient même sans les données auxquelles l'auteur pense.
   - Faisabilité : on voit quel genre de preuve y répondrait. Sinon, proposer de la recentrer sur l'effet d'une cause plutôt que sur toutes les causes d'un résultat.
9. **Faire écrire la question finale.** Une question, au plus deux sous-questions. L'auteur l'écrit ; l'agent peut proposer deux ou trois reformulations de sa phrase. Les hypothèses ne s'écrivent pas ici : elles viennent à `cartes/07_theorie_hypotheses.md`.
10. **Écrire et s'arrêter.** Reporter dans la section 3, noter dans `documentation/journal_de_recherche.md` le but et la posture retenus, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Choisir le but ou la posture à la place de l'auteur.
- Écrire des hypothèses, choisir une méthode ou des cas : c'est la phase 02.
- Élargir la question pour la rendre plus « importante ».
- Ajuster la question aux données disponibles.

## Fichiers du dépôt à consulter

- `fiches/fiche_02.md`, pour la posture, la comparaison et les amorces.
- `fiches/principes.md`, principes 2 « Dire ce qu'on cherche à faire » et 3 « Le but décide de la méthode ».
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. « rec. » : page d'un recueil de textes, à retrouver dans le livre avant de citer.

**Ce qu'est une question de recherche**

> "The theoretical or empirical puzzle that motivates a given study. It is also called a research problem." (Seawright et Collier 2010, p. 347, entrée « research question »)

**Étape 2, de l'écart à la question**

Chaque élément de l'écart se retrouve dans l'objectif (pratique retenue, sans source citée).

**Étape 3, dire le but**

> "Of course, we should always be explicit in clarifying whether the goal of a research project is description or explanation." (King, Keohane et Verba 1994, p. 75)

> "Good description is better than bad explanation." (King, Keohane et Verba 1994, p. 45)

> "Thick description and interpretation may serve as ends, not merely as spadework preparatory to explanation. Scholars may be interested in empathetic understanding, the interpretation of meanings, and detailed investigation of single (nonvarying) cases." (Caporaso 1995, p. 457)

Décrire ce qu'est une chose n'est pas l'expliquer :

> "But surely it strains our ordinary notion of explanation to say that answers to what-questions explain." (Dessler et Owen 2005, p. 599)

**Étape 4, la posture et les deux gabarits**

> "Thus, qualitative researchers will rephrase the research question as "What causes democracy in one or more particular cases?" Quantitative researchers will translate it differently: "What is the average causal effect of one or more independent variables on democracy?"" (Mahoney et Goertz 2006, p. 231)

> "By starting with cases and their outcomes and then moving backward toward the causes, qualitative analysts adopt a "causes-of-effects" approach to explanation." (Mahoney et Goertz 2006, p. 230)

**Étape 5, la comparaison**

> "In fact, there is no logically unique definition of “the causal effect of college education” since one cannot define a causal effect without at least two conditions. The conditions need not be the two listed here, but they must be very clearly identified." (King, Keohane et Verba 1994, p. 88)

> "Identifier la cause d’un effet, c’est poser une question hypothétique : que se serait-il passé dans un monde contre-factuel exactement identique au nôtre, mais où la cause aurait assumé une valeur différente?" (Arel-Bundock 2021, p. 9)

> "In a certain sense all research is comparative because it must use, implicitly or explicitly, some point of reference. Making the comparison explicit raises its value as scientific inquiry." (Przeworski et Salomon 1995, p. 4)

**Étape 6, de quoi est-ce un cas**

> "This self-consciousness can also be encouraged by insistently posing a question that, according to the traditional lore of the comparative politics subfield, should often be asked at doctoral dissertation defenses: "What is this a case of?"" (Collier 1995, p. 461)

> "Questions such as “what is this event a case of?” and “is this event a designated phenomenon?” are integral to selecting cases for study and designing and implementing research of these cases." (George et Bennett 2005, p. 275 rec.)

**Étape 7, resserrer**

> "All that we can aspire to is a collection of propositions specifying the conditions under which these impacts tend to vary." (Almond et Genco 1977, p. 495)

Concept, population et contexte, mesure, faisabilité (pratique retenue, sans source citée).

**Étape 8, les quatre tests**

Verbes causaux : « Améliore » ou « influence » annoncent une relation causale que le devis doit pouvoir soutenir (pratique retenue, sans source citée).

> "Some popularly-used phrases fall short of identifying recognizable research operations. For example, I will look at the relation between x and y is not informative." (Przeworski et Salomon 1995, p. 3)

> "What should not drive it, however, is the ready availability of data and technique." (Shapiro 2002, p. 611)

> "A proposed topic that cannot be refined into a specific research project permitting valid descriptive or causal inference should be modified along the way or abandoned." (King, Keohane et Verba 1994, p. 18)

> "One solution to the problem of indeterminacy would be to refocus the study on the effects of particular explanatory variables across a range of state action rather than on the causes of a particular set of effects, such as success in joint projects." (King, Keohane et Verba 1994, p. 120)

**Étape 9, la question et les hypothèses**

> "A tentative answer to a research question. In causal analysis, a hypothesis is a conjecture about the relationship between one or more independent variables and a dependent variable. Typically, a hypothesis is connected to a larger conceptual framework/theory." (Seawright et Collier 2010, p. 331, entrée « hypothesis »)

Le workflow sépare ici la question de l'hypothèse, comme le fait le glossaire ci-dessus.

Deux amorces possibles :

> "Questions that are clearly posed are an excellent way to begin a proposal: Are strong party systems conducive to democratic stability? [...] Stating your central point, hypothesis, or interpretation is also a good way to begin: Workers do not organize unions; unions organize workers." (Przeworski et Salomon 1995, p. 1)

**Références complètes**

- Almond, Gabriel A. et Stephen J. Genco. 1977. « Clouds, Clocks, and the Study of Politics ». *World Politics* 29 (4) : 489-522.
- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives*. Montréal : Presses de l'Université de Montréal.
- Caporaso, James A. 1995. « Research Design, Falsification, and the Qualitative-Quantitative Divide ». *American Political Science Review* 89 (2) : 457-460.
- Collier, David. 1995. « Translating Quantitative Methods for Qualitative Researchers: The Case of Selection Bias ». *American Political Science Review* 89 (2) : 461-466.
- Dessler, David et John Owen. 2005. « Constructivism and the Problem of Explanation: A Review Article ». *Perspectives on Politics* 3 (3) : 597-610.
- George, Alexander L. et Andrew Bennett. 2005. *Case Studies and Theory Development in the Social Sciences*, ch. 1. Cambridge, MA : MIT Press.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Mahoney, James et Gary Goertz. 2006. « A Tale of Two Cultures: Contrasting Quantitative and Qualitative Research ». *Political Analysis* 14 (3) : 227-249.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Seawright, Jason et David Collier. 2010. « Glossary ». Dans Henry E. Brady et David Collier (dir.), *Rethinking Social Inquiry*, 2e éd. Lanham : Rowman & Littlefield, 313-359.
- Shapiro, Ian. 2002. « Problems, Methods, and Theories in the Study of Politics ». *Political Theory* 30 (4) : 596-619.

## Gabarit : section 3 de `documentation/projet_de_recherche.md`

À placer dans le fichier créé par `cartes/01_probleme.md`, à la place de la ligne « (carte 3) ».

```markdown
## 3. Question de recherche

### De l'écart à la question
| Élément de l'écart | Où il se retrouve dans la question |
| --- | --- |

Première version de la question :

### But
Décrire / expliquer / interpréter :
Pourquoi ce but :

### Posture (si le but est d'expliquer)
Expliquer un résultat dans des cas précis / estimer l'effet moyen d'une cause :
Question reformulée selon la posture :

### Comparaison
Situation A :
Situation B :
Ce qui se serait passé si la cause avait pris une autre valeur :

### De quoi est-ce un cas ?
Classe de phénomènes :

### Resserrer
| Dimension | Précision |
| --- | --- |
| Concept étudié | |
| Population, lieu et période | |
| Résultat à décrire ou à expliquer | |
| Conditions où la réponse devrait changer | |

### Quatre tests
- [ ] Les verbes causaux correspondent au but
- [ ] La question nomme autre chose que « la relation entre x et y »
- [ ] La question tient sans les données disponibles
- [ ] On voit quel genre de preuve y répondrait

### Question finale (écrite par l'auteur)
Question :
Sous-questions (deux au plus) :
```
