---
ordre: 13
fichier: "cartes/13_devis.md"
phase: "02 Devis"
tache: "Rédiger le devis"
livrable: "Le devis complet, au gabarit exigé."
termine_quand: "La première page répond aux trois questions du lecteur ; la méthode nomme sources, opérations et tests de validité ; pour chaque hypothèse, le texte ou la figure dit quel résultat la contredirait ; 2000 mots au plus."
validation_requise: false
couverture: "Documentée"
prealables: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
section_du_projet: 13
ressources: ["fiches/fiche_13.md", "fiches/fiche_01.md", "fiches/fiche_15.md", "fiches/gabarit_fesp.md"]
---

# 13. Rédiger le devis

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/12_menaces.md`. Carte suivante : `cartes/14_approbation_devis.md`.

## Format par défaut

- **Environ 2000 mots, jamais plus.** Le devis peut être plus court. Le compte porte sur le texte et les notes ; il exclut la page titre, les titres, la figure et la bibliographie. Il est inscrit en tête du texte.
- **Quatre sections**, comme dans un devis de séminaire de deuxième cycle : 1. Introduction ; 2. Cadre théorique et hypothèses ; 3. Données et méthodes ; 4. Limites ; puis les références.
- **Une figure des mécanismes** dans le cadre théorique : un modèle par explication, et pour chacun le résultat qui le contredirait.
- **Citations auteur-date avec la page**, bibliographie au style du modèle.
- Pas de section de conclusion ni d'échéancier, sauf si une consigne les demande.
- Une consigne du programme, d'un cours ou de la direction prime sur ce format.

## But

Transformer les sections 1 à 12 de `documentation/projet_de_recherche.md` en un devis complet, au gabarit exigé, rédigé paragraphe par paragraphe sous la supervision de l'auteur.

## Ce qu'il faut avoir avant

- Les sections 1 à 12 de `documentation/projet_de_recherche.md`, validées (les sections « sans objet » comprises).
- Les consignes du devis : celles du programme, du cours ou de la direction.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- Le devis : fichier `redaction/devis.qmd`, et sa bibliographie `redaction/references.bib`. Si les consignes imposent un autre format, il prime.
- `documentation/projet_de_recherche.md`, section 13 « Devis » : le plan, la table de correspondance et le suivi des critiques.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Quarto | Rédiger le devis et produire le PDF ou le fichier Word | Outil de rédaction du livre d'outils |
| Zotero, avec Better BibTeX | Exporter la bibliographie ; vérifier que chaque référence citée y figure | Seul lieu des références (`CLAUDE.md`) ; Better BibTeX est l'outil nommé dans les instructions du gabarit FESP |
| Fichier `documentation/projet_de_recherche.md` | Plan, correspondance et suivi | Document du projet, versionné dans le dépôt |

Le gabarit FESP (`fiches/gabarit_fesp.md`) sert au mémoire, à la thèse ou à l'essai, pas au devis : il ne s'applique ici que si les consignes le demandent.

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Assembler sous chaque titre ce que l'auteur a déjà écrit ; vérifier les références (étapes 4 et 8) | Haiku |
| Conduire la carte, dresser le plan, rédiger les paragraphes demandés, critiquer la forme (étapes 1 à 3, 5, 7, 9 et 10) | Sonnet |
| Critiquer l'argument de méthode, section par section (étape 6) | Opus |
| Relire le devis entier avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 1 à 12. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Confirmer le format.** Partir du format par défaut ci-dessus. Demander à l'auteur si une consigne particulière s'y ajoute ou le remplace : sections imposées, style de citation, format du fichier, date de remise, déclaration d'IA. Fixer dès maintenant un budget de mots par section, dont le total ne dépasse pas 2000.
3. **Dresser le plan et la correspondance.** Pour chaque section du devis, dire de quelles sections de `documentation/projet_de_recherche.md` elle se nourrit. Signaler toute section du devis sans matériau, et tout matériau sans place.
4. **Assembler le matériau.** Sous chaque titre du devis, recopier ce que l'auteur a déjà écrit dans les sections correspondantes, sans le réécrire, avec la mention de sa provenance. Marquer les trous « à écrire ».
5. **Faire rédiger l'auteur, section par section.** L'auteur peut écrire lui-même, ou demander à l'agent de rédiger selon la règle de rédaction de `CLAUDE.md` : dans le style de l'auteur (l'agent demande s'il a un skill de style, et l'ajoute si c'est le cas ; sinon, il écrit simplement), à partir du matériau assemblé à l'étape 4 et des sources de Zotero seulement, un paragraphe à la fois. Pour chaque paragraphe, l'agent indique les sections et les sources sur lesquelles il repose, donne son nombre de mots, puis s'arrête ; l'auteur accepte, corrige ou refuse. La première page s'écrit en dernier, une fois le reste stable.
6. **Critiquer chaque section avec la liste de vérification.**
   - Première page : répond-elle aux trois questions du lecteur (ce qu'on apprendra, pourquoi c'est utile, comment on saura que c'est valide) ?
   - État des connaissances : ciblé sur ce à quoi le projet ajoute, à jour, positions adverses comprises ?
   - Méthode : est-ce un argument, et non une liste de tâches ? Nomme-t-elle les sources, les opérations, les techniques d'analyse et les tests de validité ?
   - Aucune formule du type « examiner la relation entre x et y ».
   - Données : dit-on comment elles seront produites et obtenues ?
   - Sélection : les règles, les biais prévisibles et ce qui est fait pour chacun sont-ils écrits ?
   - Devis comparatif : les cas éclairent-ils la question, et l'auteur peut-il mener les deux volets ?
   - Retour à la question : le texte dit-il, pour chaque hypothèse, quel résultat la contredirait ? Dans le format par défaut, c'est la figure des mécanismes et la fin du cadre théorique qui le portent, puisqu'il n'y a pas de conclusion.
7. **Écrire les limites.** Elles reprennent les menaces non écartées de la section 12, et disent à qui les conclusions s'appliquent. Un échéancier ne s'ajoute que si une consigne le demande. Si l'étude implique des participants, l'approbation éthique est mentionnée ; la documentation ne la couvre pas : écrire « à sourcer ».
8. **Vérifier les références.** Chaque source citée dans le texte existe dans Zotero ; chaque citation exacte a sa page ; aucune référence non lue par l'auteur. Dresser la liste des écarts ; l'auteur corrige.
9. **Compter, alléger et laisser reposer.** Compter les mots de chaque section selon la règle du format. Au-dessus de 2000, dire à l'auteur de combien et proposer où couper ; l'auteur coupe. Ne jamais ajouter de texte pour atteindre 2000. Retirer le jargon inutile, déplacer le matériel technique en note ou en annexe. Proposer à l'auteur de laisser le texte quelques jours avant la dernière relecture. Si une déclaration d'IA est exigée, la préparer à partir de `documentation/journal_de_recherche.md` ; l'auteur la valide.
10. **Écrire et s'arrêter.** Compiler le fichier et vérifier le résultat avant de dire que c'est fini. Noter au journal des décisions les choix de structure, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes. La carte suivante est `cartes/14_approbation_devis.md`.

## Ce que l'agent ne fait pas

- Rédiger plus d'un paragraphe à la fois, ou passer au suivant sans l'accord de l'auteur.
- Rédiger sans note ni source à l'appui, ou décider à la place de l'auteur de ce que le texte affirme.
- Ajouter une référence, un chiffre ou une citation qui ne vient pas des sections validées ou de Zotero.
- Combler un trou par du texte générique : un trou reste marqué « à écrire ».
- Annoncer que le devis est prêt sans l'avoir compilé et relu.
- Laisser passer un devis de plus de 2000 mots, ou allonger un devis plus court.

## Fichiers du dépôt à consulter

- `fiches/fiche_13.md`, pour les règles de rédaction du devis.
- `fiches/fiche_01.md`, pour les trois questions du lecteur.
- `fiches/fiche_15.md`, pour écrire les limites.
- `fiches/gabarit_fesp.md`, pour le gabarit du mémoire, si les consignes le demandent.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés.

**Étape 5 et étape 6, la première page**

> "So, say what you have to say immediately, crisply, and forcefully. The opening paragraph, or the first page at most, is your chance to grab the reviewer's attention. Use it." (Przeworski et Salomon 1995, p. 1)

**Étape 6, l'état des connaissances**

> "They need not constitute a review of the literature but a sharply focused view of the specific body or bodies of knowledge to which you will add." (Przeworski et Salomon 1995, p. 2)

**Étape 6, la méthode**

> "Second, a methodology is not just a list of research tasks but an argument as to why these tasks add up to the best attack on the problem." (Przeworski et Salomon 1995, p. 3)

> "Be as specific as you possibly can be about the activities you plan to undertake to collect information, about the techniques you will use to analyze it, and about the tests of validity to which you commit yourself. Most proposals fail because they leave reviewers wondering what the applicant will actually do. Tell them! Specify the archives, the sources, the respondents, and the proposed techniques of analysis." (Przeworski et Salomon 1995, p. 3)

> "Some popularly-used phrases fall short of identifying recognizable research operations. For example, I will look at the relation between x and y is not informative." (Przeworski et Salomon 1995, p. 3)

**Étape 6, les données et la sélection**

> "The most important rule for all data collection is to report how the data were created and how we came to possess them." (King, Keohane et Verba 1994, p. 51)

> "In any case, all studies should include a section or chapter carefully explicating the assignment and selection processes. This discussion should include the rules used, an itemization of all foreseeable hidden sources of bias and what, if anything, was done about each." (King, Keohane et Verba 1994, p. 199)

**Étape 6, le devis comparatif**

> "In evaluating a comparative proposal, readers ask whether the cases are chosen in such a way that their similarities and differences illuminate the central question. And is the proposer in a position to execute both legs of the comparison?" (Przeworski et Salomon 1995, p. 4)

**Étape 6, la conclusion**

> "A well-composed proposal, like a sonata, usually ends by alluding to the original theme. How will research procedures and their products finally connect with the central question? How will you know if your idea was wrong or right?" (Przeworski et Salomon 1995, p. 4)

**Étape 8, les références**

> "Many proposals fail because the references are incomplete or outdated. Missing even a single reference can be very costly if it shows failure to connect with research directly relevant to one's own." (Przeworski et Salomon 1995, p. 2)

**Étape 9, le style et le temps de repos**

Peu de jargon, matériel technique en annexe : Przeworski et Salomon 1995, p. 2 (résumé ; citations exactes dans `cartes/04_validation_sujet.md`).

> "Start early. Begin thinking about your topic well in advance and make it a habit to collect references while you work on other tasks. Write a first draft at least three months in advance, revise it, show it to colleagues. Let it gather a little dust, collect colleagues' comments, revise it again." (Przeworski et Salomon 1995, p. 4)

Déclaration d'IA : voir `CLAUDE.md`, section « Journal de recherche ».

**Sans source dans la documentation (choix à confirmer)**

- Le format par défaut (2000 mots au plus, quatre sections, figure des mécanismes) : pas une règle tirée d'un texte ; la structure suit un devis de séminaire de deuxième cycle. La correspondance entre ces quatre sections et les sections de `documentation/projet_de_recherche.md` est un choix du workflow.
- Écrire la première page en dernier.
- L'emplacement et le format du fichier (`redaction/devis.qmd`).
- L'approbation éthique : non couverte par la documentation.

**Références complètes**

- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). 2026. *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : section 13 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 12.

```markdown
## 13. Devis

