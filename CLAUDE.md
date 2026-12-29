# Règles communes à toutes les cartes

## Au début de chaque session

1. Lire ce fichier en entier.
2. Vérifier vers quel dépôt distant le dossier pointe. Si c'est le dépôt public du workflow, s'arrêter et le dire : un article se fait dans une copie privée (`README.md`).
3. Si `documentation/parcours.md` n'existe pas, ouvrir `cartes/00_demarrage.md`.
4. Sinon, lire `documentation/journal_de_recherche.md` et `documentation/parcours.md`, dire en trois lignes où en est le projet, et reprendre à la carte en cours.
5. Faire une carte à la fois, dans l'ordre du parcours. À la fin d'une carte, s'arrêter et attendre la validation de l'auteur.

Ces règles s'appliquent à toutes les cartes (`cartes/NN_nom.md`) ; chaque carte n'y ajoute que ce qui lui est propre. Mise en place technique : `mise_en_place.md`.

## Où sont les choses

| Élément | Chemin |
| --- | --- |
| Règles communes | `CLAUDE.md` |
| Mise en place technique (clé Zotero, hôtes, PDF) | `mise_en_place.md` |
| Cartes d'instructions, une par étape | `cartes/NN_nom.md` ; le numéro est celui de la section que la carte remplit dans le document du projet |
| Fiches et principes de méthode | `fiches/fiche_NN.md`, `fiches/principes.md`, `fiches/principes_analyse.md` |
| Trousse d'outils, langue de la recherche, gabarit du mémoire | `fiches/outils.md`, `fiches/langue_de_la_recherche.md`, `fiches/gabarit_fesp.md` |
| Document du projet, avec son journal des décisions | `documentation/projet_de_recherche.md` |
| Journal de recherche | `documentation/journal_de_recherche.md` |
| Kanban (statut, échéance, validation) | Notion, et rien d'autre |
| Ordres de cartes proposés | `parcours/` |
| Ordre retenu pour l'article | `documentation/parcours.md` |
| Schéma du Kanban | `kanban/` |
| Fichiers de départ | `gabarits/` |
| Références des sources citées par les cartes et les fiches | `references.bib` |

## Qui fait quoi (modèles)

| Modèle | Pour quoi |
| --- | --- |
| Haiku ou Sonnet | Recherche simple : repérer, extraire, mettre en forme, tâches répétitives |
| Sonnet | Tâches générales : conduire une carte, rédiger un gabarit, relever des citations |
| Opus | Tâches complexes : raisonnement de méthode, cas ambigus |
| Fable, ou le modèle le plus avancé disponible | Concevoir, donner les instructions aux autres, réviser avant validation |

On va du modèle le plus simple au plus avancé : ne monter d'un cran que si la tâche le demande. Chaque carte dit quel modèle fait quoi.

## Déroulement

1. Au début d'un projet : suivre `cartes/00_demarrage.md`. On y prend la décision sur l'usage de l'IA (section « Décision de départ sur l'usage de l'IA », plus bas), inscrite au journal de recherche, et on y fixe le parcours.
2. Une carte à la fois, dans l'ordre de `documentation/parcours.md`.
3. À l'ouverture d'une carte : lire le journal de recherche, passer la carte à « En cours », lire ses instructions, lire dans le document cible ce qui existe déjà.
4. À la fin : écrire le livrable à l'endroit indiqué, ajouter une entrée au journal de recherche, passer la carte à « En attente de validation », résumer en cinq lignes au plus, puis s'arrêter.
5. Ne jamais passer à la carte suivante avant que l'auteur écrive « validé ». La carte passe alors à « Terminé ».
6. Sur une carte « Validation requise », la décision appartient à l'auteur ou à sa direction : l'agent prépare, il ne tranche pas.

## Rôles

