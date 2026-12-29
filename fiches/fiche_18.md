# Fiche 18 : Choisir et défendre une stratégie d'identification

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

Niveaux de source pour `marginaleffects` : SITE (documentation et pages du dépôt), JSS (manuscrit de l'article), BROUILLON (chapitres avant publication ; à vérifier avant de citer).
« Remarque (non tirée du livre) » signale un ajout qui ne vient pas de l'ouvrage cité ; voir `fiches/principes_analyse.md`.

**Sert à** : choisir comment obtenir un effet causal, et savoir quel postulat il faudra défendre par écrit. Étape du workflow : plan.

## Tableau de choix (tableau établi par le workflow ; pages d'Arel-Bundock 2021)

| Stratégie | Quand | Postulat à défendre | Ce qu'on estime | Mise en garde |
| --- | --- | --- | --- | --- |
| Expérience aléatoire (ch. 12) | Le chercheur fixe le traitement par le hasard (p. 185) | Assignation aléatoire respectée | Effet moyen ; intention de traiter s'il y a non-conformité (p. 195) | Convient mieux aux phénomènes « micro » (p. 193) |
| Expérience naturelle (ch. 13) | Un mécanisme hors du contrôle du chercheur assigne le traitement (p. 200) | L'assignation est « comme si » aléatoire | Effet moyen dans les unités concernées | Il faut convaincre le lecteur (p. 200) |
| Discontinuité (ch. 13) | Un score et un seuil décident du traitement (p. 205) | Les unités de part et d'autre du seuil sont comparables (p. 206) | Effet local, près du seuil (p. 207) | Résultats sensibles aux choix de l'analyste (p. 207) |
| Variable instrumentale (ch. 14) | Une variable agit sur l'effet seulement à travers la cause (p. 213) | Inclusion, exclusion, monotonicité (p. 212) | Effet local, chez ceux que l'instrument fait bouger (p. 215) | L'exclusion ne se teste pas (p. 214) |
| Effets fixes (ch. 15) | Observations répétées par unité | Les confondants sont propres à l'unité et constants (p. 229) | Association à l'intérieur des unités (p. 229) | Rien sur ce qui ne varie pas dans l'unité (p. 232) |
| Doubles différences (ch. 15) | Un groupe traité et un groupe témoin, avant et après | Tendance commune sans traitement (p. 237) | Effet moyen chez les traités | Postulat impossible à démontrer (p. 237) |
| Multiniveau (ch. 15) | Données hiérarchiques, groupes inégaux | Effets de groupe indépendants des variables explicatives (p. 242) | Coefficients moyens et leur dispersion | Biais si le postulat est violé ; alors préférer les effets fixes (p. 249) |

## Expérience

Trois critères (liste de l'auteur) :

> "Premièrement, il s’agit d’une « expérience » ou d’un « essai » au sens où le chercheur contrôle et manipule la valeur du traitement auquel chaque individu est soumis. Deuxièmement, l’expérience est dite « contrôlée », puisque l’objectif est d’étudier la différence entre les résultats dans un « groupe de traitement » et dans un « groupe de contrôle ». Troisièmement, l’essai contrôlé est « aléatoire » car l’analyste fixe la valeur du traitement que chaque participant reçoit en faisant appel au hasard." (Arel-Bundock 2021, p. 185)

Analyse par défaut : "Souvent, il suffit de comparer la moyenne de notre variable dépendante dans les différents groupes expérimentaux ou d’estimer un modèle de régression bivarié." (p. 197)

Ne rien contrôler qui soit mesuré après le traitement (p. 195). Menaces à inventorier : refus du traitement, abandon, interférence entre participants, changement de comportement sous observation (p. 195).

Position de l'auteur, contraire à un usage courant : les tableaux d'équilibre sont rarement utiles.

> "Ce type de vérification est rarement utile (Senn, 1994; Mutz et Pemantle, 2015). En effet, l’équilibre des variables dans un seul échantillon n’est ni nécessaire ni suffisant pour justifier la démarche expérimentale ou l’interprétation causale des résultats." (Arel-Bundock 2021, p. 196)

Voir aussi `fiches/fiche_11.md` (McDermott) pour le protocole et les menaces à la validité.

## Expérience naturelle et discontinuité

Modèle de phrase pour énoncer le postulat :

> "Il est important de souligner le postulat fondamental qui doit être accepté pour qu’on puisse donner une interprétation causale à ce résultat : la tenue d’une élection dans l’année qui suit l’imposition de la taxe doit être aléatoire." (Arel-Bundock 2021, p. 203)

> "Si, en moyenne, les individus qui franchissent le seuil sont identiques aux individus qui ne franchissent pas le seuil, l’interprétation causale est justifiée." (Arel-Bundock 2021, p. 206)

Documenter et faire varier la fenêtre et la forme du modèle (p. 207). Si le seuil ne fait que changer la probabilité du traitement, passer à la variable instrumentale (p. 205, note 5).

## Variable instrumentale

> "Une bonne variable instrumentale remplit trois conditions : inclusion, exclusion et monotonicité." (Arel-Bundock 2021, p. 212)

Sur le graphe (liste de l'auteur, d'après Brito et Pearl) :

> "1. Il existe un chemin ouvert entre Z et X. 2. Tous les chemins ouverts entre Z et Y comprennent une flèche qui pointe vers X." (Arel-Bundock 2021, p. 214)

Instrument faible, règle approximative de Stock et Watson rapportée par l'auteur :

> "dans un modèle de régression par variable instrumentale en deux étapes, si la statistique F de la première équation est plus petite que 10, les instruments sont probablement trop faibles." (Arel-Bundock 2021, p. 213, note 1)

Ne pas estimer les deux étapes à la main : "Les erreurs types estimées par cette procédure seront incorrectes." (p. 220, note 5)

## Observations répétées

> "En permettant à chaque unité d’observation d’avoir sa propre constante, le modèle avec effets fixes contrôle tous les facteurs qui sont (a) propres à une unité d’observation, et (b) constants d’une période de mesure à l’autre." (Arel-Bundock 2021, p. 229)

Gabarit de lecture : "Un coefficient de régression dans un modèle avec effets fixes mesure donc l’association entre la variable dépendante et les mouvements de la variable indépendante qui ont lieu au sein d’une même unité d’analyse." (p. 229)

Ne pas combiner effets fixes et variable dépendante décalée quand il y a peu d'observations par unité (p. 234, d'après Nickell).

Doubles différences :

> "Le principal postulat qu’il faut accepter pour donner une interprétation causale à une analyse par méthode des doubles différences est le suivant : en l’absence de traitement, les groupes de traitement et de contrôle auraient suivi une tendance commune." (Arel-Bundock 2021, p. 237)

Le graphique des tendances avant traitement est à produire, sans lui faire dire trop : "Cette analyse est utile, intéressante, et rassurante, mais elle ne doit pas être interprétée comme une démonstration du postulat fondamentalement contre-factuel de la méthode des doubles différences." (p. 237). Si les unités sont traitées à des dates différentes, l'interprétation demande plus de nuance (p. 241, d'après Goodman-Bacon).

