---
ordre: 40
fichier: "cartes/40_revue_dossier.md"
phase: "09 Soumission"
tache: "Choisir la revue et préparer le dossier"
livrable: "Manuscrit au format de la revue, lettre à l'éditeur, déclarations, dossier de réplication."
termine_quand: "Les consignes aux auteurs sont cochées une à une, les fichiers de réplication tournent sur une machine propre, et tous les auteurs ont approuvé la revue et le dossier."
validation_requise: true
couverture: "Partielle"
prealables: [23, 32, 39]
section_du_projet: 40
ressources: ["fiches/outils.md", "fiches/fiche_14.md", "cartes/23_ethique_donnees.md"]
---

# 40. Choisir la revue et préparer le dossier

Phase 09 « Soumission ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/39_commentaires.md`. Carte suivante : `cartes/41_evaluateurs.md`.

## But

Choisir la revue à partir de faits relevés sur chaque candidate, puis préparer un dossier de soumission complet : manuscrit au format demandé, déclarations, dossier de réplication, lettre à l'éditeur. L'auteur choisit la revue avec ses coauteurs et soumet lui-même.

## Ce qu'il faut avoir avant

- Le manuscrit approuvé par tous les auteurs (section 39 de `documentation/projet_de_recherche.md`, validée), et sa copie datée.
- La revue provisoire retenue à la section 32, et ce qui avait été relevé sur elle.
- `documentation/journal_de_recherche.md` à jour, avec le registre de l'usage de l'IA.
- Le dossier d'éthique (section 23) : numéro d'approbation ou motif d'exemption, et ce que le consentement permet de partager.

## Où ça va

- `documentation/projet_de_recherche.md`, section 40 « Revue et dossier de soumission ».
- `soumission/AAAA-MM-JJ_nom-de-la-revue/` : les fichiers envoyés, tels qu'envoyés.
- `replication/` : le dossier de réplication, avec son fichier `README.md`.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Site de chaque revue, lu par l'auteur | Champ, consignes aux auteurs, politiques | Seule source valable sur une revue ; l'agent n'y a accès que si l'hôte est autorisé (`mise_en_place.md`), sinon l'auteur colle le texte des consignes |
| `redaction/references.bib` | Voir dans quelles revues paraissent les textes que l'article cite | Fichier déjà vérifié à `cartes/36_references_resume_titre.md` |
| Quarto | Produire le format demandé, Word ou PDF, et la version anonyme | Livre d'outils, ch. 8 |
| Dépôt de données : Borealis par défaut | Archiver les données et le code qui peuvent être partagés, avec un DOI | Livre d'outils, ch. 4 : serveurs canadiens, DOI, contrôle de l'accès |
| Git | Marquer la version soumise | Livre d'outils, ch. 4 |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Compter les revues dans la bibliographie ; transcrire les consignes en liste à cocher ; vérifier le manuscrit contre cette liste (étapes 2, 6 et 11) | Haiku |
| Conduire la carte, dresser le tableau des revues, préparer les déclarations, le dossier de réplication et la lettre (étapes 1, 3, 4, 7 à 10, 12) | Sonnet |
| Chercher ce qui, dans le dossier, révélerait les auteurs ou sortirait du consentement donné (étapes 7 et 9) | Opus |
| Relire le dossier complet avant la demande d'accord | Fable |

L'auteur et ses coauteurs choisissent la revue. L'auteur soumet.

## Instructions pour l'agent

**Partie A, choisir la revue**

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et la section 39. Si tous les auteurs n'ont pas approuvé le manuscrit, s'arrêter et le dire.
2. **Dresser la liste des candidates, trois à cinq.** Trois sources : les revues où paraissent les textes que l'article cite le plus (comptées dans `redaction/references.bib`) ; les suggestions de la direction et des coauteurs ; la revue provisoire de la section 32. L'agent ne propose aucune revue de mémoire.
3. **Remplir le tableau, une ligne par revue, à partir de son site.** Champ et lectorat ; types d'articles et longueur ; langue ; méthodes des articles des deux dernières années, relevées sur une vingtaine d'articles ; mode d'évaluation, anonyme ou non ; libre accès et frais ; politique sur les données et le code ; politique sur l'usage de l'IA ; politique sur les prépublications ; délais annoncés. Chaque case porte l'adresse et la date de consultation. Une case qu'on n'a pas pu vérifier reste vide.
4. **Vérifier le sérieux de chaque revue.** Qui l'édite ; où elle est indexée ; qui siège au comité ; si les frais et le processus d'évaluation sont annoncés clairement. En cas de doute, l'auteur demande à la direction ou à un bibliothécaire avant d'aller plus loin.
5. **Faire choisir, et s'arrêter.** L'auteur classe les revues avec ses coauteurs et sa direction : un premier choix, et un deuxième en cas de refus. Noter le choix, la raison, et qui a approuvé. Passer la carte à « En attente de validation » dans le Kanban tant que l'accord n'est pas noté.

**Partie B, préparer le dossier**

6. **Transcrire les consignes aux auteurs en liste à cocher**, une ligne par exigence, dans les mots de la revue, avec l'adresse et la date. Tout y passe : longueur, structure, résumé, mots-clés, style des références, tableaux et figures, fichiers séparés, anonymat, déclarations.
7. **Mettre le manuscrit au format.** Longueur, style de citation, titres, notes, tableaux et figures selon les consignes. Si l'évaluation est anonyme : produire une version sans noms, sans remerciements, sans mention de financement, sans lien vers le dépôt du projet, avec les autocitations à la troisième personne, et vérifier les propriétés du fichier. Tout dépassement de longueur est signalé à l'auteur, qui coupe.
8. **Préparer les déclarations que la revue demande.** Usage de l'IA, à partir du registre de `documentation/journal_de_recherche.md` et dans la forme que la revue exige ; éthique, avec le numéro d'approbation ou le motif d'exemption ; financement ; conflits d'intérêts ; contribution de chaque auteur ; disponibilité des données. L'auteur relit et signe chacune. L'agent n'est jamais inscrit comme auteur.
9. **Monter le dossier de réplication.** Dans `replication/` : le code, dans l'ordre d'exécution ; les données qui peuvent être partagées ; `renv.lock` ; un `README.md` qui dit quoi lancer, dans quel ordre, avec quelles versions, et ce que chaque script produit. Aucune donnée sensible ni aucune donnée que le consentement ou une licence interdit de partager : le `README.md` dit alors comment les obtenir. L'auteur teste le dossier sur une machine propre, ou dans un dossier neuf sans ses fichiers habituels. Le dépôt dans un entrepôt se fait au moment que la revue indique, par l'auteur.
10. **Écrire la lettre à l'éditeur.** Courte : le titre ; le point de l'article en deux phrases ; pourquoi cette revue, par un fait précis ; ce que la revue demande d'y déclarer. Elle ne dit rien de plus que l'article. L'auteur l'écrit, ou l'agent la rédige si la décision de départ le permet.
11. **Vérifier le dossier.** Chaque ligne de la liste de l'étape 6 est cochée, avec le fichier qui y répond. Le manuscrit soumis est celui que les auteurs ont approuvé, à la mise en forme près ; tout autre changement redemande leur accord. Si l'article doit entrer dans un mémoire ou une thèse, vérifier que la revue permet de l'y insérer.
12. **Remettre à l'auteur et s'arrêter.** Copier les fichiers dans `soumission/`, marquer la version dans Git, reporter dans la section 40. L'auteur soumet. Noter ensuite la date, le numéro du manuscrit et ce que la plateforme a confirmé ; ajouter une entrée à `documentation/journal_de_recherche.md` ; résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Soumettre, créer un compte sur une plateforme, ou écrire à un éditeur.
- Affirmer quoi que ce soit sur une revue de mémoire : son champ, ses délais, son classement, sa politique. Tout vient de son site, avec la date.
- Choisir la revue, ou la classer d'après un indicateur de prestige sans que l'auteur l'ait demandé.
- Mettre dans le dossier de réplication des données sensibles, ou des données que le consentement ou une licence interdit de partager.
- Rédiger une déclaration sur l'usage de l'IA qui en dit moins que le journal de recherche.
- Soumettre le même manuscrit à deux revues à la fois, ou le suggérer.
- Changer le fond du manuscrit pendant la mise en forme.

## Fichiers du dépôt à consulter

- `cartes/23_ethique_donnees.md`, pour ce qui peut être partagé et où.
- `cartes/24_projet_r.md`, pour le test de réexécution.
- `cartes/36_references_resume_titre.md`, pour le style de citation et le résumé.
- `fiches/outils.md`, pour les dépôts de données et les formats.
- `CLAUDE.md`, pour la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

**Étape 3, regarder ce que la revue publie réellement**

Bennett, Barth et Rutherford ont compté les méthodes des articles de dix revues de science politique. Leur constat et leur conseil :

> "It is not necessarily unproductive for journals and their editors to specialize in one method or another. More worrisome, however, is the fact that articles in each of these journals typically cite previous articles in the same journal and those in journals using similar methods, but they seldom cite articles from counterpart journals or from other sources using dissimilar methods." (Bennett, Barth et Rutherford 2003, p. 376)

> "As in their own research, these scholars’ decisions on curricula and journal submissions and publications need to be based on evidence rather than assumptions." (Bennett, Barth et Rutherford 2003, p. 378)

**Étape 7, le format**

> « Pour ces raisons, et aussi pour faciliter la mise en page par les éditeurs, certaines revues scientifiques refusent les fichiers PDF et demandent que les soumissions soient faites en format DOCX, ce qui pose problème pour les utilisateurs de LaTeX mais pas ceux de Markdown ou Quarto. » (Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8, « Inconvénients »)

**Étape 8, la politique de la revue sur l'IA**

Bibliothèque de l'Université Laval, page « Utiliser l'IA dans un projet de synthèse de la connaissance » (contenu daté d'avril 2025) :

> « Plusieurs revues interdisent d’attribuer un rôle d’auteur à un outil d’IA génératif, mais permettent de le citer ou de le mentionner dans la section «Méthodologie» ou «Remerciements». Assurez-vous de connaitre leurs exigences avant de soumettre votre article. »

**Étape 9, le dossier de réplication et le dépôt**

> "Our final guideline is: all data and analyses should, insofar as possible, be replicable." (King, Keohane et Verba 1994, p. 26)

> « Certains organismes subventionnaires et certaines revues académiques exigent le dépôt des données dans un dépôt reconnu. Ne pas le faire peut compromettre l'acceptation d'un article ou l'admissibilité à des subventions futures. » (Cloutier et Gilbert 2026, ch. 4, « Archivage et partage »)

> « Les outils utilisés pendant la recherche (*Nextcloud*, *GitHub*) ne sont pas conçus pour l'archivage. À l'inverse, les dépôts de données (*Borealis*, *Zenodo*, etc.) ne sont pas pratiques pour un travail quotidien, mais excellent pour la préservation et le partage. » (Cloutier et Gilbert 2026, ch. 4, « Archivage et partage »)

> « *Borealis* accepte tous les types de fichiers, héberge les données sur des serveurs canadiens sécurisés, émet des DOI (identifiants permanents) pour chaque jeu de données, et permet un contrôle précis de l'accès. Le chercheur peut choisir de rendre ses données entièrement publiques, de les mettre en embargo pour une période déterminée, ou de les garder en accès restreint si ses contraintes éthiques l'exigent. » (Cloutier et Gilbert 2026, ch. 4, « Borealis : le dépôt Dataverse canadien »)

> « Les données à préserver devraient être *réutilisables* (par soi-même ou d'autres), *compréhensibles* (avec une documentation adéquate), et avoir une *certaine valeur* (complexes, coûteuses à obtenir, ou impossibles à récolter à nouveau). » (Cloutier et Gilbert 2026, ch. 4, même section)

**Étape 11, si l'article entre dans un mémoire ou une thèse**

L'aide-mémoire de la FESP pour l'insertion d'articles prévoit que l'éditeur autorise l'insertion d'un article publié ; à vérifier dans le contrat ou la politique de la revue avant de soumettre (voir `cartes/04_validation_sujet.md` pour la liste complète).

**Sans source dans la documentation (choix à confirmer)**

- Les colonnes du tableau des revues, le premier et le deuxième choix, et l'idée de compter les revues dans la bibliographie : pratique retenue ou ajouts du workflow, sans source citée.
- Les critères pour juger du sérieux d'une revue (étape 4) : la documentation ne couvre pas les revues prédatrices. À sourcer, par exemple auprès de la Bibliothèque de l'Université Laval.
- La lettre à l'éditeur et son contenu ; l'anonymisation du manuscrit ; la liste des déclarations : pratique courante, sans source citée. Les consignes de la revue priment.
- Le contenu du `README.md` de réplication et le test sur une machine propre : dans l'esprit de King, Keohane et Verba et du livre d'outils, sans gabarit dans la documentation.
- Les indicateurs de classement des revues : la carte n'en utilise aucun par défaut.
- Rien dans la documentation ne couvre les prépublications ni les frais de publication en libre accès ; à demander à la direction et à la Bibliothèque.

**Références complètes**

- Bennett, Andrew, Aharon Barth et Kenneth R. Rutherford. 2003. « Do We Preach What We Practice? A Survey of Methods in Political Science Journals and Curricula ». *PS: Political Science & Politics* 36 (3) : 373-378.
- Bibliothèque de l'Université Laval. « Utiliser l'IA dans un projet de synthèse de la connaissance ». [https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance/utiliser-lia-dans-un-projet-de-synthese-de-la-connaissance](https://www.bibl.ulaval.ca/services/soutien-a-ledition-savante-et-a-la-recherche/syntheses-de-la-connaissance/utiliser-lia-dans-un-projet-de-synthese-de-la-connaissance)
- Cloutier et Gilbert. 2026. « Outils de gestion de données : de l'entreposage personnel à la science ouverte » (ch. 4). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Fortier-Chouinard, Proulx et Blanchard. 2026. « Outils de rédaction en sciences sociales numériques : les langages de balisage » (ch. 8). Dans le même ouvrage.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.

## Gabarit : section 40 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 39.

```markdown
## 40. Revue et dossier de soumission

