---
ordre: 15
fichier: "cartes/15_mise_en_place_revue.md"
phase: "03 Revue de littérature"
tache: "Mettre en place la revue de littérature"
livrable: "Fiche de projet remplie, collection Zotero 03_revue et registre de la revue créés, accès vérifiés."
termine_quand: "La conversation de cadrage ne relève plus de manque dans la fiche de projet."
validation_requise: false
couverture: "Documentée"
prealables: [14]
section_du_projet: 15
ressources: ["CLAUDE.md", "mise_en_place.md"]
---

# 15. Mettre en place la revue de littérature

Phase 03 « Revue de littérature ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/14_approbation_devis.md`. Carte suivante : `cartes/16_recherche_documentaire.md`.

## But

Préparer l'environnement de la revue de littérature de l'article : choisir où elle se fera, remplir la fiche de projet à partir de ce qui est déjà validé, créer la collection Zotero et le registre de la revue, vérifier les accès, et poser les règles propres à la revue.

## Ce qu'il faut avoir avant

- Le devis approuvé (section 14 de `documentation/projet_de_recherche.md`).
- Les collections Zotero `01_balayage` et `02_cadrage`.
- `documentation/journal_de_recherche.md` à jour, avec la décision de départ sur l'usage de l'IA.

## Où ça va

- `documentation/registre_revue.md` : le registre de la revue (chaînes, bases, dates, nombres, critères, tri), créé ici et rempli aux cartes 16 et 17.
- `documentation/projet_de_recherche.md`, section 15 « Mise en place de la revue » : le mode, la fiche de projet, les accès vérifiés.
- Zotero : une collection `03_revue`.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Dépôt ouvert dans Claude Code, ou projet Claude | Lieu de travail de la revue | Le dépôt donne à l'agent l'accès à Zotero et au journal ; le choix se fait à l'étape 2 |
| Zotero (API) | Créer `03_revue`, y reporter les textes de départ | `CLAUDE.md` ; possible en mode dépôt seulement (à tester au premier usage) |
| Fichier `documentation/projet_de_recherche.md` | Section 15 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Remplir la fiche de projet à partir des sections validées (étape 3) | Haiku |
| Conduire la carte, créer la collection et le registre, mener la conversation de cadrage (étapes 1, 2, 4 à 9) | Sonnet |
| Relire la fiche avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et la section 14. Si le devis n'est pas approuvé, s'arrêter et le dire.
2. **Faire choisir le mode.**
   - Mode projet : un projet Claude sur claude.ai, où l'auteur dépose `CLAUDE.md` et les fichiers `cartes/15` à `cartes/20`. Simple à monter ; l'agent n'y a pas accès à Zotero, et l'auteur importe les références lui-même.
   - Mode dépôt : un dossier ou un dépôt ouvert dans Claude Code, avec `CLAUDE.md` et `cartes/`. L'agent y lit et y écrit dans Zotero par l'API, et y tient le journal de recherche.
     Le dépôt est le mode par défaut ; l'auteur peut choisir le mode projet pour un article donné. Noter le choix et sa raison.
3. **Remplir la fiche de projet.** Reporter dans la fiche de projet de la section 15 ce qui est déjà validé, sans le réécrire et avec la section d'origine : problème et question (sections 1 et 3), écart (2), explications rivales (5), hypothèses (7), concepts (8), type de devis (6). L'auteur complète ce que le document ne contient pas : revue visée, longueur attendue de la revue, langue, date limite. Écrire « à décider » plutôt que laisser vide.
4. **Reprendre l'acquis.** Créer la collection `03_revue`. Y reporter, avec l'accord de l'auteur, les textes de `02_cadrage`. Faire choisir cinq articles de départ, que la chaîne de recherche devra retrouver à la carte suivante.
5. **Créer le registre de la revue.** Créer `documentation/registre_revue.md` avec le gabarit ci-dessous, vide. Il sera rempli à `cartes/16_recherche_documentaire.md` et à `cartes/17_criteres_tri.md`.
6. **Poser les règles de la revue.** Lire à l'auteur les sept règles ci-dessous, qui valent pour les cartes 15 à 20, et noter son accord. En mode projet, les coller à la fin des instructions du projet.
7. **Vérifier les accès, côté auteur.** Web of Science ou Scopus, Érudit, une base de science politique ; la recherche de PDF de Zotero configurée avec la Bibliothèque ; LibKey Nomad. Rappeler que la Bibliothèque offre une consultation, où un bibliothécaire peut réviser la stratégie de recherche.
8. **Mener la conversation de cadrage.** Relire la fiche et lister ce qui manque ou se contredit ; une question à la fois.
9. **Écrire et s'arrêter.** Reporter dans la section 15, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Commencer la recherche documentaire : elle vient à la carte suivante.
- Réécrire dans la fiche ce que l'auteur a déjà validé ailleurs.
- Présenter la revue comme systématique ou exhaustive.
- Supprimer ou déplacer des notices Zotero existantes.

## Nature de la revue

C'est une revue narrative à recherche documentée : jamais « systématique », et l'auteur plus un agent ne font pas un « double tri » (Bibliothèque de l'Université Laval, citations plus bas).

## Fichiers du dépôt à consulter

- `cartes/16_recherche_documentaire.md` à `cartes/20_redaction_revue.md`, pour la suite de la revue.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche ; `mise_en_place.md`, pour les accès à Zotero et aux PDF.
- `cartes/05_revue_cadrage.md`, pour la collection `02_cadrage` et la définition de la revue narrative.

## Références et citations

**Pourquoi une recherche documentée**

> "2. The procedures are public. Scientific research uses explicit, codified, and public methods to generate and analyze data whose reliability can therefore be assessed." (King, Keohane et Verba 1994, p. 8)

> "Many proposals fail because the references are incomplete or outdated. Missing even a single reference can be very costly if it shows failure to connect with research directly relevant to one's own." (Przeworski et Salomon 1995, p. 2)

**Pourquoi « revue narrative », et non « synthèse »**

Bibliothèque de l'Université Laval, page « Synthèses de la connaissance », téléchargée le 28 décembre 2026.

> « Une revue narrative peut avoir une méthodologie rigoureuse et constituer une étude de qualité sur le plan scientifique, sans pour autant remplir tous les critères exigés d’une synthèse. »

> « Une synthèse de la connaissance s'échelonne généralement sur près de deux ans, mobilise une équipe d'au moins trois personnes et requiert qu'au moins un membre maîtrise la méthodologie du type de synthèse retenu. »

**Pourquoi la recherche reste dans les bases**

Même site, page « Utiliser l'IA dans un projet de synthèse de la connaissance » (contenu daté d'avril 2025).

> « À ce jour, aucun outil d'IA ne peut remplacer la recherche structurée dans les bases de données pour repérer l’ensemble des études portant sur un sujet. Toutefois, certains assistants de recherche et agents conversationnels peuvent s'avérer utiles pour réaliser des recherches complémentaires. »

**Étape 7, la consultation de la Bibliothèque**

> « Note: Seul le volet consultation est offert aux membres de la communauté étudiante réalisant un travail universitaire dans un contexte pédagogique. »

> « Pour faire une demande de consultation ou de collaboration, remplissez le formulaire ou transmettez votre protocole de recherche à [syntheses@bibl.ulaval.ca](mailto:syntheses@bibl.ulaval.ca). »

Ce service vise les synthèses de la connaissance ; la page ne dit pas s'il s'étend à une revue narrative. À demander à la Bibliothèque.

**Sans source dans la documentation (choix à confirmer)**

- Les deux modes, projet ou dépôt.
- Remplir la fiche à partir des sections validées.
- Les cinq articles de départ repris de `02_cadrage` (le nombre vient du Kanban).
- Tenir un registre de la revue à part, à côté du journal de recherche.

**Références complètes**

- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Bibliothèque de l'Université Laval. « Synthèses de la connaissance » et « Utiliser l'IA dans un projet de synthèse de la connaissance ». [https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance)

## Règles de la revue, pour les cartes 15 à 20

Elles complètent `CLAUDE.md`. En mode projet, les coller à la fin des instructions du projet.

```markdown
# Règles de la revue