## Mécanismes et effets conditionnels

- **Modération** : la variable change la force de la relation (p. 268). Inclure les termes constitutifs (p. 269, note 1). Pour conclure qu'il y a modération :
  > "Quand l’objectif du chercheur est de déterminer si M modifie la relation entre X et Y, la statistique d’intérêt est la valeur p associée à l’interaction X · M, et non l’intervalle de confiance autour de l’effet marginal." (Arel-Bundock 2021, p. 276)
- **Médiation** : quatre conditions d'identification (liste de l'auteur, p. 280). Assigner la cause au hasard ne suffit pas ; il faut aussi exclure les confondants entre le médiateur et l'effet.
  > "Lorsque les conditions présentées précédemment ne sont pas satisfaites, le chercheur n’a pas de garantie qu’une analyse de médiation révélera les vrais effets naturels direct et indirect." (Arel-Bundock 2021, p. 281)

## Ce que cette source ne couvre pas

Les erreurs types groupées ne sont pas traitées dans cette partie du livre, et le traitement échelonné n'est que signalé. Il faudra une autre source pour ces choix.

## Passages du livre à ne pas reprendre

P. 247 (l'ordonnée citée pour la Slovaquie ne correspond pas au tableau 15.2) ; p. 275 (incohérences de chiffres) ; p. 283 (l'exemple de code de médiation dépend d'une variable hors du jeu de données).

## Terminé quand

La stratégie est nommée ; son postulat est écrit en une phrase et défendu par des arguments de fond ; la quantité estimée et la population à laquelle elle s'applique sont dites.

## Références

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Les Presses de l'Université de Montréal. ISBN 978-2-7606-4321-5.
- McDermott, Rose. 2002. « Experimental Methods in Political Science ». *Annual Review of Political Science* 5 : 31-61. https://doi.org/10.1146/annurev.polisci.5.091001.170657
