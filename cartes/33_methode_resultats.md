---
ordre: 33
fichier: "cartes/33_methode_resultats.md"
phase: "07 Rédaction"
tache: "Rédiger la méthode et les résultats"
livrable: "Sections méthode et résultats."
termine_quand: "La production des données, la sélection des cas et les mesures sont décrites assez précisément pour être refaites ; chaque chiffre du texte concorde avec les tableaux."
validation_requise: false
couverture: "Partielle"
prealables: [10, 11, 21, 22, 25, 26, 28, 29, 30, 31, 32]
section_du_projet: 33
ressources: ["fiches/fiche_14.md", "fiches/fiche_13.md", "fiches/fiche_20.md"]
---

# 33. Rédiger la méthode et les résultats

Phase 07 « Rédaction ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/32_plan_article.md`. Carte suivante : `cartes/34_discussion_conclusion.md`.

## But

Écrire la section de méthode, assez précise pour que quelqu'un d'autre puisse refaire l'étude, et la section de résultats, où chaque chiffre sort du code et où chaque test prévu est rapporté.

## Ce qu'il faut avoir avant

- La décision de départ sur l'usage de l'IA, inscrite dans `documentation/journal_de_recherche.md` (voir `CLAUDE.md`).
- La section 32 « Plan de l'article » et le squelette du manuscrit.
- Les sections 10, 11, 21, 22, 25, 26 et 28 à 31 de `documentation/projet_de_recherche.md`, validées.

## Où ça va

- Le manuscrit : `redaction/article.qmd`, sections de méthode et de résultats.
- `documentation/projet_de_recherche.md`, section 33 « Méthode et résultats » : la correspondance, le suivi par paragraphe, la vérification des chiffres.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Quarto | Le texte, le code et ses résultats dans le même document ; chiffres, tableaux et figures insérés par le code | Wickham et al., R for Data Science, ch. « Quarto » ; livre d'outils (ch. 8) |
| Zotero, avec Better BibTeX | Références, dont celles des jeux de données | `CLAUDE.md` |
| Skill de style de l'auteur, s'il en a un | Si la décision de départ permet à l'agent de rédiger : l'agent demande à l'auteur s'il en a un et l'ajoute | `CLAUDE.md` |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Assembler sous chaque titre le matériau des sections validées ; vérifier chaque chiffre du texte contre les sorties du code (étapes 2 et 8) | Haiku |
| Conduire la carte ; rédiger les paragraphes demandés, si la décision de départ le permet ; critiquer la forme (étapes 1, 4 à 7, 9 à 12) | Sonnet |
| Juger si la méthode décrite suffit pour refaire l'étude, et si les résultats disent plus que ce que l'analyse permet (étapes 3 et 7) | Opus |
| Relire les deux sections avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche, dont la décision sur l'usage de l'IA, puis la section 32. Si le plan de l'article n'est pas validé, s'arrêter et le dire.
2. **Assembler le matériau de la méthode.** Sous chaque titre, ce qui est déjà validé, avec sa provenance : les données et la façon dont elles ont été produites (section 25) ; les cas ou l'échantillon et la règle de sélection (section 11) ; les mesures et les règles de codage (section 21) ; la préparation, avec le compte des exclusions (section 26) ; la stratégie d'identification et son postulat (section 10) ; le modèle, les erreurs types et les tests (sections 22 et 28) ; les écarts au plan d'analyse.
3. **Passer le test de la réplication.** Quelqu'un qui n'a que le texte, l'annexe et le dépôt pourrait-il refaire l'étude ? Lister ce qui manque : une règle de codage, l'origine d'une donnée, le calcul d'un indice, l'unité d'analyse.
4. **Écrire la méthode, un paragraphe à la fois.** L'auteur écrit, ou demande à l'agent de rédiger, selon la décision de départ et la règle de rédaction de `CLAUDE.md`. Chaque paragraphe part du matériau de l'étape 2 ; la méthode se présente comme un argument (pourquoi ces choix répondent à la question), pas comme une liste de tâches. Dire aussi ce qui est exploratoire et ce qui s'écarte du plan.
5. **Aider le lecteur à connaître les données.** Des statistiques descriptives ou une figure des variables clés, avant tout modèle.
6. **Écrire les résultats, dans l'ordre des hypothèses.** Pour chacune : la quantité prévue, son intervalle et la phrase d'interprétation de la section 29. Tous les tests du plan sont rapportés, y compris ceux que les données n'appuient pas. Chaque tableau et chaque figure est appelé dans le texte, pour le point qu'il sert.
7. **Ne pas dire plus que l'analyse.** « Cause » et « effet » seulement si la section 10 le permet ; pas de commentaire sur les coefficients des contrôles ; pas d'explication du résultat ici, elle va dans la discussion.
8. **Faire produire chaque chiffre par le code.** Les nombres du texte sont insérés par le document, pas tapés. Vérifier que chaque chiffre du texte concorde avec les tableaux et les sorties ; dresser la liste des écarts.
9. **Décider de ce qui va en annexe.** Tableaux de régression complets, analyses de robustesse, livre de codes, détail de la préparation.
10. **Compter et compiler.** Les mots de chaque section contre leur budget ; compiler souvent, pour que les erreurs ne s'accumulent pas.
11. **Tenir le suivi.** Pour chaque paragraphe : qui l'a écrit, à partir de quelles sections, et ce que l'auteur a changé.
12. **Écrire et s'arrêter.** Reporter dans la section 33, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Rédiger si la décision de départ ne le permet pas, ou au-delà de ce qu'elle permet.
- Écrire un chiffre à la main, ou arrondir un résultat pour qu'il paraisse plus net.
- Omettre un test prévu, un écart au plan ou une exclusion.
- Décrire une étape de méthode qui n'a pas été faite, ou autrement qu'elle l'a été.
- Présenter une analyse exploratoire comme un test.

## Fichiers du dépôt à consulter

- `fiches/fiche_14.md`, pour la liste de contrôle de King.
- `fiches/fiche_20.md`, pour ce qu'il faut rapporter d'un modèle.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés.

**But, des procédures publiques**

> "2. The procedures are public. Scientific research uses explicit, codified, and public methods to generate and analyze data whose reliability can therefore be assessed." (King, Keohane et Verba 1994, p. 8)

**Étapes 2 et 3, ce que la méthode doit dire**

> "The most important rule for all data collection is to report how the data were created and how we came to possess them." (King, Keohane et Verba 1994, p. 51)

> "In any case, all studies should include a section or chapter carefully explicating the assignment and selection processes. This discussion should include the rules used, an itemization of all foreseeable hidden sources of bias and what, if anything, was done about each." (King, Keohane et Verba 1994, p. 199)

> "This means that you must be very precise about coding rules, where the data came from, how indices were computed, what the unit of analysis is, etc." (King 2006, p. 124)

**Étape 4, un argument, pas une liste**

> "Second, a methodology is not just a list of research tasks but an argument as to why these tasks add up to the best attack on the problem." (Przeworski et Salomon 1995, p. 3)

**Étape 5, faire connaître les données**

> "Understand your raw data prior to statistical modeling, and help your readers do so. Include graphics or descriptive statistics to help in this goal." (King 2006, p. 121)

**Étape 6, les résultats**

> "Tables and figures should be included to make specific points, and to draw readers’ attention to these points. They are not included to demonstrate that you did something." (King 2006, p. 123)

> "A negative result is as useful as a positive one; both can provide just as much information about the world." (King, Keohane et Verba 1994, p. 105, note 15)

Présenter la quantité d'intérêt avec son incertitude : King 2006, p. 124 (résumé, sans citation).

**Étape 7, ne pas dire plus que l'analyse**

> "Il est généralement impossible de tirer des conclusions causales d’un modèle de régression, à moins que X soit indépendant de ε." (Arel-Bundock 2021, p. 84)

**Étape 8, des chiffres produits par le code**

> "Quarto provides a unified authoring framework for data science, combining your code, its results, and your prose." (Wickham et al., R for Data Science, ch. « Quarto »)

> « Le langage de balisage peut ensuite indiquer le même chemin d'arborescence, de sorte qu'il n'est pas nécessaire de recopier-coller la figure à l'intérieur du document chaque fois que des changements y sont apportés ; la figure est mise à jour automatiquement. » (Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8)

**Étape 10, compiler souvent**

> « Une bonne façon de veiller à ce que les erreurs ne s'accumulent pas est de compiler fréquemment les documents en cours de production. » (Fortier-Chouinard, Proulx et Blanchard 2026, ch. 8)

**Sans source dans la documentation (choix à confirmer)**

- La structure de la section de méthode : la documentation dit ce qu'elle doit contenir, pas dans quel ordre. Les cinq articles de la revue visée servent de guide.
- La structure de la section de résultats pour un article qualitatif.
- La vérification systématique des chiffres du texte contre les sorties.
- Le suivi par paragraphe.

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Fortier-Chouinard, Alexandre, Étienne Proulx et Maxime Blanchard. 2026. « Outils de rédaction en sciences sociales numériques : les langages de balisage » (ch. 8). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e éd. [https://r4ds.hadley.nz/](https://r4ds.hadley.nz/)

## Gabarit : section 33 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 32.

```markdown
## 33. Méthode et résultats