1. Nature de la revue. C'est une revue narrative à recherche documentée. Ne jamais
   l'appeler « systématique », « exhaustive » ou « synthèse de la connaissance ».
   Ne jamais décrire le tri fait par l'auteur et un agent comme un « double tri ».

2. Rédaction. Tu peux rédiger si la décision de départ sur l'usage de l'IA le
   permet et si l'auteur le demande, à ces conditions : dans son
   style (demande-lui s'il a un skill de style, et ajoute-le si c'est le cas ; sinon,
   écris simplement) ; à partir de ses notes Zotero, de ses sections
   validées et des textes lus, jamais de mémoire ; un paragraphe à la fois, avec
   la liste des notes et des sources utilisées ; puis tu t'arrêtes et tu attends
   son accord. Les décisions restent les siennes.

3. Zotero. En mode dépôt, tu peux créer des collections, verser des notices à
   partir d'un DOI (étiquettes « ajouté par l'agent » et « à vérifier ») et lire
   les PDF présents. Tu ne modifies ni ne supprimes aucune notice existante. En
   mode projet, l'auteur fait ces gestes lui-même.

4. Lecture. Pas de fiche ni de citation sans le PDF lu : sinon, écrire « non lu ».
   Chaque citation exacte porte sa page.

5. Journaux. Au début de chaque conversation, lis
   documentation/journal_de_recherche.md. À la
   fin de chaque étape, ajoutes-y une entrée (qui a fait quoi, avec quel outil,
   quelle vérification). Le fichier documentation/registre_revue.md ne garde
   que le registre de la revue : chaînes, bases, dates, nombres, critères, tri.