### Revues candidates
| Revue | D'où vient la suggestion | Champ et lectorat | Types d'articles, longueur | Méthodes publiées (sur ... articles récents) | Évaluation anonyme (oui / non) | Libre accès, frais | Données et code | Usage de l'IA | Prépublications | Délais annoncés | Adresse et date de consultation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Revues les plus citées dans references.bib :
Vérification du sérieux (éditeur, indexation, comité, frais) :

### Choix
Premier choix, et pourquoi :
Deuxième choix :
Approuvé par (auteurs, direction), le :

### Consignes aux auteurs (dans les mots de la revue)
| N° | Exigence | Adresse, date | Fichier qui y répond | Fait |
| --- | --- | --- | --- | --- |

### Version anonyme (si demandée)
- [ ] Noms, affiliations, remerciements et financement retirés
- [ ] Autocitations à la troisième personne
- [ ] Aucun lien vers le dépôt du projet
- [ ] Propriétés du fichier vérifiées

### Déclarations
| Déclaration | Demandée par la revue (oui / non) | Texte préparé à partir de | Relue et signée par l'auteur le |
| --- | --- | --- | --- |
| Usage de l'IA | | journal de recherche | |
| Éthique (numéro ou exemption) | | section 23 | |
| Financement | | | |
| Conflits d'intérêts | | | |
| Contributions des auteurs | | section 39 | |
| Disponibilité des données | | section 23 | |

### Dossier de réplication
Contenu de replication/ :
Données non partagées, raison, et comment les obtenir :
Testé sur une machine propre par l'auteur le :            Résultats identiques (oui / non) :
Entrepôt, licence et moment du dépôt :

### Lettre à l'éditeur
Écrite par (auteur / agent) :            Relue par l'auteur le :

### Soumission (faite par l'auteur)
Version soumise (identifiant Git) :            Dossier : soumission/AAAA-MM-JJ_revue/
Date :            Numéro du manuscrit :
L'article entre dans un mémoire ou une thèse : insertion permise par la revue (oui / non, source) :
```