Décision de départ sur la rédaction par l'agent (journal, date) :

### Méthode : ce qu'elle doit dire
| Élément | Section d'origine | Dans le texte ? | Assez précis pour être refait ? |
| --- | --- | --- | --- |
| Données, provenance, mode de production | 25 | | |
| Cas ou échantillon, règle de sélection, biais prévisibles | 11 | | |
| Mesures et règles de codage | 21 | | |
| Préparation, exclusions comptées | 26 | | |
| Stratégie d'identification et son postulat | 10 | | |
| Modèle, erreurs types, tests | 22, 28 | | |
| Écarts au plan d'analyse | 22, 28 | | |
| Unité d'analyse | 26 | | |

### Résultats : un bloc par hypothèse du plan
| Hypothèse | Quantité, intervalle | Appuyée ? | Tableau ou figure appelé | Phrase d'interprétation reprise de la section 29 |
| --- | --- | --- | --- | --- |

Analyses exploratoires rapportées, marquées comme telles :

### Suivi par paragraphe
| Section | Paragraphe | Écrit par (auteur / agent, modèle) | À partir des sections | Ce que l'auteur a changé | Mots |
| --- | --- | --- | --- | --- | --- |

### Vérifications
- [ ] Chaque chiffre du texte est produit par le code
- [ ] Les chiffres du texte concordent avec les tableaux et les figures
- [ ] Tous les tests du plan sont rapportés
- [ ] Aucun langage causal que la section 10 ne permet pas
- [ ] Le document compile
Écarts trouvés :
Annexes prévues :
```
