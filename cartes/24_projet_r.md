---
ordre: 24
fichier: "cartes/24_projet_r.md"
phase: "05 Données"
tache: "Organiser le projet R"
livrable: "Dossier de projet, dépôt Git, environnement figé, document Quarto qui compile."
termine_quand: "Le projet se réexécute depuis une session R neuve, sans chemin absolu ni secret dans le code."
validation_requise: false
couverture: "Documentée"
prealables: [23]
section_du_projet: 24
ressources: ["fiches/fiche_22.md", "fiches/outils.md", "fiches/gabarit_fesp.md"]
---

# 24. Organiser le projet R

Phase 05 « Données ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/23_ethique_donnees.md`. Carte suivante : `cartes/25_collecte.md`.

## But

Monter le dossier du projet de façon que tout le travail puisse être refait à partir des scripts et des données : une arborescence fixe, un dépôt Git, des versions de paquets consignées, et un document Quarto qui compile.

## Ce qu'il faut avoir avant

- La section 23 « Éthique et gestion des données », validée : on sait où vont les données sensibles et ce qui peut entrer dans le dépôt.
- R et Positron installés sur l'ordinateur de l'auteur.
- Le journal de recherche à jour.

## Où ça va

- Le dossier du projet, hors de tout dossier synchronisé par Google Drive, Dropbox ou OneDrive.
- `documentation/projet_de_recherche.md`, section 24 « Projet R » : l'emplacement, l'arborescence, les versions, le résultat du test de réexécution.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| R dans Positron | Programmer | Choix du livre d'outils (ch. 2) ; RStudio reste acceptable |
| Git et GitHub | Versionner le code et les textes | Livre d'outils (ch. 4) ; dépôt privé, créé seulement avec l'accord de l'auteur |
| `renv` | Consigner les versions des paquets | Wickham et al., R for Data Science, ch. « Quarto » |
| Quarto | Le document qui réunit le code, ses résultats et le texte | Wickham et al., même chapitre ; livre d'outils (ch. 8) |
| Zotero, avec Better BibTeX | Le fichier `.bib` du projet | `CLAUDE.md` |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Chercher dans le code les chemins absolus, `setwd()`, `install.packages()` et les secrets (étape 10) | Haiku |
| Conduire la carte, créer l'arborescence et les fichiers de départ, par petits pas (étapes 1 à 9, 11 et 12) | Sonnet |
| Relire la section et le fichier `README.md` avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche et la section 23. Si les règles d'entreposage ne sont pas validées, s'arrêter et le dire.
2. **Créer le dossier du projet, un par article.** Hors de tout dossier synchronisé. Y créer l'arborescence du gabarit ci-dessous. L'auteur l'ouvre comme dossier dans Positron, pour que tous les chemins partent de sa racine.
3. **Initialiser Git avec précaution.** Écrire le fichier `.gitignore` avant le premier dépôt de version : données sensibles, fichier `.Renviron`, bibliothèque de `renv`, fichiers lourds. Ajouter les fichiers nommément, jamais tout le dossier d'un coup. Demander à l'auteur avant de créer un dépôt sur GitHub ; s'il accepte, le créer privé.
4. **Séparer les données brutes des données préparées.** Les données brutes sont en lecture seule, avec leur provenance ; les données préparées sont produites par le code et peuvent être refaites. Aucune donnée sensible dans le dossier du projet.
5. **Fixer les règles du code.** Chemins relatifs seulement ; aucun `setwd()` ; les paquets chargés en tête de script ; aucun `install.packages()` dans un script. Les paquets viennent des sources de la documentation ou de R de base (`CLAUDE.md`).
6. **Nommer.** Scripts numérotés dans l'ordre d'exécution ; noms d'objets en minuscules séparées par des traits de soulignement ; un seul style dans tout le projet. Les commentaires disent pourquoi, pas comment, et portent la source de chaque choix de méthode.
7. **Figer l'environnement.** Initialiser `renv`, verser son fichier de verrouillage dans Git, noter la version de R.
8. **Mettre les secrets à part.** Les clés (Zotero, autres) vont dans `.Renviron`, jamais dans le code, dans Notion ou dans le journal.
9. **Créer le document Quarto.** Un fichier qui compile, avec la bibliographie tirée de Zotero et un style de citation. Aucun chiffre n'y sera recopié à la main : chaque résultat viendra du code.
10. **Tester la réexécution.** L'auteur redémarre R sans rien garder en mémoire, puis exécute tout depuis le début. L'agent cherche dans le code les chemins absolus, `setwd()`, `install.packages()` et tout ce qui ressemble à un secret. Noter le résultat.
11. **Convenir de la façon de travailler avec l'agent sur le code.** Par petits pas, une fonction ou un bloc à la fois ; l'auteur lit chaque proposition et n'accepte que ce qu'il comprend ; chaque résultat se vérifie sur un petit exemple dont on connaît la réponse.
12. **Écrire et s'arrêter.** Écrire le fichier `README.md` (ce que fait le projet, comment le réexécuter). Reporter dans la section 24, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Créer un dépôt GitHub, le rendre public ou y pousser quoi que ce soit sans l'accord de l'auteur.
- Verser dans Git une donnée sensible, une clé ou un fichier `.Renviron`.
- Modifier un fichier de données brutes.
- Écrire un script entier d'un seul coup, ou du code que l'auteur ne peut pas lire.
- Installer un paquet hors des sources sans le signaler comme exception.

## Fichiers du dépôt à consulter

- `fiches/fiche_22.md`, pour le détail des règles et leurs sources.
- `fiches/outils.md`, pour la trousse d'outils.
- `fiches/gabarit_fesp.md`, pour le gabarit du mémoire, qui a sa propre arborescence.
- `cartes/23_ethique_donnees.md`, pour ce qui peut entrer dans le dépôt.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. Les livres en ligne n'ont pas de pages : la référence donne le chapitre et la section.

**But, pouvoir tout refaire**

> "With your R scripts (and your data files), you can recreate the environment." (Wickham et al., R for Data Science, ch. « Workflow: scripts and projects », section « What is the source of truth? »)

> "*nothing* is efficient unless you can quickly redo it. Documenting your code inside dynamic documents in this way ensures that analysis can be quickly re-run." (Gillespie et Lovelace, Efficient R Programming, ch. « Efficient workflow », section « Dynamic documents with R Markdown »)

**Étape 2, un projet, un dossier**

> "Create one RStudio project for each data analysis project." "Only ever use relative paths, not absolute paths." (Wickham et al., ch. « Workflow: scripts and projects », section « Summary »)

> « Deux habitudes valent la peine dès le début. Ouvrir un dossier plutôt qu'un fichier, pour que tous les chemins d'accès partent du bon endroit. Et garder son code dans un script, pas seulement dans la console, pour pouvoir le relancer, le relire et le partager. » (Rancourt et Foisy 2026, ch. 2)

**Étape 3, Git**

> « Il ne faut pas initialiser un dépôt `Git` à l'intérieur d'un dossier synchronisé par un service infonuagique comme *Dropbox* ou *OneDrive*. Ces services tentent de synchroniser les fichiers en continu, ce qui entre en conflit avec les opérations de `Git` et génère des erreurs et des doublons. » (Cloutier et Gilbert 2026, ch. 4)

> « Il est préférable de nommer les fichiers ou dossiers plutôt que d'utiliser `git add -A`, qui ajoute tout le contenu du répertoire (risqué si le `.gitignore` est incomplet). » (Cloutier et Gilbert 2026, ch. 4)

> "Keep your commits 'atomic': each one should only do one thing. Document your work with clear and concise commit messages, use the present tense, e.g.: 'Add analysis functions'." (Gillespie et Lovelace, ch. « Efficient collaboration », section « Commits »)

**Étape 4, les données brutes**

> "Before reading in a single line of data, it is worth considering a general principle for reproducible data management: never modify raw data files. Raw data should be seen as read-only, and contain information about its provenance." (Gillespie et Lovelace, ch. « Efficient input/output »)

> « Le dossier `data/` ne devrait contenir que des données *non sensibles*. Les données sensibles restent dans *Nextcloud* ou *OneDrive* institutionnel. » (Cloutier et Gilbert 2026, ch. 4)

**Étape 5, les règles du code**

> "you should never include `install.packages()` in a script you share" (Wickham et al., ch. « Workflow: scripts and projects », section « Running code »)

**Étape 6, nommer et commenter**

> "start file names with numbers so that alphabetical sorting puts them in the order they get used." (Wickham et al., ch. « Workflow: scripts and projects », section « Saving and naming »)

> "We recommend **snake_case**, where you separate lowercase words with `_`." (Wickham et al., ch. « Workflow: basics »)

> "Use comments to explain the *why* of your code, not the *how* or the *what*." (Wickham et al., ch. « Workflow: basics »)

> "There is no single 'correct' style, but using multiple styles in the same project is wrong" (Gillespie et Lovelace, ch. « Efficient collaboration »)

**Étape 7, figer l'environnement**

> "A rigorous approach is to use **renv**" (Wickham et al., ch. « Quarto », section « Workflow »)

**Étape 9, le document Quarto**

> "Quarto provides a unified authoring framework for data science, combining your code, its results, and your prose." (Wickham et al., ch. « Quarto »)

**Étape 11, travailler avec un assistant de code**

> « Un résultat scientifique vaut ce que vaut le code qui l'a produit, et un code que personne ne comprend ne peut être ni vérifié ni reproduit. » (Rancourt et Foisy 2026, ch. 2)

> « Concrètement, cela veut dire travailler par petits pas, une fonction ou un bloc à la fois, plutôt que de demander un script complet. Lire chaque proposition et n'accepter que ce que l'on comprend. Demander à l'assistant d'expliquer une ligne obscure avant de l'utiliser, c'est d'ailleurs l'un de ses meilleurs usages. Vérifier les résultats sur un petit exemple dont on connaît la réponse. Garder ses données sensibles hors des services en ligne. » (Rancourt et Foisy 2026, ch. 2)

**Sans source dans la documentation (choix à confirmer)**

- L'arborescence du gabarit : elle reprend celle du livre d'outils (ch. 4) et y ajoute ce que le workflow demande (`CLAUDE.md`, `cartes/`, `fiches/`, le journal de recherche). Les noms provisoires donnés dans les cartes précédentes (`devis/`, `analyse/`, `revue/`, `article/`, `donnees/`) sont alignés sur elle.
- La recherche automatique des chemins absolus et des secrets (étape 10).
- Le dépôt GitHub privé par défaut.

**Références complètes**

- Cloutier, Adrien et Jérémy Gilbert. 2026. « Outils de gestion de données : de l'entreposage personnel à la science ouverte » (ch. 4). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Gillespie, Colin et Robin Lovelace. *Efficient R Programming*. [https://csgillespie.github.io/efficientR/](https://csgillespie.github.io/efficientR/)
- Rancourt, Marc-Antoine et Laurence-Olivier M. Foisy. 2026. « Outils de programmation : pourquoi R, et par où commencer » (ch. 2). Dans le même ouvrage que Cloutier et Gilbert.
- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e éd. [https://r4ds.hadley.nz/](https://r4ds.hadley.nz/)

## Fichier : arborescence du projet

```txt
mon_projet/                  (hors de tout dossier synchronisé)
├── README.md                Ce que fait le projet, comment le réexécuter
├── CLAUDE.md                Instructions de l'agent (règles communes)
├── .gitignore               Écrit avant le premier dépôt de version
├── .Renviron                Secrets ; jamais dans Git
├── renv.lock                Versions des paquets
├── mise_en_place.md         Mise en place technique (Zotero, hôtes autorisés, accès aux PDF)
├── cartes/                  Les cartes du workflow, une par étape
├── fiches/                  Fiches, principes, outils, langue et gabarit FESP
├── documentation/           journal_de_recherche.md, projet_de_recherche.md, registre_revue.md,
│                            provenance.md, plan_analyse.md, livre_de_codes.md, journal_des_erreurs.md
├── redaction/               devis.qmd, article.qmd, references.bib, style de citation
├── code/                    01_import.R, 02_preparation.R, 03_exploration.R, 04_modeles.R, ...
├── data/
│   ├── brut/                Lecture seule, avec la provenance ; NON SENSIBLE seulement
│   └── propre/              Produit par le code
├── resultats/               Figures et tableaux produits par le code
├── replication/             Dossier de réplication remis à la revue (cartes/40_revue_dossier.md)
├── soumission/              Fichiers envoyés à chaque revue, tels qu'envoyés, par date
└── communication/           Un dossier par congrès : appel, proposition, diapositives, notes

Hors du dépôt :
- données sensibles et formulaires d'éthique : espace approuvé par l'université ;
- PDF des textes : Zotero et le dossier synchronisé de l'auteur.
```

## Gabarit : section 24 de `documentation/projet_de_recherche.md`

```markdown
## 24. Projet R

Emplacement du dossier (hors dossier synchronisé) :
Dépôt GitHub (non / oui, privé : adresse), créé avec l'accord de l'auteur le :
Version de R :            renv initialisé le :
Document Quarto qui compile (fichier, date) :

### Test de réexécution
Session R neuve, tout réexécuté par l'auteur le :
- [ ] Aucun chemin absolu
- [ ] Aucun setwd()
- [ ] Aucun install.packages() dans les scripts
- [ ] Aucun secret dans le code ni dans Git
- [ ] Aucune donnée sensible dans le dossier du projet
- [ ] Données brutes en lecture seule, provenance notée

### Façon de travailler avec l'agent sur le code
Petits pas, lecture de chaque proposition, vérification sur un petit exemple : convenu le
Paquets hors sources utilisés (exception, raison) :
```
