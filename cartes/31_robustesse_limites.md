---
ordre: 31
fichier: "cartes/31_robustesse_limites.md"
phase: "06 Analyse"
tache: "Robustesse et limites"
livrable: "Analyses de robustesse prévues au plan, et la liste des limites avec le sens probable des biais."
termine_quand: "Les postulats fragiles sont visibles et les conditions de portée sont écrites."
validation_requise: false
couverture: "Documentée"
prealables: [10, 12, 22, 28, 29]
section_du_projet: 31
ressources: ["fiches/fiche_15.md", "fiches/fiche_12.md", "fiches/fiche_17.md"]
---

# 31. Robustesse et limites

Phase 06 « Analyse ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/30_figures.md`. Carte suivante : `cartes/32_plan_article.md`.

## But

Faire les analyses de robustesse que le plan a prévues, les rapporter toutes, puis écrire les limites de l'étude : les postulats fragiles, le sens probable des biais, et la population à laquelle les conclusions s'appliquent.

## Ce qu'il faut avoir avant

- Les sections 28 (estimation) et 29 (résultats), validées.
- Le plan d'analyse, avec sa liste d'analyses de robustesse.
- Les sections 10 (stratégie, vérifications annoncées) et 12 (menaces, avec celles qui ont été acceptées).
- Le journal de recherche à jour.

## Où ça va

- Le script : `code/07_robustesse.R`. Ses sorties : `resultats/robustesse/`.
- `documentation/projet_de_recherche.md`, section 31 « Robustesse et limites ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Les mêmes paquets qu'à l'estimation et aux résultats | Refaire les modèles sous d'autres conditions | `cartes/28_estimation.md` et `cartes/29_resultats.md` |
| Fichier `documentation/projet_de_recherche.md` | Tableau de robustesse, tableau des menaces mis à jour, liste des limites | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Tenir le tableau de robustesse : une ligne par analyse, résultat compris (étape 2) | Haiku |
| Conduire la carte, écrire le script par petits pas (étapes 1, 3 à 6, 12) | Sonnet |
| Reprendre les menaces, raisonner le sens des biais, la portée et l'incertitude (étapes 7 à 11) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche, les sections 10, 12, 28 et 29, et la liste de robustesse du plan. Si les résultats ne sont pas validés, s'arrêter et le dire.
2. **Faire les analyses prévues, toutes, et seulement celles-là.** Une ligne par analyse : ce qu'elle vérifie, son résultat, et si elle change la conclusion. Une analyse prévue ne s'abandonne pas parce que son résultat gêne.
3. **Faire les vérifications que la stratégie appelle** (section 10). Les rapporter pour ce qu'elles sont : un appui, pas une démonstration du postulat.
4. **Éprouver la sensibilité des conclusions.** Reprendre les observations influentes de la section 28 ; pour une série, retirer les dernières observations ; si le plan le prévoit, refaire l'analyse avec une autre mesure du même concept.
5. **Marquer ce qui est hors plan.** Une analyse ajoutée maintenant est exploratoire, et le reste jusqu'à ce qu'elle soit testée sur d'autres données.
6. **Tout rapporter.** Ce qui affaiblit la conclusion figure au même titre que ce qui l'appuie. Un résultat négatif se rapporte.
7. **Reprendre le tableau des menaces.** Pour chaque menace acceptée à la section 12 : ce que les résultats et la robustesse permettent maintenant d'en dire, et dans quel sens le biais jouerait. Si on ne peut pas le dire, l'écrire.
8. **Rendre visibles les postulats fragiles.** Le postulat de la stratégie d'identification, les flèches du graphe marquées « postulat », les contrôles qu'on n'a pas pu mesurer. Dire ce que deviendrait la conclusion si l'un d'eux était faux.
9. **Écrire les conditions de portée.** À quelle population, à quelle période et à quels contextes les conclusions s'appliquent ; à quoi elles ne s'appliquent pas. Séparer ce qui est dit des cas étudiés de ce qui est avancé pour un ensemble plus large.
10. **Dire le degré d'incertitude.** Par les intervalles, pour une analyse quantitative ; par des jugements pesés, pour une analyse qualitative. Choisir un vocabulaire à la mesure de la preuve.
11. **Écrire les limites.** Par l'auteur, ou par l'agent selon la règle de rédaction de `CLAUDE.md`. Chaque limite dit : ce qu'elle est, dans quel sens elle joue, et ce qu'elle change à la conclusion. Pas de liste de précautions générales qui vaudraient pour n'importe quelle étude.
12. **Écrire et s'arrêter.** Reporter dans la section 31, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Choisir, parmi les analyses de robustesse, celles qui confirment.
- Multiplier les analyses après coup jusqu'à en trouver une favorable.
- Présenter une vérification comme la preuve d'un postulat.
- Écrire une limite vague pour en cacher une précise.
- Étendre les conclusions au-delà de la population étudiée.

## Fichiers du dépôt à consulter

- `fiches/fiche_15.md`, pour le contenu de la section sur les limites.
- `fiches/fiche_12.md` et `fiches/fiche_17.md`, pour les menaces et le sens des biais.
- `cartes/12_menaces.md`, dont cette carte reprend le tableau.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. « rec. » : pagination du recueil de textes.

**Étape 3, une vérification n'est pas une démonstration**

> "Cette analyse est utile, intéressante, et rassurante, mais elle ne doit pas être interprétée comme une démonstration du postulat fondamentalement contre-factuel de la méthode des doubles différences." (Arel-Bundock 2021, p. 237)

**Étape 4, la sensibilité**

> "If the conclusions drawn depend heavily on the last few data points, they may be proven wrong within a short space of time as more information becomes available." (Geddes 1990, p. 147)

> "This test does not constitute a definitive disconfirmation of Skocpol's argument. Competing interpretations of all the variables—village autonomy, dominant-class independence, military pressure, etc.—exist, and different operationalizations might lead to different results." (Geddes 1990, p. 145)

L'analyse de sensibilité figure parmi les remèdes d'Arel-Bundock pour la variable omise et pour l'erreur de mesure (2021, p. 155 et 176 ; résumé, sans citation). Le livre n'en donne pas la procédure.

**Étape 5, ce qui est exploratoire**

> "But until tested with new data, the status of such a theory will remain very uncertain, and it should be labeled as such." (King, Keohane et Verba 1994, p. 22)

**Étape 6, tout rapporter**

> "A negative result is as useful as a positive one; both can provide just as much information about the world." (King, Keohane et Verba 1994, p. 105, note 15)

> "Do not try to hide weaknesses in your paper. If you know of a problem with your analysis that you have not solved, clearly delineate the problem. If you think the problem is not that bad, explain why, but do so honestly." (King 2006, p. 122)

**Étape 7, le sens des biais**

> "If bias is unavoidable, we should at least try to understand its direction and likely order of magnitude. If all else fails—that is, if we know there is bias but cannot determine its direction or magnitude—our research will be better if we at least increase the level of uncertainty we use in describing our results." (King, Keohane et Verba 1994, p. 199)

**Étape 8, les postulats fragiles**

> "It is the responsibility of all researchers to make the substantive implications of this weak spot in their research designs extremely clear and visible to readers. Causal inferences should not appear like magic." (King, Keohane et Verba 1994, p. 91)

**Étape 9, la portée**

> "[...] case researchers may fail to realize that by implicitly or explicitly limiting their sample of cases (say, to history that is contemporary, Western, specific to one country, or easily researchable), they may bias their sample with regard to a wider set of cases about which they are trying to make inferences—unless they carefully define and limit the *scope* of their findings to a well-specified population that shares the same key characteristics as the cases studied." (George et Bennett 2005, p. 284 rec.)

> « Si cette analyse théorique mène à la conclusion que nos résultats souffrent de biais de sélection, il est important de faire preuve de transparence et de décrire clairement l’échantillon et la population à laquelle on peut généraliser. » (Arel-Bundock 2021, p. 168)

> "Writers should be clear about which propositions are intended to describe the unit under study and which are intended to apply to a broader set of units." (Gerring 2004, p. 345)

**Étape 10, l'incertitude**

> "Quantitative researchers should provide standard errors along with their numerical measurements; qualitative researchers should offer uncertainty estimates in the form of carefully worded judgments about their observations." (King, Keohane et Verba 1994, p. 152)

Pour un récit : « plausible », « persuasive » ou « compelling » plutôt que « true » (Büthe 2002, p. 488 ; résumé, sans citation).

**Sans source dans la documentation (choix à confirmer)**

- « Toutes les analyses prévues, et seulement celles-là » : la règle découle du plan figé.
- Les trois éléments de chaque limite : ce qu'elle est, son sens, ce qu'elle change.
- Non couvert, à sourcer si le projet en a besoin : la procédure d'une analyse de sensibilité formelle pour une variable omise.

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Büthe, Tim. 2002. « Taking Temporality Seriously: Modeling History and the Use of Narratives as Evidence ». *American Political Science Review* 96 (3) : 481-493.
- Geddes, Barbara. 1990. « How the Cases You Choose Affect the Answers You Get: Selection Bias in Comparative Politics ». *Political Analysis* 2 : 131-150.
- George, Alexander L. et Andrew Bennett. 2005. *Case Studies and Theory Development in the Social Sciences*, ch. 1. Cambridge, MA : MIT Press.
- Gerring, John. 2004. « What Is a Case Study and What Is It Good for? ». *American Political Science Review* 98 (2) : 341-354.
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.

## Gabarit : section 31 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 30.

```markdown
## 31. Robustesse et limites

