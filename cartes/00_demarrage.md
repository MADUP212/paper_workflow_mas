---
ordre: 0
fichier: "cartes/00_demarrage.md"
phase: "00 Démarrage"
tache: "Démarrer le projet"
livrable: "Décision de départ sur l'usage de l'IA, parcours retenu, fichiers du projet créés, Kanban créé."
termine_quand: "L'auteur a validé le parcours et la décision de départ ; le Kanban existe, ou l'auteur a choisi de s'en passer."
validation_requise: true
couverture: "Partielle"
prealables: []
section_du_projet: 0
ressources: ["CLAUDE.md", "mise_en_place.md", "parcours/defaut.md", "kanban/schema.md", "fiches/gabarit_fesp.md"]
---

# 00. Démarrer le projet

Phase 00 « Démarrage ». Règles communes : `CLAUDE.md`. Carte précédente : aucune. Carte suivante : la première du parcours retenu, `cartes/01_probleme.md` par défaut.

## But

Mettre le projet en place avant la première carte : vérifier où l'on travaille, connaître le projet et l'équipe, prendre la décision de départ sur l'usage de l'IA, fixer l'ordre des cartes, créer les fichiers du projet et le Kanban.

## Ce qu'il faut avoir avant

- Une copie privée du dépôt du workflow, ouverte dans Claude Code, hors de tout dossier synchronisé (`README.md`).
- La mise en place technique faite, ou prévue (`mise_en_place.md`).
- Si un Kanban est voulu : Notion connecté, et une page où le créer.

## Où ça va

- `documentation/parcours.md` : l'ordre des cartes retenu pour cet article.
- `documentation/journal_de_recherche.md` : la décision de départ sur l'usage de l'IA, et la première entrée.
- `documentation/projet_de_recherche.md` : le document du projet, créé vide à partir du gabarit.
- Notion : la base Kanban, dans la page indiquée par l'auteur.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Git | Lire l'adresse du dépôt distant | Empêcher qu'un projet soit écrit dans le dépôt public du workflow |
| Notion | Créer la base Kanban : statut, échéance, responsable | Le livre d'outils retient le Kanban et Notion pour la gestion du projet (`fiches/outils.md`). Notion ne reçoit que la gestion, pas le contenu |
| Fichiers de `gabarits/` | Créer les fichiers de départ | Tout le contenu du projet vit dans des fichiers versionnés |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Créer les fichiers à partir des gabarits ; créer les cartes du Kanban à partir de `kanban/cartes.csv` (étapes 6 et 7) | Haiku |
| Conduire la carte, poser les questions, proposer le parcours, vérifier les préalables (étapes 1 à 5, 8) | Sonnet |
| Relire le parcours et la décision de départ avant validation | Fable |

L'auteur décide du parcours, des échéances et des responsables. La décision sur l'usage de l'IA se prend avec la direction et les coauteurs.

## Instructions pour l'agent

1. **Vérifier le dépôt.** Lire l'adresse du dépôt distant. Si elle pointe vers le dépôt public du workflow, s'arrêter et expliquer comment créer une copie privée (`README.md`). Vérifier que le dossier n'est pas dans un dossier synchronisé par un service infonuagique.
2. **Poser les questions de départ, une à la fois.**
   - Le projet : un titre de travail, et le sujet en une phrase ; la langue de l'article.
   - L'article entre-t-il dans un mémoire ou une thèse ? Si oui, lire `fiches/gabarit_fesp.md` et en expliquer les règles à l'auteur, avec leurs sources, avant d'aller plus loin.
   - L'équipe : y a-t-il une direction, des coauteurs, d'autres membres liés au projet ? Le rôle de chacun, et qui valide quoi.
   - Notion : dans quelle page créer le Kanban ? Un projet ou une autre page Notion est-il lié à ce Kanban ?
   - Le point de départ : qu'est-ce qui existe déjà ? Un sujet, un devis, des données recueillies (par qui, dans quel cadre), une proposition acceptée ou à soumettre à un congrès, un brouillon.
   - Les échéances : y a-t-il une date ferme (congrès, appel, dépôt) ? Une échéance souhaitée pour chaque phase ?
