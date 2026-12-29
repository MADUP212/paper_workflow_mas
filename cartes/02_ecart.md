---
ordre: 2
fichier: "cartes/02_ecart.md"
phase: "01 Sujet et question"
tache: "Repérer l'écart dans la littérature"
livrable: "Un paragraphe d'écart, appuyé sur 20 à 30 articles récents."
termine_quand: "Chaque affirmation sur la littérature a une référence lue ; aucun « aucune étude » sans recherche documentée."
validation_requise: false
couverture: "Documentée"
prealables: [1]
section_du_projet: 2
ressources: ["fiches/fiche_02.md", "fiches/outils.md", "mise_en_place.md"]
---

# 02. Repérer l'écart dans la littérature

Phase 01 « Sujet et question ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/01_probleme.md`. Carte suivante : `cartes/03_question.md`.

## But

Vérifier, par un balayage rapide, que le problème n'est pas déjà résolu, et dire en un paragraphe ce qui manque dans la littérature. Ce n'est pas la revue de littérature : celle-ci vient à `cartes/05_revue_cadrage.md`, puis aux cartes 15 à 20.

## Ce qu'il faut avoir avant

- La section 1 « Problème » de `documentation/projet_de_recherche.md`, validée.
- La décision de départ sur l'usage de l'IA, inscrite dans `documentation/journal_de_recherche.md`.
- Un accès aux bases de la bibliothèque et une bibliothèque Zotero.

## Où ça va

- `documentation/projet_de_recherche.md`, section 2 « Écart dans la littérature » : tableau de balayage, écarts candidats, paragraphe d'écart.
- Zotero, collection `01_balayage` du projet : les 20 à 30 textes retenus.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Web of Science ou Scopus, et Érudit | Recherche par l'auteur, avec l'accès de la bibliothèque ; vérifier un « aucune étude » | Bases nommées par le livre d'outils (Pelletier et Foisy 2026, ch. 5) ; Érudit pour la production francophone. L'agent n'y a pas accès |
| OpenAlex (API) | Découverte par l'agent : recherche par mots-clés, année, type ; indique si un texte est en libre accès | Gratuit, ouvert, sans clé ; à tester au premier usage. Absent du livre d'outils : choix à confirmer. Sa couverture n'est pas triée comme celle de Web of Science |
| doi.org et Crossref (API) | Récupérer les métadonnées exactes d'un texte à partir de son DOI | Évite toute référence saisie à la main ; à tester au premier usage |
| Consensus ou Elicit | Découverte seulement, si un connecteur est installé | Nommés par le livre d'outils pour la découverte (Pelletier et Foisy 2026, ch. 5) ; Consensus peut servir à repérer les controverses (pratique retenue, sans source citée). Vérifier si un connecteur est installé. Pour Elicit, vérifier si l'université offre encore un accès (la page de la Bibliothèque, datée d'avril 2025, annonce un abonnement) |
| Web of Science Research Assistant | Recherches complémentaires par l'auteur, en langage naturel, dans Web of Science | Nommé par la Bibliothèque de l'Université Laval, avec un lien d'accès universitaire (page d'avril 2025 ; accès actuel à vérifier par l'auteur) |
| Zotero (API) | L'agent crée la collection et y verse les notices ; il lit les PDF déjà présents | Seul lieu des références (`CLAUDE.md` ; Pelletier et Foisy 2026, ch. 5). Lecture, écriture et dépôt de fichier à tester au premier usage |
| Fichier `documentation/projet_de_recherche.md` | Tableau de balayage et paragraphe | Document du projet, versionné dans le dépôt |

Connecteurs SciSpace et Consensus : si un connecteur est installé, le tester comme les autres outils (recherche, métadonnées, texte intégral, PDF) avant de l'inscrire au tableau.

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Chercher des textes, remplir une ligne du tableau par article (étapes 3 et 4) | Haiku |
| Conduire la carte, interroger le tableau, proposer les écarts candidats (étapes 2, 5 à 8) | Sonnet |
| Critiquer le paragraphe d'écart et relire la section avant validation (étapes 9 et 10) | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire la section 1. Si elle n'est pas validée, s'arrêter et le dire.
2. **Tirer les mots-clés.** Avec l'auteur, retenir trois à cinq mots-clés du problème, en anglais et en français. Pas de protocole de recherche complet : il vient à la phase 03.
3. **Rassembler 20 à 30 textes.** Priorité aux publications des trois à cinq dernières années, et d'abord aux revues systématiques et aux méta-analyses. Ajouter les textes que l'auteur connaît déjà. Inclure ce qui a été écrit hors de la discipline, et hors de l'université si c'est pertinent. Pour chaque texte : référence complète, DOI et provenance (base, outil de découverte, auteur). L'agent crée la collection `01_balayage` dans Zotero et y verse chaque notice à partir de son DOI, avec les étiquettes « ajouté par l'agent » et « à vérifier ». Il ne modifie ni ne supprime aucune notice existante. L'auteur ajoute les PDF (voir `mise_en_place.md`).
4. **Remplir le tableau de balayage, une ligne par texte.** Lire seulement l'introduction, les objectifs, la discussion et la conclusion. Colonnes : question ; méthode et cas ; résultat principal ; limites déclarées ; pistes futures ; page. Une cellule tirée du seul résumé porte la mention « résumé seulement ». Une cellule vide reste vide.
5. **Demander ce qui est déjà répondu.** Lister les questions auxquelles la littérature répond déjà. Si le problème de la section 1 en fait partie, le dire et proposer de revenir à `cartes/01_probleme.md`.
6. **Interroger le tableau, un type d'écart à la fois**, en posant ces questions aux textes et en notant la référence derrière chaque réponse :
   - **Recherche absente ou insuffisante.** Quelles questions les auteurs laissent-ils ouvertes ? Où les études ont-elles été menées, et où manquent-elles ? Qui ou quoi a surtout été étudié ? Quels sous-thèmes voisins sont négligés ? Quelles méthodes dominent, et lesquelles sont rares ?
   - **Controverse ou compréhension incomplète.** Quels résultats se contredisent ? Sur quoi les chercheurs sont-ils en désaccord ? Quels mécanismes restent mal compris ?
   - **Limites des études précédentes.** Quelles faiblesses a l'approche ? L'échantillon suffit-il ? Les facteurs confondants sont-ils contrôlés ? L'analyse convient-elle aux données ?
   - **Problème à résoudre.** Quel problème pratique, social, politique ou de méthode reste sans solution, et pourquoi vaut-il la peine ?
   - **Anomalies.** Quels résultats ont surpris ? Quels cas contredisent la théorie admise ?
     Combiner deux types d'écart renforce la justification.
7. **Proposer deux à quatre écarts candidats.** Pour chacun : son type, les références qui l'appuient, et laquelle des six façons de contribuer il permet. L'auteur choisit, et peut en combiner deux.
8. **Vérifier tout « aucune étude ».** Avant d'écrire qu'une chose n'a pas été étudiée, l'auteur lance une recherche ciblée dans une base. Noter la base, la chaîne exacte, la date et le nombre de résultats. Sans cette recherche, écrire « peu étudié dans les textes consultés ». Même avec elle, la conclusion reste « non trouvé dans une recherche non exhaustive » : un balayage ne prouve pas une absence. La recherche se fait dans une base, pas avec un assistant d'IA seul.
9. **Faire écrire le paragraphe.** Le paragraphe d'écart suit quatre temps : ce qu'on sait ; ce qui manque ; pourquoi ça compte ; ce que l'étude fera. L'auteur l'écrit, ou demande à l'agent de le rédiger si la décision de départ le permet et selon la règle de rédaction de `CLAUDE.md` : à partir du tableau de balayage et de l'écart qu'il a choisi, puis soumis à son accord. Dans les deux cas, le paragraphe passe la liste de vérification. Pour un article en anglais, quatre amorces possibles, une par type d'écart : « Work on [topic] has rarely examined [population or context]. » ; « Studies disagree on whether [X] affects [Y]. » ; « Existing evidence relies on [design], which cannot show [point]. » ; « Researchers still lack a reliable way to [task]. » Puis le lien vers l'étude : « This article therefore asks [question] using [data and method]. »
10. **Écrire et s'arrêter.** Reporter le tout dans la section 2, noter les choix au journal des décisions, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

### Mise en place

À faire avant l'étape 3 : suivre `mise_en_place.md` (hôtes à autoriser, clé Zotero, accès aux PDF).

## Ce que l'agent ne fait pas

- Citer un texte qu'il n'a pas sous les yeux, ou résumer un article de mémoire.
- Écrire « aucune étude » ou « jamais étudié » sans la recherche de l'étape 8.
- Rédiger le paragraphe d'écart sans que l'auteur ait choisi l'écart, ou sans texte lu à l'appui de chaque affirmation.
- Viser l'exhaustivité : 20 à 30 textes suffisent ici.
- Retenir seulement les textes qui vont dans le sens de l'auteur.

## Liste de vérification du paragraphe

- [ ] Chaque affirmation sur la littérature a une référence que l'auteur a lue.
- [ ] Aucun « jamais étudié » sans recherche ciblée notée.
- [ ] Le type de chaque écart est nommé ; deux écarts sont combinés quand c'est justifié.
- [ ] Le dernier temps du paragraphe répond directement à l'écart.
- [ ] Le paragraphe a été comparé à trois à cinq articles du champ.

Cette liste est une pratique retenue, sans source citée.

## Fichiers du dépôt à consulter

- `fiches/fiche_02.md`, pour les six façons de contribuer.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.
- `fiches/outils.md`, pour la trousse d'outils tirée du livre d'outils.

## Références et citations

Citations en langue originale, reprises des fiches vérifiées ; la page est celle de la publication d'origine.

**Étape 3, partir de ce qui a déjà été tenté**

> "Green and I made the case for starting with a problem in the world, next coming to grips with previous attempts that have been made to study it, and then defining the research task by reference to the value added." (Shapiro 2002, p. 598)

> "When tackling a problem, we should come to grips with the previous attempts to study it, by journalists as well as scholars in all disciplines who have studied it, and then try to come up with an account that explains what was known before-and then some." (Shapiro 2002, p. 606)

Vingt à trente textes, publiés surtout dans les trois à cinq dernières années, revues systématiques et méta-analyses d'abord (pratique retenue, sans source citée).

Les bases, selon le livre d'outils :

> « Repérer les études demande de choisir les bases de données à interroger, comme *Web of Science*, *Scopus* ou *Érudit* pour la production francophone. Il faut ensuite traduire sa question en mots-clés et en descripteurs, chaque base ayant son propre vocabulaire contrôlé, puis combiner ces termes avec des opérateurs booléens. » (Pelletier et Foisy 2026, ch. 5)

**Étape 4, ne pas tout lire**

Introduction, objectifs, discussion et conclusion (pratique retenue, sans source citée).

**Étape 5, ce qui est déjà répondu**

> "What questions of interest to us have already been answered? How can we pose and refine our question so that it seems capable of being answered with the tools available?" (King, Keohane et Verba 1994, p. 19)

> "Your proposal should tell the committee not only what will be learned as a result of your project, but what will be learned that somebody else does not already know. It is essential that the proposal summarize the current state of knowledge and provide an up-to-date, comprehensive bibliography." (Przeworski et Salomon 1995, p. 2)

**Étape 6, les types d'écart et les anomalies**

Les quatre types d'écart (pratique retenue, sans source citée).

> "Chiefly, I submit, for two reasons, which shed much light on the problems of KKV's account: (1) all of them tested, relied on, or proposed, clear and precise *theories*; and (2) all focused on *anomalies*, either in prevailing theories or in the world-cases that contradicted received beliefs or unexpected regularities that were too pronounced to be accidental." (Rogowski 1995, p. 469)

**Étape 7, situer la contribution**

> "“making a contribution,” means explicitly locating a research design within the framework of the existing social scientific literature." (King, Keohane et Verba 1994, p. 16)

Les six façons de contribuer (liste des auteurs, King, Keohane et Verba 1994, p. 16-17) :

> "1. Choose a hypothesis seen as important by scholars in the literature but for which no one has completed a systematic study." (p. 16)

> "2. Choose an accepted hypothesis in the literature that we suspect is false (or one we believe has not been adequately confirmed) and investigate whether it is indeed false or whether some other theory is correct." (p. 17)

> "3. Attempt to resolve or provide further evidence of one side of a controversy in the literature—perhaps demonstrate that the controversy was unfounded from the start." (p. 17)

> "4. Design research to illuminate or evaluate unquestioned assumptions in the literature." (p. 17)

> "5. Argue that an important topic has been overlooked in the literature and then proceed to contribute a systematic study to the area." (p. 17)

> "6. Show that theories or evidence designed for some purpose in one literature could be applied in another literature to solve an existing but apparently unrelated problem." (p. 17)

Tenir compte de ce que la littérature a déjà en abondance :

> "A field dominated by case studies may have little need for another case study. A field where cross-unit studies are hegemonic may be desperately in need of in-depth studies focused on single units." (Gerring 2004, p. 353)

**Étape 8, vérifier « aucune étude »**

Ne rien trouver dans 20 à 30 articles ne prouve pas qu'aucune étude n'existe (pratique retenue, sans source citée).

La Bibliothèque de l'Université Laval va dans le même sens (pages « Synthèses de la connaissance » et « Utiliser l'IA dans un projet de synthèse de la connaissance », téléchargées le 28 décembre 2026 ; la seconde est datée d'avril 2025). Une revue narrative se caractérise par « l'absence de stratégie documentaire exhaustive décrite en détail », et :

> « À ce jour, aucun outil d'IA ne peut remplacer la recherche structurée dans les bases de données pour repérer l’ensemble des études portant sur un sujet. Toutefois, certains assistants de recherche et agents conversationnels peuvent s'avérer utiles pour réaliser des recherches complémentaires. »

**Étape 9, le paragraphe en quatre temps**

Structure en quatre temps et liste de vérification (pratique retenue, sans source citée).

**Mise en garde, lire sans chercher à confirmer**

> "As a consequence one is liable to pick out these things which one either likes or dislikes or which one wants for other reasons to find in the book; and so did Kuhn when reading my book." (Popper 1970, p. 52)

**Références complètes**

- Gerring, John. 2004. « What Is a Case Study and What Is It Good for? ». *American Political Science Review* 98 (2) : 341-354.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.
- Popper, Karl. 1970. « Normal Science and its Dangers ». Dans Imre Lakatos et Alan Musgrave (dir.), *Criticism and the Growth of Knowledge*. Cambridge : Cambridge University Press, 51-58.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Rogowski, Ronald. 1995. « The Role of Theory and Anomaly in Social-Scientific Inference ». *American Political Science Review* 89 (2) : 467-470.
- Shapiro, Ian. 2002. « Problems, Methods, and Theories in the Study of Politics, or What's Wrong with Political Science and What to Do About It ». *Political Theory* 30 (4) : 596-619.
- Pelletier, Camille et Laurence-Olivier M. Foisy. 2026. « Outils de synthèse de la connaissance et de gestion des références : pour une revue de littérature rigoureuse et publiable » (ch. 5). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Bibliothèque de l'Université Laval. « Synthèses de la connaissance » et « Utiliser l'IA dans un projet de synthèse de la connaissance ». [https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance)

## Gabarit : section 2 de `documentation/projet_de_recherche.md`

À placer dans le fichier créé par `cartes/01_probleme.md`, à la place de la ligne « (carte 2) ».

```markdown
## 2. Écart dans la littérature

### Mots-clés du balayage
Anglais :
Français :

### Tableau de balayage (20 à 30 textes)
| Référence (auteur, année) | Provenance | Question | Méthode et cas | Résultat principal | Limites déclarées | Pistes futures | Page | Lu : sections ou résumé seulement |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

### Ce qui est déjà répondu
-

### Écarts candidats
| Écart | Type (insuffisance, controverse, limites, problème) | Références qui l'appuient | Façon de contribuer (1 à 6) | Retenu ? |
| --- | --- | --- | --- | --- |

### Recherches ciblées pour tout « aucune étude »
| Date | Base | Chaîne exacte | Résultats | Conclusion |
| --- | --- | --- | --- | --- |

### Paragraphe d'écart (écrit par l'auteur)
1. Ce qu'on sait :
2. Ce qui manque :
3. Pourquoi ça compte :
4. Ce que l'étude fera :

### Liste de vérification
- [ ] Chaque affirmation a une référence lue
- [ ] Aucun « jamais étudié » sans recherche ciblée
- [ ] Type de chaque écart nommé
- [ ] Le dernier temps répond à l'écart
- [ ] Comparé à 3 à 5 articles du champ
```
