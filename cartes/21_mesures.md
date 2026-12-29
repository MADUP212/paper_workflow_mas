---
ordre: 21
fichier: "cartes/21_mesures.md"
phase: "04 Méthode"
tache: "Opérationnaliser et valider les mesures"
livrable: "Pour chaque concept : indicateurs, règles de codage et seuils fixés d'avance, arguments de validité."
termine_quand: "Chaque mesure a au moins une vérification de validité prévue et un livre de codes."
validation_requise: false
couverture: "Documentée"
prealables: [7, 8, 11, 12]
section_du_projet: 21
ressources: ["fiches/fiche_04.md", "fiches/fiche_24.md", "fiches/fiche_17.md"]
---

# 21. Opérationnaliser et valider les mesures

Phase 04 « Méthode ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/20_redaction_revue.md`. Carte suivante : `cartes/22_plan_analyse.md`.

## But

Passer de chaque concept à sa mesure : choisir les indicateurs, fixer d'avance les règles de codage et les seuils, prévoir comment la validité sera vérifiée, et consigner le tout dans un livre de codes.

## Ce qu'il faut avoir avant

- Les sections 7 (hypothèses), 8 (concepts), 11 (cas ou échantillon) et 12 (menaces, dont l'erreur de mesure) de `documentation/projet_de_recherche.md`, validées.
- Les notes Zotero des textes lus, où figure la façon dont chaque étude mesure ses variables.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 21 « Mesures ».
- Le livre de codes : `documentation/livre_de_codes.md`.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Zotero (API) | Relever comment les textes lus mesurent chaque concept | `CLAUDE.md` |
| Fichier `documentation/projet_de_recherche.md` | Section 21 | Document du projet, versionné dans le dépôt |
| Fichier `documentation/livre_de_codes.md` | Une entrée par variable | Texte simple, versionné avec le projet ; choix du workflow |

Pour une mesure tirée de textes, voir `fiches/fiche_24.md` : ses outils (`tidytext`) viennent d'un livre en anglais, et ce qui touche le français reste à tester.

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Relever les mesures utilisées dans les textes lus (étape 2) | Haiku |
| Conduire la carte, écrire le livre de codes avec l'auteur (étapes 1, 3, 5, 7 à 12) | Sonnet |
| Examiner la validité : ce que l'indicateur omet ou ajoute, et les vérifications à prévoir (étapes 4 et 6) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 7, 8, 11 et 12. Si les concepts ne sont pas validés, s'arrêter et le dire.
2. **Relever les indicateurs candidats.** Pour chaque concept : comment les textes lus le mesurent (texte, page), et quelles données l'auteur peut obtenir. Chaque candidat porte sa source ; aucun ne vient de la mémoire de l'agent.
3. **Faire choisir les indicateurs.** L'auteur choisit, et dit pourquoi cette mesure convient à ses fins théoriques. Rattacher l'indicateur aux attributs de la définition (section 8).
4. **Vérifier la validité de contenu.** Deux questions par indicateur : des éléments clés du concept lui manquent-ils ? Contient-il des éléments qui n'en font pas partie ?
5. **Fixer d'avance les règles de codage et les seuils.** Pour chaque variable, dans le livre de codes : définition, source, valeurs possibles, règle de codage, seuils des catégories, codes des valeurs manquantes. Les seuils se décident avant de voir les résultats ; tout changement ultérieur est daté et motivé.
6. **Prévoir les vérifications de validité.** Au moins une par mesure :
   - convergente et discriminante : deux indicateurs du même concept vont-ils ensemble, et moins avec ceux d'un autre concept ? Il faut une raison théorique d'attendre cette convergence ;
   - nomologique : une hypothèse bien établie est-elle confirmée de nouveau avec cet indicateur ?
     Aucune ne suffit seule. Une hypothèse qui a servi à valider un indicateur ne peut pas ensuite être testée avec lui.
7. **Traiter les contextes hétérogènes.** Reprendre les cas signalés à la section 8. L'indicateur a-t-il le même sens partout ? Sinon, prévoir une mesure adaptée au contexte, et le justifier.
8. **Prévoir le contre-codage.** Si l'auteur code lui-même, prévoir qu'une autre personne informée code un échantillon sans connaître l'hypothèse, puis comparer. Un sous-agent qui ne reçoit pas l'hypothèse peut servir de premier contrôle ; il est décrit comme tel, jamais comme un second codeur humain. Si c'est un modèle qui code un grand volume de textes, l'auteur code à la main une fraction du corpus, on mesure l'accord (kappa de Cohen, alpha de Krippendorff ou score F1), et le résultat est rapporté.
9. **Dire le sens probable de l'erreur de mesure.** Sur le résultat, sur la cause, ou sur un contrôle ; reporter à la section 12. Ne pas supposer par réflexe qu'elle atténue l'effet.
10. **Si la mesure vient de textes.** Suivre `fiches/fiche_24.md` ; noter ce qui doit être testé en français avant de s'y fier.
11. **Prévoir la révision.** Si les premiers scores contredisent ce que le concept veut dire, on révise l'indicateur, ou le concept ; dans les deux cas c'est noté, et `cartes/08_concepts.md` est rouverte si la définition change.
12. **Écrire et s'arrêter.** Reporter dans la section 21 et dans le livre de codes, noter au journal des décisions les indicateurs retenus et écartés, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Proposer un indicateur de mémoire, sans texte lu ni donnée nommée.
- Choisir un indicateur ou un seuil à la place de l'auteur.
- Ajuster un seuil après avoir vu ce qu'il change aux résultats.
- Se présenter, ou présenter un sous-agent, comme un second codeur humain.

## Fichiers du dépôt à consulter

- `fiches/fiche_04.md`, pour les quatre niveaux, les trois vérifications et le codage.
- `fiches/fiche_24.md`, pour une mesure tirée de textes.
- `fiches/fiche_17.md`, pour le biais de mesure.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés.

**But, ce qu'est une mesure valide**

> "Valid measurement is achieved when scores (including the results of qualitative classification) meaningfully capture the ideas contained in the corresponding concept." (Adcock et Collier 2001, p. 530)

Les quatre niveaux (Adcock et Collier 2001, figure 1, p. 531) : « Background Concept », « Systematized Concept », « Indicators », « Scores for Cases ». Cette carte couvre les passages que les auteurs nomment « Operationalization » et « Scoring Cases ».

**Étape 3, la mesure qui convient à ses fins**

> "The key point is to use the measure that is most appropriate to our theoretical purposes." (King, Keohane et Verba 1994, p. 153)

**Étape 4, la validité de contenu**

> "In the framework of Figure 1, does a given indicator (level 3) adequately capture the full content of the systematized concept (level 2)? This “adequacy of content” is assessed through two further questions. First, are key elements omitted from the indicator? Second, are inappropriate elements included in the indicator?" (Adcock et Collier 2001, p. 538)

**Étape 5, des seuils fixés avec rigueur**

> "Under the circumstances, the delineation of the dichotomies or polytomies is critical and has to be done as rigorously as possible since the boundaries will influence the results enormously." (Lieberson 1991, p. 317)

**Étape 6, les vérifications de validité**

> "Are the scores (level 4) produced by alternative indicators (level 3) of a given systematized concept (level 2) empirically associated and thus convergent? Furthermore, do these indicators have a weaker association with indicators of a second, different systematized concept, thus discriminating this second group of indicators from the first?" (Adcock et Collier 2001, p. 540)

> "Scholars should have specific conceptual reasons for expecting convergence if it is to constitute evidence for validity." (Adcock et Collier 2001, p. 540)

> "In a domain of research in which a given causal hypothesis is reasonably well established, we ask: Is this hypothesis again confirmed when the cases are scored (level 4) with the proposed indicator (level 3) for a systematized concept (level 2) that is one of the variables in the hypothesis? Confirmation is treated as evidence for validity." (Adcock et Collier 2001, p. 542)

> "None of the specific types of validation alone establishes validity; rather, each provides one kind of evidence to be integrated into an overall process of assessment." (Adcock et Collier 2001, p. 543)

> "If one assumes the hypothesis in order to validate the indicator, then the indicator cannot be used to evaluate the same hypothesis." (Adcock et Collier 2001, p. 543)

**Étape 7, les contextes hétérogènes**

> "To the extent that the set is heterogeneous in ways that may affect measurement validity, it is essential to (1) assess the implications for establishing equivalence across these diverse contexts and, if necessary, (2) adopt context-sensitive measures." (Adcock et Collier 2001, p. 535)

**Étape 8, le contre-codage**

> "If you are the first person to use a set of variables, it is helpful to let other informed people code your variables without knowing your theory of the relationship you wish to evaluate. Show them your field notes and taped interviews, and see if their conclusions about measures are the same as yours." (King, Keohane et Verba 1994, p. 157)

Quand un modèle de langage code des textes, le livre d'outils du CLESSN donne la procédure (ch. 9, section « Pendant la recherche », version 0.9 du 16 novembre 2026) :

> « Confier à l'IA le traitement de grands volumes de texte, par exemple le classement de documents selon une grille de codage, en faisant coder à la main une fraction du corpus, un dixième par exemple, pour mesurer l'accord entre l'humain et la machine et en tirer un score de fiabilité (kappa de Cohen, alpha de Krippendorff ou score F1). Le chercheur garde l'interprétation, la validation, et il est en mesure de répondre des résultats. » (Rivest, Foisy et Cadieux 2026, ch. 9)

« Un dixième » y est un exemple, pas un seuil, et le livre ne donne aucun accord minimal.

**Étape 9, le sens de l'erreur de mesure**

> "Random measurement error in the dependent variable reduces the efficiency of the causal estimate but does not bias it." (King, Keohane et Verba 1994, p. 158)

> "[...] random error in an explanatory variable produces bias in the estimate of the relationship between the explanatory and the dependent variable. That bias takes a particular form: it results in the estimation of a weaker causal relationship than is the case." (King, Keohane et Verba 1994, p. 158)

Ces deux règles valent pour une erreur aléatoire. Arel-Bundock précise le cas général :

> "En règle générale, la force du biais est proportionnelle à la taille de l’erreur de mesure. Par contre, la taille ou la direction du biais de mesure est très difficile à anticiper en pratique, surtout lorsque les erreurs sont dépendantes et/ou différentielles." (Arel-Bundock 2021, p. 173)

**Sans source dans la documentation (choix à confirmer)**

- Le livre de codes et ses rubriques : la documentation demande de fixer et de documenter les règles, sans en donner le gabarit.
- Le sous-agent sans l'hypothèse comme premier contrôle du codage (étape 8).
- « Au moins une vérification de validité par mesure » : le seuil vient du Kanban.

**Références complètes**

- Adcock, Robert et David Collier. 2001. « Measurement Validity: A Shared Standard for Qualitative and Quantitative Research ». *American Political Science Review* 95 (3) : 529-546.
- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Rivest, Jozef, Laurence-Olivier M. Foisy et Hubert Cadieux. 2026. « Outils d'intelligence artificielle » (ch. 9). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Lieberson, Stanley. 1991. « Small N's and Big Conclusions: An Examination of the Reasoning in Comparative Studies Based on a Small Number of Cases ». *Social Forces* 70 (2) : 307-320.

## Gabarit : section 21 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 20. Répéter le bloc pour chaque concept.

```markdown
## 21. Mesures

### Concept : [nom, section 8]

#### Indicateurs candidats
| Indicateur | Utilisé par (texte, page) ou donnée disponible | Retenu ? Pourquoi |
| --- | --- | --- |

#### Validité de contenu de l'indicateur retenu
Éléments du concept que l'indicateur omet :
Éléments que l'indicateur contient et qui n'en font pas partie :

#### Vérifications de validité prévues (au moins une)
| Type (convergente et discriminante / nomologique) | Avec quoi | Raison théorique d'attendre ce résultat |
| --- | --- | --- |

- [ ] Aucune hypothèse du projet n'a servi à valider cet indicateur

#### Contextes hétérogènes
Cas où l'indicateur n'a pas le même sens, et mesure prévue :

#### Erreur de mesure
Où elle est attendue (résultat, cause, contrôle), aléatoire ou non, sens probable :

### Contre-codage
Qui code :            Échantillon recodé sans connaître l'hypothèse (qui, combien) :
Accord obtenu :

### Entrée du livre de codes (une par variable)
variable : 
concept :
définition :
source des données :
valeurs possibles :
règle de codage :
seuils des catégories (fixés le AAAA-MM-JJ) :
codes des valeurs manquantes :
changements (date, changement, raison) :
```
