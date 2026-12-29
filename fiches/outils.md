# Outils du workflow

Cette fiche répond à trois questions pour chaque étape : quel outil, pourquoi, et ce que la source en dit. Ouvrez la section de l'étape en cours.

**Source des citations.** Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). *Outils de recherche en sciences sociales numériques. De l'idéation à la publication scientifique*. CLESSN, 2026. Version 0.9, manuscrit soumis. <https://clessn.github.io/livre-outils/>

**Licence du livre.** Texte et figures : CC BY-NC-ND 4.0. Extraits de code : licence MIT.

**Règle du workflow.** Les outils viennent de ce livre. Tout autre outil est une exception, nommée dans la carte qui l'utilise (voir aussi la dernière section).

**Portée.** Les citations appuient des choix d'outils, pas des choix de méthode. Les recommandations sont datées : revérifiez les prix, les licences et les fonctions avant de vous y fier. Dans les citations, [...] marque une coupure ; la mise en forme (italique, code) n'est pas reproduite.

## Critères de choix d'un outil

Six critères : accessibilité, communauté, popularité dans la discipline, compatibilité, transparence et réplicabilité, adaptabilité. Appliquez-les avant d'ajouter un outil au projet.

> « 1.  Accessibilité (Qui peut accéder à cet outil, et à quel coût ?) ;
> 2.  Existence d’une communauté active (En cas de problème, vers quelle communauté se tourner ?) ;
> 3.  Popularité dans la discipline (Cet outil facilite-t-il la collaboration avec les pairs ?) ;
> 4.  Compatibilité avec d’autres outils (S’intègre-t-il dans un flux de travaux existant ?) ;
> 5.  Transparence et réplicabilité (Un collègue pourrait-il reproduire un travail avec cet outil ?) ;
> 6.  Adaptabilité et flexibilité (Évoluera-t-il avec les besoins ?). »

(Bibeau-Gagnon, Cloutier et Dufresne 2026, Prélude)

> « Avant d'adopter un outil, il vaut la peine de se demander comment ses fichiers entreront dans le reste de notre chaîne de travail, et comment ils en sortiront. »

