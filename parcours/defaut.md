# Parcours par défaut

Un parcours est une liste ordonnée de cartes. Celui-ci convient à un article dont rien n'existe encore : ni devis, ni données, ni engagement envers un congrès. L'ordre se décide à `cartes/00_demarrage.md` et s'écrit dans `documentation/parcours.md`.

## Ordre

| Phase | Cartes, dans l'ordre |
| --- | --- |
| 00 Démarrage | 00 |
| 01 Sujet et question | 01, 02, 03, 04 |
| 02 Devis | 05, 06, 07, 08, 09, 10, 11, 12, 13, 14 |
| 03 Revue de littérature | 15, 16, 17, 18, 19, 20 |
| 04 Méthode | 21, 22, 23 |
| 05 Données | 24, 25, 26, 27 |
| 06 Analyse | 28, 29, 30, 31 |
| 07 Rédaction | 32, 33, 34, 35, 36 |
| 08 Révision | 37, 38, 39 |
| 09 Soumission | 40, 41 |
| 10 Présentation | 42, 43, 44 |

La liste complète, avec le livrable et le critère « terminé » de chaque carte, est dans `kanban/cartes.csv`.

## Ce qui ne se déplace pas

Quel que soit le parcours, cinq règles tiennent. L'agent les vérifie au démarrage et à chaque changement de parcours.

1. **La décision de départ sur l'usage de l'IA précède tout** (`CLAUDE.md`).
2. **L'éthique (23) précède toute collecte et tout accès à des données sur des personnes.** Dans le parcours par défaut, elle vient avant la collecte (25) ; si des données existent déjà, elle remonte (voir `donnees_existantes.md`).
3. **Le plan d'analyse (22) précède l'estimation (28).** Ce qui n'était pas au plan est exploratoire.
4. **La relecture de fond (37) précède la soumission (40).**
5. **L'accord de tous les auteurs (39) précède la soumission (40).**

## Cartes qui peuvent être sans objet

- **09 (graphe causal) et 10 (stratégie d'identification)** : seulement si le but de l'article est d'expliquer. Sinon, elles sont inscrites « sans objet », avec la raison.
- **04, 14 et 39** : sans direction ni coauteur, la validation se fait par un lecteur que l'auteur choisit ; la carte reste, adaptée.
- **42 à 44** : si aucune présentation n'est prévue.
- **41** : elle ne s'ouvre qu'à la réception d'une décision de la revue.

Une carte sans objet reste dans le parcours et dans le Kanban, avec son statut et sa raison. Elle n'est jamais simplement retirée.

## Cartes déjà faites

Un devis approuvé dans un séminaire, une revue de littérature écrite pour un autre travail, des données déjà préparées : la carte est inscrite « déjà fait », avec le document qui en tient lieu. L'agent reporte dans `documentation/projet_de_recherche.md` ce que ce document permet de remplir, avec sa provenance, et signale les sections qui restent vides : ce sont souvent celles dont une carte ultérieure aura besoin.

## Changer de parcours en route

Un changement s'écrit dans `documentation/parcours.md`, avec la date et la raison, et le Kanban est mis à jour dans le même geste. Les cinq règles ci-dessus sont revérifiées.
