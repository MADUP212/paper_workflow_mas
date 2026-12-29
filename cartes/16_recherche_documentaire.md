---
ordre: 16
fichier: "cartes/16_recherche_documentaire.md"
phase: "03 Revue de littérature"
tache: "Mots-clés, chaîne de recherche et bases"
livrable: "Tableau de mots-clés, une chaîne par base, registre de la revue."
termine_quand: "La chaîne retrouve les cinq articles de départ et la recherche peut être refaite à partir du registre."
validation_requise: false
couverture: "Documentée"
prealables: [3, 8, 15]
section_du_projet: 16
ressources: ["cartes/15_mise_en_place_revue.md", "documentation/registre_revue.md", "fiches/outils.md"]
---

# 16. Mots-clés, chaîne de recherche et bases

Phase 03 « Revue de littérature ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/15_mise_en_place_revue.md`. Carte suivante : `cartes/17_criteres_tri.md`.

## But

Écrire un protocole de recherche que quelqu'un d'autre pourrait refaire : les mots-clés, une chaîne par base, les bases et les filtres, puis lancer la recherche et en garder le registre.

## Ce qu'il faut avoir avant

- La section 15 « Mise en place de la revue », validée : fiche de projet, collection `03_revue`, cinq articles de départ, accès vérifiés.
- Les sections 3 (question) et 8 (concepts) de `documentation/projet_de_recherche.md`.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 16 « Protocole de recherche » : mots-clés, bases, chaînes, protocole daté.
- Le registre de la revue, `documentation/registre_revue.md` : une ligne par recherche lancée.
- Les exports des bases : `data/revue/exports/`, un fichier par base et par date.
- Zotero, collection `03_revue`.

## Outils et justification

| Outil | Qui | Usage ici | Justification |
| --- | --- | --- | --- |
| Web of Science ou Scopus ; une base de science politique ; Érudit | L'auteur | Recherche principale, celle qui est décrite dans l'article | Bases listées à l'étape 4 ; au moins une généraliste et une spécialisée (pratique retenue, sans source citée). L'agent n'y a pas accès |
| OpenAlex (API) | L'agent | Recherches complémentaires : par mots-clés, et à partir des références des articles de départ | La recherche par mots-clés et le suivi des références sont à tester au premier usage |
| Consensus | L'auteur, ou l'agent si un connecteur est installé | Recherches complémentaires en langage naturel ; repérer les controverses | Cité dans le livre d'outils ; nommé par la Bibliothèque parmi les assistants de recherche. À tester avant usage par l'agent |
| Zotero (API) | L'agent | Relever les mots-clés des textes de départ ; verser les textes complémentaires | `CLAUDE.md` |
| Google Scholar | L'auteur | Complément seulement | Recherche non reproductible |
| Consultation à la Bibliothèque | L'auteur | Faire réviser la stratégie de recherche | Service de la Bibliothèque de l'Université Laval ; à confirmer pour une revue narrative |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Relever les termes dans les titres, résumés et mots-clés des textes de départ ; recherches complémentaires (étapes 3 et 10) | Haiku |
| Conduire la carte, construire les chaînes, tenir le registre (étapes 1, 2, 4 à 9, 11 et 12) | Sonnet |
| Relire le protocole avant le lancement | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, la fiche de projet (section 15 de `documentation/projet_de_recherche.md`) et, s'il existe, `documentation/registre_revue.md`. Si la section 15 n'est pas validée, s'arrêter et le dire.
2. **Découper la question en blocs.** Deux à quatre blocs de concepts, tirés de la question (section 3) et des définitions (section 8) : par exemple la cause, l'effet, la population ou le contexte.
3. **Dresser le tableau de mots-clés.** Cinq à dix mots-clés en tout. Pour chacun : synonymes, acronymes, variantes, expression exacte, en anglais et en français. Les puiser dans les titres, résumés et mots-clés des cinq articles de départ et des textes de `02_cadrage`, pas dans la mémoire de l'agent. L'auteur demande des termes à deux ou trois collègues. Noter les termes écartés et pourquoi.
4. **Faire choisir les bases.** Au moins une généraliste, une spécialisée en science politique, et Érudit si la littérature francophone compte. Écrire pourquoi chacune. Pour la science politique :
   - généralistes : Web of Science, Scopus ;
   - spécialisées : Worldwide Political Science Abstracts, Political Science Complete ;
   - francophone : Érudit ;
   - Google Scholar : en complément seulement, jamais comme base principale.
5. **Construire la chaîne modèle.** OR entre les synonymes d'un bloc, AND entre les blocs, parenthèses autour de chaque bloc, guillemets droits pour une expression exacte. NOT sert à exclure un terme.
6. **Adapter la chaîne à chaque base.** La troncature, les jokers et les champs changent d'une base à l'autre. L'agent propose une version par base et marque chaque point de syntaxe « à vérifier dans l'aide de la base » ; l'auteur vérifie. Pour Web of Science, à vérifier dans l'aide de la base :
   - `*` : zéro caractère ou plus (`democra*` trouve democracy et democratic) ;
   - `?` : exactement un caractère (`wom?n` trouve woman et women) ;
   - `$` : zéro ou un caractère (`colo$r` trouve color et colour).
7. **Fixer le protocole avant de lancer.** Bases, chaînes, filtres (années, langue, type de publication), date. Faire relire. À partir de là, tout changement s'écrit au registre avec sa raison.
8. **Faire lancer la recherche par l'auteur.** Pour chaque base, noter dans `documentation/registre_revue.md` (créé à `cartes/15_mise_en_place_revue.md`, qui en donne le gabarit) : date, base, chaîne exacte, filtres, nombre de résultats. Exporter les résultats dans `data/revue/exports/`, le nom du fichier portant la base et la date.
9. **Tester et corriger.** Les cinq articles de départ sont-ils retrouvés ? Sinon, chercher quel terme manque, corriger et relancer. Trop peu de résultats : chercher les termes un à un, remplacer un AND par un OR, retirer un NOT ou une partie de la chaîne. Chaque version de la chaîne reste au registre.
10. **Faire les recherches complémentaires.** À partir des articles de départ : leurs références, et les textes qui les citent (recherche « boule de neige »). Puis une recherche par mots-clés dans OpenAlex, et dans Consensus. Chaque texte ainsi trouvé porte l'étiquette « complémentaire », avec la requête et la date. Ces recherches ne remplacent pas la recherche dans les bases et ne s'y additionnent pas sans être distinguées.
11. **Verser dans Zotero.** L'auteur importe les exports des bases dans `03_revue`, avec une étiquette par base. L'agent n'y ajoute que les textes complémentaires, à partir de leur DOI. Aucune notice existante n'est modifiée ni supprimée.
12. **Écrire et s'arrêter.** Reporter dans la section 16, ajouter une entrée à `documentation/journal_de_recherche.md` (outils utilisés, ce que l'agent a fait, vérification), passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Proposer des mots-clés de mémoire sans les rattacher à un texte lu ou à une suggestion de l'auteur.
- Affirmer la syntaxe d'une base sans la marquer « à vérifier ».
- Présenter une recherche dans OpenAlex, dans Consensus ou dans un autre outil d'IA comme la recherche principale.
- Reprendre une référence proposée par Consensus sans vérifier son DOI et sans l'étiqueter « complémentaire ».
- Changer la chaîne ou un filtre après le lancement sans l'écrire au registre.
- Appeler la recherche « exhaustive » ou « systématique ».

## Fichiers du dépôt à consulter

- `cartes/15_mise_en_place_revue.md`, pour la mise en place de la revue et les règles qui l'encadrent.
- `fiches/outils.md`, pour la trousse d'outils tirée du livre d'outils.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

**But, une recherche que l'on peut refaire**

> "2. The procedures are public. Scientific research uses explicit, codified, and public methods to generate and analyze data whose reliability can therefore be assessed." (King, Keohane et Verba 1994, p. 8)

**Étapes 3 à 6, mots-clés, bases et chaîne**

Cinq à dix mots-clés, synonymes et acronymes, deux ou trois collègues ; opérateurs AND, OR, NOT ; au moins une base généraliste et une spécialisée ; noter chaque chaîne et le nombre de résultats (pratique retenue, sans source citée). La syntaxe de Web of Science est donnée à l'étape 6 (choix à confirmer).

**Étape 7, fixer le protocole avant de lancer**

La Bibliothèque de l'Université Laval le demande aux équipes qui préparent une synthèse de la connaissance ; le workflow l'étend à la revue narrative à recherche documentée (extension du workflow). Page « Synthèses de la connaissance », téléchargée le 28 décembre 2026 :

> « Fournir une version préliminaire du protocole de recherche avant le développement de la stratégie de recherche dans les bases de données et la version finale du protocole avant le lancement de la stratégie de recherche »

**Étape 8, documenter chaque recherche**

Même site, page « Outils et ressources pour réaliser une synthèse de la connaissance », à propos d'un gabarit de la Bibliothèque (non consulté) :

> « Ce gabarit aide à planifier, réaliser et documenter une recherche documentaire dans les bases de données. »

La même page nomme PRISMA-S (non lu) :

> « Guide consacré à la documentation rigoureuse des stratégies de recherche documentaire. »

**Étape 10, la place des outils d'IA et d'OpenAlex**

Même site, page « Utiliser l'IA dans un projet de synthèse de la connaissance » (contenu daté d'avril 2025) :

> « À ce jour, aucun outil d'IA ne peut remplacer la recherche structurée dans les bases de données pour repérer l’ensemble des études portant sur un sujet. Toutefois, certains assistants de recherche et agents conversationnels peuvent s'avérer utiles pour réaliser des recherches complémentaires. »

Élargir par les références des articles clés (pratique retenue, sans source citée).

**Sans source dans la documentation (choix à confirmer)**

- Le découpage de la question en blocs (étape 2).
- Puiser les termes dans les textes déjà lus plutôt que dans la mémoire de l'agent (étape 3).
- Le test des cinq articles de départ (ajout du workflow).
- La liste des bases de science politique (étape 4).
- Le dossier `data/revue/exports/` et le nom des fichiers.
- OpenAlex pour les recherches complémentaires.

**Références complètes**

- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). 2026. *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Bibliothèque de l'Université Laval. « Synthèses de la connaissance », « Outils et ressources pour réaliser une synthèse de la connaissance » et « Utiliser l'IA dans un projet de synthèse de la connaissance ». [https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance)

## Gabarit : section 16 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 15. Le registre des recherches lancées se tient dans `documentation/registre_revue.md`.

```markdown
## 16. Protocole de recherche

