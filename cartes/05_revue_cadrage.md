---
ordre: 5
fichier: "cartes/05_revue_cadrage.md"
phase: "02 Devis"
tache: "Faire une revue narrative de cadrage"
livrable: "Une revue narrative courte qui situe la question : ce qu'on sait, ce qui est débattu, ce qui manque. Elle sert le devis ; la revue complète vient à la phase 03."
termine_quand: "Les théories et les explications rivales à discuter dans le devis sont nommées, chacune avec ses références lues."
validation_requise: false
couverture: "Partielle"
prealables: [1, 2, 3, 4]
section_du_projet: 5
ressources: ["fiches/fiche_02.md", "fiches/fiche_05.md", "fiches/fiche_13.md", "mise_en_place.md"]
---

# 05. Faire une revue narrative de cadrage

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/04_validation_sujet.md`. Carte suivante : `cartes/06_but_type_devis.md`.

## But

Lire à fond un petit nombre de textes pour nommer les théories et les explications rivales que le devis devra discuter, et dire de quelle façon le projet contribue à cette littérature.

## Partage avec les autres cartes

| Carte | Ce qu'elle fait | Nombre de textes |
| --- | --- | --- |
| `cartes/02_ecart.md` | Balayage rapide, à partir des résumés, pour vérifier que l'écart existe | 20 à 30 |
| Cette carte | Lecture complète des textes centraux, pour les théories et les rivales du devis | 8 à 15 |
| `cartes/15_mise_en_place_revue.md` à `cartes/20_redaction_revue.md` | Recherche reproductible, tri, notes, plan et rédaction de la revue de l'article | Selon la recherche |

Les nombres 8 à 15 sont un choix du workflow.

Le livrable est une revue narrative : elle n'est pas exhaustive et ne se présente jamais comme une synthèse de la connaissance ni comme une revue systématique (définitions de la Bibliothèque, plus bas).

## Ce qu'il faut avoir avant

- Les sections 1 à 3 de `documentation/projet_de_recherche.md`, validées, et la section 4 avec la décision de la direction.
- La collection Zotero `01_balayage` et le tableau de balayage.
- La mise en place décrite dans `mise_en_place.md` (clé Zotero, hôtes autorisés).
- Pour obtenir les PDF, côté auteur : la recherche de PDF de Zotero configurée avec les abonnements de la Bibliothèque, l'extension LibKey Nomad, et le prêt entre bibliothèques pour ce qui reste (page « Accéder au texte intégral d'une ressource », plus bas).

## Où ça va

- `documentation/projet_de_recherche.md`, section 5 « Revue narrative de cadrage ».
- Zotero : collection `02_cadrage`, une note de lecture attachée à chaque texte.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Zotero (API) | Collection `02_cadrage`, lecture des PDF présents, notes de lecture attachées aux notices | Seul lieu des notes et des références (`CLAUDE.md` ; le livre d'outils, ch. 5). Lecture, écriture et ajout d'une note à tester au premier usage |
| Fichier `documentation/projet_de_recherche.md` | Section 5 | Document du projet, versionné dans le dépôt |
| OpenAlex et doi.org (API) | Retrouver un texte cité par les textes lus, ou suggéré par la direction | À tester avec `cartes/02_ecart.md` |
| SciSpace, Consensus | Aucun pour l'instant | Si un connecteur est installé ; à tester avant usage |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Rédiger la fiche de chaque texte à partir de son PDF (étape 3) | Haiku, ou Sonnet si le texte est théorique ou long |
| Conduire la carte, choisir les textes avec l'auteur, vérifier la bibliographie (étapes 1, 2, 4, 7 à 9) | Sonnet |
| Dégager les explications rivales et leurs prédictions, situer la contribution (étapes 5 et 6) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire les sections 1 à 4. Si la direction n'a pas approuvé le sujet, s'arrêter et le dire.
2. **Choisir les textes à lire à fond.** Chercher d'abord s'il existe une synthèse de la connaissance ou une revue récente sur le sujet ; si oui, la lire en premier. Partir ensuite du tableau de balayage et des textes suggérés par la direction. Retenir avec l'auteur 8 à 15 textes : ceux qui portent une théorie, ceux qui se contredisent, les plus récents sur la question. Les verser dans `02_cadrage`. Vérifier lesquels ont un PDF dans Zotero et remettre à l'auteur la liste de ceux qui manquent.
3. **Faire une fiche par texte, à partir du PDF.** Question, thèse, théorie et mécanisme, cas et données, méthode, résultat, limite reconnue, et deux ou trois citations exactes avec leur page. L'écrire dans une note Zotero attachée à la notice, étiquetée « fiche de l'agent, à vérifier ». Sans PDF, ne pas faire de fiche : inscrire « non lu ».
4. **Faire lire l'auteur.** L'auteur lit lui-même les textes qui portent les théories retenues et corrige leurs fiches. L'agent note quels textes l'auteur a lus.
5. **Dégager les explications rivales.** Remplir le tableau : explication ; mécanisme ; ce qu'elle prédit pour la question de l'auteur ; textes qui la portent ; ce qui l'appuie et ce qui la contredit. Deux explications ne sont rivales que si elles prédisent des observations différentes ; sinon, le dire.
6. **Situer la contribution.** Demander à l'auteur laquelle des six façons de contribuer décrit son projet (liste de King, Keohane et Verba, plus bas), et vérifier qu'elle concorde avec l'écart de la section 2. Regarder aussi quel type d'études domine la littérature.
7. **Vérifier la bibliographie.**
   - Les références incontournables y sont-elles ? Chercher les textes cités par au moins trois des textes lus et absents de la collection.
   - Est-elle à jour ? Signaler si rien n'a moins de cinq ans.
   - Penche-t-elle d'un côté ? Dire quelles écoles ou approches sont représentées et lesquelles manquent.
   - La littérature francophone a-t-elle été cherchée ?
8. **Faire écrire la revue narrative par l'auteur.** Une vue ciblée, pas un catalogue : organisée par explication ou par débat, chaque paragraphe menant à un « et alors ? » pour la question. Retenir trois à cinq thèmes tirés de la question, puis choisir un ordre : chronologique, par thème, par auteur ou théorie, ou du général au particulier (pratique retenue, sans source citée). L'auteur l'écrit, ou demande à l'agent de la rédiger selon la règle de rédaction de `CLAUDE.md` : dans son style, à partir des fiches de lecture et du tableau des explications rivales, un paragraphe à la fois, chacun soumis à son accord. Chaque citation est vérifiée contre les fiches.
9. **Écrire et s'arrêter.** Reporter dans la section 5, noter dans `documentation/journal_de_recherche.md` les théories retenues et celles écartées, avec la raison. Passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Rédiger plus d'un paragraphe à la fois, ou sans fiche de lecture à l'appui.
- Résumer ou citer un texte dont il n'a pas lu le PDF.
- Ajouter une référence qui ne vient pas de doi.org, de Crossref ou d'OpenAlex.
- Lancer la recherche reproductible : c'est la phase 03.
- Écarter une explication rivale parce qu'elle gêne l'argument de l'auteur.

## Fichiers du dépôt à consulter

- `fiches/fiche_02.md`, pour les six façons de contribuer.
- `fiches/fiche_05.md`, pour le type d'études qui domine une littérature.
- `fiches/fiche_13.md`, pour l'état des connaissances ciblé.
- `mise_en_place.md`, pour la clé Zotero, les hôtes autorisés et l'accès aux PDF.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. « rec. » : page d'un recueil de textes.

**But : une vue ciblée, pas une revue complète**

> "Your proposal should tell the committee not only what will be learned as a result of your project, but what will be learned that somebody else does not already know. It is essential that the proposal summarize the current state of knowledge and provide an up-to-date, comprehensive bibliography." (Przeworski et Salomon 1995, p. 2)

> "They need not constitute a review of the literature but a sharply focused view of the specific body or bodies of knowledge to which you will add." (Przeworski et Salomon 1995, p. 2)

> "In almost all cases, do not include a section titled “literature review,” and any literature review you include should be short and directed toward your point only." (King 2006, p. 122-123)

King écrit pour un article ; un devis ou un mémoire peut exiger une section de revue.

**Revue narrative et synthèse de la connaissance**

Bibliothèque de l'Université Laval, page « Synthèses de la connaissance » ([https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance)), téléchargée le 28 décembre 2026 ; aucune date de mise à jour affichée.

> « La revue narrative, aussi souvent appelée “ revue de la littérature traditionnelle ” est généralement réalisée au début d'un mémoire, d'une thèse, d'un article ou dans le cadre d'un travail universitaire. Son objectif est de présenter un portrait des connaissances disponibles sur un sujet. Son niveau d'exhaustivité varie selon les besoins du projet et elle ne suit pas nécessairement une méthodologie explicite et reproductible. Elle est généralement plus rapide à réaliser qu'une synthèse de la connaissance. »

> « Une revue narrative peut avoir une méthodologie rigoureuse et constituer une étude de qualité sur le plan scientifique, sans pour autant remplir tous les critères exigés d’une synthèse. »

Tableau de la page, reproduit en partie :

|  | Synthèse de la connaissance | Revue narrative |
| --- | --- | --- |
| Durée | 2 ans | Quelques semaines |
| Membres de l’équipe | Au moins 3 | Souvent 1 seule personne |
| Recherche documentaire | Visée d’exhaustivité | Non exhaustive |

**Étape 2, chercher d'abord une synthèse récente**

La page le demande aux équipes qui préparent une synthèse ; le workflow l'étend à la revue narrative (extension du workflow) :

> « Vérifier qu'aucune synthèse de la connaissance récente n'a déjà été publiée sur le sujet »

**Obtenir les PDF**

Même site, page « Accéder au texte intégral d'une ressource » (la coquille « logicielconfiguré » est dans la page) :

> « EndNote ou Zotero permettent tous deux l’utilisation d’une fonction automatisée de recherche de PDF. Une fois le logicielconfiguré, la recherche s’effectue à la fois dans les abonnements de la Bibliothèque et dans les ressources en libre accès. »

> « LibKey Nomad facilite le repérage de textes intégraux disponibles via les abonnements de la Bibliothèque ou en libre accès via Unpaywall. »

> « Le service de Prêt entre bibliothèques (PEB) est offert aux membres de la communauté universitaire. »

**Étapes 3 et 4, vérifier ce que l'agent tire des textes**

Même site, page « Utiliser l'IA dans un projet de synthèse de la connaissance » (contenu daté d'avril 2025) :

> « Les outils d'IA ne garantissent pas systématiquement des résultats exacts, et leur utilisation doit s’accompagner d’une validation rigoureuse pour vous assurer de l’exactitude et de la pertinence des informations obtenues. Déterminez le niveau de vérification appliqué aux données générées et évaluez leur fiabilité. »

**Étape 5, les explications rivales**

> "Progress in social science is ultimately a matter of drawing fine judgments based on a three-cornered comparison among a theory, its principal rivals, and sets of observations." (Hall 2003, p. 392)

> "The theory should be rendered as “brittle” as possible against observations and other theories, that is, it should be formed so as to yield predictions that could be shown to be false by available data and that are distinguishable from the predictions of rival theories. As usual, the analyst should seek as many and as diverse a set of predictions and observations as possible." (Hall 2003, p. 394)

**Étape 6, situer la contribution**

> "Second, a research project should make a specific contribution to an identifiable scholarly literature by increasing our collective ability to construct verified scientific explanations of some aspect of the world." (King, Keohane et Verba 1994, p. 15)

> "“making a contribution,” means explicitly locating a research design within the framework of the existing social scientific literature." (King, Keohane et Verba 1994, p. 16)

Les six façons (King, Keohane et Verba 1994, p. 16-17) :

> "1. Choose a hypothesis seen as important by scholars in the literature but for which no one has completed a systematic study."

> "2. Choose an accepted hypothesis in the literature that we suspect is false (or one we believe has not been adequately confirmed) and investigate whether it is indeed false or whether some other theory is correct."

> "3. Attempt to resolve or provide further evidence of one side of a controversy in the literature—perhaps demonstrate that the controversy was unfounded from the start."

> "4. Design research to illuminate or evaluate unquestioned assumptions in the literature."

> "5. Argue that an important topic has been overlooked in the literature and then proceed to contribute a systematic study to the area."

> "6. Show that theories or evidence designed for some purpose in one literature could be applied in another literature to solve an existing but apparently unrelated problem."

Le type d'études qui domine :

> "A field dominated by case studies may have little need for another case study. A field where cross-unit studies are hegemonic may be desperately in need of in-depth studies focused on single units." (Gerring 2004, p. 353)

**Étape 7, la bibliographie est jugée**

> "Many proposals fail because the references are incomplete or outdated. Missing even a single reference can be very costly if it shows failure to connect with research directly relevant to one's own." (Przeworski et Salomon 1995, p. 2)

Dire de quelle école viennent ses sources. Lustick écrit sur les sources historiques ; le workflow l'étend ici, par analogie, au choix des textes d'une revue (extension du workflow, à confirmer) :

> "[...] one strategy available to researchers is to grant explicit consideration to the historiographical terrain at the outset of the study, identify the particular approach or school of historiography whose work is most convincing, and indicate its distinctive (even if implicit) theoretic commitments and biases." (Lustick 1996, p. 615)

**Étape 8, écrire selon la contribution**

> "Space in your paper should be allocated in proportion to how much of a contribution it makes to changing the minds of someone in the literature about something important." (King 2006, p. 120)

Thèmes tirés de la question, « et alors ? » pour chaque thème, quatre façons d'organiser (pratique retenue, sans source citée).

**Sans source dans la documentation (choix à confirmer)**

- Le nombre de 8 à 15 textes.
- Les rubriques de la fiche par texte.
- Les seuils de l'étape 7 : « cité par au moins trois textes », « moins de cinq ans ».
- La recherche de la littérature francophone (règle reprise de `cartes/02_ecart.md`).

**Références complètes**

- Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). 2026. *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Gerring, John. 2004. « What Is a Case Study and What Is It Good for? ». *American Political Science Review* 98 (2) : 341-354.
- Hall, Peter A. 2003. « Aligning Ontology and Methodology in Comparative Research ». Dans James Mahoney et Dietrich Rueschemeyer (dir.), *Comparative Historical Analysis in the Social Sciences*. Cambridge : Cambridge University Press, 373-404.
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Lustick, Ian S. 1996. « History, Historiography, and Political Science: Multiple Historical Records and the Problem of Selection Bias ». *American Political Science Review* 90 (3) : 605-618.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.

## Gabarit : section 5 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 4.

```markdown
## 5. Revue narrative de cadrage

### Textes lus à fond (collection Zotero 02_cadrage)
| Texte (auteur, année) | Pourquoi retenu | PDF dans Zotero | Fiche faite | Lu par l'auteur |
| --- | --- | --- | --- | --- |

### Explications rivales
| Explication | Mécanisme | Ce qu'elle prédit pour ma question | Textes | Ce qui l'appuie | Ce qui la contredit |
| --- | --- | --- | --- | --- | --- |

Explications écartées, et pourquoi :

### Contribution
Façon de contribuer (1 à 6, King, Keohane et Verba) :
Concorde avec l'écart de la section 2 (oui / non, pourquoi) :
Type d'études qui domine cette littérature :

### Vérification de la bibliographie
- [ ] Les textes cités par plusieurs des textes lus sont dans la collection
- [ ] Des textes récents y figurent
- [ ] Les écoles ou approches représentées sont nommées, ainsi que celles qui manquent
- [ ] La littérature francophone a été cherchée

### Revue narrative (écrite par l'auteur)
Ce qu'on sait :
Ce qui est débattu :
Ce qui manque, et ce que le projet y ajoute :
```
