---
ordre: 34
fichier: "cartes/34_discussion_conclusion.md"
phase: "07 Rédaction"
tache: "Rédiger la discussion et la conclusion"
livrable: "Discussion, limites et conclusion dans redaction/article.qmd."
termine_quand: "La conclusion revient à la question de départ et ne dit rien de plus que ce que les résultats soutiennent ; chaque limite dit son sens et ce qu'elle change."
validation_requise: false
couverture: "Partielle"
prealables: [2, 3, 5, 7, 10, 29, 31, 32, 33]
section_du_projet: 34
ressources: ["fiches/fiche_15.md", "fiches/fiche_14.md", "fiches/principes.md"]
---

# 34. Rédiger la discussion et la conclusion

Phase 07 « Rédaction ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/33_methode_resultats.md`. Carte suivante : `cartes/35_introduction.md`.

## But

Écrire la discussion et la conclusion : répondre à la question de départ, situer les résultats par rapport aux textes lus et aux explications rivales, dire les limites et la portée, et ne rien affirmer que les résultats ne soutiennent pas.

## Ce qu'il faut avoir avant

- La décision de départ sur l'usage de l'IA, dans `documentation/journal_de_recherche.md`.
- Dans `documentation/projet_de_recherche.md`, les sections validées : 29 (résultats), 31 (robustesse et limites), 32 (plan de l'article) et 33 (méthode et résultats).
- Les sections 2 (écart), 3 (question), 5 et 7 (explications rivales et hypothèses), 10 (stratégie d'identification).
- Les notes de lecture dans Zotero, collection `03_revue/retenus`.

## Où ça va

- `redaction/article.qmd`, sections « Discussion » et « Conclusion », ou la forme que le plan de la section 32 a retenue.
- `documentation/projet_de_recherche.md`, section 34 « Discussion et conclusion » : le suivi et les vérifications.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Quarto, fichier `redaction/article.qmd` | Rédaction ; les chiffres repris viennent des objets produits par le code | Langage de balisage retenu à `cartes/32_plan_article.md` (livre d'outils, ch. 8) |
| Zotero (API) | Retrouver les notes et les pages des textes auxquels les résultats sont comparés ; citer | `CLAUDE.md` |
| Fichier `documentation/projet_de_recherche.md` | Section 34 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Vérifier que chaque chiffre de la discussion est celui de la section des résultats, et que chaque référence est dans Zotero avec sa page (étape 11) | Haiku |
| Conduire la carte, assembler le matériau, rédiger ou critiquer paragraphe par paragraphe (étapes 1 à 10, 12) | Sonnet |
| Lire en sceptique : chercher chaque phrase qui dit plus que les résultats, et chaque rivale laissée sans réponse (étapes 4 et 5) | Opus |
| Relire la discussion et la conclusion avant validation | Fable |

Qui rédige dépend de la décision de départ : l'auteur écrit, ou l'agent rédige un paragraphe à la fois, à partir des sections validées et des notes, puis s'arrête (`CLAUDE.md`).

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et les sections 29, 31, 32 et 33. Si l'une n'est pas validée, s'arrêter et le dire. Relire la décision de départ : elle dit si l'agent peut rédiger.
2. **Assembler le matériau, sans le réécrire.** Dans la section 34, un tableau par hypothèse : le résultat (section 29), ce que les analyses de robustesse en font (section 31), les textes lus qu'il rejoint ou contredit (notes Zotero, avec la page), et ce qu'il dit des explications rivales (sections 5 et 7). Une case sans matériau reste vide et devient une question à l'auteur.
3. **Répondre d'abord à la question.** Le premier paragraphe de la discussion répond à la question de la section 3 en une ou deux phrases, puis dit pour chaque hypothèse si elle est soutenue, non soutenue ou indéterminée. Il reprend le point de l'article fixé à la section 32. Il ne répète pas les tableaux.
4. **Confronter aux textes lus et aux rivales.** Pour chaque résultat principal : quels travaux il rejoint, lesquels il contredit, et pourquoi la différence peut s'expliquer (cas, mesure, méthode, période). Dire ce que les résultats font de chaque explication rivale : écartée, affaiblie, ou toujours possible. Une rivale que les données ne départagent pas est dite telle.
5. **Interpréter sans dépasser.** Séparer trois registres, et les marquer dans le texte : ce que les résultats montrent ; ce qu'ils suggèrent ; ce qui reste une conjecture. Le langage causal suit la section 10. Un résultat exploratoire est étiqueté ainsi et ne devient pas la conclusion principale. Pour un récit ou une étude de cas, préférer « plausible » ou « convaincant » à « vrai » (Büthe 2002, p. 488).
6. **Rapporter les résultats nuls et inattendus.** Ils ont leur paragraphe. Un résultat non significatif ne s'écrit pas comme une absence d'effet, sauf test d'équivalence prévu au plan (`cartes/28_estimation.md`).
7. **Écrire les limites.** Reprendre le tableau de la section 31, sans en retirer. Chaque limite dit ce qu'elle est, dans quel sens elle joue, et ce qu'elle change à la conclusion. Rendre visibles les postulats fragiles. Pas de liste de précautions qui vaudrait pour n'importe quelle étude. La place des limites (dans la discussion ou en section à part) suit le plan de la section 32.
8. **Dire la portée.** À quelle population, quelle période et quels contextes les conclusions s'étendent, et auxquels elles ne s'étendent pas, d'après la section 11.
9. **Dire ce que cela change, et la suite.** Ce que l'étude ajoute à l'écart de la section 2, en des termes qu'un lecteur du champ reconnaîtra. Puis une ou deux pistes précises : l'implication qu'une étude suivante devrait tester, et avec quelles données nouvelles. Une recommandation pratique ne s'écrit que si les résultats la soutiennent.
10. **Écrire la conclusion.** Courte. Elle revient à la question, redit le point de l'article et sa principale réserve, et s'arrête. Elle n'apporte ni résultat, ni citation, ni argument nouveau. Si la revue visée n'a pas de conclusion séparée, ces phrases ferment la discussion.
11. **Vérifier.** Chaque affirmation renvoie à un résultat de l'article ou à un texte lu, avec la page. Chaque chiffre est celui de la section des résultats, et vient du code. Aucune hypothèse ni aucun test du plan n'a disparu. Les mots par section respectent le budget de la section 32. Le fichier compile.
12. **Écrire et s'arrêter.** Reporter dans la section 34, ajouter une entrée à `documentation/journal_de_recherche.md` (qui a écrit chaque paragraphe, ce que l'auteur a changé), passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Rédiger si la décision de départ ne le permet pas, ou plus d'un paragraphe à la fois.
- Introduire dans la discussion un résultat, une analyse ou une référence qui n'est pas déjà dans l'article ou dans les notes.
- Écrire « cause », « effet » ou « démontre » au-delà de ce que la section 10 permet.
- Adoucir ou retirer une limite de la section 31, ou passer sous silence un résultat contraire à l'hypothèse.
- Étendre les conclusions au-delà de la population étudiée.
- Comparer les résultats à un texte de mémoire, sans la note de lecture.

## Fichiers du dépôt à consulter

- `fiches/fiche_15.md`, pour ce que la section des limites doit contenir.
- `fiches/fiche_14.md`, pour la liste de contrôle de rédaction d'un article.
- `fiches/principes.md`, pour l'incertitude et les explications rivales.
- `cartes/31_robustesse_limites.md` et `cartes/29_resultats.md`, pour le matériau.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. « rec. » : page d'un recueil de textes, pas de la publication d'origine.

**Étape 3, un point, dit clairement**

> "Your paper should address a substantive problem in your field of interest and contain one or a few clear points; one point with several supporting points is better than a lot of unrelated points." (King 2006, p. 119)

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

**Étape 4, la théorie, ses rivales et les observations**

> "Progress in social science is ultimately a matter of drawing fine judgments based on a three-cornered comparison among a theory, its principal rivals, and sets of observations." (Hall 2003, p. 392)

> "It is easy to ask such questions about the research of others, but it is more important to ask them about our own research." (King, Keohane et Verba 1994, p. 32)

**Étape 5, ne pas dépasser les résultats**

> "3. The conclusions are uncertain. By definition, inference is an imperfect process." (King, Keohane et Verba 1994, p. 8)

> "we should avoid forging sweeping conclusions from weak data." (King, Keohane et Verba 1994, p. 32)

> "we should always report a reasonable estimate of the degree of certainty we have in each of our inferences." (King, Keohane et Verba 1994, p. 32)

> "But until tested with new data, the status of such a theory will remain very uncertain, and it should be labeled as such." (King, Keohane et Verba 1994, p. 22)

> "Quantitative researchers should provide standard errors along with their numerical measurements; qualitative researchers should offer uncertainty estimates in the form of carefully worded judgments about their observations." (King, Keohane et Verba 1994, p. 152)

**Étape 6, le résultat négatif**

> "A negative result is as useful as a positive one; both can provide just as much information about the world." (King, Keohane et Verba 1994, p. 105, note 15)

**Étape 7, les limites**

> "It is the responsibility of all researchers to make the substantive implications of this weak spot in their research designs extremely clear and visible to readers. Causal inferences should not appear like magic." (King, Keohane et Verba 1994, p. 91)

Un modèle de formulation :

> "This test does not constitute a definitive disconfirmation of Skocpol's argument. Competing interpretations of all the variables—village autonomy, dominant-class independence, military pressure, etc.—exist, and different operationalizations might lead to different results." (Geddes 1990, p. 145)

**Étape 8, la portée**

> "[...] unless they carefully define and limit the *scope* of their findings to a well-specified population that shares the same key characteristics as the cases studied." (George et Bennett 2005, p. 284 rec.)

**Étape 9, la place à la mesure de l'apport**

> "Space in your paper should be allocated in proportion to how much of a contribution it makes to changing the minds of someone in the literature about something important." (King 2006, p. 120)

**Sans source dans la documentation (choix à confirmer)**

- L'ordre des paragraphes de la discussion (réponse, confrontation, résultats inattendus, limites, portée, suite) : la documentation dit ce que la discussion doit contenir, pas dans quel ordre. Les cinq articles de la revue visée, relevés à `cartes/32_plan_article.md`, priment.
- Les trois registres de l'étape 5 (montre, suggère, conjecture) : ajout du workflow, dans l'esprit de King, Keohane et Verba.
- La règle « la conclusion n'apporte rien de nouveau » : pratique retenue, sans source citée.
- Rien dans la documentation ne couvre la discussion d'un article qualitatif ou interprétatif en particulier.

**Références complètes**

- Büthe, Tim. 2002. « Taking Temporality Seriously: Modeling History and the Use of Narratives as Evidence ». *American Political Science Review* 96 (3) : 481-493.
- Geddes, Barbara. 1990. « How the Cases You Choose Affect the Answers You Get: Selection Bias in Comparative Politics ». *Political Analysis* 2 : 131-150.
- George, Alexander L. et Andrew Bennett. 2005. *Case Studies and Theory Development in the Social Sciences*. Cambridge : MIT Press.
- Hall, Peter A. 2003. « Aligning Ontology and Methodology in Comparative Research ». Dans James Mahoney et Dietrich Rueschemeyer (dir.), *Comparative Historical Analysis in the Social Sciences*. Cambridge : Cambridge University Press, 373-404.
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.

## Gabarit : section 34 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 33.

```markdown
## 34. Discussion et conclusion

