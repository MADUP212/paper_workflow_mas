---
ordre: 6
fichier: "cartes/06_but_type_devis.md"
phase: "02 Devis"
tache: "Dire le but et choisir le type de devis"
livrable: "Une phrase sur le but (décrire, expliquer ou interpréter) et le type de devis retenu, avec sa justification."
termine_quand: "Le choix est justifié par le but et par l'état de la littérature, et les solutions écartées sont nommées."
validation_requise: false
couverture: "Documentée"
prealables: [3, 5]
section_du_projet: 6
ressources: ["fiches/fiche_05.md", "fiches/principes.md"]
---

# 06. Dire le but et choisir le type de devis

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/05_revue_cadrage.md`. Carte suivante : `cartes/07_theorie_hypotheses.md`.

## But

Confirmer le but de la recherche après la revue narrative, puis choisir le type de devis qui convient à ce but, en nommant les options écartées.

## Ce qu'il faut avoir avant

- La section 3 « Question de recherche » (but, posture, comparaison) et la section 5 « Revue narrative de cadrage » de `documentation/projet_de_recherche.md`, validées.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

`documentation/projet_de_recherche.md`, section 6 « But et type de devis ».

## Outil et justification

- Fichier `documentation/projet_de_recherche.md` : document du projet, versionné dans le dépôt.
- Aucun autre outil : c'est une carte de raisonnement. Les outils d'analyse se choisissent à la phase 04.

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Conduire la carte, remplir les tableaux avec l'auteur (étapes 1, 2, 6 à 10) | Sonnet |
| Examiner ce qu'on suppose du monde et passer les options en revue (étapes 3 à 5) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 3 et 5. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Reprendre le but.** Recopier le but et la posture de la section 3, sans les refaire. Demander à l'auteur si la revue narrative les a changés. Si oui, rouvrir `cartes/03_question.md` plutôt que corriger ici.
3. **Faire dire ce qu'on suppose du monde.** Une question à la fois : combien de cas existent, et sont-ils indépendants ? Le résultat dépend-il de peu de causes, ou de combinaisons de causes ? Plusieurs chemins mènent-ils au même résultat ? L'effet est-il le même partout ? Noter les réponses : elles décident de la méthode.
4. **Si le but est d'expliquer, poser la question de départ.** Quelle option se rapproche le plus de l'idéal expérimental, compte tenu de ce qui est faisable ?
5. **Passer les options en revue, une à une.** Régression, méthode comparative, étude de cas, expérience, ethnographie, devis mixte. Pour chacune, remplir le tableau : les conditions de la source sont-elles remplies ici ? Que permettrait-elle de dire ? Que ne permettrait-elle pas de dire ? Ne pas partir d'une méthode préférée.
6. **Tenir compte de la littérature.** À partir de la section 5, dire quel type d'études domine le champ et ce qui y manque.
7. **Vérifier la faisabilité.** Données et accès, temps, compétences, approbation éthique. Une option infaisable est écartée, et la raison est écrite.
8. **Si une étude de cas est retenue, dire son type.** L'une des six catégories de Lijphart.
9. **Faire choisir et écrire l'auteur.** Une phrase sur le but, une sur le type de devis, la justification par le but et par la littérature, les options écartées avec leur raison, et ce que ce devis ne permettra pas de conclure.
10. **Écrire et s'arrêter.** Reporter dans la section 6, noter le choix au journal des décisions, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Choisir le type de devis à la place de l'auteur.
- Traiter la méthode quantitative comme le choix par défaut, ou juger une option sans égard au but.
- Choisir les cas, les variables ou la stratégie d'identification : ce sont les cartes suivantes.
- Taire ce que le devis retenu ne permettra pas de dire.

## Fichiers du dépôt à consulter

- `fiches/fiche_05.md`, pour les conditions de chaque option et le tableau des dix contrastes de Mahoney et Goertz.
- `fiches/principes.md`, principes 2 « Dire ce qu'on cherche à faire » et 3 « Le but décide de la méthode ».
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. « rec. » : page d'un recueil de textes.

**Étape 2, le but**

> "Of course, we should always be explicit in clarifying whether the goal of a research project is description or explanation." (King, Keohane et Verba 1994, p. 75)

**Étape 3, la méthode doit convenir à ce qu'on suppose du monde**

> "To be valid, the methodologies used in a field must be congruent with its prevailing ontologies." (Hall 2003, p. 374)

> "Like Brady and Collier (2004), we believe that qualitative and quantitative scholars share the overarching goal of producing valid descriptive and causal inferences. Yet, we also believe that these scholars pursue different specific research goals, which in turn produce different norms about research practices." (Mahoney et Goertz 2006, p. 228)

**Étape 4, la question de départ**

> "In any case, the most important single question researchers should ask themselves as they contemplate various research designs is which one of these options most closely approximates the experimental ideal." (Gerring 2004, p. 352)

**Étape 5, quand utiliser quoi**

Régression :

> "Standard regression methods will be especially useful when the cases available are large in number and genuinely independent of each other, the relevant outcomes heavily dependent enough on a small set of causal variables that are independent of each other and so powerful that their impact shows up consistently across cases, and the relevant interaction effects limited enough to be modeled within the available degrees of freedom." (Hall 2003, p. 397)

Méthode comparative :

> "The comparative method should be resorted to when the number of cases available for analysis is so small that cross-tabulating them further in order to establish credible controls is not feasible." (Lijphart 1971, p. 684)

Étude de cas :

> "Ceteris paribus, case studies are generally more useful (1) when inferences are descriptive rather than causal, (2) when propositional depth is prized over breadth and boundedness, (3) when (internal) case comparability is given precedence over (external) case representativeness, (4) when insight into causal mechanisms is more important than insight into causal effects, (5) when the causal proposition at issue is invariant rather than probabilistic, (6) when the strategy of research is exploratory, rather than confirmatory, and (7) when useful variance is available for only a single unit or a small number of units." (Gerring 2004, p. 352)

Expérience :

> "Rather, I argue that experimentation can be particularly useful under certain circumstances: when existing methods of inquiry have produced inconsistent or contradictory results; when empirical validation of formal models is required; when investigators want to triangulate in on specific processes that have already been examined in a more general way using other methodologies; and when evidence is needed to support strong causal claims." (McDermott 2002, p. 32)

Ethnographie : pour accéder à l'expérience vécue des acteurs et aux écarts entre discours officiel et croyances (Wedeen 2010, p. 261-262 ; résumé, sans citation).

Devis mixte, en séquence :

> "Statistical analysis can help identify outliers or deviant cases, and case studies can then investigate why these cases are deviant, perhaps leading to the identification of omitted variables. Case studies can also explore the possible causal mechanisms behind the correlations or patterns observed in statistical studies [...]" (George et Bennett 2005, p. 293 rec.)

Ne pas juger une option sans égard au but :

> "Given the different assumptions and research goals underlying the two traditions, it necessarily follows that what is good advice and good practice in statistical research might be bad advice and bad practice in qualitative research and vice versa. In this framework, it is not helpful to condemn research practices without taking into consideration basic research goals." (Mahoney et Goertz 2006, p. 246)

**Étape 6, tenir compte de la littérature**

> "A field dominated by case studies may have little need for another case study. A field where cross-unit studies are hegemonic may be desperately in need of in-depth studies focused on single units." (Gerring 2004, p. 353)

**Étape 7, la faisabilité**

Critère « Réalisable et mesurable » (pratique retenue, sans source citée). La liste « données, temps, compétences, éthique » est un choix du workflow, à confirmer.

**Étape 8, les types d'étude de cas**

> "(1) Atheoretical case studies; (2) Interpretative case studies; (3) Hypothesis-generating case studies; (4) Theory-confirming case studies; (5) Theory-infirming case studies; (6) Deviant case studies." (Lijphart 1971, p. 691)

**Étape 9, ce que le devis ne permettra pas de dire**

> "Otherwise, case studies remain much stronger at assessing *whether* and *how* a variable mattered to the outcome than at assessing *how much* it mattered." (George et Bennett 2005, p. 285 rec.)

**Références complètes**

- George, Alexander L. et Andrew Bennett. 2005. *Case Studies and Theory Development in the Social Sciences*, ch. 1. Cambridge, MA : MIT Press.
- Gerring, John. 2004. « What Is a Case Study and What Is It Good for? ». *American Political Science Review* 98 (2) : 341-354.
- Hall, Peter A. 2003. « Aligning Ontology and Methodology in Comparative Research ». Dans James Mahoney et Dietrich Rueschemeyer (dir.), *Comparative Historical Analysis in the Social Sciences*. Cambridge : Cambridge University Press, 373-404.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Lijphart, Arend. 1971. « Comparative Politics and the Comparative Method ». *American Political Science Review* 65 (3) : 682-693.
- Mahoney, James et Gary Goertz. 2006. « A Tale of Two Cultures: Contrasting Quantitative and Qualitative Research ». *Political Analysis* 14 (3) : 227-249.
- McDermott, Rose. 2002. « Experimental Methods in Political Science ». *Annual Review of Political Science* 5 : 31-61.
- Wedeen, Lisa. 2010. « Reflections on Ethnographic Work in Political Science ». *Annual Review of Political Science* 13 : 255-272.

## Gabarit : section 6 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 5.

```markdown
## 6. But et type de devis