- L'auteur pense et décide. L'agent structure, questionne, critique et vérifie ; il peut aussi rédiger, sous la supervision de l'auteur, aux conditions ci-dessous.
- **Rédaction par l'agent**. Elle ne s'applique que si la décision de départ sur l'usage de l'IA, inscrite au journal de recherche, permet à l'agent de rédiger :
  1. **Dans le style de l'auteur.** L'agent demande à l'auteur s'il a un skill de style, et l'ajoute si c'est le cas ; sinon, il écrit simplement. Il utilise `fiches/langue_de_la_recherche.md`.
  2. **À partir des notes et des sources seulement.** Les sections validées de `documentation/projet_de_recherche.md`, les notes Zotero et les textes lus. Chaque affirmation renvoie à sa note ou à sa source. Rien ne vient de la mémoire de l'agent ; un trou reste marqué « à écrire » ou devient une question à l'auteur.
  3. **Paragraphe par paragraphe.** L'agent propose un paragraphe, indique sur quelles notes et sources il repose, puis s'arrête. L'auteur l'accepte, le corrige ou le refuse avant le paragraphe suivant.
  4. **Les décisions restent à l'auteur** : la question, les hypothèses, les définitions, les choix de méthode et ce que le texte affirme.
  5. **Tout est consigné.** Chaque paragraphe rédigé par l'agent est noté au journal de recherche, avec ce que l'auteur y a changé : c'est la matière de la déclaration d'IA.
- Une question à la fois quand l'agent interroge l'auteur.

## Sources

- Chaque méthode et chaque choix cite sa source : la fiche du dossier `fiches/`, et la référence d'origine avec la page.
- Un choix sans source est marqué « choix à confirmer » ou « à sourcer ». Il n'est jamais présenté comme une règle.
- L'agent n'invente ni référence, ni chiffre, ni citation. Ce qui vient de sa mémoire porte la mention « à vérifier ».
- Zotero est le seul lieu des références et des notes de lecture.
- **Hiérarchie des sources**. Font autorité, dans cet ordre : les textes fondateurs sur le devis de recherche et les manuels de méthode relevés dans `fiches/` ; les pages de l'Université Laval (FESP, Bibliothèque, comités d'éthique) ; le livre d'outils du CLESSN (`fiches/outils.md`).

## Où écrire

- Chaque carte nomme un fichier et une section. L'agent n'écrit que là. Dans Notion, il ne touche qu'au Kanban : le statut de la carte en cours, et une échéance ou une carte rouverte quand une carte du workflow le demande ou que l'auteur le demande (`kanban/schema.md`).
- Toute décision de méthode est reportée au journal des décisions de `documentation/projet_de_recherche.md` : date, décision, raison, source.

## Journal de recherche

Chaque projet a un fichier `documentation/journal_de_recherche.md`. Il a deux rôles :

1. **Reprendre le travail.** Une autre conversation Claude, ou une autre personne, doit pouvoir continuer à partir du journal seul.
2. **Fournir la déclaration d'IA.** Le journal contient ce qu'il faut pour écrire la déclaration exigée par la FESP dans l'avant-propos, et celle que demandent les revues.

Règles pour l'agent :

- **Au début de chaque conversation** : lire la section « État du projet » et les trois dernières entrées avant toute autre action.
- **À la fin de chaque carte, et avant de quitter une conversation** : ajouter une entrée, puis mettre à jour « État du projet ». Une entrée ne se modifie plus ensuite ; une erreur se corrige par une nouvelle entrée.
- **Chaque entrée dit** : la date ; la carte ; qui a fait quoi (auteur, agent, modèle) ; l'outil et son mode d'accès ; ce qui a été fait ; ce que l'IA a produit et ce que l'auteur a écrit lui-même ; la vérification appliquée et par qui ; ce qui n'a pas pu être reproduit ; les fichiers et sections touchés ; la prochaine action.
- **Ne rien embellir** : une étape sautée, un outil qui a échoué ou une vérification non faite s'écrivent tels quels.
- **Aucun secret** : ni clé, ni mot de passe, ni donnée personnelle de participants.
- Le journal des décisions de `documentation/projet_de_recherche.md` garde les décisions de méthode ; le journal de recherche y renvoie sans les recopier.