### Blocs de concepts (2 à 4)
| Bloc | Concept (section 8) | Rôle dans la question |
| --- | --- | --- |

### Mots-clés (5 à 10)
| Bloc | Terme principal | Synonymes | Acronymes | Variantes | Expression exacte | Français | Tiré de (texte, collègue, auteur) |
| --- | --- | --- | --- | --- | --- | --- | --- |

Termes écartés, et pourquoi :

### Bases
| Base | Type (généraliste, spécialisée, francophone) | Pourquoi |
| --- | --- | --- |

### Chaîne modèle
(bloc 1 : terme OR synonyme) AND (bloc 2 : "expression" OR synonyme) AND (...)

### Chaîne par base
| Base | Chaîne exacte | Points de syntaxe vérifiés dans l'aide (oui / non) |
| --- | --- | --- |

### Protocole fixé le : AAAA-MM-JJ
Filtres (années, langue, type de publication) :
Relu par :
Changements après cette date (date, changement, raison) :

### Test
Articles de départ retrouvés : sur 5
Manquants, et correction apportée :

### Recherches complémentaires (distinguées de la recherche principale)
| Date | Outil | Requête ou point de départ | Textes ajoutés |
| --- | --- | --- | --- |

### Zotero
Exports importés par l'auteur (base, date, nombre) :
Textes complémentaires versés par l'agent (nombre) :
```

## Rappel : `documentation/registre_revue.md`

Le fichier et son gabarit complet viennent de `cartes/15_mise_en_place_revue.md`. Cette carte en remplit la partie « Recherches », une ligne par recherche ; les changements de chaîne ou de filtre s'ajoutent à la partie « Changements au protocole », avec leur date et leur raison. Rappel des deux tableaux utilisés ici :

```markdown
## Recherches
| Date | Base | Chaîne exacte | Filtres | Résultats | Notes |
| --- | --- | --- | --- | --- | --- |

## Changements au protocole
| Date | Changement | Raison |
| --- | --- | --- |
```
