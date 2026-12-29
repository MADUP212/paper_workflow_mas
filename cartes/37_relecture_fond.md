---
ordre: 37
fichier: "cartes/37_relecture_fond.md"
phase: "08 Révision"
tache: "Relecture de fond"
livrable: "Registre des constats de la relecture, décidés un à un ; manuscrit vérifié : chiffres, code, limites."
termine_quand: "Le code reproduit tous les résultats depuis les données brutes ; chaque affirmation causale correspond à ce que le devis permet ; aucun constat bloquant ne reste sans décision."
validation_requise: false
couverture: "Partielle"
prealables: [3, 7, 10, 11, 12, 21, 22, 29, 31, 36]
section_du_projet: 37
ressources: ["fiches/fiche_15.md", "fiches/fiche_22.md", "fiches/fiche_12.md"]
---

# 37. Relecture de fond

Phase 08 « Révision ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/36_references_resume_titre.md`. Carte suivante : `cartes/38_relecture_langue.md`.

## But

Vérifier le fond du manuscrit avant de s'occuper de la langue : que le code reproduit les résultats, que chaque chiffre vient du code, que l'argument se tient de la question à la conclusion, et que le texte ne dit rien de plus que ce que le devis permet. La carte produit un registre de constats ; l'auteur décide de chacun.

## Ce qu'il faut avoir avant

- `redaction/article.qmd` complet, avec résumé, titre et bibliographie (section 36 de `documentation/projet_de_recherche.md`, validée).
- `documentation/plan_analyse.md`, daté, avec ses écarts.
- Les sections 3, 7, 10, 11, 12, 21, 29 et 31 de `documentation/projet_de_recherche.md`.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 37 « Relecture de fond » : le registre des constats et les décisions.
- Les corrections se font dans les fichiers concernés (`redaction/article.qmd`, `code/`), par la carte qui en est responsable.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| R, dans une session neuve, par l'auteur | Relancer toute la chaîne depuis `data/brut/`, puis compiler l'article | Test de reproductibilité de `cartes/24_projet_r.md` ; R tourne sur l'ordinateur de l'auteur |
| Git | Marquer la version relue ; voir ce que chaque correction change | Livre d'outils, ch. 4 et 8 |
| Zotero (API) | Retrouver la note et la page derrière une affirmation sur un texte | `CLAUDE.md` |
| Sous-agents sans le contexte du projet | Lire le manuscrit seul, comme le ferait un évaluateur | Un relecteur qui connaît les intentions de l'auteur lit ce qu'il attend ; choix du workflow |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Comparer chaque chiffre du texte, des tableaux, des figures et du résumé aux sorties du code ; comparer les tests rapportés au plan d'analyse (étapes 3 et 4) | Haiku |
| Conduire la carte, suivre la chaîne de l'argument, vérifier les affirmations sur les textes, tenir le registre (étapes 1, 2, 5, 8, 10 à 12) | Sonnet |
| Vérifier le langage causal, la portée et les limites ; puis lire le manuscrit seul, en évaluateur sceptique, et rédiger un rapport (étapes 6, 7 et 9) | Opus |
| Relire le registre, trancher la gravité des constats disputés, avant validation | Fable |

L'agent constate et propose. L'auteur décide de chaque constat, et reste responsable de ce que l'article affirme.

## Instructions pour l'agent

1. **Ouvrir et figer.** Lire `documentation/journal_de_recherche.md` et la section 36. Si elle n'est pas validée, s'arrêter et le dire. Demander à l'auteur de déposer la version à relire dans Git et de la marquer ; noter l'identifiant de la version. Si le temps le permet, laisser reposer le manuscrit quelques jours avant de commencer.
2. **Faire reproduire.** L'auteur ouvre une session R neuve, relance les scripts de `code/` dans l'ordre depuis `data/brut/`, puis compile `redaction/article.qmd`. Noter la date, la version de R et des paquets (`renv.lock`), et le résultat. Un script qui échoue ou un résultat qui change est un constat bloquant.
3. **Vérifier chaque chiffre.** Pour chaque nombre du texte, des tableaux, des légendes, des notes et du résumé : de quel objet du code vient-il, et la valeur est-elle la même ? Un chiffre tapé à la main est un constat, même s'il est juste. Vérifier aussi les nombres d'observations d'un tableau à l'autre : toute différence s'explique dans le texte.
4. **Comparer au plan d'analyse.** Chaque test de `documentation/plan_analyse.md` est rapporté, ou son absence est expliquée. Chaque écart au plan est déclaré dans l'article. Toute analyse hors plan est marquée exploratoire, dans le texte comme dans les tableaux.
5. **Suivre la chaîne de l'argument.** De la question (section 3) aux hypothèses (7), aux mesures (21), aux résultats (29), à la conclusion : chaque maillon mène-t-il au suivant ? Chaque hypothèse a-t-elle une mesure, un test et un verdict ? Chaque concept garde-t-il le même mot et le même sens du début à la fin (section 8) ? L'introduction promet-elle ce que la conclusion livre ?
6. **Vérifier le langage causal et la portée.** Relever chaque phrase qui emploie « cause », « effet », « explique », « démontre », « influence », « mène à », ou leurs équivalents. Pour chacune : la stratégie d'identification (section 10) la permet-elle ? Relever chaque généralisation : la sélection des cas (section 11) la permet-elle ?
7. **Vérifier les limites.** Toutes les limites de la section 31 sont dans le texte, avec leur sens et ce qu'elles changent. Les menaces non écartées de la section 12 y sont. Aucune faiblesse connue n'est passée sous silence ou noyée dans une note.
8. **Vérifier les affirmations sur les textes.** Chaque citation exacte se retrouve dans le PDF, à la page donnée. Chaque affirmation qui porte l'argument (« X montre que », « la littérature s'accorde ») renvoie à une note de lecture qui dit bien cela. Une affirmation plus forte que la note est un constat.
9. **Faire lire par un évaluateur sceptique.** Un sous-agent qui n'a reçu que le manuscrit compilé, sans le document du projet ni le journal, rédige un rapport d'évaluation : ce que l'article prétend montrer ; les trois objections les plus sérieuses ; les explications rivales non traitées ; les analyses qu'il demanderait ; ce qu'il n'a pas compris. Ce qu'il n'a pas compris est un défaut du texte, pas du lecteur.
10. **Vérifier ce qui sort du dépôt.** Aucune donnée sensible ni aucun renseignement permettant d'identifier une personne dans le manuscrit, les tableaux, les figures, les annexes ou le dépôt (`cartes/23_ethique_donnees.md`).
11. **Tenir le registre et faire décider.** Chaque constat : où, ce qui est constaté, la preuve, la gravité (bloquant, important, mineur), la correction proposée et la carte qui en est responsable. L'auteur décide : corriger, ne pas corriger avec la raison, ou reporter. Une correction qui touche l'analyse rouvre la carte concernée (`cartes/26` à `cartes/31`) ; elle ne se fait pas ici. Après les corrections, refaire les étapes 2 et 3.
12. **Écrire et s'arrêter.** Reporter dans la section 37, ajouter une entrée à `documentation/journal_de_recherche.md` (ce que les agents ont vérifié, ce que l'auteur a décidé), passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Corriger le manuscrit ou le code de lui-même pendant la relecture : il constate, l'auteur décide.
- Déclarer que le code reproduit les résultats sans que l'auteur l'ait relancé.
- Relancer ou modifier une analyse pour faire disparaître un constat.
- Écarter une objection de l'évaluateur sceptique sans l'inscrire au registre.
- S'occuper ici du style, de la grammaire ou de la mise en forme : c'est `cartes/38_relecture_langue.md`.
- Présenter le rapport d'un sous-agent comme une évaluation par les pairs.

## Fichiers du dépôt à consulter

- `fiches/fiche_15.md`, pour ce que les limites doivent contenir.
- `fiches/fiche_22.md`, pour le projet reproductible.
- `fiches/fiche_12.md`, pour la liste des menaces à l'inférence.
- `documentation/plan_analyse.md`, pour les tests prévus et les écarts.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés.

**Étape 1, laisser reposer**

> "Start early. Begin thinking about your topic well in advance and make it a habit to collect references while you work on other tasks. Write a first draft at least three months in advance, revise it, show it to colleagues. Let it gather a little dust, collect colleagues' comments, revise it again." (Przeworski et Salomon 1995, p. 4)

**Étapes 2 et 3, pouvoir refaire**

> "Our final guideline is: all data and analyses should, insofar as possible, be replicable." (King, Keohane et Verba 1994, p. 26)

> "Replicability is important even if no one actually replicates our study." (King, Keohane et Verba 1994, p. 26)

> "scholars should always record the exact methods, rules, and procedures used to gather information and draw inferences so that another researcher can do the same thing and draw (one hopes) the same conclusion." (King, Keohane et Verba 1994, p. 27)

**Étape 5, les implications observables**

> "The basic idea is the same as any scientific analysis: look for as many observable implications of your theory as possible and to check those (King, Keohane, and Verba 1994)." (King 2006, p. 121)

**Étapes 6 et 7, ne rien cacher, ne rien gonfler**

> "Do not try to hide weaknesses in your paper. If you know of a problem with your analysis that you have not solved, clearly delineate the problem. If you think the problem is not that bad, explain why, but do so honestly." (King 2006, p. 122)

> "It is the responsibility of all researchers to make the substantive implications of this weak spot in their research designs extremely clear and visible to readers. Causal inferences should not appear like magic." (King, Keohane et Verba 1994, p. 91)

> "we should avoid forging sweeping conclusions from weak data." (King, Keohane et Verba 1994, p. 32)

**Étape 9, le regard sceptique**

> "It is easy to ask such questions about the research of others, but it is more important to ask them about our own research." (King, Keohane et Verba 1994, p. 32)

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

> "Progress in social science is ultimately a matter of drawing fine judgments based on a three-cornered comparison among a theory, its principal rivals, and sets of observations." (Hall 2003, p. 392)

**Qui est responsable**

> « La première, et la plus importante, est que le chercheur reste imputable de ce qu'il produit. Si des erreurs s'introduisent dans les résultats de sa recherche et si ces erreurs mènent à des décisions politiques ou sociales néfastes, ce ne sera pas l'IA qui sera blâmée, mais bien le chercheur. » (Rivest, Foisy et Cadieux 2026, ch. 9, introduction)

**Sans source dans la documentation (choix à confirmer)**

- L'ordre de la relecture, le fond avant la langue : choix du workflow, pour ne pas polir un texte dont l'analyse va changer.
- Le sous-agent sans contexte comme évaluateur sceptique, et les cinq rubriques de son rapport : ajout du workflow. Il ne remplace ni la direction, ni les coauteurs, ni les évaluateurs.
- Les trois niveaux de gravité et la forme du registre.
- La règle « un chiffre tapé à la main est un constat, même s'il est juste ».
- La documentation ne donne pas de liste de vérification pour la relecture d'un article qualitatif : les étapes 2 à 4 s'adaptent alors aux sources, au codage et aux règles de sélection.

**Références complètes**

- Hall, Peter A. 2003. « Aligning Ontology and Methodology in Comparative Research ». Dans James Mahoney et Dietrich Rueschemeyer (dir.), *Comparative Historical Analysis in the Social Sciences*. Cambridge : Cambridge University Press, 373-404.
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Rivest, Foisy et Cadieux. 2026. « Outils d'intelligence artificielle » (ch. 9). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : section 37 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 36.

```markdown
## 37. Relecture de fond

