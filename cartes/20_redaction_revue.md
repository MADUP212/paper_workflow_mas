---
ordre: 20
fichier: "cartes/20_redaction_revue.md"
phase: "03 Revue de littérature"
tache: "Rédiger la revue de littérature"
livrable: "La section rédigée par l'auteur, relue paragraphe par paragraphe."
termine_quand: "La liste de contrôle de la revue est cochée et toutes les citations viennent de Zotero."
validation_requise: false
couverture: "Partielle"
prealables: [19]
section_du_projet: 20
ressources: ["fiches/langue_de_la_recherche.md", "cartes/15_mise_en_place_revue.md"]
---

# 20. Rédiger la revue de littérature

Phase 03 « Revue de littérature ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/19_plan_revue.md`. Carte suivante : `cartes/21_mesures.md`.

## But

Rédiger la revue de littérature à partir du plan et des notes, un paragraphe à la fois, chaque affirmation étant rattachée à une note et à une source lue, et toutes les citations venant de Zotero.

## Ce qu'il faut avoir avant

- La section 19 « Plan de la revue », validée : forme, thèmes, sommets, sous-thèmes, notes rattachées, budgets de mots.
- Les notes Zotero des textes retenus.
- La langue de l'article et la revue visée, dans la fiche de projet.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- Le texte : `redaction/article.qmd` (section de la revue), avec la bibliographie exportée de Zotero.
- `documentation/projet_de_recherche.md`, section 20 « Rédaction de la revue » : le suivi par paragraphe et les listes de contrôle.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Quarto | Rédiger et compiler | Outil de rédaction du livre d'outils |
| Zotero, avec Better BibTeX | Clés de citation ; aucune référence saisie à la main | Seul lieu des références (`CLAUDE.md`) |
| Zotero (API) | Relire les notes et, pour vérifier un fait, le PDF d'origine | `CLAUDE.md` |
| Skill de style de l'auteur, s'il en a un | L'agent demande à l'auteur s'il en a un et l'ajoute | Règle de rédaction de `CLAUDE.md` |
| Détecteurs d'IA ou de plagiat | Aucun par défaut | Un score n'est pas une preuve (pratique retenue, sans source citée) |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Vérifier chaque affirmation contre sa note et sa page ; vérifier les clés de citation (étapes 4 et 10) | Haiku |
| Conduire la carte, préparer et rédiger les paragraphes demandés, appliquer la liste de contrôle (étapes 1 à 3, 5 à 9, 11 et 12) | Sonnet |
| Critiquer l'argument : position prise, synthèse, réponse aux positions adverses (étape 5) | Opus |
| Relire la revue entière avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et la section 19. Si le plan n'est pas validé, s'arrêter et le dire.
2. **Préparer le paragraphe suivant du plan.** Rassembler : sa phrase d'ouverture, le sommet du thème, les notes Zotero qui l'appuient, avec leurs pages. Si les notes ne suffisent pas à soutenir le paragraphe, s'arrêter et le dire ; ne pas combler.
3. **Écrire le paragraphe.** L'auteur l'écrit, ou demande à l'agent de le rédiger selon la règle de rédaction de `CLAUDE.md`. Dans les deux cas :
   - paraphraser à partir des notes, pas en regardant le texte d'origine, en changeant la structure des phrases et non seulement les mots (les faits sont ensuite vérifiés à l'étape 4) ;
   - éviter le remplissage : dire ce que les études ont trouvé, pas où ni comment elles ont été menées, sauf si c'est le propos ; donner le message utile d'un livre ou d'un article, pas son sujet ; couper les descriptions qui ne font pas avancer l'argument ;
   - synthétiser : plusieurs références par affirmation, pas un paragraphe par étude ni une phrase par article ; dans une énumération, une ou deux références après chaque élément ;
   - être critique : prendre position, reconnaître les limites, présenter la position adverse, puis y répondre ;
   - varier les tournures : mettre en avant tantôt les chercheurs, tantôt le sujet ou le but, le moment ou l'étude ; ne pas commencer chaque phrase par un nom d'auteur ; varier les verbes ;
   - en anglais, choisir le temps : *present perfect* pour résumer des années de travaux, *present simple* pour les faits généraux et les affirmations des chercheurs, *past simple* pour ce qu'une étude précise a fait.
     Quand l'agent rédige, il donne le paragraphe, la note et la source derrière chaque phrase, et le nombre de mots, puis il s'arrête.
4. **Vérifier le paragraphe contre les sources.** Chaque affirmation renvoie à une note, et chaque note à une page. Les faits, les chiffres et les citations exactes sont revus dans le PDF d'origine. Signaler toute phrase trop proche du texte d'origine, et toute affirmation sans référence.
5. **Critiquer le paragraphe.** La première phrase annonce-t-elle l'idée ? Quelles phrases sont seulement descriptives ? Combien commencent par un nom d'auteur ? Le paragraphe sert-il le sommet du thème ? L'agent applique cette critique aussi à ce qu'il a rédigé.
6. **Faire décider l'auteur.** Il accepte, corrige ou refuse. Noter au suivi qui a écrit le paragraphe et ce que l'auteur a changé. Passer ensuite au paragraphe suivant, pas avant.
7. **Citer par Zotero.** Chaque référence entre par sa clé de citation ; aucune n'est tapée à la main. Citer chaque fois qu'on utilise l'idée ou le résultat de quelqu'un, même reformulé. Pour un point important, trois à cinq références ; éviter les longues listes (plus de cinq ou six est rare). Une étude très importante, seule, peut ouvrir le paragraphe avec sa référence, puis être reprise par « les chercheurs ».
8. **Clore chaque thème.** Relire le thème entier : les paragraphes s'enchaînent-ils, et le sommet est-il lisible à la fin ? Compter les mots contre le budget.
9. **Passer la revue entière à la liste de contrôle** plus bas (« Liste de contrôle de la revue »). En particulier : les désaccords entre études sont nommés ; la revue se termine sur l'écart et mène à la question ; la longueur respecte la cible.
10. **Vérifier les références une dernière fois.** Chaque clé citée existe dans Zotero ; le texte a une note dont l'origine n'est pas « non lu » ; auteurs, année et DOI sont exacts. Dresser la liste des écarts.
11. **Vérifier les règles sur l'IA.** Lire, avec l'auteur, la politique de la revue visée et celle de l'université. Préparer la déclaration à partir de `documentation/journal_de_recherche.md` ; l'auteur la valide.
12. **Écrire et s'arrêter.** Compiler le fichier et relire le résultat. Reporter dans la section 20, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Rédiger plus d'un paragraphe à la fois, ou passer au suivant sans l'accord de l'auteur.
- Écrire une phrase qu'aucune note ne soutient, ou ajouter une référence que l'auteur n'a pas dans Zotero avec une note.
- Reprendre de près la formulation d'un texte d'origine.
- Taire un désaccord entre études, ou un résultat contraire à l'hypothèse.
- Annoncer que la revue est finie sans l'avoir compilée et relue.

## Garde-fous de la rédaction par l'agent

La rédaction par l'agent dépend de la décision de départ sur l'usage de l'IA (`CLAUDE.md`). Trois garde-fous l'encadrent : tout part des notes de l'auteur ; chaque paragraphe est vérifié contre les sources, puis accepté ou non par l'auteur ; l'usage est consigné et déclaré.

## Liste de contrôle de la revue

- [ ] Chaque paragraphe a une première phrase qui annonce son idée.
- [ ] Chaque thème a un sommet lisible à la fin.
- [ ] Aucun paragraphe ne résume une seule étude sans raison.
- [ ] Chaque affirmation sur la littérature a une référence lue.
- [ ] Moins de la moitié des phrases commencent par un nom d'auteur.
- [ ] Les désaccords entre études sont nommés, pas seulement juxtaposés.
- [ ] La revue se termine sur l'écart et mène à la question.
- [ ] La longueur respecte la cible de la fiche de projet (section 15 de `documentation/projet_de_recherche.md`).
- [ ] Toutes les citations viennent de Zotero.
- [ ] L'usage de l'IA respecte les règles de l'université et de la revue.

Cette liste est une pratique retenue, sans source citée.

## Fichiers du dépôt à consulter

- Documentation sur la langue de la recherche : `fiches/langue_de_la_recherche.md`, pour les tournures en anglais.
- `cartes/15_mise_en_place_revue.md`, pour la mise en place de la revue et les règles qui l'encadrent.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

**Étape 3, écrire pour l'argument**

Paraphraser à partir de ses notes, éviter le remplissage, être critique, synthétiser (pratique retenue, sans source citée).

> "Space in your paper should be allocated in proportion to how much of a contribution it makes to changing the minds of someone in the literature about something important." (King 2006, p. 120)

> "In almost all cases, do not include a section titled “literature review,” and any literature review you include should be short and directed toward your point only." (King 2006, p. 122-123)

**Étape 4, vérifier ce qu'un outil d'IA produit**

Bibliothèque de l'Université Laval, page « Utiliser l'IA dans un projet de synthèse de la connaissance » (contenu daté d'avril 2025, téléchargée le 28 décembre 2026) ; la page vise les synthèses de la connaissance, et le workflow l'étend à la rédaction.

> « Les outils d'IA ne garantissent pas systématiquement des résultats exacts, et leur utilisation doit s’accompagner d’une validation rigoureuse pour vous assurer de l’exactitude et de la pertinence des informations obtenues. Déterminez le niveau de vérification appliqué aux données générées et évaluez leur fiabilité. »

**Étapes 7 et 10, les références**

Citer chaque fois qu'on utilise l'idée ou le résultat de quelqu'un, même reformulé ; trois à cinq références pour un point important (pratique retenue, sans source citée). « Aucune référence saisie à la main » (choix à confirmer).

> "Many proposals fail because the references are incomplete or outdated. Missing even a single reference can be very costly if it shows failure to connect with research directly relevant to one's own." (Przeworski et Salomon 1995, p. 2)

**Étape 11, les règles sur l'IA**

Même page de la Bibliothèque :

> « Avant d'intégrer l'IA à votre projet de recherche, vérifiez les politiques d'utilisation de l'IA des revues ciblées pour la publication ou contactez directement les éditeurs pour obtenir des précisions. »

> « Plusieurs revues interdisent d’attribuer un rôle d’auteur à un outil d’IA génératif, mais permettent de le citer ou de le mentionner dans la section «Méthodologie» ou «Remerciements». Assurez-vous de connaitre leurs exigences avant de soumettre votre article. »

FESP, page « Contenu des sections » (téléchargée le 28 décembre 2026), si l'article entre dans un mémoire :

> « À compter du 12 janvier 2026, il est obligatoire que l'avant-propos de votre mémoire ou de votre thèse comporte une déclaration sur l'utilisation de l'intelligence artificielle (IA) générative. »

**Sans source dans la documentation (choix à confirmer)**

- La vérification phrase par phrase contre les notes et les pages (étape 4).
- Le suivi par paragraphe : qui a écrit, ce que l'auteur a changé (étape 6).
- Le nom du fichier `redaction/article.qmd`.
- La liste de contrôle de la revue.

**Références complètes**

- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). 2026. *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Bibliothèque de l'Université Laval. « Utiliser l'IA dans un projet de synthèse de la connaissance ». [https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance/utiliser-lia-dans-un-projet-de-synthese-de-la-connaissance](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance/utiliser-lia-dans-un-projet-de-synthese-de-la-connaissance)
- Faculté des études supérieures et postdoctorales, Université Laval. « Contenu des sections ». [https://www.fesp.ulaval.ca/memoires-et-theses/contenu-des-sections](https://www.fesp.ulaval.ca/memoires-et-theses/contenu-des-sections)

## Gabarit : section 20 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 19.

```markdown
## 20. Rédaction de la revue

