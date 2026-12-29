# Fiche 17 : Diagnostiquer les quatre biais

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

Niveaux de source pour `marginaleffects` : SITE (documentation et pages du dépôt), JSS (manuscrit de l'article), BROUILLON (chapitres avant publication ; à vérifier avant de citer).
« Remarque (non tirée du livre) » signale un ajout qui ne vient pas de l'ouvrage cité ; voir `fiches/principes_analyse.md`.

**Sert à** : passer en revue les menaces d'une étude sur données d'observation. Complète `fiches/fiche_12.md`. Étape du workflow : plan et révision.

> "Une des premières étapes de toute analyse causale devrait être de réfléchir sérieusement à la sélection des cas d’étude et à la possibilité que l’assignement au traitement dépende des autres variables du modèle. Cette réflexion doit passer par l’analyse d’un GOA (chapitre 6) ou par un argument explicite concernant l’indépendance entre le traitement et les résultats potentiels (chapitre 7)." (Arel-Bundock 2021, p. 167-168)

## Tableau de diagnostic (tableau établi par le workflow ; les pages renvoient à Arel-Bundock 2021)

| Biais | Question à se poser | Sens du biais | Remèdes cités par l'auteur |
| --- | --- | --- | --- |
| Variable omise | Y a-t-il un tiers facteur lié à la cause et à l'effet ? (p. 147, 153) | Prévisible pour une seule variable omise : signes identiques, biais positif ; signes opposés, biais négatif (p. 153). Difficile à prévoir s'il y en a plusieurs (p. 155) | Expérience ; contrôle ; méthode quasi expérimentale ; variable instrumentale ; analyse de sensibilité (p. 155) |
| Sélection dans l'analyse | Mon échantillon exclut-il des cas selon une variable liée à la cause ou à l'effet ? (p. 156-157) | Selon le graphe ; choisir les cas sur la variable dépendante aplatit la relation (p. 160) | Ne pas choisir les cas sur la variable dépendante (p. 159) ; décrire la population à laquelle on peut généraliser (p. 168) |
| Sélection dans le traitement | Sans traitement, les traités auraient-ils eu le même résultat que les autres ? (p. 165-166) | Résultat plus élevé : effet surestimé ; plus faible : sous-estimé (p. 166) | Expérience ; méthode quasi expérimentale ; variable instrumentale (p. 168) |
| Mesure | L'erreur est-elle liée à la cause, à l'effet, ou à l'autre erreur ? Un contrôle est-il mal mesuré ? (p. 171-173) | Erreur aléatoire sur l'effet : plus d'incertitude, pas de biais (p. 173-174). Sur la cause : atténuation (p. 176). Sinon, difficile à prévoir (p. 173) | Meilleurs instruments ; variable instrumentale ; analyse de sensibilité (p. 176) |
| Simultanéité | L'effet cause-t-il aussi la cause ? (p. 177) | Difficile à prévoir (p. 180) | Expérience ; méthode quasi expérimentale ; variable instrumentale (p. 181) |

## Variable omise

> "Une relation observée entre deux variables peut être factice si elle est causée par une troisième variable ignorée par notre modèle statistique. Dans ce cas, on dit que notre estimé de l’effet causal souffre d’un biais par variable omise." (Arel-Bundock 2021, p. 147)

Trouver ces variables est un travail de lecture et de théorie :

> "Le chercheur qui observe une corrélation entre deux variables doit faire preuve d’imagination scientifique afin de penser aux tiers facteurs pertinents. C’est là un travail créatif et théorique qui doit être soutenu par notre connaissance qualitative de l’objet d’étude ainsi que par les études antérieures." (Arel-Bundock 2021, p. 148)

## Sélection : deux problèmes sous un même nom

> "En sciences sociales, cette expression peut faire référence à deux problèmes distincts, qui impliquent des solutions distinctes." (Arel-Bundock 2021, p. 156)

Exclure des observations revient à contrôler une variable :

> "La variable S est encadrée pour représenter une intuition importante : lorsqu’une analyste exclut des observations de son échantillon en fonction de S, c’est comme si elle « conditionnait » ou si elle « contrôlait » cette variable." (Arel-Bundock 2021, p. 157)

Trois sources à vérifier : "Il peut être lié au choix du chercheur d’étudier certaines régions, organisations, ou phénomènes plutôt que d’autres. Il peut découler du choix des individus de participer ou non à une expérience. Il peut être lié à la difficulté d’observer ou de mesurer certains objets d’étude." (Arel-Bundock 2021, p. 156)

La règle rejoint celle de KKV et de Geddes (`fiches/fiche_06.md`) : "Il ne faut pas que le chercheur choisisse ses cas en fonction de la variable dépendante." (Arel-Bundock 2021, p. 159). L'auteur ajoute un cas qu'ils ne traitent pas, la sélection sur une collision, utile pour lire une littérature publiée :

> "Même s’il n’y a aucune relation causale entre le niveau d’intérêt généré par un article et sa rigueur méthodologique, il y a une relation statistique négative entre ces deux variables dans l’échantillon des articles publiés" (Arel-Bundock 2021, p. 162 ; l'exemple vient de McElreath)

## Mesure

> "Pour comprendre la diversité des sources d’erreur de mesure, il est utile de distinguer trois types : l’erreur indépendante, l’erreur différentielle et l’erreur sur les variables de contrôle." (Arel-Bundock 2021, p. 171)

Ne pas supposer par réflexe que l'erreur atténue l'effet :

> "En règle générale, la force du biais est proportionnelle à la taille de l’erreur de mesure. Par contre, la taille ou la direction du biais de mesure est très difficile à anticiper en pratique, surtout lorsque les erreurs sont dépendantes et/ou différentielles." (Arel-Bundock 2021, p. 173)

## Simultanéité

Avant de l'invoquer, préciser la temporalité.

> "Ce GOA motive une mise en garde : avant de postuler qu’une relation entre deux variables est bidirectionnelle et que l’analyse souffre d’un biais de simultanéité, l’analyste doit offrir une théorie claire à cet effet et s’assurer que la supposée simultanéité n’est pas simplement due au fait que le mécanisme causal est mal spécifié ou que la temporalité du phénomène n’est pas spécifiée avec suffisamment de granularité." (Arel-Bundock 2021, p. 179)

Vocabulaire : l'auteur préfère « simultanéité » à « endogénéité », terme qu'il juge moins précis (p. 177, note 1).

## Postulats à énoncer dans tout devis causal (Arel-Bundock 2021, p. 143-144)

Indépendance du traitement et des résultats potentiels ; stabilité et non-interférence (un traitement bien défini, et le traitement d'une unité n'affecte pas les autres) ; positivité (p. 143, note 3).

## À écrire dans les limites

> "Si cette analyse théorique mène à la conclusion que nos résultats souffrent de biais de sélection, il est important de faire preuve de transparence et de décrire clairement l’échantillon et la population à laquelle on peut généraliser." (Arel-Bundock 2021, p. 168)

## Passages du livre à ne pas citer (erreurs repérées par le workflow, confirmées sur l'image des pages)

P. 159, le panneau de droite de la figure 9.1 est dit sélectionné sur la variable indépendante alors qu'il s'agit de la dépendante ; p. 174-175, la comparaison des deux variances résiduelles paraît inversée.

## Références

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Les Presses de l'Université de Montréal. ISBN 978-2-7606-4321-5.
- Geddes, Barbara. 1990. « How the Cases You Choose Affect the Answers You Get: Selection Bias in Comparative Politics ». *Political Analysis* 2 (1) : 131-150.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton, NJ : Princeton University Press. ISBN 978-0-691-03471-3. (Abrégé KKV.)