6. Recherche. La recherche reproductible se fait dans les bases de la
   bibliothèque, par l'auteur. Les outils d'IA et OpenAlex ne servent qu'aux
   recherches complémentaires, et leur usage est noté.

7. Données et PDF. Ils restent dans le dossier du projet de l'auteur. Tu ne
   déposes aucun PDF dans un autre outil.
```

## Gabarit : `documentation/registre_revue.md`

```markdown
# Registre de la revue

## Recherches
| Date | Base | Chaîne exacte | Filtres | Résultats | Notes |
| --- | --- | --- | --- | --- | --- |

## Critères d'inclusion et d'exclusion (figés le : )
| Critère | Inclusion ou exclusion | Justification |
| --- | --- | --- |

## Tri
| Étape | Entrés | Exclus | Retenus | Date |
| --- | --- | --- | --- | --- |

## Changements au protocole
| Date | Changement | Raison |
| --- | --- | --- |
```

## Gabarit : section 15 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 14.

```markdown
## 15. Mise en place de la revue

Mode (projet Claude / dépôt), et pourquoi :
Registre de la revue créé le :
Règles de la revue acceptées le :

### Fiche de projet
| Rubrique | Reprise de la section | Complétée par l'auteur |
| --- | --- | --- |
| Problème et question | 1, 3 | |
| Écart | 2 | |
| Explications rivales et hypothèses | 5, 7 | |
| Concepts | 8 | |
| Type de devis | 6 | |
| Revue visée, longueur de la revue, langue, date limite | | |

### Zotero
Collection 03_revue créée le :
Cinq articles de départ :
1.
2.
3.
4.
5.

### Accès vérifiés par l'auteur
- [ ] Web of Science ou Scopus
- [ ] Érudit
- [ ] Une base de science politique :
- [ ] Recherche de PDF de Zotero configurée avec la Bibliothèque
- [ ] LibKey Nomad
Consultation à la Bibliothèque demandée (oui / non / sans objet) :

### Conversation de cadrage
Manques relevés, et réponses :
```