Rédaction permise à l'agent par la décision de départ (oui / non, limites) :
Forme retenue à la section 32 (discussion et conclusion séparées, fondues, limites à part) :

### Matériau par hypothèse
| Hypothèse | Résultat (section 29) | Après robustesse (section 31) | Textes rejoints (auteur, année, page) | Textes contredits, et explication possible | Ce que cela dit des rivales | Verdict (soutenue, non soutenue, indéterminée) |
| --- | --- | --- | --- | --- | --- | --- |

### Réponse à la question (une ou deux phrases)

### Résultats nuls ou inattendus
| Résultat | Ce qu'on peut en dire | Ce qu'on ne peut pas en dire |
| --- | --- | --- |

### Limites reprises de la section 31
| Limite | Sens dans lequel elle joue | Ce qu'elle change à la conclusion | Présente dans le texte (oui / non) |
| --- | --- | --- | --- |

### Portée
S'étend à :
Ne s'étend pas à :

### Apport et suite
Ce que l'étude ajoute à l'écart (section 2) :
Implication à tester ensuite, et avec quelles données :

### Suivi des paragraphes
| Paragraphe | Rôle | Écrit par (auteur / agent) | Sources et notes utilisées | Changé par l'auteur | Mots |
| --- | --- | --- | --- | --- | --- |

### Vérifications
- [ ] Le premier paragraphe répond à la question de la section 3
- [ ] Chaque hypothèse a son verdict ; aucun test du plan n'a disparu
- [ ] Chaque rivale est dite écartée, affaiblie ou toujours possible
- [ ] Ce qui est exploratoire ou conjectural est marqué
- [ ] Aucun langage causal que la section 10 ne permet pas
- [ ] Toutes les limites de la section 31 sont dans le texte
- [ ] Chaque chiffre est celui de la section des résultats
- [ ] La conclusion n'apporte ni résultat ni référence nouvelle
- [ ] Budget de mots respecté ; le fichier compile
```
