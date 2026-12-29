---
ordre: 10
fichier: "cartes/10_identification.md"
phase: "02 Devis"
tache: "Choisir et défendre la stratégie d'identification"
livrable: "La stratégie, son postulat en une phrase, la quantité estimée et la population visée."
termine_quand: "Le postulat est défendu par des arguments de fond, pas par un test."
validation_requise: false
couverture: "Partielle"
prealables: [6, 7, 8, 9]
section_du_projet: 10
ressources: ["fiches/fiche_18.md", "fiches/fiche_11.md", "fiches/fiche_07.md", "fiches/principes_analyse.md"]
---

# 10. Choisir et défendre la stratégie d'identification

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/09_graphe_causal.md`. Carte suivante : `cartes/11_cas_echantillon.md`.

Non documenté : erreurs types groupées, traitement échelonné.

## But

Choisir comment l'étude obtiendra un effet causal, écrire en une phrase le postulat dont tout dépend, le défendre par des arguments de fond, et dire quelle quantité sera estimée, pour quelle population.

## Quand cette carte s'applique

- Si le but n'est pas causal (section 6) : l'agent inscrit « sans objet » dans la section 10, avec la raison.
- Si le but est causal et le devis repose sur peu de cas (étude de cas, méthode comparative) : le tableau des stratégies ne s'applique pas. L'agent fait seulement les étapes 4 à 6 (postulat, défense, ce qu'on pourra conclure) et renvoie à `fiches/fiche_07.md` et à `cartes/11_cas_echantillon.md`. Ce partage est un choix du workflow, à confirmer.
- Sinon : la carte s'applique en entier.

## Ce qu'il faut avoir avant

- Les sections 6 à 9 de `documentation/projet_de_recherche.md`, validées ; en particulier, à la section 9, les chemins qui restent ouverts.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

`documentation/projet_de_recherche.md`, section 10 « Stratégie d'identification ».

## Outil et justification

- **Fichier `documentation/projet_de_recherche.md`** : document du projet, versionné dans le dépôt.
- Aucun outil d'analyse : la stratégie se choisit et se défend avant de toucher aux données.

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Conduire la carte, passer les stratégies en revue, remplir les tableaux (étapes 1 à 3, 6 à 10) | Sonnet |
| Jouer le lecteur sceptique face au postulat (étapes 4 et 5) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 6 à 9. Appliquer la règle « Quand cette carte s'applique ».
2. **Partir de ce qui reste ouvert.** Reprendre de la section 9 les chemins que les contrôles ne ferment pas. Si tous sont fermés par des variables mesurées, la stratégie est le contrôle statistique, et son postulat est que le graphe est juste et complet : l'écrire tel quel.
3. **Passer les stratégies en revue, une à une.** Expérience aléatoire ; expérience naturelle ; discontinuité ; variable instrumentale ; effets fixes ; doubles différences ; multiniveau. Pour chacune : la condition « quand » de `fiches/fiche_18.md` est-elle remplie ici ? Écarter celles qui ne le sont pas, avec la raison.
4. **Faire écrire le postulat en une phrase.** Sur le modèle : « Pour donner une interprétation causale à ce résultat, il faut accepter que... ». Une stratégie, un postulat principal.
5. **Faire défendre le postulat.** L'auteur donne ses arguments de fond : ce qu'il sait du contexte, du mécanisme d'assignation, des acteurs. L'agent joue le lecteur sceptique : il propose, une à la fois, les situations où le postulat serait faux. Un test empirique peut rassurer ; il ne démontre pas le postulat, et l'agent ne le laisse pas écrire autrement.
6. **Nommer la quantité estimée et sa population.** Effet moyen, effet chez les traités, effet local près d'un seuil, effet chez ceux que l'instrument fait bouger, association à l'intérieur des unités. Dire à qui le résultat s'appliquera, et à qui il ne s'appliquera pas.
7. **Lister les menaces propres à la stratégie.** Par exemple, pour une expérience : refus du traitement, abandon, interférence entre participants, changement de comportement sous observation. Pour chacune, ce qui est prévu.
8. **Annoncer d'avance les vérifications.** Celles que la stratégie appelle (graphique des tendances avant traitement, variation de la fenêtre et de la forme du modèle, force de l'instrument). Elles sont décidées maintenant, avant de voir les données.
9. **Signaler ce que la documentation ne couvre pas.** Erreurs types groupées, traitement échelonné en doubles différences, puissance statistique, préinscription. Si le projet en a besoin, l'écrire « à sourcer » et le noter dans `documentation/journal_de_recherche.md` ; ne rien affirmer de mémoire.
10. **Écrire et s'arrêter.** Le paragraphe de défense reprend les arguments de l'auteur ; l'auteur l'écrit, ou demande à l'agent de le rédiger selon la règle de rédaction de `CLAUDE.md`. Reporter dans la section 10, noter au journal des décisions la stratégie, le postulat et les stratégies écartées, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Choisir la stratégie à la place de l'auteur.
- Écrire qu'un test « confirme » ou « démontre » un postulat.
- Taire qu'un effet est local.
- Donner de mémoire une règle sur un point que la documentation ne couvre pas.
- Estimer quoi que ce soit : l'estimation vient à la phase 06.

## Fichiers du dépôt à consulter

- `fiches/fiche_18.md`, pour le tableau de choix et le détail de chaque stratégie.
- `fiches/fiche_11.md`, pour le protocole d'une expérience et les menaces à sa validité.
- `fiches/fiche_07.md`, pour l'inférence avec peu de cas.
- `fiches/principes_analyse.md`, principes 16 « Nommer la quantité qu'on estime » et 17 « Un postulat se défend, il ne se teste pas ».
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. Pages du livre imprimé.

**But, pourquoi il faut une stratégie**

> "Malheureusement, nous ne pouvons jamais observer les deux résultats potentiels pour un seul et même individu. Par conséquent, l’effet de traitement individuel dans l’équation 7.1 est toujours impossible à mesurer. C’est ce qu’on appelle le problème fondamental de l’inférence causale." (Arel-Bundock 2021, p. 139)

**Étape 3, les stratégies**

Le tableau de choix est dans `fiches/fiche_18.md` ; il est un ajout du workflow, construit à partir des chapitres 12 à 15 d'Arel-Bundock (2021).

> "Premièrement, il s’agit d’une « expérience » ou d’un « essai » au sens où le chercheur contrôle et manipule la valeur du traitement auquel chaque individu est soumis. Deuxièmement, l’expérience est dite « contrôlée », puisque l’objectif est d’étudier la différence entre les résultats dans un « groupe de traitement » et dans un « groupe de contrôle ». Troisièmement, l’essai contrôlé est « aléatoire » car l’analyste fixe la valeur du traitement que chaque participant reçoit en faisant appel au hasard." (Arel-Bundock 2021, p. 185)

> "Une bonne variable instrumentale remplit trois conditions : inclusion, exclusion et monotonicité." (Arel-Bundock 2021, p. 212)

> "En permettant à chaque unité d’observation d’avoir sa propre constante, le modèle avec effets fixes contrôle tous les facteurs qui sont (a) propres à une unité d’observation, et (b) constants d’une période de mesure à l’autre." (Arel-Bundock 2021, p. 229)

**Étape 4, le postulat en une phrase** (deux modèles)

> "Il est important de souligner le postulat fondamental qui doit être accepté pour qu’on puisse donner une interprétation causale à ce résultat : la tenue d’une élection dans l’année qui suit l’imposition de la taxe doit être aléatoire." (Arel-Bundock 2021, p. 203)

> "Le principal postulat qu’il faut accepter pour donner une interprétation causale à une analyse par méthode des doubles différences est le suivant : en l’absence de traitement, les groupes de traitement et de contrôle auraient suivi une tendance commune." (Arel-Bundock 2021, p. 237)

**Étape 5, un postulat se défend, il ne se teste pas**

> "De plus, contrairement à la condition d’inclusion, la condition d’exclusion est une propriété essentiellement théorique; les tests empiriques ne peuvent habituellement pas démontrer qu’elle est satisfaite. [...] Justifier l’utilisation d’une variable instrumentale est un exercice théorique et rhétorique : le chercheur doit faire appel à sa connaissance substantive de l’objet de recherche pour convaincre son interlocuteur que l’exclusion est raisonnable." (Arel-Bundock 2021, p. 214)

> "Ceci dit, il est important de souligner que la méthode des doubles différences ne nous permet pas d’échapper au problème fondamental de l’inférence causale. En effet, le postulat des tendances communes fait appel à une hypothèse contre-factuelle impossible à démontrer." (Arel-Bundock 2021, p. 237)

> "Si ce postulat n’est pas crédible, la stratégie d’identification causale ne l’est pas non plus." (Arel-Bundock 2021, p. 210)

**Étape 6, la quantité et sa population**

> "En effet, Imbens et Angrist (1994) expliquent que l’estimé produit par une analyse par variable instrumentale est « local » au sens où il mesure l’effet causal moyen dans le sous-échantillon des individus chez qui l’instrument affecte la variable explicative." (Arel-Bundock 2021, p. 215)

> "Si, en moyenne, les individus qui franchissent le seuil sont identiques aux individus qui ne franchissent pas le seuil, l’interprétation causale est justifiée." (Arel-Bundock 2021, p. 206)

**Étape 7, les menaces**

> "En somme, l’expérience aléatoire est une approche extrêmement puissante, mais elle n’est pas une panacée." (Arel-Bundock 2021, p. 195)

Refus du traitement, abandon, interférence, changement de comportement sous observation : Arel-Bundock 2021, p. 195 (résumé, sans citation).

**Étape 8, les vérifications annoncées**

> "Cette analyse est utile, intéressante, et rassurante, mais elle ne doit pas être interprétée comme une démonstration du postulat fondamentalement contre-factuel de la méthode des doubles différences." (Arel-Bundock 2021, p. 237)

> "dans un modèle de régression par variable instrumentale en deux étapes, si la statistique F de la première équation est plus petite que 10, les instruments sont probablement trop faibles." (Arel-Bundock 2021, p. 213, note 1)

Documenter et faire varier la fenêtre et la forme du modèle en discontinuité : Arel-Bundock 2021, p. 207 (résumé, sans citation).

**Passages du livre à ne pas reprendre** : p. 247, p. 275 et p. 283 (voir `fiches/fiche_18.md`).

**Sans source dans la documentation (choix à confirmer)**

- Le traitement à part des devis à peu de cas.
- L'étape 2, le cas où tous les chemins sont fermés par des variables mesurées.
- Décider les vérifications avant de voir les données (étape 8) : la documentation ne couvre pas la préinscription.

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.

## Gabarit : section 10 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 9.

```markdown
## 10. Stratégie d'identification

S'applique ? (oui / sans objet / devis à peu de cas : étapes 4 à 6 seulement) :

### Ce qui reste ouvert (section 9)
Chemins non fermés par les contrôles :

### Stratégies passées en revue
| Stratégie | Condition « quand » remplie ici ? | Retenue ou écartée, et pourquoi |
| --- | --- | --- |
| Contrôle statistique seul | | |
| Expérience aléatoire | | |
| Expérience naturelle | | |
| Discontinuité | | |
| Variable instrumentale | | |
| Effets fixes | | |
| Doubles différences | | |
| Multiniveau | | |

### Postulat (écrit par l'auteur)
« Pour donner une interprétation causale à ce résultat, il faut accepter que... » :

### Défense du postulat
Arguments de fond :
| Situation où le postulat serait faux | Réponse de l'auteur |
| --- | --- |

### Quantité estimée
Quantité (effet moyen, chez les traités, local, à l'intérieur des unités) :
S'applique à :
Ne s'applique pas à :

### Menaces propres à la stratégie
| Menace | Ce qui est prévu |
| --- | --- |

### Vérifications annoncées (décidées avant de voir les données)
-

### À sourcer (non couvert par la documentation)
-
```
