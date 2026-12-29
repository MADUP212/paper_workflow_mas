---
ordre: 19
fichier: "cartes/19_plan_revue.md"
phase: "03 Revue de littérature"
tache: "Faire le plan de la revue"
livrable: "Thèmes, sommet de chacun, organisation, sous-thèmes ordonnés."
termine_quand: "Chaque sous-thème renvoie à des notes et le dernier thème mène à l'écart."
validation_requise: false
couverture: "Documentée"
prealables: [2, 3, 7, 15, 18]
section_du_projet: 19
ressources: ["fiches/fiche_14.md"]
---

# 19. Faire le plan de la revue

Phase 03 « Revue de littérature ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/18_lecture_notes.md`. Carte suivante : `cartes/20_redaction_revue.md`.

## But

Transformer les thèmes tirés des notes en plan de la revue : la forme qu'elle prendra dans l'article, les thèmes, ce que le lecteur doit retenir de chacun, leur ordre, et les notes qui appuient chaque sous-thème.

## Ce qu'il faut avoir avant

- La section 18 « Lecture et notes », validée, avec ses thèmes provisoires.
- Les sections 2 (écart), 3 (question) et 7 (hypothèses et rivales) de `documentation/projet_de_recherche.md`.
- La revue visée et la longueur attendue, dans la fiche de projet (section 15 du même fichier).
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

`documentation/projet_de_recherche.md`, section 19 « Plan de la revue ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Zotero (API) | Retrouver les notes qui appuient chaque sous-thème ; lire la structure d'articles proches déjà présents | `CLAUDE.md` |
| Fichier `documentation/projet_de_recherche.md` | Section 19 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Relever la forme et la longueur de la revue dans cinq à dix articles proches (étape 2) | Haiku |
| Conduire la carte, proposer les découpages, rattacher les notes (étapes 1, 3 à 6, 8 à 10) | Sonnet |
| Vérifier que chaque sommet mène à l'écart et que les positions adverses y sont (étape 7) | Opus |
| Relire le plan avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et la section 18. Si les notes ne sont pas validées, s'arrêter et le dire.
2. **Faire trancher la forme.** Trois possibilités : la revue tient dans l'introduction ; elle forme une section séparée ; elle est fondue dans une section « cadre théorique et hypothèses ». Pour décider, relever la forme et la longueur de la revue dans cinq à dix articles proches de la revue visée, et lire ses consignes. L'auteur choisit, et fixe une longueur cible.
3. **Proposer deux ou trois découpages en thèmes.** À partir des thèmes de la section 18, des notes, de la question et des hypothèses. Trois à cinq thèmes, du général au particulier. Dire ce que chaque découpage met en avant ; l'auteur choisit.
4. **Faire dire le sommet de chaque thème.** « Et alors ? » : ce que le lecteur doit retenir, en une phrase. Le sommet se fixe avant d'écrire, et il commande l'ordre. La même question se pose pour chaque sous-thème. Sans sommet, la revue devient descriptive.
5. **Choisir l'organisation de chaque thème.** Quatre façons, avec la raison du choix, et les thèmes n'ont pas à suivre la même organisation. Chronologique, pour montrer l'évolution d'une idée ; par thèmes et sous-thèmes, pour présenter plusieurs dimensions ; par auteur, discipline ou théorie, pour confronter des perspectives ; en pyramide inversée, pour aller du général au précis.
6. **Ordonner les sous-thèmes et y rattacher les notes.** Trois à cinq sous-thèmes par thème. Pour chacun : la phrase d'ouverture du futur paragraphe, et les notes Zotero qui l'appuient (auteur, année, page). Section séparée : les thèmes sont les sous-sections, les sous-thèmes les paragraphes. Revue dans l'introduction : les thèmes sont les paragraphes, les sous-thèmes les phrases. La première phrase de chaque paragraphe en résume le contenu.
7. **Vérifier le plan.** Un thème sans notes, ou des notes sans thème ? Un thème appuyé sur un ou deux textes seulement ? Les explications rivales (section 7) et les textes qui contredisent l'hypothèse de l'auteur ont-ils leur place ? Le dernier thème mène-t-il à l'écart et à la question ? La place donnée à chaque thème est-elle à la mesure de ce qu'il apporte à l'argument ?
8. **Répartir les mots.** Un budget par thème, dont le total ne dépasse pas la longueur cible.
9. **Vérifier l'accord avec le reste.** La lecture a-t-elle changé l'écart (section 2) ou les rivales (section 5 et 7) ? Si oui, rouvrir la carte correspondante plutôt que d'adapter le plan en silence.
10. **Écrire et s'arrêter.** Reporter dans la section 19, noter au journal des décisions la forme et le découpage retenus, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Choisir le découpage ou les sommets à la place de l'auteur.
- Mettre au plan un texte absent de Zotero ou sans note.
- Écarter du plan un texte parce qu'il contredit l'hypothèse.
- Rédiger des paragraphes : la rédaction est `cartes/20_redaction_revue.md`.

## Fichiers du dépôt à consulter

- `fiches/fiche_14.md`, pour la place de la revue dans un article selon King.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés.

**Étape 2, la forme de la revue**

Dans un article, la revue tient surtout dans l'introduction ; certaines revues demandent une section séparée d'environ 1000 à 1500 mots ; vérifier les consignes de la revue visée. En science politique, la revue est souvent fondue dans une section de théorie (pratique retenue, sans source citée).

King, qui écrit pour un article quantitatif, est plus tranché :

> "In almost all cases, do not include a section titled “literature review,” and any literature review you include should be short and directed toward your point only." (King 2006, p. 122-123)

> "They need not constitute a review of the literature but a sharply focused view of the specific body or bodies of knowledge to which you will add." (Przeworski et Salomon 1995, p. 2)

La revue visée décide ; ces deux textes donnent la direction quand elle laisse le choix.

**Étapes 3 à 6, thèmes, sommet, organisation**

Trois à cinq thèmes tirés des questions ; trois à cinq sous-thèmes ; « et alors ? » pour chaque thème ; quatre façons d'organiser ; la première phrase d'un paragraphe en résume le contenu (pratique retenue, sans source citée).

**Étape 7, les positions adverses**

> "Progress in social science is ultimately a matter of drawing fine judgments based on a three-cornered comparison among a theory, its principal rivals, and sets of observations." (Hall 2003, p. 392)

**Étape 7, la place à la mesure de l'apport**

> "Space in your paper should be allocated in proportion to how much of a contribution it makes to changing the minds of someone in the literature about something important." (King 2006, p. 120)

**Sans source dans la documentation (choix à confirmer)**

- La troisième forme, la revue fondue dans « cadre théorique et hypothèses » : elle vient d'un devis de séminaire de deuxième cycle, pas d'un texte.
- « Le dernier thème mène à l'écart » et le signal du thème mince : ajouts du workflow.
- La vérification d'accord avec les sections 2, 5 et 7 (étape 9).

**Références complètes**

- Hall, Peter A. 2003. « Aligning Ontology and Methodology in Comparative Research ». Dans James Mahoney et Dietrich Rueschemeyer (dir.), *Comparative Historical Analysis in the Social Sciences*. Cambridge : Cambridge University Press, 373-404.
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.

## Gabarit : section 19 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 18.

```markdown
## 19. Plan de la revue