### But (repris de la section 3)
Décrire / expliquer / interpréter :
Posture, si le but est d'expliquer :
Changé par la revue narrative ? (non / oui : carte 3 rouverte le ...)

### Ce qu'on suppose du monde
| Question | Réponse | Sur quoi elle s'appuie |
| --- | --- | --- |
| Combien de cas existent, et sont-ils indépendants ? | | |
| Peu de causes, ou des combinaisons de causes ? | | |
| Plusieurs chemins vers le même résultat ? | | |
| L'effet est-il le même partout ? | | |

### Options passées en revue
| Option | Conditions de la source remplies ? | Ce qu'elle permettrait de dire | Ce qu'elle ne permettrait pas de dire | Faisable ? | Retenue ? |
| --- | --- | --- | --- | --- | --- |
| Régression | | | | | |
| Méthode comparative | | | | | |
| Étude de cas | | | | | |
| Expérience | | | | | |
| Ethnographie | | | | | |
| Devis mixte | | | | | |

### État de la littérature
Type d'études qui domine :
Ce qui y manque :

### Choix (écrit par l'auteur)
But, en une phrase :
Type de devis, en une phrase :
Type d'étude de cas, s'il y a lieu (Lijphart, 1 à 6) :
Justification par le but :
Justification par la littérature :
Options écartées, et pourquoi :
Ce que ce devis ne permettra pas de conclure :
```
