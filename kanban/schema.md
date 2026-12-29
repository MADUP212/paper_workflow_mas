# Schéma du Kanban

Le Kanban sert à gérer le projet : où en est chaque carte, pour quand, et qui en répond. Il ne contient pas les instructions ; elles restent dans `cartes/`, où elles sont versionnées. L'agent crée la base une fois, à `cartes/00_demarrage.md`, dans la page Notion indiquée par l'auteur.

## La base

Nom : « Kanban : » suivi du titre de travail de l'article.

| Propriété | Type | Valeurs | Remplie à partir de |
| --- | --- | --- | --- |
| Tâche | Titre | | `tache`, dans le bloc de métadonnées de la carte |
| Ordre | Nombre | Rang dans le parcours retenu | `documentation/parcours.md` |
| Carte | Texte | `cartes/NN_nom.md` | `fichier` |
| Phase | Sélection | 00 Démarrage ; 01 Sujet et question ; 02 Devis ; 03 Revue de littérature ; 04 Méthode ; 05 Données ; 06 Analyse ; 07 Rédaction ; 08 Révision ; 09 Soumission ; 10 Présentation | `phase` |
| Statut | Sélection | À faire ; En cours ; En attente de validation ; Terminé ; Sans objet | « À faire » au départ ; « Terminé » ou « Sans objet » selon le parcours |
| Livrable | Texte | | `livrable` |
| Terminé quand | Texte | | `termine_quand` |
| Validation requise | Case à cocher | | `validation_requise` |
| Responsable | Personne, ou texte | | Réponses de l'auteur au démarrage |
| Échéance | Date | | Réponses de l'auteur au démarrage |
| Couverture | Sélection | Documentée ; Partielle | `couverture` |

`kanban/cartes.csv` réunit ces métadonnées pour les 45 cartes, dans l'ordre par défaut. Il est produit à partir des blocs de métadonnées ; après une modification d'une carte, il est régénéré.

## Les vues

| Vue | Type | Réglage |
| --- | --- | --- |
| Par statut | Tableau Kanban | Groupé par Statut, trié par Ordre |
| Par phase | Tableau Kanban | Groupé par Phase, trié par Ordre |
| Liste | Table | Triée par Ordre ; colonnes Tâche, Statut, Responsable, Échéance, Carte |
| Calendrier | Calendrier | Sur Échéance |
| En attente | Table | Filtre : Statut est « En attente de validation » |

## Ce que l'agent y fait

- **Au démarrage** : il crée la base, les vues, et une carte par ligne du parcours.
- **Au début d'une carte** : il passe son statut à « En cours ».
- **À la fin d'une carte** : il le passe à « En attente de validation », et s'arrête.
- **Quand l'auteur valide** : il le passe à « Terminé ».
- **Quand le parcours change** : il met à jour l'ordre, les statuts et les échéances dans le même geste que `documentation/parcours.md`.

## Ce que l'agent n'y fait pas

- Copier les instructions, le manuscrit, les données ou le journal de recherche dans Notion.
- Changer une échéance ou un responsable sans que l'auteur le demande.
- Inviter quelqu'un, partager la page ou changer ses droits d'accès.
- Supprimer une carte : une carte écartée passe à « Sans objet », avec sa raison dans `documentation/parcours.md`.
- Écrire dans Notion une clé, un mot de passe ou un renseignement sur une personne autre que son nom et son rôle dans le projet.

## Sans Notion

Le Kanban est facultatif. Sans lui, le tableau « Ordre des cartes » de `documentation/parcours.md` porte le statut, le responsable et l'échéance de chaque carte, et l'agent le tient à jour de la même façon.