Version relue (identifiant Git) :            Date :
Manuscrit laissé au repos du ... au ... :

### Reproduction
Relancée par l'auteur le :            R et paquets (renv.lock) :
Tous les scripts passent (oui / non) :            Résultats identiques (oui / non) :
Article compilé sans erreur (oui / non) :

### Chiffres
Nombres vérifiés :            Écarts :            Tapés à la main :

### Plan d'analyse
| Test prévu | Rapporté (où) | Sinon, pourquoi |
| --- | --- | --- |

Écarts au plan déclarés dans l'article (oui / non) :
Analyses hors plan, toutes marquées exploratoires (oui / non) :

### Chaîne de l'argument
| Hypothèse | Mesure (section 21) | Test (plan) | Résultat (où) | Verdict dans la discussion | Maillon faible |
| --- | --- | --- | --- | --- | --- |

### Langage causal et portée
| Phrase (section, paragraphe) | Ce que la section 10 ou 11 permet | Constat |
| --- | --- | --- |

### Rapport de l'évaluateur sceptique
Ce que l'article prétend montrer, selon lui :
Trois objections :
Rivales non traitées :
Analyses demandées :
Ce qu'il n'a pas compris :

### Registre des constats
| N° | Où | Constat | Preuve | Gravité (bloquant, important, mineur) | Correction proposée | Carte responsable | Décision de l'auteur, et raison | Fait le |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

### Clôture
- [ ] Aucun constat bloquant sans décision
- [ ] Reproduction et chiffres revérifiés après les corrections
- [ ] Aucune donnée sensible dans le manuscrit ni dans le dépôt
```