### Consignes
Format par défaut : 2000 mots au plus (texte et notes ; hors page titre, titres, figure, bibliographie) ; quatre sections ; citations auteur-date avec page.
Consigne particulière qui s'ajoute ou remplace (source) :
Format du fichier :   Date de remise :
Déclaration d'IA exigée (oui / non) :

### Plan et correspondance
| Section du devis | Contenu | Se nourrit des sections | Budget de mots | Mots écrits | Critiquée |
| --- | --- | --- | --- | --- | --- |
| 1. Introduction | Problème, pourquoi il compte, lacunes de la littérature, question, annonce des hypothèses et des données | 1, 2, 3, 5 | | | |
| 2. Cadre théorique et hypothèses | Concepts, un modèle par explication, hypothèses, contrôle, figure des mécanismes avec ce qui contredirait chaque modèle | 5, 7, 8, 9 | | | |
| 3. Données et méthodes | Sources, population, définition des groupes, tailles d'échantillon, mesures, comparaisons et leur postulat | 6, 10, 11 | | | |
| 4. Limites | Menaces non écartées, portée des conclusions | 12 | | | |
| Références (hors compte) | | Zotero | | | |
| Total (2000 au plus) | | | | | |

### Liste de vérification
- [ ] La première page répond aux trois questions du lecteur
- [ ] L'état des connaissances est ciblé, à jour, positions adverses comprises
- [ ] La méthode est un argument ; sources, opérations, techniques et tests de validité sont nommés
- [ ] Aucune formule « examiner la relation entre x et y »
- [ ] La production des données est décrite
- [ ] Les règles de sélection et les biais prévisibles sont écrits
- [ ] Si comparatif : les cas éclairent la question, et les deux volets sont faisables
- [ ] Pour chaque hypothèse, le texte ou la figure dit quel résultat la contredirait
- [ ] 2000 mots au plus, compte inscrit en tête du texte
- [ ] Chaque référence citée est dans Zotero et a été lue ; chaque citation a sa page
- [ ] Le fichier compile, et le résultat a été relu

### Écarts de références à corriger
-
```
