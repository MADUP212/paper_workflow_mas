---
ordre: 35
fichier: "cartes/35_introduction.md"
phase: "07 Rédaction"
tache: "Rédiger l'introduction"
livrable: "Introduction qui annonce la question, l'argument et le résultat principal, dans redaction/article.qmd."
termine_quand: "La question empirique et la variable dépendante sont claires dès les premières pages ; la liste de contrôle de l'introduction est cochée."
validation_requise: false
couverture: "Documentée"
prealables: [1, 2, 3, 19, 20, 32, 33, 34]
section_du_projet: 35
ressources: ["fiches/fiche_14.md", "fiches/fiche_13.md", "fiches/fiche_01.md", "fiches/langue_de_la_recherche.md"]
---

# 35. Rédiger l'introduction

Phase 07 « Rédaction ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/34_discussion_conclusion.md`. Carte suivante : `cartes/36_references_resume_titre.md`.

## But

Écrire l'introduction en dernier, quand le reste de l'article existe : elle dit tout de suite la question, pourquoi elle compte, ce qui manquait, ce que l'article fait et ce qu'il trouve, sans rien promettre que les sections suivantes ne tiennent pas.

## Ce qu'il faut avoir avant

- La décision de départ sur l'usage de l'IA, dans `documentation/journal_de_recherche.md`.
- Dans `redaction/article.qmd` : la méthode, les résultats, la discussion et la conclusion, validés (sections 33 et 34 de `documentation/projet_de_recherche.md`).
- Les sections 1 (problème), 2 (écart), 3 (question), 19 et 20 (revue de littérature), 32 (plan de l'article, avec la forme de la revue et le budget de mots).

## Où ça va

- `redaction/article.qmd`, section « Introduction ».
- `documentation/projet_de_recherche.md`, section 35 « Introduction » : le plan des paragraphes, le suivi et les vérifications.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Quarto, fichier `redaction/article.qmd` | Rédaction | Langage de balisage retenu à `cartes/32_plan_article.md` (livre d'outils, ch. 8) |
| Zotero (API) | Retrouver les références et les pages de ce que l'introduction affirme sur la littérature | `CLAUDE.md` |
| Fichier `documentation/projet_de_recherche.md` | Section 35 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Relever la longueur et les mouvements de l'introduction dans les cinq articles de la revue visée ; vérifier chiffres et références (étapes 2 et 10) | Haiku |
| Conduire la carte, dresser le plan des paragraphes, rédiger ou critiquer un paragraphe à la fois (étapes 1, 3 à 9, 11) | Sonnet |
| Lire comme un évaluateur pressé : la question, la variable dépendante et l'apport sont-ils clairs après la première page ? L'introduction promet-elle plus que l'article ne livre ? (étape 9) | Opus |
| Relire l'introduction avant validation | Fable |

Qui rédige dépend de la décision de départ : l'auteur écrit, ou l'agent rédige un paragraphe à la fois, à partir des sections validées et des notes, puis s'arrête (`CLAUDE.md`).

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et les sections 32 à 34. Si la discussion et la conclusion ne sont pas validées, s'arrêter et le dire : l'introduction s'écrit après elles. Relire la décision de départ.
2. **Caler sur la revue visée.** Reprendre les cinq articles relevés à `cartes/32_plan_article.md`. Pour chacun : longueur de l'introduction, ordre des mouvements, présence ou non d'un paragraphe qui annonce le plan, place de la revue de littérature. Les consignes de la revue priment sur le plan par défaut de l'étape 3.
3. **Dresser le plan des paragraphes.** Par défaut, six mouvements, un paragraphe chacun, plus ou moins selon le budget de mots de la section 32 :
   - le problème, et pourquoi il compte (section 1) ;
   - ce qu'on sait déjà, en quelques références ciblées (sections 19 et 20) ;
   - ce qui manque ou ce qui fait débat (section 2) ;
   - la question, puis l'argument ou l'hypothèse (sections 3 et 7) ;
   - ce que l'article fait : cas, données et méthode, en deux ou trois phrases (section 33) ;
   - ce qu'il trouve et ce que cela change, avec la principale réserve (section 34).
     Un paragraphe de plan (« la section 2 présente... ») ne s'ajoute que si la revue visée en a l'habitude.
4. **Soigner l'ouverture.** Le premier paragraphe pose la question ou énonce la thèse. Pas d'ouverture par une généralité sur l'époque ou sur l'importance du sujet. Proposer deux amorces à l'auteur, une par la question et une par la thèse ; il choisit.
5. **Dire la question empirique tôt.** La question et la variable dépendante, ou l'objet à décrire ou à interpréter, sont nommées dès la première page, dans les mots des sections 3 et 8.
6. **Répondre aux trois questions du lecteur.** Vérifier que l'introduction dit ce qu'on apprend qu'on ne savait pas, pourquoi cela vaut d'être su, et comment on saura que les conclusions tiennent.
7. **Garder la littérature courte et tournée vers l'argument.** Si la revue de littérature a sa section (forme retenue à la section 19), l'introduction n'en donne que l'essentiel. Chaque affirmation sur la littérature renvoie à un texte lu ; « aucune étude » ne s'écrit que si la recherche ciblée de `cartes/02_ecart.md` l'appuie, et se formule comme une absence constatée dans une recherche non exhaustive.
8. **Annoncer le résultat, sans le gonfler.** L'introduction dit le résultat principal avec les mots de la discussion : même verdict, même langage causal (section 10), même réserve. Un chiffre cité est celui de la section des résultats.
9. **Vérifier la promesse.** Lire l'introduction, puis la conclusion : la conclusion répond-elle à la question posée ? Chaque annonce de l'introduction (hypothèse, analyse, apport) se retrouve-t-elle dans l'article ? Ce qui n'est pas tenu est retiré de l'introduction, pas ajouté à l'article.
10. **Vérifier la forme.** Mots dans le budget de la section 32 ; chaque référence dans Zotero ; termes des concepts identiques à ceux de la section 8 ; le fichier compile.
11. **Écrire et s'arrêter.** Reporter dans la section 35, ajouter une entrée à `documentation/journal_de_recherche.md` (qui a écrit chaque paragraphe, ce que l'auteur a changé), passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Écrire l'introduction avant que les résultats et la discussion soient validés.
- Rédiger si la décision de départ ne le permet pas, ou plus d'un paragraphe à la fois.
- Annoncer un résultat, un apport ou une portée que la discussion ne soutient pas.
- Affirmer quoi que ce soit sur la littérature de mémoire, ou écrire « aucune étude » sans la recherche ciblée.
- Choisir l'amorce à la place de l'auteur.
- Reprendre telle quelle l'introduction du devis : la question a pu bouger, et les résultats n'existaient pas.

## Liste de contrôle de l'introduction

- [ ] La première page dit la question et la variable dépendante, ou l'objet étudié.
- [ ] Les trois questions du lecteur ont une réponse : ce qu'on apprend, pourquoi cela compte, comment on sait que c'est valide.
- [ ] L'écart est précis, typé, et appuyé sur des textes lus.
- [ ] La méthode tient en deux ou trois phrases : cas, données, stratégie.
- [ ] Le résultat principal est dit, avec sa réserve, dans les mots de la discussion.
- [ ] Rien n'est annoncé qui ne soit tenu dans l'article.
- [ ] Un lecteur peut résumer l'article en une phrase après l'introduction.
- [ ] La longueur et la forme suivent la revue visée.

Cette liste est construite à partir des sources citées plus bas ; son assemblage est un choix du workflow.

## Fichiers du dépôt à consulter

- `fiches/fiche_14.md`, pour la liste de contrôle de rédaction d'un article selon King.
- `fiches/fiche_13.md` et `fiches/fiche_01.md`, pour les trois questions du lecteur et l'ouverture d'un texte.
- `fiches/langue_de_la_recherche.md`, pour la langue.
- `cartes/02_ecart.md`, pour le paragraphe d'écart en quatre temps et la règle sur « aucune étude ».
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. Przeworski et Salomon écrivent pour une demande de financement ; leurs recommandations sont appliquées ici à l'introduction d'un article (extension du workflow).

**Étape 4, l'ouverture**

> "So, say what you have to say immediately, crisply, and forcefully. The opening paragraph, or the first page at most, is your chance to grab the reviewer's attention. Use it." (Przeworski et Salomon 1995, p. 1)

> "Questions that are clearly posed are an excellent way to begin a proposal: Are strong party systems conducive to democratic stability? [...] Stating your central point, hypothesis, or interpretation is also a good way to begin: Workers do not organize unions; unions organize workers." (Przeworski et Salomon 1995, p. 1)

**Étape 5, la question empirique dès le début**

> "In the text, identify the specific empirical question you are interested in immediately and get to it. [...] If it is not clear to a reader what you are planning to accomplish with some specificity (including what your dependent variable is) after a few pages, something is wrong." (King 2006, p. 122)

**Étape 6, les trois questions du lecteur**

> "[...] every proposal reader constantly scans for clear answers to three questions: • What are we going to learn as the result of the proposed project that we do not know now? • Why is it worth knowing? • How will we know that the conclusions are valid?" (Przeworski et Salomon 1995, p. 1)

La question de la contribution : "*Whose mind are you going to change about what?*" (King 2006, p. 119)

**Étape 7, la littérature au service de l'argument**

> "In almost all cases, do not include a section titled “literature review,” and any literature review you include should be short and directed toward your point only." (King 2006, p. 122-123)

> "They need not constitute a review of the literature but a sharply focused view of the specific body or bodies of knowledge to which you will add." (Przeworski et Salomon 1995, p. 2)

**Étape 8, l'article porte sur l'apport**

> "This paper should not be about you or a report of what you did; it should be about what you contribute to our collective knowledge about the world." (King 2006, p. 120)

> "we should avoid forging sweeping conclusions from weak data." (King, Keohane et Verba 1994, p. 32)

**Étape 9, un message qui reste, et un texte clair**

> "But even if you adopt this strategy, do not fail to leave the reviewer with something to remember: some message that will remain after reading many other proposals and discussing them for hours and hours." (Przeworski et Salomon 1995, p. 1)

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

**Sans source dans la documentation (choix à confirmer)**

- Écrire l'introduction en dernier : ordre retenu à `cartes/32_plan_article.md`.
- Les six mouvements de l'étape 3 et leur ordre : pratique retenue, sans source citée. Les articles de la revue visée priment.
- La vérification de la promesse (étape 9) et la règle « retirer de l'introduction plutôt qu'ajouter à l'article » : ajouts du workflow.
- La liste de contrôle : assemblée par le workflow à partir de King et de Przeworski et Salomon.
- Rien dans la documentation ne couvre l'introduction d'un article interprétatif ou de théorie politique en particulier.

**Références complètes**

- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.

## Gabarit : section 35 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 34.

```markdown
## 35. Introduction

