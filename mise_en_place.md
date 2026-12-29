# Mise en place technique

Règles communes : `CLAUDE.md`.

## But

Donner à l'agent les accès dont les cartes ont besoin, une fois par environnement : les services de métadonnées, Zotero et les PDF.

## Quand

Une fois par environnement, avant `cartes/02_ecart.md`. À refaire si l'environnement change.

## Étapes

1. **Autoriser les hôtes** dans les réglages réseau de l'environnement : `api.openalex.org`, `api.crossref.org`, `doi.org`. L'agent en fait la demande ; l'auteur l'approuve sur la carte qui s'affiche.
2. **Créer une clé d'API Zotero** : dans Zotero en ligne, Paramètres, Sécurité, « Créer une nouvelle clé privée », avec accès à la bibliothèque personnelle en lecture et en écriture, fichiers et notes compris.
3. **Donner la clé par le formulaire sécurisé**, pour l'hôte `api.zotero.org`. Ne jamais la coller dans la conversation ni dans un fichier. Le formulaire autorise aussi l'hôte.
4. **Vérifier l'accès** : l'agent lit le nombre de notices de la bibliothèque et le dit à l'auteur. Il n'appelle pas l'adresse `/keys/current` de l'API, qui renvoie la clé en clair.
5. **PDF, trois cas** :
   - Déjà dans Zotero et synchronisé : l'agent peut le lire par l'API, si la décision de départ sur l'usage de l'IA le permet (`CLAUDE.md`).
   - En libre accès : OpenAlex donne l'adresse, mais les sites des éditeurs peuvent être bloqués par le réseau de la session. L'auteur le récupère (dans Zotero, « Trouver le PDF disponible »), ou autorise l'hôte de l'éditeur au cas par cas.
   - Payant : l'auteur le télécharge avec l'accès de sa bibliothèque et le dépose dans Zotero. L'agent n'y a pas accès.
6. **Côté auteur, pour obtenir les PDF** : la recherche de PDF de Zotero configurée avec les abonnements de la Bibliothèque, l'extension LibKey Nomad, et le prêt entre bibliothèques pour ce qui reste.
7. **Unpaywall** exige une adresse courriel dans chaque requête. Non utilisé ; OpenAlex donne déjà l'adresse du libre accès.

## À vérifier dans votre environnement

| Service | Ce que les cartes en attendent | Vérifié (oui / non, date) |
| --- | --- | --- |
| OpenAlex | Recherche par mots-clés, année et type ; suivi des références | |
| doi.org et Crossref | Métadonnées à partir d'un DOI | |
| Zotero, lecture | Lire la bibliothèque et ses notices | |
| Zotero, création de collection et de notice | Créer une collection et y verser des notices | |
| Zotero, lecture d'un PDF présent | Lire le texte d'un PDF déjà synchronisé | |
| Zotero, dépôt d'un fichier | Déposer un fichier dans la bibliothèque | |
| Zotero, ajout d'une note attachée | Attacher une note de lecture à une notice | |
| Zotero, ajout d'un texte à une sous-collection | Classer un texte dans une sous-collection | |
| PDF en libre accès chez un éditeur | Récupérer le PDF | |
| Web of Science, Scopus, Érudit | Recherche documentaire, au besoin par l'auteur | |
| Connecteurs Consensus et SciSpace | Découverte de textes, si un connecteur est installé | |

Dans l'environnement où le workflow a été écrit, les sites des éditeurs et les bases de données de la bibliothèque n'étaient pas accessibles à l'agent : l'auteur récupère les PDF.

## Ce que l'agent ne fait pas

- Écrire une clé, un mot de passe ou une adresse courriel dans un fichier, dans le journal ou dans la conversation.
- Modifier ou supprimer une notice Zotero existante.
- Demander l'accès à un hôte sans dire pourquoi.

## Références

> « EndNote ou Zotero permettent tous deux l’utilisation d’une fonction automatisée de recherche de PDF. Une fois le logicielconfiguré, la recherche s’effectue à la fois dans les abonnements de la Bibliothèque et dans les ressources en libre accès. » (Bibliothèque de l'Université Laval, page « Accéder au texte intégral d'une ressource », téléchargée le 28 décembre 2026 ; la coquille « logicielconfiguré » est dans la page)

> « LibKey Nomad facilite le repérage de textes intégraux disponibles via les abonnements de la Bibliothèque ou en libre accès via Unpaywall. » (même page)

> « Le service de Prêt entre bibliothèques (PEB) est offert aux membres de la communauté universitaire. » (même page)

Bibliothèque de l'Université Laval. « Accéder au texte intégral d'une ressource ». [https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance/acceder-au-texte-integral-dune-ressource](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance/acceder-au-texte-integral-dune-ressource)
