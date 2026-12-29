# paper_workflow_mas

Un workflow pour écrire un article de science politique avec un agent (Claude Code), du choix du sujet à la présentation en congrès.

Chaque étape est une **carte** : un fichier d'instructions qui dit quoi faire, avec quel outil, où écrire le résultat, et sur quelle source chaque règle s'appuie. L'agent lit les cartes une à une ; vous validez chacune avant de passer à la suivante.

## Ce que le workflow fait, et ne fait pas

- Il conduit le projet carte par carte et s'arrête à la fin de chaque carte pour votre validation.
- Il cite ses sources : textes de méthode, pages de l'Université Laval, livre d'outils du CLESSN. Ce qui n'a pas de source est marqué « pratique retenue » ou listé sous « Sans source dans la documentation ».
- Il ne décide pas à votre place. La question, les hypothèses, les choix de méthode, la revue visée et ce que l'article affirme restent à vous.
- Il n'envoie rien : ni message, ni soumission. Il prépare, vous envoyez.
- Ce que l'agent peut rédiger dépend d'une décision prise au départ, avec votre direction et vos coauteurs, et consignée dans le journal de recherche.

## Démarrer un article

1. **Créez votre copie, privée.** Sur GitHub, bouton « Use this template », puis « Private ». Ne travaillez jamais dans ce dépôt public : il recevrait votre manuscrit, votre journal et vos données.
2. **Placez la copie hors de tout dossier synchronisé** (Google Drive, Dropbox, OneDrive).
3. **Ouvrez le dossier dans Claude Code.**
4. **Faites la mise en place technique**, une fois par environnement : suivez `mise_en_place.md` (Zotero, accès de l'agent, PDF).
5. **Connectez Notion**, si vous voulez le Kanban. Sans Notion, le fichier `documentation/parcours.md` en tient lieu.
6. **Écrivez à l'agent : « Démarre le projet. »** Il ouvre `cartes/00_demarrage.md`, pose les questions de départ, fixe avec vous l'ordre des cartes et crée le Kanban.
7. **Ensuite, une carte à la fois : « Passe à la carte suivante. »** À la fin de chaque carte, l'agent s'arrête ; vous validez, ou vous demandez des changements.

## Reprendre un projet

Nouvelle conversation, autre jour ou autre personne : l'agent lit `CLAUDE.md`, puis `documentation/journal_de_recherche.md` et `documentation/parcours.md`, dit où en est le projet et reprend à la carte en cours. C'est le rôle du journal de recherche : il permet de continuer le travail ailleurs, et il fournit la matière d'une déclaration sur l'usage de l'IA.

## Où sont les choses

| Élément | Chemin |
| --- | --- |
| Règles communes à toutes les cartes | `CLAUDE.md` |
| Mise en place technique | `mise_en_place.md` |
| Cartes d'instructions, une par étape | `cartes/00_demarrage.md`, puis `cartes/01_...` à `cartes/44_...` |
| Fiches et principes de méthode, avec leurs citations | `fiches/` |
| Références de toutes les sources citées | `references.bib` |
| Ordres de cartes proposés | `parcours/` |
| Schéma du Kanban et liste des cartes | `kanban/` |
| Fichiers de départ d'un projet | `gabarits/` |
| Dans votre copie : le projet lui-même | `documentation/`, `redaction/`, `code/`, `data/`, `resultats/`, `replication/`, `soumission/`, `communication/` |

## Les dix phases

| Phase | Cartes |
| --- | --- |
| 01 Sujet et question | 01 à 04 |
| 02 Devis | 05 à 14 |
| 03 Revue de littérature | 15 à 20 |
| 04 Méthode | 21 à 23 |
| 05 Données | 24 à 27 |
| 06 Analyse | 28 à 31 |
| 07 Rédaction | 32 à 36 |
| 08 Révision | 37 à 39 |
| 09 Soumission | 40 et 41 |
| 10 Présentation | 42 à 44 |

## Adapter l'ordre

Trois parcours sont fournis dans `parcours/` :

- `defaut.md` : les cartes dans l'ordre, de 01 à 44 ;
- `donnees_existantes.md` : les données sont déjà recueillies, par exemple par une chaire ou une équipe ;
- `congres_dabord.md` : une proposition de communication est soumise avant que l'article soit écrit.

L'ordre se décide au démarrage et s'écrit dans `documentation/parcours.md`. Il peut changer ensuite, avec la date et la raison. Cinq règles ne se déplacent pas ; elles sont dans `parcours/defaut.md`.

## Les modèles

Les cartes répartissent le travail du modèle le plus simple au plus avancé : Haiku pour les relevés et les vérifications mécaniques, Sonnet pour conduire une carte, Opus pour les raisonnements difficiles, le modèle le plus avancé disponible pour la relecture. Les noms figurent dans chaque carte, sous « Qui fait quoi ». Adaptez-les aux modèles dont vous disposez.

## Limites connues

- Le workflow est pensé pour la science politique et pour l'Université Laval. Les règles d'éthique, de dépôt et d'usage de l'IA qu'il cite sont celles de cet établissement, à la date de consultation indiquée dans chaque carte. Relisez-les à la source pour chaque projet ; ailleurs, remplacez-les par celles de votre établissement.
- Il est mieux documenté pour un article quantitatif que pour un article qualitatif ou interprétatif.
- Plusieurs étapes reposent surtout sur la pratique courante, faute de source dans la documentation : la validation par la direction, la réponse aux évaluateurs, l'exposé oral, le choix d'un congrès. La colonne « couverture » de `kanban/cartes.csv` le dit carte par carte.
- Les outils et leurs interfaces changent. Une carte qui nomme un outil dit ce qu'elle en attend ; vérifiez-le au premier usage.

## Sources et droits

- Les textes du workflow sont sous licence CC BY 4.0 (`LICENSE`).
- Les citations reproduites dans les cartes et les fiches restent la propriété de leurs auteurs et de leurs éditeurs. Elles sont courtes, attribuées, avec la page ou le chapitre, et leurs références complètes sont dans `references.bib`. Si vous êtes l'auteur d'un texte cité et souhaitez une correction ou un retrait, ouvrez un ticket.
- Le livre *Outils de recherche en sciences sociales numériques* (CLESSN) est cité d'après sa version 0.9, manuscrit soumis ; il est sous licence CC BY-NC-ND 4.0.

## Contribuer

Toute personne peut proposer une modification par une demande de fusion. Voir `CONTRIBUTING.md`.
