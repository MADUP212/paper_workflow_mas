---
ordre: 41
fichier: "cartes/41_evaluateurs.md"
phase: "09 Soumission"
tache: "Répondre aux évaluateurs"
livrable: "Tableau de réponse point par point et manuscrit révisé."
termine_quand: "Chaque commentaire des évaluateurs a une réponse et un renvoi au changement fait ; chaque changement annoncé existe dans le manuscrit ; tous les auteurs ont approuvé."
validation_requise: true
couverture: "Partielle"
prealables: [22, 37, 40]
section_du_projet: 41
ressources: ["cartes/37_relecture_fond.md", "cartes/39_commentaires.md", "fiches/fiche_15.md"]
---

# 41. Répondre aux évaluateurs

Phase 09 « Soumission ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/40_revue_dossier.md`. Carte suivante : `cartes/42_proposition_communication.md`.

## But

Après la décision de la revue : découper les rapports en commentaires, faire décider les auteurs de chacun, réviser le manuscrit, et écrire une réponse point par point où chaque changement annoncé existe vraiment. En cas de refus, tirer des rapports ce qui améliore l'article avant de le soumettre ailleurs.

## Ce qu'il faut avoir avant

- La lettre de décision et les rapports, déposés par l'auteur dans `soumission/AAAA-MM-JJ_revue/decision/`.
- La version soumise, marquée dans Git, et la section 40 de `documentation/projet_de_recherche.md`.
- `documentation/plan_analyse.md` et la section 37 (registre de la relecture de fond).
- L'accord de l'auteur pour que l'agent lise les rapports (voir l'étape 1).

## Où ça va

- `documentation/projet_de_recherche.md`, section 41 « Réponse aux évaluateurs » : le registre des commentaires et les décisions.
- `redaction/article.qmd` : la révision.
- `soumission/AAAA-MM-JJ_revue/revision/` : la lettre de réponse, le manuscrit révisé, la version avec changements marqués si la revue la demande.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Git | Comparer la version soumise et la version révisée ; prouver que chaque changement annoncé existe | Livre d'outils, ch. 8 : les langages de balisage n'ont pas de suivi des modifications |
| Quarto | Produire le manuscrit révisé et, si demandé, une version où les changements sont visibles | Livre d'outils, ch. 8 |
| Zotero (API) | Ajouter et lire les textes que les évaluateurs suggèrent, avant de les citer | `CLAUDE.md` |
| Slack ou courriel, par l'auteur | Consulter les coauteurs et la direction | L'agent ne prépare qu'un brouillon ; il n'envoie rien |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Découper les rapports en commentaires, mot pour mot ; vérifier que chaque changement annoncé se retrouve dans la comparaison des versions (étapes 2 et 9) | Haiku |
| Conduire la carte, classer, tenir le registre, réviser et rédiger ou critiquer la réponse (étapes 1, 3, 4, 6 à 8, 10 à 12) | Sonnet |
| Examiner les commentaires de fond et les analyses demandées : ce que chaque réponse possible change à l'argument, et ce qu'un évaluateur objecterait encore (étapes 4 et 5) | Opus |
| Relire la lettre et le manuscrit révisé avant la demande d'accord | Fable |

Les auteurs décident de chaque réponse. L'agent ne répond jamais à la revue.

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et la section 40. Demander à l'auteur s'il autorise l'agent à lire les rapports : ils sont confidentiels, et la revue peut avoir une règle sur leur partage avec un outil d'IA ; l'auteur la vérifie. Sans cet accord, l'auteur résume lui-même les commentaires dans le registre. Noter la décision (acceptation, révision mineure, révision majeure, refus) et la date limite. Conseiller à l'auteur de laisser passer un jour ou deux avant de décider quoi que ce soit.
2. **Découper.** Un commentaire par ligne, numéroté par évaluateur (É1.1, É1.2, R2.1), dans ses mots exacts, sans en fusionner ni en omettre. La lettre de l'éditeur est découpée de la même façon, et ce qu'elle désigne comme essentiel est marqué.
3. **Classer.** Pour chaque commentaire : ce qu'il demande (clarification, analyse nouvelle, littérature, argument, limite, forme) ; ce qu'il touche dans le projet et la carte responsable ; s'il rejoint ou contredit un autre commentaire ; s'il recoupe un constat déjà noté à la section 37. Un commentaire qui montre que l'évaluateur n'a pas compris un passage est classé comme un défaut du texte.
4. **Faire décider, un commentaire à la fois.** Trois réponses possibles : fait ; fait en partie, avec ce qui ne l'est pas et pourquoi ; non fait, avec une raison argumentée et appuyée sur une source ou un résultat. Pour chaque commentaire de fond, dire ce que chaque option change à l'argument, aux analyses et aux limites. Deux évaluateurs qui se contredisent : l'auteur tranche, le dit à l'éditeur et explique pourquoi. Les coauteurs et la direction sont consultés avant de réviser.
5. **Traiter à part les analyses demandées.** Une analyse que le plan ne prévoyait pas est un écart au plan : elle est notée dans `documentation/plan_analyse.md`, marquée « demandée par un évaluateur », faite selon `cartes/28_estimation.md` à `cartes/31_robustesse_limites.md`, et rapportée quel que soit son résultat. Aucune analyse prévue n'est retirée pour faire de la place. Si le résultat change une conclusion, la discussion, le résumé et l'introduction changent aussi.
6. **Lire avant de citer.** Un texte suggéré par un évaluateur entre dans Zotero, est lu et reçoit une note avant d'être cité. S'il n'est pas pertinent, la réponse dit pourquoi.
7. **Réviser le manuscrit.** Dans l'ordre du registre, paragraphe par paragraphe, selon la décision de départ sur l'usage de l'IA. Chaque changement renvoie à son commentaire. Refaire ensuite les vérifications de `cartes/37_relecture_fond.md` que la révision touche, puis recompter les mots.
8. **Écrire la lettre de réponse.** D'abord trois ou quatre phrases sur les principaux changements. Puis, pour chaque commentaire : le commentaire cité en entier ; la réponse ; le changement exact, avec la section, la page ou la ligne, et le passage révisé quand il est court. Ton factuel et courtois. Un désaccord s'écrit avec sa raison et sa preuve. La lettre ne promet rien que le manuscrit ne fasse.
9. **Vérifier.** Chaque commentaire a une réponse. Chaque « nous avons modifié » correspond à une différence réelle entre les deux versions. Aucun changement non annoncé ne touche le fond. Les chiffres de la lettre sont ceux du manuscrit. Les déclarations sont à jour, y compris celle sur l'usage de l'IA si la révision en a fait usage.
10. **Faire approuver et remettre.** Tous les auteurs approuvent le manuscrit révisé et la lettre, par écrit. Copier les fichiers dans `soumission/.../revision/`, marquer la version. L'auteur soumet, avant la date limite. Passer la carte à « En attente de validation » dans le Kanban tant que l'accord n'est pas noté.
11. **En cas de refus.** Les étapes 2 et 3 se font quand même : les commentaires rejoignent le registre de la section 37. L'auteur décide de ce qu'il corrige, puis reprend `cartes/40_revue_dossier.md` avec le deuxième choix. Le manuscrit ne repart pas tel quel si un commentaire a montré une erreur.
12. **Écrire et s'arrêter.** Reporter dans la section 41, ajouter une entrée à `documentation/journal_de_recherche.md`, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Lire les rapports sans l'accord de l'auteur, ou les verser dans un autre outil.
- Répondre à l'éditeur, soumettre la révision, ou écrire à un évaluateur.
- Résumer un commentaire au point d'en changer le sens, ou en laisser un sans réponse.
- Annoncer dans la lettre un changement qui n'est pas dans le manuscrit.
- Céder sur un point juste pour plaire, ou refuser un point sans raison écrite : l'auteur décide, avec ses raisons.
- Lancer une analyse demandée sans l'inscrire comme écart au plan, ou cacher son résultat.
- Citer un texte suggéré sans qu'il ait été lu.
- Chercher à deviner l'identité d'un évaluateur.

## Fichiers du dépôt à consulter

- `cartes/37_relecture_fond.md`, pour le registre des constats et les vérifications à refaire.
- `cartes/39_commentaires.md`, pour le registre des commentaires et l'accord des auteurs.
- `cartes/40_revue_dossier.md`, pour le dossier de soumission et le deuxième choix de revue.
- `documentation/plan_analyse.md`, pour les écarts au plan.
- `fiches/fiche_15.md`, pour les limites.
- `CLAUDE.md`, pour la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

La documentation ne contient aucun texte sur la réponse aux évaluateurs. Les citations qui suivent viennent de textes écrits pour d'autres moments de la recherche ; le workflow les applique ici, et le signale.

**Étape 3, un passage mal compris est un défaut du texte**

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

**Étape 4, réviser avec générosité, mais selon son jugement**

King l'écrit à propos des commentaires de l'auteur dont on réplique le travail ; le workflow l'étend aux évaluateurs.

> "When you receive a response, you should revise, being as generous as possible, but only as you think is appropriate." (King 2006, p. 121)

> « En ce sens, l'IA peut être utile afin de revoir, d'évaluer et de faire des suggestions sur ce que le chercheur a produit. Mais le chercheur doit rester au centre des décisions et évaluer si les recommandations faites par l'IA sont utiles et ne dérogent pas du propos et de l'argument qu'il souhaite faire. » (Rivest, Foisy et Cadieux 2026, ch. 9, « Après la recherche »)

**Étape 5, les analyses ajoutées après coup**

> "But until tested with new data, the status of such a theory will remain very uncertain, and it should be labeled as such." (King, Keohane et Verba 1994, p. 22)

> "A negative result is as useful as a positive one; both can provide just as much information about the world." (King, Keohane et Verba 1994, p. 105, note 15)

**Étape 8, ne pas cacher ce qui reste faible**

> "Do not try to hide weaknesses in your paper. If you know of a problem with your analysis that you have not solved, clearly delineate the problem. If you think the problem is not that bad, explain why, but do so honestly." (King 2006, p. 122)

**Étape 9, pouvoir retracer ce qui a été fait**

> "scholars should always record the exact methods, rules, and procedures used to gather information and draw inferences so that another researcher can do the same thing and draw (one hopes) the same conclusion." (King, Keohane et Verba 1994, p. 27)

**Sans source dans la documentation (choix à confirmer)**

- Tout le déroulement : le découpage numéroté, le classement, les trois réponses possibles, la forme de la lettre point par point, la vérification de chaque changement annoncé contre la comparaison des versions. C'est la pratique courante, sans source citée ; les consignes de la revue priment.
- La règle « une analyse demandée par un évaluateur est un écart au plan, marqué et rapporté » : ajout du workflow, dans la suite de `cartes/22_plan_analyse.md`.
- L'accord de l'auteur avant que l'agent lise les rapports, et la vérification de la règle de la revue sur le partage des rapports avec un outil d'IA : précaution du workflow. Aucune source de la documentation n'en parle.
- La marche à suivre après un refus.
- Rien ne couvre l'appel d'une décision ni le retrait d'un manuscrit : à voir avec la direction.

**Références complètes**

- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.
- Rivest, Foisy et Cadieux. 2026. « Outils d'intelligence artificielle » (ch. 9). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : section 41 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 40. Une section par ronde d'évaluation.

```markdown
## 41. Réponse aux évaluateurs (ronde n° ...)

