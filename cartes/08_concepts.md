---
ordre: 8
fichier: "cartes/08_concepts.md"
phase: "02 Devis"
tache: "Définir les concepts clés"
livrable: "Pour chaque concept : définition (genre et attributs), ce qu'il n'est pas, niveau d'abstraction."
termine_quand: "Aucun concept n'est étiré : la définition convient à tous les cas retenus."
validation_requise: false
couverture: "Documentée"
prealables: [3, 6, 7]
section_du_projet: 8
ressources: ["fiches/fiche_04.md", "fiches/principes.md"]
---

# 08. Définir les concepts clés

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/07_theorie_hypotheses.md`. Carte suivante : `cartes/09_graphe_causal.md`.

## But

Donner à chaque concept clé une définition explicite (genre et attributs), dire ce qu'il n'est pas, et le placer au niveau d'abstraction qui convient aux cas visés. Les indicateurs et leur validité viennent à la phase 04.

## Ce qu'il faut avoir avant

- Les sections 3 (question), 6 (but et type de devis) et 7 (théorie et hypothèses) de `documentation/projet_de_recherche.md`, validées.
- La collection Zotero `02_cadrage` avec ses fiches de lecture.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

`documentation/projet_de_recherche.md`, section 8 « Concepts clés ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Zotero (API) | Relever, dans les fiches et les PDF de `02_cadrage`, comment chaque texte définit le concept | Seul lieu des notes et des références (`CLAUDE.md` ; le livre d'outils, ch. 5) |
| Fichier `documentation/projet_de_recherche.md` | Section 8 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Relever les définitions existantes dans les textes lus (étape 3) | Haiku |
| Conduire la carte, faire écrire les définitions, vérifier la cohérence (étapes 1, 2, 4, 5, 8 et 9) | Sonnet |
| Placer le concept sur l'échelle d'abstraction et chercher l'étirement (étapes 6 et 7) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 3, 6 et 7. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Lister les concepts clés.** Ceux qui figurent dans la question et dans les hypothèses : la cause, l'effet, et ce qui délimite la population. Viser trois à six concepts. Un terme courant qui n'a pas de rôle dans l'argument n'a pas à être défini.
3. **Relever les sens existants.** Pour chaque concept, relever comment les textes de `02_cadrage` le définissent, avec la citation exacte et la page. Sans PDF lu, écrire « non lu ». Présenter les définitions côte à côte, avec leurs différences.
4. **Faire choisir et écrire la définition.** L'auteur écrit : le genre (la classe à laquelle le concept appartient), puis les attributs qui le distinguent des autres membres de cette classe. Il justifie son choix par le but et le contexte de sa recherche, pas par ce que le concept signifierait « réellement ». Une phrase ne suffit pas : préciser ce que la définition implique.
5. **Faire dire ce que le concept n'est pas.** Nommer les concepts voisins et la différence avec chacun. Donner un cas qui en fait clairement partie, un cas qui n'en fait clairement pas partie, et un cas limite avec la décision prise.
6. **Placer le concept sur l'échelle d'abstraction.** Reprendre de la section 6 les cas visés. Plus le concept doit couvrir de cas, moins il garde d'attributs. Test de l'étirement : si le concept couvre plus de cas que dans les textes d'origine sans qu'aucun attribut ait été retiré, il est étiré. Il doit garder au moins un attribut précis.
7. **Vérifier que la définition convient à tous les cas visés.** Passer les cas un à un. Si les cas sont hétérogènes au point que le concept n'y a pas le même sens, le noter pour `cartes/21_mesures.md`.
8. **Vérifier la cohérence.** Chaque concept garde le même mot et le même sens dans les sections 3, 7 et 8. Signaler chaque écart ; l'auteur corrige.
9. **Écrire et s'arrêter.** Reporter dans la section 8, noter au journal des décisions les définitions retenues et celles écartées, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Écrire une définition à la place de l'auteur, ou en proposer une de mémoire.
- Attribuer une définition à un texte sans citation exacte et page.
- Choisir des indicateurs ou des mesures : c'est la phase 04.
- Élargir un concept pour qu'il couvre un cas gênant.

## Fichiers du dépôt à consulter

- `fiches/fiche_04.md`, pour les quatre niveaux d'Adcock et Collier et le gabarit de définition.
- `fiches/principes.md`, pour le principe « former le concept avant de le mesurer ».
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. Sartori est cité selon l'article original (1033-1053).

**Pourquoi cette carte vient avant la mesure**

> "In this messy controversy about quantification and its bearing on standard logical rules we simply tend to forget that *concept formation stands prior to quantification*." (Sartori 1970, p. 1038)

Les quatre niveaux (Adcock et Collier 2001, figure 1, p. 531) : « Background Concept », « Systematized Concept », « Indicators », « Scores for Cases ». Cette carte couvre le passage du premier au deuxième, que les auteurs nomment « Conceptualization ». L'étape 3 correspond au premier niveau, l'étape 4 au deuxième.

**Étape 4, écrire la définition**

> "[...] "definition by analysis," that is, the process of defining a term by finding the genus to which the object designated by the word belongs, and then specifying the attributes which distinguish such object from all the other species of the same genus." (Sartori 1970, p. 1043)

Trois mises en garde (Adcock et Collier 2001, p. 532) :

> "First, they should not misconstrue the flexibility inherent in these choices as suggesting that everything is up for grabs."

> "Rather than make sweeping claims about what the background concept “really” means, scholars should present specific arguments, linked to the goals and context of their research, that justify their particular choices."

> "This requires not just a one-sentence definition, but a broader specification of the meaning and entailments of the systematized concept."

**Étape 5, ce que le concept n'est pas**

> "But even if no minimal positive identification can be afforded, I do not see how we can renounce the requirement of negative identification." (Sartori 1970, p. 1042)

**Étape 6, l'échelle d'abstraction et l'étirement**

> "We make a concept more abstract and more general by lessening its properties or attributes. Conversely, a concept is specified by the addition (or unfolding) of qualifications, i.e., by augmenting its attributes or properties." (Sartori 1970, p. 1041)

> "[...] "conceptual stretching," which adds up to being an attempt to augment the extension without diminishing the intension: *the denotation is extended by obfuscating the connotation*. As a result we do not obtain a more general concept, but its counterfeit, a mere generality [...]" (Sartori 1970, p. 1041)

> "In principle the extension of a concept should not be broadened beyond the point at which at least one relatively precise connotation (property or attribute) is retained." (Sartori 1970, p. 1042)

> "The remedy resides—I submit—in our combined ability 1) to develop the discipline along a medium level of abstraction with better intermediate categories, and 2) to maneuver, both upwards and downwards, along a ladder of abstraction in such a way as to bring together assimilation and differentiation, a relatively high explanatory power and a relatively precise descriptive content, macro-theory and empirical testing." (Sartori 1970, p. 1053)

**Étape 7, des cas hétérogènes**

> "To the extent that the set is heterogeneous in ways that may affect measurement validity, it is essential to (1) assess the implications for establishing equivalence across these diverse contexts and, if necessary, (2) adopt context-sensitive measures." (Adcock et Collier 2001, p. 535)

**Sans source dans la documentation (choix à confirmer)**

- Le nombre de trois à six concepts (étape 2).
- Les trois cas de l'étape 5 : un cas clair, un contre-exemple clair, un cas limite.
- La vérification de cohérence entre sections (étape 8).

**Références complètes**

- Adcock, Robert et David Collier. 2001. « Measurement Validity: A Shared Standard for Qualitative and Quantitative Research ». *American Political Science Review* 95 (3) : 529-546.
- Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). 2026. *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Sartori, Giovanni. 1970. « Concept Misformation in Comparative Politics ». *American Political Science Review* 64 (4) : 1033-1053.

## Gabarit : section 8 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 7. Répéter le bloc pour chaque concept.

```markdown
## 8. Concepts clés

Concepts retenus (3 à 6) et rôle de chacun (cause, effet, population) :

### Concept : [nom]

#### Sens existants (textes de 02_cadrage)
| Texte (auteur, année, page) | Définition, citation exacte | Ce qui la distingue des autres |
| --- | --- | --- |

#### Définition retenue (écrite par l'auteur)
Genre :
Attributs distinctifs :
Ce que la définition implique :
Pourquoi ce choix, pour ce but et ce contexte :
Définitions écartées, et pourquoi :

#### Ce que le concept n'est pas
| Concept voisin | Différence |
| --- | --- |

Cas qui en fait clairement partie :
Cas qui n'en fait clairement pas partie :
Cas limite, et décision :

#### Niveau d'abstraction
Cas visés (section 6) :
Attributs gardés / retirés par rapport aux textes d'origine :
- [ ] Le concept garde au moins un attribut précis
- [ ] Aucun cas n'est couvert sans qu'un attribut ait été retiré
- [ ] La définition convient à chaque cas visé
Cas hétérogènes à signaler pour la mesure :

### Cohérence
- [ ] Même mot et même sens dans les sections 3, 7 et 8
```