### Forme
| Article proche (auteur, année, revue) | Forme de la revue (introduction, section séparée, fondue dans la théorie) | Longueur approximative |
| --- | --- | --- |

Consignes de la revue visée :
Forme retenue, et pourquoi :
Longueur cible :

### Découpages envisagés
| Découpage | Ce qu'il met en avant | Retenu ? |
| --- | --- | --- |

### Plan
| Thème | Sommet (et alors ?) | Organisation, et pourquoi | Sous-thèmes dans l'ordre, avec leur phrase d'ouverture | Notes Zotero (auteur, année, page) | Budget de mots |
| --- | --- | --- | --- | --- | --- |

Total des budgets (ne dépasse pas la cible) :

### Vérifications
- [ ] Aucun thème sans notes, aucune note importante sans thème
- [ ] Aucun thème appuyé sur un ou deux textes seulement, ou raison écrite
- [ ] Les explications rivales et les textes contraires à l'hypothèse ont leur place
- [ ] Le dernier thème mène à l'écart et à la question
- [ ] La place de chaque thème est à la mesure de son apport
- [ ] Tout texte au plan est dans Zotero et a une note

### Accord avec le reste
L'écart (section 2) a-t-il changé ? Les rivales (sections 5 et 7) ? Cartes rouvertes :
```