Revue :            Numéro du manuscrit :
Décision (acceptation, révision mineure, révision majeure, refus) :            Reçue le :
Date limite de la révision :
Lecture des rapports par l'agent autorisée par l'auteur (oui / non), règle de la revue vérifiée le :
Version soumise (identifiant Git) :

### Registre des commentaires
| N° (É, R1.1, R2.1...) | Commentaire, mot pour mot | Demande (clarification, analyse, littérature, argument, limite, forme) | Carte responsable | Rejoint ou contredit | Décision des auteurs (fait, en partie, non fait) | Raison | Changement (section, page ou ligne) | Vérifié dans la comparaison des versions |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

Points que l'éditeur désigne comme essentiels :
Commentaires contradictoires, et comment les auteurs ont tranché :

### Analyses demandées
| Commentaire | Analyse | Inscrite comme écart au plan le | Résultat | Ce qu'il change aux conclusions |
| --- | --- | --- | --- | --- |

### Textes suggérés
| Commentaire | Référence | Lu le, note Zotero | Cité (où), ou raison de ne pas le citer |
| --- | --- | --- | --- |

### Lettre de réponse
Écrite par (auteur / agent) :            Relue par l'auteur le :
- [ ] Chaque commentaire a une réponse
- [ ] Chaque changement annoncé existe dans le manuscrit
- [ ] Aucun changement de fond non annoncé
- [ ] Chiffres de la lettre identiques à ceux du manuscrit
- [ ] Vérifications de la section 37 refaites pour ce qui a changé
- [ ] Déclarations à jour

### Accord et envoi
| Auteur | Accord écrit reçu le |
| --- | --- |

Version révisée (identifiant Git) :            Soumise par l'auteur le :

### En cas de refus
Commentaires retenus pour corriger l'article :
Revue suivante (deuxième choix de la section 40) :
```