Script :            Exécuté par l'auteur le :

### Analyses de robustesse du plan (toutes)
| Analyse | Ce qu'elle vérifie | Résultat | Change la conclusion ? |
| --- | --- | --- | --- |

### Vérifications appelées par la stratégie (section 10)
| Vérification | Résultat | Ce qu'elle appuie, sans le démontrer |
| --- | --- | --- |

### Sensibilité
Sans les observations influentes :
Sans les dernières observations de la série :
Avec une autre mesure du concept (si prévu) :

### Analyses hors plan (exploratoires)
| Analyse | Pourquoi | Résultat |
| --- | --- | --- |

### Menaces acceptées (section 12), revues à la lumière des résultats
| Menace | Ce qu'on peut en dire maintenant | Sens probable du biais | Ampleur, ou « inconnue » |
| --- | --- | --- | --- |

### Postulats fragiles
| Postulat | Si faux, la conclusion devient |
| --- | --- |

### Portée
S'applique à (population, période, contextes) :
Ne s'applique pas à :
Propositions sur les cas étudiés / propositions sur un ensemble plus large :

### Limites (une ligne chacune)
| Limite | Sens dans lequel elle joue | Ce qu'elle change à la conclusion |
| --- | --- | --- |

Écrites par (auteur / agent), acceptées le :
```