Fichier :            Langue :            Longueur cible :

### Suivi par paragraphe
| Thème | Sous-thème | Écrit par (auteur / agent, modèle) | Notes et sources utilisées | Vérifié contre les sources (oui / écarts) | Décision de l'auteur (accepté, corrigé, refusé) | Ce que l'auteur a changé | Mots |
| --- | --- | --- | --- | --- | --- | --- | --- |

### Par thème
| Thème | Sommet lisible à la fin ? | Mots écrits / budget |
| --- | --- | --- |

### Revue entière
- [ ] Chaque paragraphe a une première phrase qui annonce son idée
- [ ] Chaque thème a un sommet lisible à la fin
- [ ] Aucun paragraphe ne résume une seule étude sans raison
- [ ] Chaque affirmation sur la littérature a une référence lue
- [ ] Moins de la moitié des phrases commencent par un nom d'auteur
- [ ] Les désaccords entre études sont nommés
- [ ] La revue se termine sur l'écart et mène à la question
- [ ] La longueur respecte la cible
- [ ] Toutes les citations viennent de Zotero
- [ ] L'usage de l'IA respecte les règles de l'université et de la revue
- [ ] Chaque clé citée existe dans Zotero, avec une note qui n'est pas « non lu »
- [ ] Le fichier compile, et le résultat a été relu

### Écarts de références à corriger
-

### Règles sur l'IA
Politique de la revue visée (lien, date de consultation) :
Règle de l'université ou du programme (lien, date de consultation) :
Déclaration préparée à partir du journal, validée par l'auteur le :
```