Rédaction permise à l'agent par la décision de départ (oui / non, limites) :

### Introductions de la revue visée
| Article (auteur, année) | Longueur | Ordre des mouvements | Paragraphe de plan (oui / non) | Place de la revue de littérature |
| --- | --- | --- | --- | --- |

Longueur cible (section 32) :

### Amorces proposées
Par la question :
Par la thèse :
Retenue par l'auteur :

### Plan des paragraphes
| Paragraphe | Mouvement | Reprend la section | Références (auteur, année, page) | Écrit par (auteur / agent) | Changé par l'auteur | Mots |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Problème, et pourquoi il compte | 1 | | | | |
| 2 | Ce qu'on sait | 19, 20 | | | | |
| 3 | Ce qui manque | 2 | | | | |
| 4 | Question et argument | 3, 7 | | | | |
| 5 | Ce que l'article fait | 33 | | | | |
| 6 | Ce qu'il trouve, et sa réserve | 34 | | | | |

### Promesse tenue
| Annonce dans l'introduction | Où elle est tenue dans l'article | Sinon : retirée le |
| --- | --- | --- |

### Liste de contrôle
- [ ] La première page dit la question et la variable dépendante, ou l'objet étudié
- [ ] Les trois questions du lecteur ont une réponse
- [ ] L'écart est précis, typé, appuyé sur des textes lus
- [ ] La méthode tient en deux ou trois phrases
- [ ] Le résultat principal est dit, avec sa réserve, dans les mots de la discussion
- [ ] Rien n'est annoncé qui ne soit tenu
- [ ] Résumé en une phrase possible après lecture :
- [ ] Longueur et forme conformes à la revue visée ; le fichier compile
```
