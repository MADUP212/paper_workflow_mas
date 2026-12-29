---
ordre: 17
fichier: "cartes/17_criteres_tri.md"
phase: "03 Revue de littérature"
tache: "Critères d'inclusion et d'exclusion, puis tri"
livrable: "Critères justifiés, suivi du tri par étape, collection Zotero triée."
termine_quand: "Les exclusions sont comptées à chaque étape et aucun critère n'a changé sans note au journal."
validation_requise: false
couverture: "Documentée"
prealables: [16]
section_du_projet: 17
ressources: ["documentation/registre_revue.md", "cartes/16_recherche_documentaire.md", "cartes/15_mise_en_place_revue.md"]
---

# 17. Critères d'inclusion et d'exclusion, puis tri

Phase 03 « Revue de littérature ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/16_recherche_documentaire.md`. Carte suivante : `cartes/18_lecture_notes.md`.

## But

Écrire les critères d'inclusion et d'exclusion avant de trier, puis trier les résultats en trois temps (titres, résumés, texte intégral), en comptant les exclusions à chaque étape et en gardant la raison de chacune.

## Ce qu'il faut avoir avant

- La section 16 « Protocole de recherche », validée, et le registre des recherches lancées, `documentation/registre_revue.md`.
- La collection Zotero `03_revue`, avec les exports importés et les textes complémentaires étiquetés.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 17 « Critères et tri » : les critères datés, le suivi du tri, l'accord mesuré.
- Le tableau de tri : `data/revue/tri.csv`, une ligne par texte.
- Zotero : une sous-collection `03_revue/retenus`.
- Le registre de la revue, `documentation/registre_revue.md`, pour tout changement de critère.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Zotero | Dédoublonnage par l'auteur ; lecture des titres et des résumés par l'agent (API) ; sous-collection des textes retenus | `CLAUDE.md`. L'agent ne modifie aucune notice : il ajoute seulement les textes retenus à la sous-collection (geste à tester) |
| Fichier `data/revue/tri.csv` | Décision, critère invoqué, raison, et qui a décidé, pour chaque texte | Garde le tri hors de Zotero, vérifiable et recomptable ; choix du workflow |
| Fichier `documentation/projet_de_recherche.md` | Critères et suivi | Document du projet, versionné dans le dépôt |
| Covidence | Aucun par défaut | Offert par la Bibliothèque pour les synthèses de la connaissance ; conçu pour une équipe. À envisager seulement si la revue devient une synthèse |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Proposer un classement sur les titres et les résumés (étape 5) | Haiku |
| Conduire la carte, écrire les critères avec l'auteur, tenir le suivi, lire le texte intégral (étapes 1 à 4, 6 à 11) | Sonnet |
| Examiner les cas limites que l'auteur lui soumet | Opus |
| Relire les critères avant qu'ils soient figés | Fable |

L'auteur décide de chaque inclusion et de chaque exclusion. L'agent propose.

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, `documentation/registre_revue.md` et la section 16. Si la recherche n'a pas été lancée, s'arrêter et le dire.
2. **Faire écrire les critères, avant tout tri.** Une ligne par critère : type de publication, années, type d'étude et méthode, sujets, population ou objet, région, langue. Pour chacun : ce qui est inclus, ce qui est exclu, et la justification, qui dit en quoi le critère sert la question (section 3), les concepts (section 8) ou l'univers des cas (section 11).
3. **Tester les critères, puis les figer.** Les appliquer à une vingtaine de textes, dont les cinq articles de départ. Les cinq doivent passer ; sinon, corriger le critère ou expliquer l'exception. Faire relire, puis dater les critères.
4. **Faire retirer les doublons par l'auteur**, dans Zotero. Noter le nombre retiré. Aucun outil ne les retire tous : en signaler d'autres s'ils apparaissent pendant le tri.
5. **Trier sur les titres, puis sur les résumés.**
   - L'auteur trie d'abord seul une cinquantaine de textes. L'agent classe les mêmes sans voir ses décisions. Comparer, noter le taux d'accord et discuter chaque désaccord : c'est souvent un critère mal écrit.
   - Ensuite, l'agent propose pour chaque texte : inclure, exclure ou incertain, avec le critère invoqué. Un texte incertain passe à l'étape suivante.
   - L'auteur décide. Il parcourt au moins toutes les exclusions proposées.
6. **Trier sur le texte intégral.** Il faut le PDF ; sinon, la décision est « PDF introuvable », et le texte reste compté à part. Lire la section qui permet de décider. Toute exclusion porte sa raison, choisie dans la liste des critères.
7. **Vérifier les rétractations.** Pour les textes retenus, chercher s'il y a un avis de rétractation ou de correction. Le noter ; l'auteur décide.
8. **Compter à chaque étape.** Résultats, doublons, titres, résumés, texte intégral, retenus : textes retirés, textes restants, motifs. Compter à part les textes venus des bases et les textes complémentaires.
9. **Si un critère change en cours de route.** L'écrire dans `documentation/registre_revue.md` avec la date et la raison, puis retrier les textes déjà décidés que le changement touche.
10. **Ranger les textes retenus.** Les ajouter à la sous-collection `03_revue/retenus`. Vérifier que les cinq articles de départ y sont, ou expliquer leur absence.
11. **Écrire et s'arrêter.** Reporter dans la section 17. L'entrée à `documentation/journal_de_recherche.md` dit ce que l'agent a classé, le taux d'accord mesuré et ce que l'auteur a vérifié. Passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Exclure un texte de lui-même : il propose, l'auteur décide.
- Décrire ce tri comme un « double tri » ou un tri « par deux évaluateurs ».
- Décider sur le texte intégral sans avoir lu le PDF.
- Arrêter le tri avant la fin parce que les textes restants semblent peu pertinents.
- Modifier ou supprimer une notice Zotero.

## Fichiers du dépôt à consulter

- `cartes/16_recherche_documentaire.md`, pour le protocole de recherche.
- `cartes/15_mise_en_place_revue.md`, pour la mise en place de la revue et les règles qui l'encadrent.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Bibliothèque de l'Université Laval, pages « Synthèses de la connaissance », « Utiliser l'IA dans un projet de synthèse de la connaissance » et « Utiliser Covidence », téléchargées le 28 décembre 2026. Ces pages visent les synthèses de la connaissance ; elles sont appliquées ici à une revue narrative à recherche documentée, et c'est signalé à chaque fois.

**Étape 2, des critères écrits d'avance**

Définir les critères d'inclusion et d'exclusion (type de publication, années, population, région, méthode, comparaison) ; cadres PICO et SPIDER (pratique retenue, sans source citée).

La Bibliothèque décrit ainsi ce qui manque d'habitude à une revue narrative, et ce qu'une synthèse exige :

> « l'absence de critères de sélection des études explicitement définis à l'avance et rapportés dans le manuscrit de façon transparente. »

> « des critères d'inclusion et d'exclusion des études prédéfinis, »

Cette carte emprunte donc à la synthèse une de ses exigences, sans en faire une (extension du workflow).

**Étape 4, les doublons**

> « Aucun outil n’est efficace à 100% pour retirer les doublons. Covidence réussit toutefois à en retirer la majorité, et ce, sans faire de faux positifs, contrairement à EndNote ou Zotero. »

**Étape 5, la place de l'agent dans le tri**

Selon la Bibliothèque, Cochrane :

> « n'encourage pas l'utilisation de l'IA pour trier les résultats de manière automatique sans intervention humaine, et ne recommande pas d'arrêter le tri avant la fin du processus. »

Trier en trois étapes, compter les exclusions à chaque étape (pratique retenue, sans source citée).

Dans Covidence, deux votes sont un réglage par défaut du logiciel, et les votants sont des personnes :

> « Par défaut, deux personnes doivent voter pour qu’une référence passe à l’étape suivante dans le projet. Cependant, il est possible de paramétrer le projet pour que seul le vote d’une personne soit nécessaire. »

D'où la règle : l'auteur plus un agent ne font pas un « double tri ».

**Étape 6, la raison de chaque exclusion**

> « Si vous choisissez d’exclure une référence, vous devez indiquer la raison de l’exclusion à partir du menu déroulant qui s’affiche. »

C'est une règle du logiciel Covidence ; le workflow la reprend comme règle de la carte (extension du workflow).

**Étape 7, les rétractations**

Parmi les tâches des bibliothécaires dans une synthèse :

> « Fournir la liste des articles rétractés présents dans les références à examiner au 2e tri »

**Étape 8, rendre compte du tri**

> « Les organigrammes PRISMA permettent de documenter de façon transparente le processus de sélection des études, depuis les résultats obtenus lors de la recherche documentaire jusqu'aux études incluses dans la synthèse. »

PRISMA vise les synthèses. Pour une revue narrative, le tableau de suivi de la section 17 suffit ; un organigramme reste possible si la revue visée le demande.

**Sans source dans la documentation (choix à confirmer)**

- Le test des critères sur une vingtaine de textes, puis leur date (étape 3).
- La mesure de l'accord sur une cinquantaine de textes (étape 5) : les nombres sont un choix du workflow.
- La catégorie « PDF introuvable ».
- Le fichier `data/revue/tri.csv` et la sous-collection `03_revue/retenus`.
- La façon de chercher une rétractation : aucun outil n'est nommé ni testé.

**Références complètes**

- Bibliothèque de l'Université Laval. « Synthèses de la connaissance », « Utiliser l'IA dans un projet de synthèse de la connaissance », « Utiliser Covidence » et ses sous-pages. [https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance)

## Gabarit : section 17 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 16.

```markdown
## 17. Critères et tri

