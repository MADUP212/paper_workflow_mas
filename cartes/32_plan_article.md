---
ordre: 32
fichier: "cartes/32_plan_article.md"
phase: "07 Rédaction"
tache: "Faire le plan de l'article"
livrable: "Plan par section avec longueur cible, calé sur 5 articles de la revue visée."
termine_quand: "La liste des titres de section se lit comme un résumé de l'argument."
validation_requise: false
couverture: "Documentée"
prealables: [7, 19, 29, 30, 31]
section_du_projet: 32
ressources: ["fiches/fiche_14.md"]
---

# 32. Faire le plan de l'article

Phase 07 « Rédaction ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/31_robustesse_limites.md`. Carte suivante : `cartes/33_methode_resultats.md`.

## But

Fixer le plan de l'article avant de rédiger : le ou les points qu'il défend, des titres de section qui les disent, la place donnée à chaque section, et l'endroit de chaque tableau et de chaque figure.

## Ce qu'il faut avoir avant

- Les sections 29 (résultats), 30 (figures) et 31 (robustesse et limites) de `documentation/projet_de_recherche.md`, validées.
- Les sections 7 (hypothèses) et 19 (plan de la revue de littérature).
- Une revue visée, au moins provisoire, et cinq de ses articles récents dans Zotero, avec leur PDF.
- Le journal de recherche à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 32 « Plan de l'article ».
- Le squelette du manuscrit : `redaction/article.qmd`, avec ses titres de section et rien d'autre.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Zotero (API) | Lire la structure de cinq articles de la revue visée | `CLAUDE.md` |
| Quarto | Le squelette du manuscrit, qui compile en PDF ou en DOCX | Livre d'outils (ch. 8) : certaines revues exigent le DOCX, que Quarto produit |
| Fichier `documentation/projet_de_recherche.md` | Section 32 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Relever la structure et les longueurs de cinq articles de la revue visée (étape 3) | Haiku |
| Conduire la carte, dresser la correspondance, créer le squelette (étapes 1, 2, 7 à 12) | Sonnet |
| Raisonner avec l'auteur le point de l'article, les titres et la répartition de l'espace (étapes 4 à 6) | Opus |
| Relire le plan avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche et les sections 7, 19 et 29 à 31. Si les résultats ou les limites ne sont pas validés, s'arrêter et le dire.
2. **Lire les consignes de la revue visée.** Longueur, sections imposées, format du fichier, style de citation, nombre de tableaux et de figures, règles sur l'IA. Vérifier aussi que la revue publie bien le type de méthode de l'article. Le choix définitif de la revue se fait à la phase 09 ; ici, elle sert de cible.
3. **Caler le plan sur cinq articles de cette revue.** Pour chacun : les titres de section, la longueur approximative de chaque section, la place de la revue de littérature, le nombre de tableaux et de figures. Présenter le relevé ; ne pas en tirer une règle.
4. **Faire dire le point de l'article.** Un point, avec quelques points d'appui, plutôt que plusieurs points sans lien. L'auteur l'écrit en une ou deux phrases, à partir des résultats de la section 29 et de la contribution annoncée à la section 5. Si les résultats ne soutiennent pas le point prévu au devis, le dire.
5. **Écrire des titres de section qui disent le point.** Clairs, sans sigle, chacun résumant ce que la section établit. La liste des titres doit se lire comme un résumé de l'argument ; la reprendre jusqu'à ce que ce soit le cas.
6. **Répartir l'espace selon la contribution.** Un budget de mots par section, à la mesure de ce qu'elle apporte à l'argument, et non de l'effort qu'elle a coûté. Le total respecte la limite de la revue.
7. **Placer les tableaux et les figures.** Chacun sert un point précis ; dire lequel, et dans quelle section. Ce qui ne sert qu'à montrer qu'un travail a été fait va en annexe, ou sort.
8. **Dresser la correspondance.** Pour chaque section de l'article, les sections de `documentation/projet_de_recherche.md` qui la nourrissent. Signaler toute section sans matériau.
9. **Fixer l'ordre de rédaction.** Par défaut : méthode et résultats, puis discussion et conclusion, puis introduction, enfin références, résumé et titre.
10. **Si l'article entre dans un mémoire ou une thèse.** Rappeler la liste FESP de `cartes/04_validation_sujet.md`, et noter dès maintenant l'état de l'article, le rôle exact de l'auteur et les coauteurs, pour l'avant-propos.
11. **Créer le squelette.** Le fichier `redaction/article.qmd` avec les titres de section, les budgets en commentaire et l'emplacement des tableaux et des figures. Le compiler.
12. **Écrire et s'arrêter.** Reporter dans la section 32, noter au journal des décisions le point de l'article et la revue visée, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Décider du point de l'article à la place de l'auteur.
- Présenter comme point principal un résultat exploratoire.
- Rédiger des paragraphes : la rédaction commence avec `cartes/33_methode_resultats.md`.
- Imposer la structure d'une revue comme une règle générale.

## Fichiers du dépôt à consulter

- `fiches/fiche_14.md`, pour la liste de contrôle de King.
- `cartes/19_plan_revue.md`, pour la forme retenue pour la revue de littérature.
- `cartes/04_validation_sujet.md`, pour la liste FESP.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. King (2006) écrit pour une note de recherche quantitative fondée sur une réplication : ses consignes de longueur sont celles de son cours.

**Étape 2, les consignes de la revue**

> « Tout d'abord, il faut porter attention aux exigences des revues lors de la soumission d'articles scientifiques. » (Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8)

> « Pour ces raisons, et aussi pour faciliter la mise en page par les éditeurs, certaines revues scientifiques refusent les fichiers PDF et demandent que les soumissions soient faites en format DOCX, ce qui pose problème pour les utilisateurs de LaTeX mais pas ceux de Markdown ou Quarto. » (même chapitre)

Vérifier les méthodes que la revue publie réellement : Bennett, Barth et Rutherford 2003, p. 375 (résumé, sans citation).

**Étape 4, un petit nombre de points**

> "Your paper should address a substantive problem in your field of interest and contain one or a few clear points; one point with several supporting points is better than a lot of unrelated points." (King 2006, p. 119)

**Étape 5, des titres qui disent le point**

> "Heading titles should be clear, contain no acronyms, and should summarize the key point you are making in the section." (King 2006, p. 121)

> "While writing, keep revising the list of section headings until it looks like a table of contents that conveys your key point well even if one does not read the paper." (King 2006, p. 122)

**Étape 6, l'espace suit la contribution**

> "Space in your paper should be allocated in proportion to how much of a contribution it makes to changing the minds of someone in the literature about something important." (King 2006, p. 120)

**Étape 7, tableaux et figures**

> "Tables and figures should be included to make specific points, and to draw readers’ attention to these points. They are not included to demonstrate that you did something." (King 2006, p. 123)

**Sans source dans la documentation (choix à confirmer)**

- Caler le plan sur cinq articles de la revue visée : le nombre vient du Kanban.
- L'ordre de rédaction (étape 9) : il reprend l'ordre des cartes du Kanban.
- La correspondance avec les sections de `documentation/projet_de_recherche.md`.
- La structure d'un article qualitatif ou interprétatif : King vise une note quantitative ; pour un autre genre, les cinq articles de la revue visée servent de guide.

**Références complètes**

- Bennett, Andrew, Aharon Barth et Kenneth R. Rutherford. 2003. « Do We Preach What We Practice? A Survey of Methods in Political Science Journals and Curricula ». *PS: Political Science & Politics* 36 (3) : 373-378.
- Fortier-Chouinard, Alexandre, Étienne Proulx et Maxime Blanchard. 2026. « Outils de rédaction en sciences sociales numériques : les langages de balisage » (ch. 8). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.

## Gabarit : section 32 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 31.

```markdown
## 32. Plan de l'article

### Revue visée (cible provisoire)
Revue :            Publie ce type de méthode (oui / non, exemples) :
Longueur :            Sections imposées :            Format du fichier :
Style de citation :   Tableaux et figures :          Règles sur l'IA (lien, date) :

### Cinq articles de la revue
| Article (auteur, année) | Titres de section | Longueur par section | Place de la revue de littérature | Tableaux, figures |
| --- | --- | --- | --- | --- |

### Point de l'article (écrit par l'auteur)
Le point, en une ou deux phrases :
Points d'appui :
Concorde avec le devis (oui / non, pourquoi) :

### Plan
| Section, avec un titre qui dit le point | Ce qu'elle établit | Se nourrit des sections | Budget de mots | Tableaux et figures, et le point que chacun sert |
| --- | --- | --- | --- | --- |

Total (limite de la revue) :
- [ ] La liste des titres se lit comme un résumé de l'argument
- [ ] Aucun titre ne contient de sigle
- [ ] Chaque tableau et chaque figure sert un point précis

Annexes :
Ordre de rédaction :

### Si l'article entre dans un mémoire ou une thèse
État de l'article :            Rôle exact de l'auteur :            Coauteurs :
Squelette compilé le :
```