(Rivest et Ouellet 2026, ch. 1, « La compatibilité avec d'autres outils »)

> « Si je disparaissais demain, quelqu'un pourrait-il reproduire mon travail avec ce que j'ai laissé ? »

(Rivest et Ouellet 2026, ch. 1, « La transparence et la réplicabilité »)

> « certains logiciels propriétaires sont parfois recommandés alors même qu'une version libre existe. »

(Rivest et Ouellet 2026, ch. 1, « Les critères de sélection »)

**Dans le workflow** : toute carte qui propose un outil absent de ce livre.

## Gestion du projet

| Outil | Usage | Chapitre |
|---|---|---|
| Notion | gestion de projet et Kanban | 3 |
| Trello, monday.com | solutions de rechange au cadre plus balisé | 3 |
| OpenProject, Taiga | outils Agiles libres | 3 |

> « Notre choix d'outil de gestion de projet compatible avec la philosophie Agile s'arrête sur Notion. »

(Cloutier 2026, ch. 3, « Manuel d'instruction : utiliser Notion »)

> « un projet Agile doit être divisé, dès le départ, en de nombreux livrables, chacun avec une date d'échéance déterminée. »

(Cloutier 2026, ch. 3, « Les valeurs fondamentales de l'Agilité »)

> « un agent lit les notes de nos rencontres et propose les stories correspondantes dans le kanban, avec une échéance et une personne assignée. Un humain valide chaque story avant qu'elle n'existe. »

(Cloutier 2026, ch. 3, « Manuel d'instruction : utiliser Notion »)

> « Il faut cependant garder en tête que ces outils et méthodes ne sont que des moyens au service des objectifs de chacun »

(Cloutier 2026, ch. 3, « En terminant »)

**Dans le workflow** : le Kanban qui porte l'ensemble des cartes. Aucune carte en particulier.

## Revue de littérature et références

| Outil | Usage | Chapitre |
|---|---|---|
| Web of Science, Scopus, Érudit | bases à interroger (Érudit pour le francophone) | 5 |
| Elicit, Consensus, Connected Papers, ResearchRabbit | découverte assistée par IA | 5, 9 |
| PROSPERO, Open Science Framework | enregistrement du protocole | 5 |
| Covidence, Colandr, Rayyan | tri et extraction d'une synthèse | 5 |
| Zotero, Zotero Connector | gestion des références | 5 |
| Better BibTeX | synchronisation continue du fichier .bib | 5 |

> « L'équation ainsi construite, la liste des bases interrogées et la date de l'interrogation font partie de ce qui doit être consigné, au même titre que les résultats obtenus. »

(Pelletier et Foisy 2026, ch. 5, « Point d'observation : la connaissance et les références »)

> « Les outils fondés sur l'intelligence artificielle sont d'ailleurs utiles dans ce contexte, car ils élargissent la portée de la lecture en proposant des références liées aux travaux déjà identifiés. »

(Pelletier et Foisy 2026, ch. 5, « Point d'observation : la connaissance et les références »)

> « Lorsqu'un établissement met Covidence à la disposition de ses membres sans frais, il y a tout intérêt à l'utiliser ; dans le cas contraire, plutôt que de souscrire un abonnement personnel, mieux vaut se tourner vers une solution de logiciel libre comme Colandr. »

(Pelletier et Foisy 2026, ch. 5, « Choix éditorial : pourquoi Covidence ? »)

> « Zotero se distingue des autres outils de gestion des références par sa gratuité et son accessibilité en tant que logiciel libre »

(Pelletier et Foisy 2026, ch. 5, « Choix éditorial : pourquoi Zotero ? »)

> « Cette méthode native est suffisante pour la grande majorité des usages. Pour les projets partagés via des systèmes de versionnement comme GitHub, Better BibTeX offre une option supplémentaire. »

(Pelletier et Foisy 2026, ch. 5, « Génération du fichier .bib »)

La « méthode native » est l'export d'une collection au format BibLaTeX. Dans un groupe Zotero, les suppressions se synchronisent chez tous les membres.

**Dans le workflow** : 02_ecart et cartes 15 à 20.

## Programmation

| Outil | Usage | Chapitre |
|---|---|---|
| R | analyse statistique et visualisation | 2 |
| Positron | environnement de développement | 2 |
| RStudio, Visual Studio Code | solutions de rechange | 2 |
| Assistant de code (Claude, ChatGPT, Copilot) | aide à l'écriture et à l'explication du code | 2 |

> « considérant les tâches à effectuer et la communauté de chercheurs travaillant déjà en R, apprendre le langage de programmation R est un excellent choix. »

(Rancourt et Foisy 2026, ch. 2, « Pourquoi choisir le langage de programmation R ? »)

> « Posit recommande maintenant Positron à quiconque commence et y réserve ses nouveautés, RStudio n'étant plus qu'entretenu. [...] Celui qui préfère y rester peut suivre ce livre sans problème. »

(Rancourt et Foisy 2026, ch. 2, « Pourquoi Positron ? »)

> « Concrètement, cela veut dire travailler par petits pas, une fonction ou un bloc à la fois, plutôt que de demander un script complet. Lire chaque proposition et n'accepter que ce que l'on comprend. »

(Rancourt et Foisy 2026, ch. 2, « Programmer avec l'intelligence artificielle : le codage par instinct »)

> « Vérifier les résultats sur un petit exemple dont on connaît la réponse. Garder ses données sensibles hors des services en ligne. »

(Rancourt et Foisy 2026, ch. 2, « Programmer avec l'intelligence artificielle : le codage par instinct »)

> « garder son code dans un script, pas seulement dans la console, pour pouvoir le relancer, le relire et le partager. »

(Rancourt et Foisy 2026, ch. 2, « Comment utiliser Positron ? »)

Positron est gratuit, mais sa licence (Elastic License) n'est pas une licence libre au sens du livre (ch. 2).

**Dans le workflow** : 24_projet_r, 26_preparation, 27_exploration, 28_estimation, 29_resultats, 30_figures.

## Gestion et entreposage des données

| Outil | Usage | Chapitre |
|---|---|---|
| OneDrive ou Nextcloud institutionnel | données sensibles | 4 |
| Dropbox, Google Drive | données non sensibles | 4 |
| Git, GitHub, GitLab | versionnement du code et des scripts | 4 |
| Borealis, DFDR, Zenodo, OSF | dépôt des données finales | 4 |
| Assistant PGD | plan de gestion des données | 4 |
| Open Science Framework, AsPredicted | préinscription | 1, 4 |

### Données sensibles

> « Une donnée est considérée comme sensible si elle permet d'identifier directement ou indirectement des individus, ou si elle contient des informations confidentielles ou privées. »

(Cloutier et Gilbert 2026, ch. 4, « Collecte et analyse »)

> « Avant de choisir une solution pour des données sensibles, il convient de consulter le bureau de soutien à la recherche de son institution pour connaître les options approuvées et les procédures à suivre. »

(Cloutier et Gilbert 2026, ch. 4, « Solutions d'entreposage pour données sensibles »)

### Git et GitHub

> « Il ne faut pas initialiser un dépôt Git à l'intérieur d'un dossier synchronisé par un service infonuagique comme Dropbox ou OneDrive. »

(Cloutier et Gilbert 2026, ch. 4, « Manuel d'instruction : utiliser Git et GitHub pour un projet de recherche »)

> « Le dossier data/ ne devrait contenir que des données non sensibles. »

(Cloutier et Gilbert 2026, ch. 4, « Manuel d'instruction : utiliser Git et GitHub pour un projet de recherche »)

### Dépôt, plan de gestion et préinscription

> « Borealis accepte tous les types de fichiers, héberge les données sur des serveurs canadiens sécurisés, émet des DOI (identifiants permanents) pour chaque jeu de données, et permet un contrôle précis de l'accès. »

(Cloutier et Gilbert 2026, ch. 4, « Borealis : le dépôt Dataverse canadien »)

> « Au Canada, l'[Assistant PGD](https://dmp-pgd.ca) est l'outil officiel développé par l'Alliance de recherche numérique pour guider les chercheurs dans cette démarche. »

(Cloutier et Gilbert 2026, ch. 4, « Planification »)

> « On dépose ses hypothèses, sa méthode et son plan d'analyse avant de collecter et d'analyser les données. »

(Rivest et Ouellet 2026, ch. 1, « Avant la recherche »)

**Dans le workflow** : 21_mesures, 22_plan_analyse, 23_ethique_donnees, 24_projet_r, 26_preparation.

## Collecte

| Outil | Usage | Chapitre |
|---|---|---|
| Qualtrics, REDCap, SurveyMonkey, Google Forms | sondage | 6 |
| Factiva, Eureka | articles de presse | 6 |
| rvest | extraction d'une page web en R | 6 |
| polite | extraction de plusieurs pages | 6 |
| Selenium | pages construites en JavaScript | 6 |

### Sondage

> « Son principal désavantage provient de son coût d'acquisition, qui est extrêmement dispendieux. Cependant, certaines universités possèdent des licences »

(Drouin, Carignan et Beaulé 2026, ch. 6, « Point d'observation : la collecte de données à l'ère numérique »)

La citation porte sur Qualtrics. REDCap est gratuit pour les établissements membres de son consortium (ch. 6).

> « il présente toutefois des limitations importantes pour la recherche : logique conditionnelle basique, absence de randomisation par blocs »

(Drouin, Carignan et Beaulé 2026, ch. 6, « Point d'observation : la collecte de données à l'ère numérique »)

La citation porte sur Google Forms.

### Extraction web

> « Avant d'extraire une quelconque information, il est absolument primordial de s'assurer que les données soient publiques, faute de quoi l'extraction serait illégale. Il est donc recommandé de prendre connaissance des termes et conditions des sites web étudiés »

(Drouin, Carignan et Beaulé 2026, ch. 6, « Arpentage et choix éditorial : les extracteurs de données web »)

> « ce n'est pas parce que des données sont publiques qu'il est nécessairement légal de les extraire et de les utiliser en recherche. »

(Drouin, Carignan et Beaulé 2026, ch. 6, « Arpentage et choix éditorial : les extracteurs de données web »)

> « avant d'extraire le contenu d'un site web, il est important de vérifier s'il n'offre pas déjà une option pour télécharger les données ! »

(Drouin, Carignan et Beaulé 2026, ch. 6, « Fonctions de base du package rvest utilisant pour exemple le site de LEGISinfo »)

**Dans le workflow** : 25_collecte.

## Visualisation

| Outil | Usage | Chapitre |
|---|---|---|
| ggplot2 | figures du manuscrit | 7 |
| plotly, ggplotly() | exploration interactive | 7 |
| shiny | application où le lecteur manipule les données | 7 |

> « Dans ce livre, notre choix éditorial se porte sur ggplot2 »

(Bouillon et Cadieux 2026, ch. 7, « Arpentage et choix éditorial : les systèmes graphiques dans R »)

> « Un graphique doit représenter fidèlement les données : les choix de mise en forme, comme l'échelle des axes ou le type de graphique retenu, ne doivent pas déformer la réalité ni induire le lecteur en erreur. »

(Bouillon et Cadieux 2026, ch. 7, « Les bonnes pratiques de visualisation graphique »)

> « Un graphique doit être autosuffisant : le lecteur doit pouvoir le comprendre sans avoir à se référer au texte qui l'entoure. »

(Bouillon et Cadieux 2026, ch. 7, « Les bonnes pratiques de visualisation graphique »)

> « Un graphique interactif ne peut pas s'afficher dans un document imprimé. »

(Bouillon et Cadieux 2026, ch. 7, « Graphiques interactifs »)

**Dans le workflow** : 27_exploration, 30_figures.

## Rédaction

| Outil | Usage | Chapitre |
|---|---|---|
| Markdown, Quarto | manuscrit avec code et texte | 8 |
| LaTeX (Overleaf pour l'édition en ligne) | PDF, équations, gabarits | 8 |
| Word | tâches simples, suivi des modifications, exigence d'une revue | 8 |
| BibTeX, Zotero | citations et bibliographie | 5, 8 |
| LanguageTool (LTeX) | correction dans VS Code, Positron ou Overleaf | 8 |

> « R Markdown et Quarto sont conçus dès le départ pour intégrer programmation lettrée et recherche reproductible »

(Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8, « Point d'observation : qu'est-ce qu'un langage de balisage ? »)

> « si l'une des sources citées n'est pas incluse dans la bibliographie, une erreur s'affiche »

(Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8, « Référencement »)

La compilation repère une source absente. Elle ne vérifie pas l'exactitude d'une notice.

> « certaines revues scientifiques refusent les fichiers PDF et demandent que les soumissions soient faites en format DOCX, ce qui pose problème pour les utilisateurs de LaTeX mais pas ceux de Markdown ou Quarto. »

(Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8, « Inconvénients »)

> « Quarto facilite particulièrement cette tâche en permettant d'écrire un texte en format Markdown et de produire un fichier DOCX à partir d'un gabarit Word. »

(Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8, « Inconvénients »)

> « les auteurs du présent ouvrage suggèrent fortement que les utilisateurs des langages de balisage fassent appel à VS Code, Positron, ou Overleaf plutôt qu'à RStudio pour l'édition de leurs documents »

(Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8, « Inconvénients »)

**Dans le workflow** : 29_resultats, 36_references_resume_titre, 38_relecture_langue.

## Intelligence artificielle

| Outil | Usage | Chapitre |
|---|---|---|
| Elicit, Consensus, ResearchRabbit | repérage d'articles | 9 |
| Assistant conversationnel ou agent | réviser, évaluer, suggérer | 9 |
| Assistant de code | code que le chercheur peut lire et vérifier | 2, 9 |

### Règle générale

> « l'IA devrait être utilisée pour peaufiner des tâches que l'on est déjà capable de faire soi-même, et non pas des tâches que l'on ne saurait pas réaliser seul. »

(Rivest, Foisy et Cadieux 2026, ch. 9, « Arpentage et choix éditorial : l'IA à toutes les étapes de la recherche, guide pratique pour une utilisation informée de l'IA »)

> « le chercheur reste imputable de ce qu'il produit. »

(Rivest, Foisy et Cadieux 2026, ch. 9, introduction)

### Avant la recherche

Déconseillé :

> « Laisser l'IA lire et résumer les textes à la place du chercheur, ou lui faire écrire la revue des écrits. »

(Rivest, Foisy et Cadieux 2026, ch. 9, « Avant la recherche »)

Recommandé :

> « Lire les textes et les résumer dans ses mots, puis faire un premier jet de la structure de la revue des écrits et se servir de l'IA comme réviseure. »

(Rivest, Foisy et Cadieux 2026, ch. 9, « Avant la recherche »)

### Pendant la recherche

Déconseillé :

> « Confier à l'IA l'entièreté des analyses, du code statistique jusqu'à l'interprétation des résultats. »

(Rivest, Foisy et Cadieux 2026, ch. 9, « Pendant la recherche »)

Recommandé, pour classer un grand volume de texte :

> « en faisant coder à la main une fraction du corpus, un dixième par exemple, pour mesurer l'accord entre l'humain et la machine »

(Rivest, Foisy et Cadieux 2026, ch. 9, « Pendant la recherche »)

Le dixième est un exemple, pas un seuil.

### Après la recherche

> « l'IA peut être utile afin de revoir, d'évaluer et de faire des suggestions sur ce que le chercheur a produit. Mais le chercheur doit rester au centre des décisions »

(Rivest, Foisy et Cadieux 2026, ch. 9, « Après la recherche »)

**Dans le workflow** : toutes les cartes où l'agent intervient, en particulier 38_relecture_langue et 40_revue_dossier.

## Outils du workflow qui ne viennent pas du livre

Ces outils sont des choix du workflow. Le livre ne les recommande pas pour l'usage indiqué.

- **OpenAlex** : découverte et métadonnées interrogées par l'agent ; choix du workflow.
- **doi.org et Crossref** : vérification des métadonnées d'une référence par l'agent ; choix du workflow.
- **Consensus** : recherche complémentaire ; le livre le nomme (ch. 5 et 9) sans l'évaluer, et ce rôle précis est un choix du workflow.
- **marginaleffects** (package R) : tiré des travaux d'Arel-Bundock, une autre source du workflow ; choix du workflow.
- **tidyverse** (packages R) : le livre le nomme, mais l'usage qu'en fait le workflow s'appuie sur *R for Data Science* ; choix du workflow.
- **dagitty** : exception facultative ; choix du workflow.
- **Slack ou courriel** : messages envoyés par l'auteur ou l'autrice de l'article ; choix du workflow (le livre ne nomme Slack que parmi les logiciels de gestion de projet, ch. 3).
