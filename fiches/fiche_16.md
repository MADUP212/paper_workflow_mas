# Fiche 16 : Tracer le graphe causal et choisir les contrôles

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

Niveaux de source pour `marginaleffects` : SITE (documentation et pages du dépôt), JSS (manuscrit de l'article), BROUILLON (chapitres avant publication ; à vérifier avant de citer).
« Remarque (non tirée du livre) » signale un ajout qui ne vient pas de l'ouvrage cité ; voir `fiches/principes_analyse.md`.

**Sert à** : décider, avant d'estimer, quelles variables inclure et lesquelles exclure. Étape du workflow : plan.

## Vocabulaire

- A cause C si un chemin va de A à C avec toutes les flèches pointant vers C :
  > "Dans la théorie causale structurelle, A cause C si, et seulement si, A est l’ancêtre de C. Dit autrement, A cause C si, et seulement si, il existe un chemin entre A et C où toutes les flèches pointent vers C." (Arel-Bundock 2021, p. 117)
- Trois structures (liste de l'auteur, p. 119-120) : la fourchette (B cause A et C), la chaîne (A cause B, qui cause C), la collision (A et C causent B).
- Un chemin par la porte arrière relie la cause à l'effet et a une extrémité qui pointe vers la cause (p. 125).

## Les deux conditions d'identification (liste de l'auteur, conditions suffisantes, p. 124)

Le modèle ne contrôle aucun descendant de la cause ; tous les chemins par la porte arrière entre la cause et l'effet sont fermés.

> "La condition d’identification 1 identifie les variables qui doivent être exclues d’un modèle statistique, et la condition d’identification 2 identifie les variables de contrôle qui doivent être incluses." (Arel-Bundock 2021, p. 124)

## Procédure

1. Dessiner le graphe à partir de la théorie et de la littérature, en notant la source de chaque flèche.
2. Vérifier qu'il n'y a aucune boucle (p. 117). S'il y en a une, voir la simultanéité (`fiches/fiche_17.md`).
3. Appliquer les trois étapes de l'auteur (p. 126) :
   > "faire la liste de tous les chemins qui lient la cause X à l’effet Y, c’est-à-dire la liste de tous les chemins où la cause et l’effet sont à différentes extrémités ;"
   > "identifier les chemins dont une extrémité pointe vers X ;"
   > "vérifier si ces chemins sont ouverts."
4. Pour chaque chemin ouvert par la porte arrière, choisir une variable à contrôler qui le ferme.
5. Retirer de la liste tout descendant de la cause.
6. Ajouter au graphe chaque filtre appliqué aux données, comme un nœud de sélection (`fiches/fiche_17.md`).
7. Écrire le tableau « contrôles inclus, contrôles exclus, raison ».

## Règles pour juger un chemin

> "Un chemin complexe est ouvert si, et seulement si, tous les maillons qui le composent sont ouverts. Dès qu’un seul des maillons est fermé, le chemin dans son ensemble est fermé." (Arel-Bundock 2021, p. 123)

> "Finalement, il est utile de souligner un phénomène contre-intuitif : contrôler le descendant d’une collision ouvre le chemin." (Arel-Bundock 2021, p. 123)

## Sept configurations de référence

Figure 6.1, p. 128-129 ; description établie par le workflow, pas une citation ; la légende du livre annonce six modèles, la figure en montre sept.

| Configuration | À contrôler |
| --- | --- |
| Z → X → Y | Rien |
| X → Y ← Z | Rien |
| X → Y, X → Z ← Y | Ne pas contrôler Z |
| Z → X, Z → Y, X → Y | Contrôler Z |
| X → Z1 → Y, Z2 → X, Z2 → Y | Contrôler Z2, pas Z1 |
| X → Z1 → Y, Z2 → Z1, Z2 → Y | Rien |
| Z1 → X, Z1 → Y, X → Z2 → Y, Z2 → Z3 ← Y | Contrôler Z1, ni Z2 ni Z3 |

## Le piège le plus fréquent : contrôler en aval de la cause

> "Ce type de biais survient lorsqu’un analyste contrôle un descendant de la cause. Ceci viole la première condition de l’identification causale et risque d’introduire un biais post-traitement. Ce type de biais peut prendre deux formes spécifiques : bloquer un chemin causal et ouvrir un chemin non causal." (Arel-Bundock 2021, p. 130)

Exemple à retenir :

> "Une étude sur la discrimination « à occupation comparable », c’est-à-dire une analyse statistique qui contrôle l’occupation des individus, ignorerait un des principaux mécanismes qui lient le genre et le salaire." (Arel-Bundock 2021, p. 125)

## Vérifier la spécification par simulation, avant de toucher aux vraies données

> "L’objectif de cet exercice est de créer une banque de données artificielles qui se conforment exactement à la théorie causale encodée par un GOA. Puisque nous avons créé cette banque de données nous-mêmes, nous connaissons précisément la vraie valeur de l’effet causal qu’un bon modèle statistique devrait estimer." (Arel-Bundock 2021, p. 132)

## À éviter

- Choisir les contrôles avec un test de multicollinéarité : "Par contre, ces tests ne devraient généralement pas servir à justifier l’inclusion ou l’exclusion de variables d’un modèle de régression." (Arel-Bundock 2021, p. 93)
- Choisir un modèle causal d'après son R² : "un modèle pourrait facilement produire un estimé complètement biaisé de l’effet causal qui nous intéresse, tout en ayant un R² élevé." (Arel-Bundock 2021, p. 102)
- Interpréter les coefficients des contrôles (p. 131).

## Terminé quand

Le graphe existe, chaque flèche a une source ou est marquée comme postulat ; la liste des chemins par la porte arrière est écrite ; aucun contrôle n'est un descendant de la cause ; le tableau des contrôles inclus et exclus est rédigé.

## Références

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Les Presses de l'Université de Montréal. ISBN 978-2-7606-4321-5.
