---
ordre: 25
fichier: "cartes/25_collecte.md"
phase: "05 Données"
tache: "Collecter ou importer les données"
livrable: "Données brutes en lecture seule, avec leur provenance et la façon dont elles ont été produites."
termine_quand: "La provenance de chaque fichier est notée et rien n'a été modifié à la main."
validation_requise: false
couverture: "Partielle"
prealables: [21, 22, 23, 24]
section_du_projet: 25
ressources: ["fiches/fiche_23.md", "fiches/fiche_09.md", "fiches/fiche_10.md", "fiches/fiche_11.md", "fiches/fiche_24.md"]
---

# 25. Collecter ou importer les données

Phase 05 « Données ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/24_projet_r.md`. Carte suivante : `cartes/26_preparation.md`.

Non documenté : sondages, extraction web, analyse de texte en français.

## But

Faire entrer les données dans le projet sans jamais les modifier à la main, et noter pour chaque fichier d'où il vient, quand il a été obtenu et comment les données ont été produites.

## Ce qu'il faut avoir avant

- La section 23 « Éthique et gestion des données » : si une approbation ou une exemption est requise, elle est obtenue et datée.
- La section 24 « Projet R » : le dossier, le dépôt et les règles du code sont en place.
- Les sections 21 (mesures) et 22 (plan d'analyse), qui disent quelles données il faut.
- Le journal de recherche à jour.

## Où ça va

- Les données brutes non sensibles : `data/brut/`, en lecture seule. Les données sensibles : l'espace approuvé par l'université, hors du dépôt.
- Le registre de provenance : `documentation/provenance.md`.
- Le script d'importation ou de collecte : `code/01_import.R`.
- `documentation/projet_de_recherche.md`, section 25 « Collecte et provenance ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| R : `readr` et `haven` (tidyverse), `rio` | Lire les fichiers obtenus | Wickham et al., R for Data Science ; Arel-Bundock (2021, p. 318 et 331) |
| R : `rvest`, et `polite` pour plusieurs pages | Extraire des données d'un site, si rien d'autre n'est offert | Livre d'outils (ch. 6) |
| R de base : `tools::md5sum()` | Empreinte de chaque fichier brut | R de base ; l'usage est un choix du workflow |
| Factiva ou Eureka ; Qualtrics ou une autre plateforme de sondage | Contenu médiatique ; collecte par sondage, par l'auteur | Livre d'outils (ch. 6) ; accès par l'université. Pour un sondage, le CÉRUL demande un serveur de l'université ou canadien |
| Zotero | La référence de chaque jeu de données | `CLAUDE.md` |

Selon le type de données, la fiche à suivre : sources historiques (`fiches/fiche_09.md`), terrain et entrevues (`fiches/fiche_10.md`), expérience (`fiches/fiche_11.md`), texte (`fiches/fiche_24.md`).

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Tenir le registre de provenance ; vérifier le nombre de lignes, de colonnes et les empreintes (étapes 6 et 7) | Haiku |
| Conduire la carte, écrire le script d'importation ou de collecte par petits pas (étapes 1 à 5, 8 à 11) | Sonnet |
| Relire le registre et le script avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche et la section 23. Si une source exige une approbation ou une exemption qui n'est pas encore obtenue, ne rien collecter de cette source et le dire.
2. **Classer chaque source par voie d'accès.** Fichier déjà produit par un organisme ; sondage à mener ; contenu médiatique ; site Web ; archives ; entrevues ou terrain ; expérience. Renvoyer à la fiche qui convient.
3. **Avant toute extraction sur le Web, passer cinq vérifications.**
   - Le site offre-t-il déjà un téléchargement ? Une API ?
   - Les données sont-elles publiques ?
   - Que disent les conditions d'utilisation du site ?
   - Y a-t-il des droits d'auteur à respecter ?
   - L'extraction évite-t-elle toute information qui permettrait d'identifier une personne ?
     L'auteur répond et décide ; en cas de doute, la question va au comité d'éthique (section 23).
4. **Écrire le script, par petits pas.** Il lit ou collecte, et écrit dans `data/brut/` ; il ne corrige rien. Déclarer dès la lecture les types et les codes de valeurs manquantes connus ; lire les identifiants comme du texte. L'auteur lit et exécute chaque bloc.
5. **Déposer le brut en lecture seule.** Aucun fichier brut n'est ouvert pour être corrigé à la main ; une correction se fera par du code, avec `cartes/26_preparation.md`. L'agent ne lit ni ne déplace les données sensibles.
6. **Tenir le registre de provenance.** Pour chaque fichier : la source et son adresse ou son identifiant, la date d'obtention, la version, les conditions d'utilisation ou la licence, et la façon dont les données ont été produites (par qui, quand, auprès de qui, comment). Conserver à côté la documentation de la source : dictionnaire des codes, questionnaire, guide.
7. **Vérifier ce qui est entré.** Nombre de lignes et de colonnes, comparés à ce qu'annonce la source ; empreinte de chaque fichier, notée au registre. Tout écart est signalé, pas corrigé.
8. **Citer les données.** Créer dans Zotero la référence de chaque jeu de données, dans la forme que demande son fournisseur.
9. **Noter ce qui peut changer.** Une API ou un site peut restreindre son accès : écrire la date de collecte et garder la copie obtenue.
10. **Ne rien analyser.** Ni modèle, ni tableau croisé entre la cause et le résultat : le plan d'analyse est figé, et l'exploration a sa propre carte, `cartes/27_exploration.md`.
11. **Écrire et s'arrêter.** Reporter dans la section 25, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Collecter auprès de personnes, ou accéder à des données personnelles, avant l'approbation ou l'exemption.
- Extraire un site sans que l'auteur ait répondu aux cinq vérifications.
- Modifier un fichier brut, ou « nettoyer » pendant l'importation.
- Inventer une provenance : une rubrique inconnue reste « à trouver ».
- Regarder la relation entre la cause et le résultat.

## Fichiers du dépôt à consulter

- `fiches/fiche_23.md`, pour l'importation.
- `fiches/fiche_09.md`, `fiches/fiche_10.md`, `fiches/fiche_11.md` et `fiches/fiche_24.md`, selon le type de données.
- `cartes/23_ethique_donnees.md`, pour ce qui doit être approuvé avant de collecter.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés.

**But, dire comment les données ont été produites**

> "The most important rule for all data collection is to report how the data were created and how we came to possess them." (King, Keohane et Verba 1994, p. 51)

> "Before reading in a single line of data, it is worth considering a general principle for reproducible data management: never modify raw data files. Raw data should be seen as read-only, and contain information about its provenance." (Gillespie et Lovelace, Efficient R Programming, ch. « Efficient input/output »)

**Étape 1, pas avant l'approbation**

> « L’approbation éthique doit être obtenue avant de débuter le recrutement des participants ou d'accéder aux données déjà collectées auprès d'individus. » (CÉRUL, page « Approbation requise ou non? »)

**Étape 2, des données déjà mises en forme par d'autres**

> « Qualtrics et Factiva couvrent des besoins précis, et les données qu'ils livrent ont été mises en forme par quelqu'un d'autre avant d'arriver au chercheur. » (Drouin, Carignan et Beaulé 2026, ch. 6)

**Étape 3, avant d'extraire**

> « Finalement, avant d'extraire le contenu d'un site web, il est important de vérifier s'il n'offre pas déjà une option pour télécharger les données ! » (Drouin, Carignan et Beaulé 2026, ch. 6)

> « Avant d'extraire une quelconque information, il est absolument primordial de s'assurer que les données soient publiques, faute de quoi l'extraction serait illégale. Il est donc recommandé de prendre connaissance des termes et conditions des sites web étudiés afin de s'assurer de la légalité de l'extraction de données. » (même chapitre)

> « De plus, ce n'est pas parce que des données sont publiques qu'il est nécessairement légal de les extraire et de les utiliser en recherche. » (même chapitre)

> « Il est également important de respecter toute norme de droit d'auteur et de propriété intellectuelle ou physique des données. » (même chapitre)

> « En effet, il ne faut pas faire ressortir dans les données extraites une quelconque information privée qui pourrait permettre d'identifier des individus (comme des numéros de téléphone, des adresses courriels, des codes postaux, etc.). » (même chapitre)

> « En raison de l'automatisation, les API réduisent les chances d'erreurs dans le processus d'extraction, elles ont tendance à maintenir une interface plus stable et conviviale. » (même chapitre)

**Étape 4, l'outil d'extraction**

> « rvest est principalement conçu pour extraire une seule page web. Pour extraire de multiples pages, d'autres packages sont recommandés, notamment `polite`. » (même chapitre)

À ne pas reprendre du livre : son dernier exemple de code `rvest` utilise un objet qui n'est jamais créé.

**Étape 6, noter l'origine**

Gillespie et Lovelace demandent au minimum un commentaire sur l'origine des données :

> "simply providing a comment relating to the data's origin" (Gillespie et Lovelace, ch. « Efficient input/output »)

Le registre de cette carte va plus loin : date, version, conditions, mode de production. Ces rubriques sont un ajout du workflow.

**Étape 9, des accès qui changent**

> « Prenons l'exemple de l'API de X, qui a restreint les accès accordés et augmenté les coûts pour récupérer les informations sur la plateforme. Il faut donc rester à l'affût de ces possibles modifications. » (Drouin, Carignan et Beaulé 2026, ch. 6)

**Sans source dans la documentation (choix à confirmer)**

- Les rubriques du registre de provenance et l'empreinte des fichiers.
- La comparaison du nombre de lignes avec ce qu'annonce la source.
- La règle « ne rien analyser pendant l'importation ».
- La citation des jeux de données dans Zotero : la documentation n'en parle pas ; un devis de séminaire de deuxième cycle le fait.

**Références complètes**

- Comités d'éthique de la recherche avec des êtres humains de l'Université Laval (CÉRUL). Site consulté le 29 décembre 2026. [https://www.cerul.ulaval.ca/](https://www.cerul.ulaval.ca/)
- Drouin, Jérémie, Benjamin Carignan et Arnaud Beaulé. 2026. « Outils de collecte de données : du sondage au web scraping » (ch. 6). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Gillespie, Colin et Robin Lovelace. *Efficient R Programming*. [https://csgillespie.github.io/efficientR/](https://csgillespie.github.io/efficientR/)
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.

## Fichier : gabarit `documentation/provenance.md`

Le résumé va aussi dans la section 25 de `documentation/projet_de_recherche.md`.

```markdown
# Provenance des données : [titre de travail]

## [nom du fichier dans data/brut/, ou « espace institutionnel » si sensible]
Source (organisme, auteur) :
Adresse, DOI ou identifiant :
Obtenu le :            Par (auteur / script code/01_import.R) :
Version ou édition :
Conditions d'utilisation ou licence :
Comment les données ont été produites (par qui, quand, auprès de qui, comment) :
Documentation conservée (dictionnaire des codes, questionnaire, guide) :
Lignes et colonnes attendues selon la source :            Obtenues :
Empreinte md5 :
Sensible ? (non / oui : approbation ou exemption du ..., numéro ...) :
Référence dans Zotero (clé) :
Écarts ou anomalies constatés (signalés, non corrigés) :

## Extraction sur le Web (si applicable)
- [ ] Aucun téléchargement ni API offert, ou raison de ne pas les utiliser :
- [ ] Données publiques
- [ ] Conditions d'utilisation lues le :            Ce qu'elles permettent :
- [ ] Droits d'auteur vérifiés
- [ ] Aucune information permettant d'identifier une personne
Décision de l'auteur, et question posée au comité s'il y a lieu :
```
