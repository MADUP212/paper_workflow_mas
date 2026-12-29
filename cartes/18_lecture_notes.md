---
ordre: 18
fichier: "cartes/18_lecture_notes.md"
phase: "03 Revue de littérature"
tache: "Lire et prendre les notes dans Zotero"
livrable: "Une note par article retenu, avec pages et origine, classée par thème."
termine_quand: "Les notes se regroupent en 3 à 5 thèmes et je peux dire pour chacun ce qui fait consensus, ce qui est débattu et ce qui manque."
validation_requise: false
couverture: "Documentée"
prealables: [3, 7, 8, 17]
section_du_projet: 18
ressources: ["cartes/15_mise_en_place_revue.md", "cartes/16_recherche_documentaire.md"]
---

# 18. Lire et prendre les notes dans Zotero

Phase 03 « Revue de littérature ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/17_criteres_tri.md`. Carte suivante : `cartes/19_plan_revue.md`.

## But

Lire les textes retenus avec un but précis, en tirer une note par texte dans Zotero, avec les pages et l'origine de chaque élément, puis regrouper les notes en thèmes qui serviront de plan à la revue.

## Ce qu'il faut avoir avant

- La section 17 « Critères et tri », validée, et la sous-collection Zotero `03_revue/retenus`.
- Les sections 3 (question), 7 (hypothèses et rivales) et 8 (concepts) de `documentation/projet_de_recherche.md`.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- Zotero : une note par texte retenu, attachée à sa notice.
- `documentation/projet_de_recherche.md`, section 18 « Lecture et notes » : les buts de lecture, la répartition des textes, la vérification, les thèmes.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Zotero, lecteur PDF et notes | L'auteur surligne, commente et crée ses notes à partir des annotations | Seul lieu des notes (`CLAUDE.md`) |
| Zotero (API) | L'agent lit les PDF présents et les notes ; il ajoute ses fiches comme notes attachées | La lecture et l'ajout d'une note sont à tester au premier usage. Une note attachée ne modifie pas la notice |
| Fichier `documentation/projet_de_recherche.md` | Section 18 | Document du projet, versionné dans le dépôt |
| SciSpace, Consensus | Aucun par défaut | Ils servent à résumer et à interroger un PDF. Ici, l'agent lit le PDF lui-même ; ces outils restent possibles pour l'auteur |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Ficher les textes empiriques courants à partir du PDF (étape 5) | Haiku |
| Ficher les textes théoriques ou longs ; conduire la carte ; critiquer les notes de l'auteur ; regrouper en thèmes (étapes 1 à 6, 8 à 11) | Sonnet |
| Repérer les accords et les désaccords entre études, et les thèmes minces (étape 8) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et la section 17. Si le tri n'est pas validé, s'arrêter et le dire.
2. **Faire fixer les buts de lecture.** Avant d'ouvrir un texte : qu'y cherche-t-on ? Tirer deux à cinq buts de la question (section 3), des hypothèses et des rivales (section 7) et des concepts (section 8). Chaque texte est lu pour un ou deux de ces buts, pas en entier par principe. Quoi lire selon le but :
   - explorer un sujet large : les résultats et la conclusion ;
   - trouver d'autres textes : les revues de littérature, et l'introduction des articles récents ;
   - trouver l'écart : l'objectif, les limites et les recherches futures ;
   - trouver une preuve précise : chercher les mots-clés dans le PDF ;
   - bâtir sa méthode : la section méthode d'études aux données comparables.
3. **Faire répartir les textes.** L'auteur désigne les textes centraux, qu'il lit lui-même : ceux qui portent une théorie ou une rivale, et ceux qu'il compte citer de près. Les autres sont fichés par l'agent.
4. **Vérifier les PDF.** Dresser la liste des textes retenus sans PDF dans Zotero et la remettre à l'auteur. Sans PDF, la note dit « non lu » et rien d'autre.
5. **Ficher, à partir du PDF.** Suivre le modèle de note : thème ; question ou objectif ; méthode et échantillon ; résultats clés, avec la page ; accord ou désaccord avec d'autres études ; limites et recherches futures ; origine. Lire d'abord la section qui sert le but ; pour un texte central, lire aussi la méthode. Une citation exacte est entre guillemets, avec la page. La note de l'agent porte l'origine « fiche de l'agent, à vérifier » et les étiquettes de thème et de méthode, en termes constants. La ligne « origine » dit s'il s'agit d'une paraphrase, d'une citation entre guillemets avec la page, ou d'une réponse d'IA à vérifier.
   - Principes des notes, pour l'auteur comme pour l'agent : brèves (mots-clés et bouts de phrase) ; structurées par thèmes, comme la future revue ; cherchables, avec des termes constants ; dans ses propres mots ; sélectives, seulement ce qui sert le but de lecture ; réunies en un seul endroit.
   - Pour ses textes centraux, l'auteur suit cette marche dans Zotero : ranger le texte dans la collection du projet ; surligner et commenter dans le lecteur PDF ; créer la note à partir des annotations (les extraits gardent le lien vers la page) ; reformuler sous chaque extrait ; étiqueter avec des termes constants (thème, méthode, « à vérifier »).
   - Une idée paraphrasée garde sa référence. Une réponse d'IA collée dans une note est marquée comme telle, puis reformulée après lecture du passage original.
6. **Critiquer les notes de l'auteur.** Quand l'auteur a fiché un texte central : signaler une note trop longue, trop descriptive, sans page, ou sans lien avec le but de lecture. L'agent ne la réécrit pas.
7. **Faire vérifier les fiches de l'agent.** L'auteur relit dans le texte une fiche sur cinq, choisie au hasard, et tout chiffre ou affirmation qu'il compte citer. Noter le nombre de fiches vérifiées et les erreurs trouvées. Si les erreurs sont fréquentes, reprendre les fiches avec un modèle plus avancé, ou faire lire l'auteur.
8. **Regrouper en thèmes.** Proposer trois à cinq thèmes à partir des notes. Pour chacun : ce qui fait consensus, ce qui est débattu, ce qui manque, avec les textes à l'appui. Signaler les thèmes qui reposent sur un ou deux textes seulement.
9. **Lister les questions sans réponse.** Ce que les notes ne permettent pas encore de dire. Pour chacune : chercher d'autres textes (retour à `cartes/16_recherche_documentaire.md`, en recherche complémentaire), ou l'écrire comme une limite.
10. **Savoir arrêter.** Demander à l'auteur : y a-t-il assez de matière pour appuyer les affirmations et commencer le plan ? Si oui, passer au plan (`cartes/19_plan_revue.md`) ; l'écriture révélera les trous.
11. **Écrire et s'arrêter.** Reporter dans la section 18. L'entrée à `documentation/journal_de_recherche.md` dit combien de textes l'agent a fichés, combien l'auteur en a lus et vérifiés, et les erreurs trouvées. Passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Ficher un texte à partir de son titre, de son résumé ou de sa mémoire.
- Présenter une de ses fiches comme une note de l'auteur.
- Donner un chiffre ou une citation sans la page.
- Retenir seulement les passages qui vont dans le sens des hypothèses de l'auteur.
- Modifier ou supprimer une note de l'auteur.

## Fichiers du dépôt à consulter

- `cartes/15_mise_en_place_revue.md`, pour la mise en place de la revue et les règles qui l'encadrent : l'agent peut ficher un texte à partir de son PDF.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

**Étape 2, lire avec un but**

Ne jamais ouvrir un article sans but de lecture ; quoi lire selon le but (pratique retenue, sans source citée).

**Étape 5, les principes des notes et le modèle**

Notes brèves, structurées, cherchables, dans ses mots, sélectives, en un seul endroit ; colonnes de l'organisateur ; choix de Zotero, marche à suivre et ligne « Origine » (pratique retenue, sans source citée).

**Étapes 5 et 7, vérifier ce qu'un outil d'IA tire d'un texte**

Bibliothèque de l'Université Laval, page « Utiliser l'IA dans un projet de synthèse de la connaissance » (contenu daté d'avril 2025, téléchargée le 28 décembre 2026). La page vise les synthèses de la connaissance ; le workflow l'étend à la lecture pour une revue narrative.

> « Les outils d'IA ne garantissent pas systématiquement des résultats exacts, et leur utilisation doit s’accompagner d’une validation rigoureuse pour vous assurer de l’exactitude et de la pertinence des informations obtenues. Déterminez le niveau de vérification appliqué aux données générées et évaluez leur fiabilité. »

À propos d'un autre outil, Elicit, la même page écrit :

> « Toutes les informations extraites par Elicit devraient être validées manuellement. »

La carte ne demande qu'une fiche sur cinq, plus tout ce qui sera cité : c'est moins que ce que la page recommande pour Elicit, et c'est un choix à confirmer.

**Ce que l'agent ne fait pas, lire sans chercher à confirmer**

> "As a consequence one is liable to pick out these things which one either likes or dislikes or which one wants for other reasons to find in the book; and so did Kuhn when reading my book." (Popper 1970, p. 52)

**Étape 10, quand arrêter**

Assez pour appuyer ses affirmations et commencer la section ; l'écriture révèle les trous (pratique retenue, sans source citée).

**Sans source dans la documentation (choix à confirmer)**

- La répartition entre textes centraux, lus par l'auteur, et textes fichés par l'agent (étape 3).
- La vérification d'une fiche sur cinq (étape 7).
- Le signalement des thèmes qui reposent sur un ou deux textes (étape 8).

**Références complètes**

- Popper, Karl. 1970. « Normal Science and its Dangers ». Dans Imre Lakatos et Alan Musgrave (dir.), *Criticism and the Growth of Knowledge*. Cambridge : Cambridge University Press, 51-58.
- Bibliothèque de l'Université Laval. « Utiliser l'IA dans un projet de synthèse de la connaissance ». [https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance/utiliser-lia-dans-un-projet-de-synthese-de-la-connaissance](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance/utiliser-lia-dans-un-projet-de-synthese-de-la-connaissance)

## Gabarit : section 18 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 17. Le modèle de note est à l'étape 5.

```markdown
## 18. Lecture et notes

### Buts de lecture (2 à 5)
| But | Tiré de la section | Quelle partie des textes lire |
| --- | --- | --- |

### Répartition des textes retenus
Textes centraux, lus par l'auteur (nombre, et pourquoi ceux-là) :
Textes fichés par l'agent (nombre) :
Textes sans PDF, « non lu » (nombre, liste remise à l'auteur le ...) :

### Vérification des fiches de l'agent
Fiches vérifiées dans le texte par l'auteur :      sur :
Erreurs trouvées (texte, nature, correction) :
Chiffres et citations à citer, tous vus dans le texte (oui / non) :

### Thèmes (3 à 5)
| Thème | Ce qui fait consensus | Ce qui est débattu | Ce qui manque | Textes à l'appui | Thème mince (1 ou 2 textes) ? |
| --- | --- | --- | --- | --- | --- |

### Questions sans réponse
| Question | Chercher d'autres textes, ou limite assumée |
| --- | --- |

### Arrêt
Assez de matière pour commencer le plan (oui / non, pourquoi) :
```