3. **Prendre la décision de départ sur l'usage de l'IA.** Suivre la section correspondante de `CLAUDE.md` : situer le projet, expliquer les règles qui s'appliquent, dresser la liste des usages à décider, faire décider usage par usage avec la direction et les coauteurs, inscrire la décision au journal de recherche. Tant qu'elle n'est pas inscrite, l'agent ne rédige rien et ne lit ni PDF ni données.
4. **Proposer un parcours.** D'après le point de départ, partir du fichier de `parcours/` qui convient : `defaut.md`, `donnees_existantes.md` ou `congres_dabord.md`. Les variantes se combinent. Pour chaque carte, l'auteur dit : à faire ; déjà fait, avec le document qui en tient lieu ; sans objet, avec la raison.
5. **Vérifier les préalables.** Chaque carte liste ses préalables dans son bloc de métadonnées. Une carte placée avant l'un de ses préalables est signalée : l'auteur dit comment le préalable est rempli, ou l'ordre est corrigé. Les cinq règles de `parcours/defaut.md` qui ne se déplacent pas sont vérifiées une à une.
6. **Créer les fichiers du projet.** À partir de `gabarits/` : `documentation/projet_de_recherche.md`, `documentation/journal_de_recherche.md`, `documentation/parcours.md`. Pour une carte « déjà faite », reporter dans le document du projet ce que le document fourni permet de remplir, avec sa provenance, et laisser vide le reste.
7. **Créer le Kanban.** Dans la page Notion indiquée, selon `kanban/schema.md` : une carte par ligne du parcours, dans l'ordre retenu, avec la phase, le livrable, le critère « terminé », la validation requise, le responsable et l'échéance. Les cartes sans objet y figurent avec ce statut. La carte Notion ne contient pas les instructions : elle donne le chemin du fichier `cartes/NN_nom.md`. Si une date ferme existe, proposer les échéances à rebours depuis cette date, et dire tout de suite si le calendrier ne tient pas.
8. **Résumer et s'arrêter.** Ce qui a été décidé, le parcours, la première carte, ce qui reste à mettre en place. Ajouter la première entrée au journal de recherche. Attendre la validation de l'auteur.

## Ce que l'agent ne fait pas

- Écrire un fichier de projet dans le dépôt public du workflow.
- Fixer une échéance ou un responsable à la place de l'auteur.
- Inviter quelqu'un dans Notion, ou lui écrire.
- Écarter une carte sans l'inscrire au parcours avec sa raison.
- Copier les instructions des cartes dans Notion.
- Commencer la première carte avant que le parcours et la décision de départ soient validés.

## Fichiers du dépôt à consulter

- `CLAUDE.md`, pour les règles communes et la décision de départ sur l'usage de l'IA.
- `parcours/`, pour les ordres proposés et les règles qui ne se déplacent pas.
- `kanban/schema.md` et `kanban/cartes.csv`, pour la base à créer.
- `fiches/gabarit_fesp.md`, si l'article entre dans un mémoire ou une thèse.
- `mise_en_place.md`, pour les accès techniques.

## Références et citations

Cette carte organise le travail ; elle ne s'appuie sur aucun texte de méthode. Les règles sur l'usage de l'IA et leurs sources sont dans `CLAUDE.md` ; celles sur le mémoire par articles, dans `fiches/gabarit_fesp.md` ; le choix du Kanban et de Notion, dans `fiches/outils.md`.

**Sans source dans la documentation (choix à confirmer)**

- Les questions de départ et leur ordre.
- L'idée de parcours, les trois parcours fournis et la vérification des préalables.
- La règle des deux dépôts, public pour le workflow et privé pour chaque article.

## Gabarit : `documentation/parcours.md`

```markdown
# Parcours de l'article

Titre de travail :
Parcours de départ (défaut / données existantes / congrès d'abord / combiné) :
Date ferme, s'il y en a une :
Fixé le :            Validé par l'auteur le :

## Équipe
| Personne | Rôle (auteur, direction, coauteur, autre) | Valide quoi |
| --- | --- | --- |

Kanban : page Notion, ou « aucun » :
Projet ou page Notion liée :
L'article entre dans un mémoire ou une thèse (oui / non) :

## Ordre des cartes
| Rang | Carte | État (à faire, déjà fait, sans objet) | Document qui en tient lieu, ou raison | Responsable | Échéance | Validée le |
| --- | --- | --- | --- | --- | --- | --- |

## Préalables vérifiés
| Carte déplacée | Préalable concerné | Comment il est rempli |
| --- | --- | --- |

- [ ] La décision sur l'usage de l'IA précède tout
- [ ] L'éthique (23) précède toute collecte et tout accès à des données sur des personnes
- [ ] Le plan d'analyse (22) précède l'estimation (28)
- [ ] La relecture de fond (37) précède la soumission (40)
- [ ] L'accord de tous les auteurs (39) précède la soumission (40)

## Changements au parcours
| Date | Changement | Raison |
| --- | --- | --- |
```
