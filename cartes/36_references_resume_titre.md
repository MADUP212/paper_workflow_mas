---
ordre: 36
fichier: "cartes/36_references_resume_titre.md"
phase: "07 Rédaction"
tache: "Références, résumé et titre"
livrable: "Bibliographie Zotero propre, résumé au gabarit de Gilardi, trois titres candidats."
termine_quand: "Chaque citation du texte a sa notice Zotero vérifiée et le fichier compile sans référence manquante ; les six fonctions du résumé sont présentes ; un titre est retenu par l'auteur."
validation_requise: false
couverture: "Partielle"
prealables: [32, 33, 34, 35]
section_du_projet: 36
ressources: ["fiches/fiche_14.md", "fiches/outils.md", "mise_en_place.md"]
---

# 36. Références, résumé et titre

Phase 07 « Rédaction ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/35_introduction.md`. Carte suivante : `cartes/37_relecture_fond.md`.

## But

Fermer le manuscrit : une bibliographie où chaque référence vient de Zotero et a été vérifiée, un résumé écrit au gabarit de Gilardi, et un titre qui dit le point de l'article.

## Ce qu'il faut avoir avant

- La décision de départ sur l'usage de l'IA, dans `documentation/journal_de_recherche.md`.
- `redaction/article.qmd` complet : introduction, méthode, résultats, discussion et conclusion validées (sections 33 à 35 de `documentation/projet_de_recherche.md`).
- La section 32 (plan, revue visée et ses consignes).
- L'accès de l'agent à Zotero (`mise_en_place.md`).

## Où ça va

- `redaction/references.bib` : exporté de Zotero, jamais écrit à la main.
- `redaction/article.qmd` : le résumé, le titre, les mots-clés.
- `documentation/projet_de_recherche.md`, section 36 « Références, résumé et titre ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Zotero, et son export en `.bib` | Seule source des références ; export du fichier `redaction/references.bib` | `CLAUDE.md` ; livre d'outils, ch. 5 |
| Better BibTeX (extension de Zotero) | Garder le `.bib` à jour automatiquement, si le projet est partagé par Git | Livre d'outils, ch. 5 : l'export natif suffit le plus souvent ; l'extension sert à la synchronisation continue |
| Quarto, fichier `redaction/article.qmd` | Citer par clé (`[@cle, p. 12]`) ; la compilation signale toute clé absente du `.bib` | Livre d'outils, ch. 8 |
| doi.org et Crossref (API) | Comparer les métadonnées d'une notice à celles de son DOI | À tester au premier usage (`mise_en_place.md`) |
| Fichier `documentation/projet_de_recherche.md` | Section 36 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Lister les clés citées, les comparer au `.bib`, comparer chaque notice à son DOI, relever les résumés et les titres de la revue visée (étapes 2 à 4, 6 et 10) | Haiku |
| Conduire la carte, remplir le gabarit du résumé avec l'auteur, rédiger ou critiquer, proposer les titres (étapes 1, 5, 7 à 9, 11 à 13) | Sonnet |
| Vérifier que le résumé et le titre ne disent rien de plus que l'article (étape 9) | Opus |
| Relire avant validation | Fable |

Qui rédige dépend de la décision de départ (`CLAUDE.md`). Le titre est choisi par l'auteur.

## Instructions pour l'agent

**Partie A, les références**

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et les sections 32 à 35. Si l'introduction n'est pas validée, s'arrêter et le dire.
2. **Lister ce qui est cité.** Relever toutes les clés de citation de `redaction/article.qmd`, y compris dans les notes, les tableaux et les légendes. Relever aussi toute référence écrite à la main dans le texte (auteur et année sans clé) : chacune doit devenir une clé.
3. **Comparer au `.bib`.** Trois listes : clés citées absentes du `.bib` ; notices du `.bib` jamais citées ; doublons (même texte sous deux clés). L'auteur ajoute dans Zotero ce qui manque, à partir du DOI, puis réexporte. Le `.bib` ne garde que les références citées.
4. **Vérifier chaque notice.** Pour chaque référence qui a un DOI, comparer auteurs, année, titre, revue, volume, numéro et pages aux métadonnées du DOI. Pour un livre ou un chapitre sans DOI, l'auteur vérifie sur l'exemplaire ou sur la notice de l'éditeur. Tout écart est listé ; l'auteur le corrige dans Zotero, jamais dans le `.bib`.
5. **Vérifier que chaque référence a été lue.** Une référence citée a une note de lecture dans Zotero, ou l'auteur confirme l'avoir lue. Une citation exacte porte sa page, et se retrouve dans le PDF. Une référence que personne n'a lue est retirée, ou lue.
6. **Appliquer le style de la revue.** Relever le style demandé (fichier CSL) dans les consignes. Compiler. La compilation doit se terminer sans clé manquante ; relire ensuite la bibliographie produite, ligne par ligne, pour les majuscules, les noms composés et les caractères accentués.

**Partie B, le résumé**

7. **Caler sur la revue visée.** Relever dans cinq articles de la revue : nombre de mots, un paragraphe ou résumé structuré, éléments absents ou déplacés. Noter la limite de mots des consignes.
8. **Remplir le gabarit de Gilardi, une phrase par fonction** : importance ; lacune ; angle ; devis, données et méthode ; résultats ; portée. Chaque phrase reprend une section déjà validée (voir le gabarit plus bas), dans ses mots. Les résultats peuvent prendre deux ou trois phrases si la limite le permet. Puis ajuster à la limite de la revue.
9. **Vérifier le résumé contre l'article.** Chaque résultat annoncé se retrouve dans la section des résultats, avec le même chiffre et le même langage causal (section 10). La portée ne dépasse pas celle de la discussion. Le résumé se comprend seul : pas de référence, pas d'acronyme non défini.

**Partie C, le titre et les mots-clés**

10. **Relever les titres de la revue visée** : longueur, forme, limite de caractères des consignes.
11. **Proposer trois titres**, un de chaque forme : titre et sous-titre ; question ; phrase déclarative. Chacun dit le point de l'article, pas une liste de sujets ni « l'effet de A sur B ». L'auteur choisit, et peut demander l'avis de collègues.
12. **Choisir les mots-clés** que la revue demande, à partir des concepts de la section 8 et des termes de recherche de la section 16.
13. **Écrire et s'arrêter.** Reporter dans la section 36, ajouter une entrée à `documentation/journal_de_recherche.md` (ce que l'agent a vérifié et rédigé, ce que l'auteur a changé), passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Écrire ou compléter une référence de mémoire. Une notice vient de Zotero, et ses métadonnées d'un DOI ou d'un exemplaire.
- Modifier `redaction/references.bib` à la main, ou modifier ou supprimer une notice dans Zotero : il liste les écarts, l'auteur corrige.
- Garder une référence que personne n'a lue.
- Annoncer dans le résumé ou le titre un résultat, une cause ou une portée que l'article ne soutient pas.
- Allonger le titre pour y placer des mots-clés.
- Choisir le titre à la place de l'auteur.

## Fichiers du dépôt à consulter

- `fiches/fiche_14.md`, pour ce que King dit du titre et du résumé.
- `fiches/outils.md`, pour Zotero et le fichier `.bib`.
- `mise_en_place.md`, pour l'accès à Zotero, à doi.org et à Crossref.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

**Étapes 2 à 6, les références**

Le livre d'outils, chapitre 5 :

> « Il est recommandé de maintenir dans le fichier `.bib` uniquement les références utilisées, organisées par ordre alphabétique, afin de faciliter la collaboration et le partage des ressources. » (Pelletier et Foisy 2026, ch. 5, « Choix éditorial : pourquoi Zotero ? »)

> « Cette méthode native est suffisante pour la grande majorité des usages. Pour les projets partagés via des systèmes de versionnement comme *GitHub*, Better BibTeX offre une option supplémentaire. En choisissant le format `Better BibLaTeX` et en cochant `[x] Keep updated`, le fichier `.bib` sera mis à jour automatiquement chaque fois que de nouvelles références seront ajoutées à *Zotero*. » (Pelletier et Foisy 2026, ch. 5, « Génération du fichier .bib »)

Chapitre 8, sur la compilation comme contrôle :

> « De plus, si l'une des sources citées n'est pas incluse dans la bibliographie, une erreur s'affiche, permettant d'identifier le problème plutôt que de se retrouver avec une référence manquante. » (Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8, « Référencement »)

La compilation vérifie qu'une clé existe, pas que la notice est exacte : d'où l'étape 4.

Chapitre 9, pourquoi l'agent n'écrit aucune référence de mémoire :

> « Un grand modèle de langage repose sur le même principe, à ceci près que la prédiction porte sur le mot suivant. À partir du texte qui précède, le modèle choisit la suite la plus probable. Rien dans ce calcul ne vérifie l'exactitude du résultat, ce qui explique qu'un modèle puisse produire une référence bibliographique qui n'existe pas. » (Rivest, Foisy et Cadieux 2026, ch. 9, « Définition et différents types d'IA »)

> "Many proposals fail because the references are incomplete or outdated. Missing even a single reference can be very costly if it shows failure to connect with research directly relevant to one's own." (Przeworski et Salomon 1995, p. 2)

**Étape 8, le gabarit du résumé**

Le gabarit de Gilardi est lui-même un résumé de six phrases. Texte intégral (page unique, téléchargée le 29 décembre 2026) :

> "Everyone agrees that this issue is really important. But we do not know much about this specific question, although it matters a great deal, for these reasons. We approach the problem from this perspective. Our research design focuses on these cases and relies on these data, which we analyze using this method. Results show what we have learned about the question. They have these broader implications." (Gilardi 2021)

Les six noms de fonction (importance, lacune, angle, devis et données, résultats, portée) sont un découpage du workflow, pas des mots de Gilardi.

King donne une autre consigne, pour une note de recherche :

> "Include a one-paragraph abstract, no longer than 150 words, on the page following the title page. [...] The point of the abstract is to drive home to readers your main contribution and “who’s mind you’re going to change about what.”" (King 2006, p. 122)

Ordre de priorité : la limite de la revue visée ; puis le gabarit de Gilardi ; la limite de 150 mots de King ne vaut que si la revue n'en fixe pas.

**Étape 9, ne pas dépasser l'article**

> "we should avoid forging sweeping conclusions from weak data." (King, Keohane et Verba 1994, p. 32)

**Étape 11, le titre**

> "Your title should convey *your* key point by summarizing clearly your argument or angle. An appropriate title is not a list of topics or “the effect of A on B.”" (King 2006, p. 122)

**Sans source dans la documentation (choix à confirmer)**

- La comparaison de chaque notice aux métadonnées de son DOI (étape 4) et la règle « une référence que personne n'a lue est retirée, ou lue » (étape 5) : ajouts du workflow.
- Les trois formes de titre, et l'habitude de relever cinq résumés et cinq titres de la revue visée : pratique retenue, sans source citée.
- Le lien entre la longueur d'un titre et le nombre de citations est contesté ; la carte n'en tire aucune règle (pratique retenue, sans source vérifiée).
- La documentation ne donne pas de procédure pour appliquer un style de citation (fichier CSL) dans Quarto : à vérifier dans la documentation de Quarto au premier usage.

**Références complètes**

- Fortier-Chouinard, Proulx et Blanchard. 2026. « Outils de rédaction en sciences sociales numériques : les langages de balisage » (ch. 8). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Gilardi, Fabrizio. 2021. « Good Abstracts: A Template ». 24 février 2021. [https://fabriziogilardi.org/media/files/good-abstracts.pdf](https://fabriziogilardi.org/media/files/good-abstracts.pdf)
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.
- Pelletier, Camille et Laurence-Olivier M. Foisy. 2026. « Outils de synthèse de la connaissance et de gestion des références : pour une revue de littérature rigoureuse et publiable » (ch. 5). Dans le même ouvrage.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Rivest, Foisy et Cadieux. 2026. « Outils d'intelligence artificielle » (ch. 9). Dans le même ouvrage.

## Gabarit : section 36 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 35.

```markdown
## 36. Références, résumé et titre