### Critères (figés le : AAAA-MM-JJ, relus par : ...)
| Critère | Inclusion | Exclusion | Justification (en quoi il sert la question) |
| --- | --- | --- | --- |
| Type de publication | | | |
| Années | | | |
| Type d'étude et méthode | | | |
| Sujets | | | |
| Population ou objet | | | |
| Région | | | |
| Langue | | | |

Test sur une vingtaine de textes : articles de départ qui passent, sur 5 :
Changements après la date (date, changement, raison, textes retriés) :

### Accord entre l'auteur et l'agent (échantillon)
Textes comparés :        Décisions identiques :        Taux d'accord :
Désaccords, et ce qu'ils ont changé aux critères :

### Suivi du tri
| Étape | Retirés (bases) | Restants (bases) | Retirés (complémentaires) | Restants (complémentaires) | Motifs |
| --- | --- | --- | --- | --- | --- |
| Résultats de la recherche | s. o. | | s. o. | | |
| Doublons | | | | | |
| Titres | | | | | |
| Résumés | | | | | |
| Texte intégral | | | | | |
| PDF introuvable | | | | | |
| Total retenu | s. o. | | s. o. | | |

Rétractations ou corrections repérées, et décision :
Articles de départ dans les retenus, sur 5 (absences expliquées) :

### Colonnes de data/revue/tri.csv
cle_zotero ; titre ; source (base ou complémentaire) ; etape ; proposition_agent ; critere ; decision_auteur ; raison ; date
```