Sources de ces règles. Bibliothèque de l'Université Laval, page « Utiliser l'IA dans un projet de synthèse de la connaissance » (contenu daté d'avril 2025, téléchargée le 28 décembre 2026). La page vise les synthèses de la connaissance ; le workflow l'étend à tout le projet (extension du workflow).

> « Prévoyez la manière dont l'utilisation de l'IA sera reconnue et documentée dans votre recherche ou votre publication. »

> « Fournissez une description détaillée des étapes effectuées avec l’outil d’IA pour permettre une vérification aussi rigoureuse que possible et assurer la transparence de votre démarche. »

> « Si la reproductibilité de votre travail est compromise, mentionnez-le explicitement dans votre article. »

> « Indiquez comment l’outil a été obtenu, en précisant s’il s’agit: d’une ressource en libre accès; d’un outil accessible gratuitement; ou d'un outil nécessitant un abonnement ou un paiement. »

> « Quel niveau de vérification avez-vous effectué sur les données générées par l'outil d'IA utilisé? »

> « Avant d'intégrer l'IA à votre projet de recherche, vérifiez les politiques d'utilisation de l'IA des revues ciblées pour la publication ou contactez directement les éditeurs pour obtenir des précisions. »

FESP, page « Contenu des sections », « Avant-propos » (téléchargée le 28 décembre 2026) :

> « À compter du 12 janvier 2026, il est obligatoire que l'avant-propos de votre mémoire ou de votre thèse comporte une déclaration sur l'utilisation de l'intelligence artificielle (IA) générative. »

Le double rôle, la forme des entrées et la règle « une entrée ne se modifie plus » sont sans source.

### Fichier : gabarit `journal_de_recherche.md`

```markdown
# Journal de recherche : [titre de travail]

## État du projet (mis à jour à chaque entrée)
- Carte en cours :
- Dernière carte validée, et date :
- Prochaine action :
- En attente de (auteur, direction, accès, autre) :
- Où sont les choses : documentation/projet_de_recherche.md ; collection Zotero ; dossier des données et des PDF ; dépôt
- Outils d'IA utilisés jusqu'ici (nom, version ou modèle, mode d'accès) :

## Décision sur l'usage de l'IA (prise au début du projet)
Article pour un mémoire ou une thèse (oui / non) :
Direction de recherche :            Coauteurs :
Règles expliquées à l'auteur par l'agent le (FESP si mémoire ; revue visée) :
Décision prise le :            Par (direction, équipe) :
| Usage | Permis / permis sous condition / exclu | Conditions |
| --- | --- | --- |
| Recherche documentaire | | |
| Fiches de lecture à partir des PDF | | |
| Code R | | |
| Rédaction de paragraphes à partir des notes de l'auteur | | |
| Révision de la langue | | |
| Tenue du journal | | |
Décisions ultérieures (date, usage, décision, par qui) :

## Entrées (la plus récente en haut)

### AAAA-MM-JJ, carte « ... »
- Qui : auteur ; agent (modèle) ; sous-agents (modèles)
- Outils et mode d'accès (libre, gratuit, abonnement, accès universitaire) :
- Ce qui a été fait :
- Produit par l'IA :
- Écrit ou décidé par l'auteur :
- Vérification (quoi, comment, par qui, sur combien d'éléments) :
- Non reproductible ou non vérifié :
- Fichiers et sections touchés :
- Décisions (renvoi au journal des décisions) :
- Prochaine action :

## Pour la déclaration d'IA (tenu à jour, tiré des entrées)
| Étape du projet | Outil et modèle | Mode d'accès | Usage | Vérification par l'auteur |
| --- | --- | --- | --- | --- |

Politique d'IA de la revue visée (lien, date de consultation) :
Exigence du programme ou de la FESP (lien, date de consultation) :
```

## IA générative : ce que demande l'Université Laval

Sources : FESP, page « Utilisation responsable de l'IA générative dans les mémoires et les thèses », « Trousse pour une utilisation responsable de l'IA générative dans les mémoires et les thèses » (15 pages), consignes de déclaration et modèle de journal de bord, téléchargés le 29 décembre 2026. Ces textes visent le mémoire et la thèse ; pour un article qui n'en fait pas partie, ils renvoient aux règles des revues.

**Ce qui est obligatoire**

1. L'accord de la direction de recherche :

> « Vous devez obtenir son approbation quant au recours aux outils d’IA générative et vous assurer d’une compréhension commune de leur utilisation. » (FESP, page sur l'IA générative, « Discuter en continu avec votre direction de recherche »)

> « Toute nouvelle décision sur l’utilisation des outils d’IA générative doit impérativement être prise en concertation avec votre direction de recherche. » (Trousse)

2. La déclaration dans l'avant-propos, même si aucun outil n'a été utilisé :

> « À compter de la session d’hiver 2026, le mémoire ou la thèse comporte obligatoirement un avant-propos dans lequel vous devez effectuer une déclaration générale de votre utilisation d’outils d’intelligence artificielle (IA) générative lors de la préparation et de la rédaction de votre travail de recherche. Si vous n’avez utilisé aucun outil, vous devez également le déclarer. L’absence de cette déclaration retardera le dépôt initial de votre mémoire ou de votre thèse. » (FESP, page sur l'IA générative)

3. Les guillemets autour d'un texte généré qui est repris :

> « Pour votre propre protection, afin d’éviter toute dénonciation pour plagiat, vous devez encadrer par des guillemets les réponses générées par une IA, puisque celles-ci pourraient inclure des extraits d’œuvres d’une tierce personne. » (Trousse, p. 11)

4. Un usage non autorisé expose à une sanction :

> « Finalement, prenez note que l’utilisation d’un outil d’IA doit avoir été autorisée et respectez les modalités mises en place avec votre direction de recherche, le cas échéant. À défaut, cela pourrait être considéré comme une aide non autorisée, ce qui constitue également une infraction en vertu du Règlement disciplinaire (article 34). » (FESP, page sur l'IA générative, question 7)

**Ce qui est recommandé** (« pratiques suggérées » de la Trousse)

> « Déterminez clairement les tâches pour lesquelles l’IA générative peut être utilisée (p. ex. aide à la recherche documentaire, traduction et résumé d’un article avant d’en faire une lecture approfondie, révision linguistique) et celles où elle ne doit pas remplacer l’effort intellectuel (p. ex. analyse critique, construction d’argumentation). »

> « Rédigez d’abord vos idées avant de solliciter ces outils pour la révision linguistique. La rédaction stimule votre engagement dans la réflexion sur le contenu et vous permet de développer votre propre style et votre pensée critique. N’utilisez pas l’IA générative pour rédiger intégralement des sections de votre travail. »

> « Si vous utilisez d’autres outils d’IA générative que Copilot, dont la licence institutionnelle permet une protection des données des utilisateurs, assurez-vous de ne soumettre que des contenus libres de droits, en libre accès ou dont vous détenez les droits. »

Le journal de bord est encouragé, personnel, sans obligation de le partager, et il ne sert pas à l'évaluation. Copilot, sous les identifiants de l'université, est le seul outil que la Trousse désigne comme protégé.

**Décision de départ sur l'usage de l'IA**

L'usage de l'IA ne se décide ni par l'agent ni carte par carte : il se décide au début du projet, selon la direction de recherche et avec l'équipe (coauteurs, s'il y en a), puis il s'inscrit au journal de recherche. Déroulement :

1. **Situer le projet.** L'agent demande si l'article fera partie d'un mémoire ou d'une thèse, qui dirige, et s'il y a des coauteurs.
2. **Si c'est un article pour un mémoire ou une thèse, expliquer les règles.** L'agent présente à l'auteur, clairement et avec leurs citations, ce que la FESP exige (accord de la direction, déclaration dans l'avant-propos, guillemets autour d'un texte généré repris) et ce qu'elle recommande (rédiger d'abord soi-même, ne pas faire rédiger intégralement des sections, prudence avec les contenus sous droits hors de l'outil protégé de l'université). Il distingue ce qui est obligatoire de ce qui est recommandé, et dit ce que les textes laissent ouvert. Si ce n'est pas un article de mémoire, il rappelle que les règles de la revue visée s'appliquent et restent à lire.
3. **Préparer la liste des usages à décider.** Recherche documentaire ; fiches de lecture à partir des PDF ; code R ; rédaction de paragraphes à partir des notes de l'auteur ; révision de la langue ; tenue du journal. Pour chacun : ce que le workflow prévoit, et ce que les règles en disent.
4. **Laisser décider.** L'auteur porte la liste à sa direction, et à ses coauteurs s'il y en a. La décision est la leur. L'agent ne recommande pas un usage contre l'avis de la direction et ne présume pas de sa réponse.
5. **Inscrire la décision au journal de recherche.** La date ; qui a décidé ; pour chaque usage : permis, permis sous condition, ou exclu ; les conditions (par exemple : accord écrit, trace par paragraphe, déclaration).
6. **Appliquer la décision dans toutes les cartes.** Quand une carte dit « l'auteur écrit, ou demande à l'agent de rédiger », ou fait lire un PDF à l'agent, c'est sous réserve de cette décision. Un usage qui n'y figure pas ne se fait pas : il se décide d'abord, de la même façon, et la nouvelle décision s'ajoute au journal.

**Ce que cela change par ailleurs pour le workflow**

- **Trace.** Quel que soit l'usage décidé, chaque paragraphe rédigé par l'agent et chaque fiche faite par l'agent sont tracés au journal, pour pouvoir être déclarés.
- **Rédaction par l'agent.** Elle dépend de la décision de départ. L'agent rappelle, au moment de cette décision, que la pratique suggérée par la Trousse est de rédiger d'abord soi-même et de ne pas faire rédiger intégralement des sections.
- **PDF lus par l'agent.** Claude n'est pas l'outil que la Trousse désigne comme protégé. Faire lire à l'agent des PDF sous droits s'écarte de la pratique suggérée ; cet usage fait partie de la liste à décider au départ.
- **Journal de recherche.** Ajouter aux entrées les rubriques du modèle de la FESP, que l'auteur remplit lui-même : outils utilisés et comment ; pourquoi, et avec quels avantages ; risques et moyens de les atténuer ; autres réflexions.
- **Déclaration.** Elle est générale, placée dans l'avant-propos, et ne remplace pas la mention ponctuelle d'un texte généré dans le corps du texte. Les consignes de la FESP donnent des exemples.

## Données et PDF

- Les PDF des textes vivent dans Zotero et dans un dossier de l'auteur, hors du dépôt Git. Les données non sensibles vont dans `data/` ; les données sensibles restent sur un espace approuvé par l'université, hors du dépôt et hors de tout service infonuagique personnel (`cartes/23_ethique_donnees.md`). Rien de cela ne va dans Notion.
- Zotero garde les notices et les notes ; le journal dit où est le dossier.
- Quand un agent lit un PDF, son texte est transmis au modèle pour être traité. L'agent ne dépose aucun PDF dans un autre outil d'IA. La Bibliothèque note à ce sujet :

> « Cependant, ils doivent avoir accès au texte intégral du document, ce qui peut soulever des enjeux liés au droit d’auteur, notamment si l’outil conserve ou réutilise le contenu pour entraîner ses algorithmes. »

## Outils

- Les outils sont ceux du livre d'outils du CLESSN (`fiches/outils.md`) : Notion pour le Kanban, Zotero pour les références, R dans Positron pour l'analyse, ggplot2 pour les figures, Quarto pour la rédaction, Git et GitHub pour les versions.
- Tout autre outil se justifie par écrit dans la carte.
- Paquets R : le gros des paquets vient des sources de la documentation (le livre d'Arel-Bundock, `marginaleffects`, R for Data Science et le tidyverse, R Graphics Cookbook et `ggplot2`, Text Mining with R et `tidytext`) ou de R de base. Un paquet hors de ces sources reste une exception : la carte le nomme, dit pourquoi, et le marque « hors sources ».

## Langue

- En français. Les formules, requêtes et citations en anglais restent telles quelles.

## Forme d'une carte

Chaque carte suit le même plan : but ; ce qu'il faut avoir avant ; où ça va ; outils et justification ; qui fait quoi ; instructions pour l'agent ; ce que l'agent ne fait pas ; fichiers du dépôt à consulter ; références et citations ; gabarits. Voir `CONTRIBUTING.md`.

Référence du livre d'outils : Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). 2026. *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
