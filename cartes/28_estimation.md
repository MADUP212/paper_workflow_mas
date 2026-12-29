---
ordre: 28
fichier: "cartes/28_estimation.md"
phase: "06 Analyse"
tache: "Estimer et vérifier le modèle"
livrable: "Modèle estimé selon le plan d'analyse, avec erreurs types justifiées et recherche des observations influentes."
termine_quand: "Tout écart au plan d'analyse est noté avec sa raison."
validation_requise: false
couverture: "Documentée"
prealables: [22, 26, 27]
section_du_projet: 28
ressources: ["fiches/fiche_19.md", "fiches/principes_analyse.md"]
---

# 28. Estimer et vérifier le modèle

Phase 06 « Analyse ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/27_exploration.md`. Carte suivante : `cartes/29_resultats.md`.

## But

Estimer les modèles tels que le plan d'analyse les a fixés, vérifier ce qui peut l'être, et écrire tout écart au plan avec sa raison.

## Ce qu'il faut avoir avant

- Le plan d'analyse figé (section 22), avec l'identifiant et la date de son dépôt Git.
- La section 27 « Exploration », validée ; les écarts au plan qui en découlent sont déjà écrits.
- Le jeu préparé, reproduit par le script de préparation.
- Le journal de recherche à jour.

## Où ça va

- Le script : `code/04_modeles.R`. Les modèles estimés : `resultats/modeles/`.
- Les écarts : dans `documentation/plan_analyse.md`, section « Écarts au plan ».
- `documentation/projet_de_recherche.md`, section 28 « Estimation ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| R de base : `lm()`, `glm()` | Estimer | Arel-Bundock (2021) |
| `sandwich`, `estimatr` | Erreurs types robustes ou groupées | Paquets nommés par Arel-Bundock (2021, p. 104) |
| `marginaleffects` | Tests prévus au plan, dont le test d'équivalence | Arel-Bundock, Greifer et Heiss (2024) |
| R de base : mesures d'influence | DFBETA, DFFITS, distance de Cook | Arel-Bundock (2021, p. 106) |

Un autre modèle (ordinal, multinomial, de survie, multiniveau) demande un paquet que le plan aura nommé ; s'il est hors des sources, il est marqué comme exception (`CLAUDE.md`).

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Compter l'échantillon de chaque modèle et le comparer à la section 26 (étape 3) | Haiku |
| Conduire la carte, écrire le script par petits pas (étapes 1, 2, 4, 5, 8, 11 et 12) | Sonnet |
| Lire les vérifications avec l'auteur ; juger ce qui est un écart au plan (étapes 6, 7, 9 et 10) | Opus |
| Relire le script et la section avant validation | Fable |

L'auteur lit et exécute chaque bloc.

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche, le plan d'analyse et la section 27. Vérifier que le plan n'a pas changé depuis son dépôt, hors des écarts écrits. Sinon, s'arrêter et le dire.
2. **Écrire le code de chaque test, tel que planifié.** Un bloc par hypothèse : mêmes données, mêmes variables, mêmes contrôles, même modèle. Le commentaire du bloc nomme l'hypothèse, renvoie au plan et donne la source du choix de méthode.
3. **Vérifier l'échantillon avant d'estimer.** Combien d'observations entrent dans chaque modèle, combien sont perdues à cause des manquants, et si cela concorde avec la section 26.
4. **Estimer.** L'auteur exécute. L'agent ne lance rien de plus que ce que le plan prévoit.
5. **Appliquer les erreurs types prévues.** Celles du plan, avec leur raison. Ne pas en essayer plusieurs pour retenir celles qui arrangent.
6. **Chercher les observations influentes.** D'abord une figure, puis les mesures d'influence, puis une réestimation sans les observations repérées. Rapporter les deux résultats ; ne rien retirer en silence. Regarder aussi l'effet d'en retirer plusieurs à la fois.
7. **Lire les coefficients avec prudence.** « Est associée à », pas « cause », sauf si la stratégie de la section 10 le permet. Ne pas commenter les coefficients des contrôles. Juger la taille par rapport à ce que le plan a dit qui compterait. Les coefficients d'un modèle non linéaire ou d'une interaction ne se commentent pas bruts : c'est l'objet de `cartes/29_resultats.md`.
8. **Faire les tests prévus.** Rapporter l'estimation, son intervalle et sa valeur p, pour chaque hypothèse du plan, y compris celles qui ne sont pas appuyées. Un résultat non significatif ne montre pas l'absence d'effet ; seul le test d'équivalence prévu au plan peut soutenir qu'un effet est négligeable.
9. **Écrire chaque écart au plan.** Date, écart, raison. Une analyse que le plan ne prévoyait pas est faite à part, et marquée « exploratoire » dans le code, dans les sorties et plus tard dans le texte.
10. **Ne pas chercher la significativité.** Pas de variantes essayées jusqu'à obtenir un résultat ; si l'auteur veut une variante, elle s'écrit d'abord comme écart ou comme analyse exploratoire.
11. **Enregistrer et relancer.** Sauvegarder les modèles estimés. L'auteur relance toute la chaîne depuis les données brutes dans une session R neuve ; les résultats doivent être identiques.
12. **Écrire et s'arrêter.** Reporter dans la section 28, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Ajouter ou retirer un contrôle, changer de modèle ou d'échantillon sans que ce soit un écart écrit.
- Essayer plusieurs spécifications et ne montrer que celle qui « marche ».
- Retirer une observation influente sans rapporter le résultat avec et sans.
- Écrire « cause », « effet » ou « impact » quand la stratégie d'identification ne le permet pas.
- Taire un test prévu dont le résultat déçoit.

## Fichiers du dépôt à consulter

- `fiches/fiche_19.md`, pour le test, les erreurs types, les observations influentes et les types de variables.
- `cartes/22_plan_analyse.md`, pour le plan d'analyse et ses écarts.
- `fiches/principes_analyse.md`, principes 13 et 19.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. Pages du livre imprimé.

**But, s'en tenir au plan, résultats décevants compris**

> "At some point, deciding that we are wrong is best; indeed, negative findings can be quite valuable for a scholarly literature." (King, Keohane et Verba 1994, p. 22)

Le livre d'outils dit la même chose de la préinscription : on ne peut plus « laisser tomber en silence » les résultats qui déçoivent (Rivest et Ouellet 2026, ch. 1 ; citation complète dans `cartes/22_plan_analyse.md`).

**Étape 5, les erreurs types**

> "Les erreurs robustes Huber-White tiennent compte de motifs arbitraires d’hétéroscédasticité; la procédure HAC produit des erreurs types consistantes en présence d’hétéroscédasticité et d’autocorrélation; et les erreurs en « clusters » permettent aux erreurs d’être corrélées au sein de groupes spécifiés par l’analyste" (Arel-Bundock 2021, p. 104, note 17)

**Étape 6, les observations influentes**

> "On dit qu’une observation est « influente » si exclure cette observation de la banque de données a un effet important sur le coefficient de régression estimé par notre modèle." (Arel-Bundock 2021, p. 105)

> "Il est intéressant de noter qu’omettre plusieurs observations peut avoir une influence beaucoup plus importante que l’influence individuelle de chacune des observations." (Arel-Bundock 2021, p. 107, note 21)

**Étape 7, lire un coefficient**

> "Il est généralement impossible de tirer des conclusions causales d’un modèle de régression, à moins que X soit indépendant de ε." (Arel-Bundock 2021, p. 84)

> "En général, il est donc prudent de ne pas interpréter les coefficients associés aux variables de contrôle d’un modèle de régression multiple. Idéalement, chaque question de recherche devrait être testée à l’aide d’un modèle propre." (Arel-Bundock 2021, p. 131)

> "L’importance ou la magnitude d’un coefficient doit toujours être jugée en se référant à ces éléments contextuels." (Arel-Bundock 2021, p. 83)

**Étape 8, les tests**

> "La valeur p permet de mesurer à quel point les données observées sont compatibles avec l’hypothèse nulle." (Arel-Bundock 2021, p. 71)

> "En général, l’analyste rejette une hypothèse nulle si celle-ci se situe hors de l’intervalle de confiance." (Arel-Bundock 2021, p. 72)

> "Les tests d’hypothèse nulle sont donc fondamentalement asymétriques : nous pouvons rejeter l’hypothèse nulle, mais jamais l’accepter." (Arel-Bundock 2021, p. 75)

> "D’abord, il est important de mentionner que la valeur p est juste seulement si notre modèle statistique est juste." (Arel-Bundock 2021, p. 75)

**Étape 9, exploratoire ou confirmatoire**

> "Lorsque l’analyse exploratoire suscite une nouvelle hypothèse, il faudra généralement tester cette hypothèse dans une banque de données différente." (Arel-Bundock 2021, p. 20, note 1)

**Passages du livre à ne pas reprendre** : p. 73 (formulation de l'intervalle de confiance) ; p. 74-75, où le texte renvoie à « l'étape 1 » pour le seuil alors que sa liste le fixe à l'étape 2 (voir `fiches/fiche_19.md`).

**Sans source dans la documentation (choix à confirmer)**

- La règle « ne pas chercher la significativité » (étape 10) : elle découle du plan figé et de la préinscription, sans texte qui la formule ainsi.
- La comparaison de l'échantillon de chaque modèle avec la section 26 (étape 3).
- Le marquage « exploratoire » dans le code et dans les sorties.
- Non couverts, à sourcer si le projet en a besoin : les corrections pour tests multiples, et les diagnostics propres aux modèles non linéaires.

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Arel-Bundock, Vincent, Noah Greifer et Andrew Heiss. 2024. « How to Interpret Statistical Models Using marginaleffects for R and Python ». *Journal of Statistical Software* 111 (9).
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Rivest, Jozef et Catherine Ouellet. 2026. « Choisir ses outils de recherche à l'ère du numérique » (ch. 1). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : section 28 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 27.

```markdown
## 28. Estimation

Plan d'analyse (identifiant et date du dépôt Git) :
Script :            Exécuté par l'auteur le :

### Tests du plan (une ligne par hypothèse, appuyée ou non)
| Hypothèse | Modèle et fonction | Observations (entrées / perdues par manquants) | Erreurs types | Estimation | Intervalle | Valeur p | Test d'équivalence (si prévu) | Hypothèse appuyée ? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

### Observations influentes
| Modèle | Observations repérées (mesure) | Estimation avec | Estimation sans | Retirées plusieurs à la fois |
| --- | --- | --- | --- | --- |

### Écarts au plan
| Date | Écart | Raison |
| --- | --- | --- |

### Analyses exploratoires (hors plan, marquées comme telles)
| Analyse | Pourquoi | Résultat |
| --- | --- | --- |

### Reproductibilité
Chaîne relancée depuis le brut, session R neuve, par l'auteur le :
Résultats identiques (oui / non) :

### À sourcer
Tests multiples :            Diagnostics propres au modèle :
```
