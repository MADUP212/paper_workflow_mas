---
ordre: 9
fichier: "cartes/09_graphe_causal.md"
phase: "02 Devis"
tache: "Tracer le graphe causal et choisir les contrôles"
livrable: "Le graphe, la liste des chemins par la porte arrière, le tableau des contrôles inclus et exclus. Seulement si le but est causal."
termine_quand: "Chaque flèche a une source ou est marquée comme postulat ; aucun contrôle n'est un descendant de la cause."
validation_requise: false
couverture: "Documentée"
prealables: [6, 7, 8]
section_du_projet: 9
ressources: ["fiches/fiche_16.md", "fiches/fiche_17.md", "fiches/principes_analyse.md"]
---

# 09. Tracer le graphe causal et choisir les contrôles

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/08_concepts.md`. Carte suivante : `cartes/10_identification.md`.

## But

Rendre visibles les postulats causaux du projet dans un graphe orienté acyclique (GOA), puis en tirer la liste des variables à contrôler et de celles à ne pas contrôler, avant toute estimation.

## Quand cette carte s'applique

Seulement si le but, à la section 6, est d'expliquer par une inférence causale. Sinon, l'agent inscrit « sans objet » dans la section 9 avec la raison, et passe à la carte suivante après validation.

## Ce qu'il faut avoir avant

- Les sections 6 (but et type de devis), 7 (théorie, hypothèses, rivales) et 8 (concepts) de `documentation/projet_de_recherche.md`, validées.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 9 « Graphe causal et contrôles ».
- Le script de simulation, s'il y en a un : `code/00_simulation_goa.R`.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Fichier `documentation/projet_de_recherche.md` | Liste des flèches, chemins, tableau des contrôles | Document du projet, versionné dans le dépôt |
| Zotero (API) | Retrouver la source de chaque flèche dans les textes lus | `CLAUDE.md` |
| R, dans Positron | Simuler des données conformes au graphe et vérifier la spécification | Outil d'analyse du livre d'outils ; la simulation est la méthode d'Arel-Bundock (2021, p. 132) |
| Paquet R `dagitty` | Facultatif : contre-vérifier la liste des chemins | Absent des sources de la documentation (le livre d'Arel-Bundock ne l'utilise pas). Admis comme exception ; la liste des chemins se fait d'abord à la main, et la simulation en R de base (règle des paquets de `CLAUDE.md`) |

Le graphe s'écrit d'abord en texte, une flèche par ligne (`A -> B`), pour être lisible par l'auteur, par l'agent et par R.

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Conduire la carte, lister les variables et les flèches avec l'auteur (étapes 1 à 4, 11) | Sonnet |
| Lister les chemins, appliquer les deux conditions d'identification, choisir les contrôles (étapes 5 à 9) | Opus |
| Écrire le script de simulation (étape 10) | Sonnet |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 6 à 8. Si le but n'est pas causal, inscrire « sans objet » et s'arrêter.
2. **Lister les variables.** La cause et l'effet (section 7), les variables des explications rivales, et les facteurs que la littérature lie à l'une ou à l'autre. Utiliser les noms de concepts de la section 8.
3. **Dessiner les flèches une à une.** Pour chaque flèche, demander à l'auteur sur quoi elle repose : une théorie, une étude lue (référence et page), ou un postulat. Une flèche sans source est marquée « postulat ». Demander aussi quelles flèches sont absentes, et pourquoi : l'absence d'une flèche est aussi un postulat.
4. **Vérifier qu'il n'y a aucune boucle.** S'il y en a une, la signaler comme un risque de simultanéité et renvoyer à `fiches/fiche_17.md`.
5. **Lister les chemins.** Tous les chemins entre la cause et l'effet ; parmi eux, ceux dont une extrémité pointe vers la cause (porte arrière) ; pour chacun, dire s'il est ouvert, maillon par maillon.
6. **Choisir les contrôles.** Pour chaque chemin ouvert par la porte arrière, choisir une variable qui le ferme.
7. **Retirer ce qui ne doit pas être contrôlé.** Tout descendant de la cause ; toute collision, et tout descendant d'une collision. Écrire la raison de chaque exclusion.
8. **Ajouter les filtres.** Tout filtre appliqué aux données (échantillon, exclusions, non-réponse) entre dans le graphe comme un nœud de sélection.
9. **Dire ce qui reste ouvert.** Si un chemin ne peut pas être fermé parce que la variable n'est pas mesurable, l'écrire : c'est le point de départ de `cartes/10_identification.md`.
10. **Vérifier par simulation.** Écrire un script R qui crée des données conformes au graphe, avec un effet connu, puis estime le modèle avec les contrôles retenus. L'auteur l'exécute et rapporte si l'effet est retrouvé. Sinon, revenir à l'étape 5.
11. **Écrire et s'arrêter.** Reporter dans la section 9 le graphe, les chemins et le tableau des contrôles. Noter au journal des décisions les postulats retenus, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Ajouter une flèche de son propre chef, ou lui attribuer une source non lue.
- Choisir les contrôles d'après un test de multicollinéarité, un R² ou la significativité.
- Estimer quoi que ce soit sur les vraies données : la simulation n'utilise que des données artificielles.
- Présenter le graphe comme prouvé : c'est un ensemble de postulats.

## Fichiers du dépôt à consulter

- `fiches/fiche_16.md`, pour le vocabulaire, la procédure et les sept configurations de référence.
- `fiches/fiche_17.md`, pour la simultanéité et la sélection.
- `fiches/principes_analyse.md`, principes 14 « Rendre ses postulats visibles » et 15 « Contrôler n'est pas neutre ».
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. Pages du livre imprimé.

**But, rendre ses postulats visibles**

> "D’abord, toute analyse causale repose nécessairement sur des postulats théoriques, et pas seulement sur des relations mathématiques ou statistiques. Dessiner un GOA force l’analyste à révéler ses postulats et ses hypothèses de recherche de façon explicite et transparente." (Arel-Bundock 2021, p. 116)

**Étape 3, d'où viennent les flèches**

> "Pour dessiner un GOA, une analyste doit d’abord mobiliser ses connaissances du domaine d’étude. Celles-ci pourraient être dérivées logiquement d’une théorie, être informées par une analyse empirique ou tirées d’études scientifiques antérieures." (Arel-Bundock 2021, p. 115)

> "Dans la théorie causale structurelle, A cause C si, et seulement si, A est l’ancêtre de C. Dit autrement, A cause C si, et seulement si, il existe un chemin entre A et C où toutes les flèches pointent vers C." (Arel-Bundock 2021, p. 117)

**Étape 5, lister et juger les chemins** (trois étapes de l'auteur, p. 126)

> "faire la liste de tous les chemins qui lient la cause X à l’effet Y, c’est-à-dire la liste de tous les chemins où la cause et l’effet sont à différentes extrémités ;"

> "identifier les chemins dont une extrémité pointe vers X ;"

> "vérifier si ces chemins sont ouverts."

> "(1) les chaînes et les fourchettes sont ouvertes, mais les collisions sont fermées ; (2) lorsqu’un modèle de régression contrôle le maillon central d’un chemin, il renverse le flot d’information : un chemin fermé devient ouvert, et un chemin ouvert devient fermé." (Arel-Bundock 2021, p. 120)

> "Un chemin complexe est ouvert si, et seulement si, tous les maillons qui le composent sont ouverts. Dès qu’un seul des maillons est fermé, le chemin dans son ensemble est fermé." (Arel-Bundock 2021, p. 123)

**Étapes 6 et 7, les deux conditions d'identification**

> "La condition d’identification 1 identifie les variables qui doivent être exclues d’un modèle statistique, et la condition d’identification 2 identifie les variables de contrôle qui doivent être incluses." (Arel-Bundock 2021, p. 124)

> "Ce type de biais survient lorsqu’un analyste contrôle un descendant de la cause. Ceci viole la première condition de l’identification causale et risque d’introduire un biais post-traitement. Ce type de biais peut prendre deux formes spécifiques : bloquer un chemin causal et ouvrir un chemin non causal." (Arel-Bundock 2021, p. 130)

> "Finalement, il est utile de souligner un phénomène contre-intuitif : contrôler le descendant d’une collision ouvre le chemin." (Arel-Bundock 2021, p. 123)

Exemple à retenir :

> "Une étude sur la discrimination « à occupation comparable », c’est-à-dire une analyse statistique qui contrôle l’occupation des individus, ignorerait un des principaux mécanismes qui lient le genre et le salaire." (Arel-Bundock 2021, p. 125)

King, Keohane et Verba disaient déjà de ne pas contrôler une conséquence de la cause (1994, p. 173 ; résumé, sans citation).

**Étape 10, vérifier par simulation**

> "L’objectif de cet exercice est de créer une banque de données artificielles qui se conforment exactement à la théorie causale encodée par un GOA. Puisque nous avons créé cette banque de données nous-mêmes, nous connaissons précisément la vraie valeur de l’effet causal qu’un bon modèle statistique devrait estimer." (Arel-Bundock 2021, p. 132)

> "Comme prévu, le modèle avec un seul contrôle sur la variable Z1 est juste (coefficient de 1 pour la variable X). Par contre, les sept autres modèles produisent des résultats erronés. Choisir les bonnes variables à inclure et à exclure de notre modèle statistique est crucial." (Arel-Bundock 2021, p. 136)

**Ce que l'agent ne fait pas**

> "Comme nous le verrons dans le chapitre 6, le choix des variables à inclure dans un modèle doit surtout être guidé par des considérations théoriques." (Arel-Bundock 2021, p. 93)

> "Par contre, ces tests ne devraient généralement pas servir à justifier l’inclusion ou l’exclusion de variables d’un modèle de régression." (Arel-Bundock 2021, p. 93)

> "un modèle pourrait facilement produire un estimé complètement biaisé de l’effet causal qui nous intéresse, tout en ayant un R² élevé." (Arel-Bundock 2021, p. 102)

> "En général, il est donc prudent de ne pas interpréter les coefficients associés aux variables de contrôle d’un modèle de régression multiple. Idéalement, chaque question de recherche devrait être testée à l’aide d’un modèle propre." (Arel-Bundock 2021, p. 131)

**À ne pas citer** : la légende de la figure 6.1 du livre annonce six modèles alors que la figure en montre sept (voir `fiches/fiche_16.md`).

**Sans source dans la documentation (choix à confirmer)**

- Écrire le graphe en texte, une flèche par ligne.
- Demander quelles flèches sont absentes (étape 3).
- Le paquet `dagitty`, facultatif (exception admise).
- Le nom et l'emplacement du script de simulation.

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). 2026. *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : section 9 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 8.

```markdown
## 9. Graphe causal et contrôles

S'applique ? (oui / sans objet, parce que ...) :

### Variables
Cause (X) :
Effet (Y) :
Autres variables (noms de la section 8) :

### Flèches
| Flèche (A -> B) | Repose sur (théorie, étude lue avec page, postulat) |
| --- | --- |

Flèches absentes qui sont des postulats forts, et pourquoi :
- [ ] Aucune boucle

### Chemins entre X et Y
| Chemin | Porte arrière ? | Ouvert ? (maillon par maillon) | Fermé par |
| --- | --- | --- | --- |

### Contrôles
| Variable | Incluse ou exclue | Raison (ferme quel chemin ; descendant de X ; collision ; descendant d'une collision) |
| --- | --- | --- |

Nœuds de sélection (filtres appliqués aux données) :
Chemins qui restent ouverts, et pourquoi :

### Simulation
Script :
Effet fixé dans la simulation :
Effet retrouvé avec les contrôles retenus (exécuté par l'auteur le ...) :
```