### Références
Clés citées dans le texte :            Notices dans references.bib :
| Problème | Clé ou référence | Correction (faite par l'auteur dans Zotero) | Date |
| --- | --- | --- | --- |
| Citée, absente du .bib | | | |
| Dans le .bib, jamais citée | | | |
| Doublon | | | |
| Écart avec les métadonnées du DOI | | | |
| Sans note de lecture, lecture non confirmée | | | |
| Citation exacte sans page | | | |

Style de la revue (fichier CSL) :
Compilation sans clé manquante le :            Bibliographie relue ligne par ligne par :

### Résumés de la revue visée
| Article (auteur, année) | Mots | Paragraphe ou structuré | Éléments absents ou déplacés |
| --- | --- | --- | --- |

Limite de mots des consignes :            Format retenu :

### Résumé au gabarit de Gilardi
| Phrase | Fonction | Reprend la section | Mon texte |
| --- | --- | --- | --- |
| 1 | Importance | 1 | |
| 2 | Lacune | 2 | |
| 3 | Angle | 3, 7 | |
| 4 | Devis, données, méthode | 33 | |
| 5 | Résultats (une à trois phrases) | 29, 34 | |
| 6 | Portée | 34 | |

Mots :            Écrit par (auteur / agent) :            Changé par l'auteur :

### Vérification du résumé
- [ ] Les six fonctions sont présentes
- [ ] Chaque résultat annoncé est dans l'article, avec le même chiffre
- [ ] Même langage causal que la section 10 ; portée égale à celle de la discussion
- [ ] Se comprend seul : pas de référence, pas d'acronyme non défini
- [ ] Limite de mots respectée

### Titres de la revue visée
| Article | Titre | Mots | Forme |
| --- | --- | --- | --- |

Limite des consignes :

### Titres candidats
| Forme | Titre | Mots | Dit le point de l'article (oui / non) |
| --- | --- | --- | --- |
| Titre et sous-titre | | | |
| Question | | | |
| Phrase déclarative | | | |

Titre retenu par l'auteur, et pourquoi :
Mots-clés :
```
