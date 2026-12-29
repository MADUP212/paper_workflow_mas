---
ordre: 12
fichier: "cartes/12_menaces.md"
phase: "02 Devis"
tache: "Passer en revue les menaces à l'inférence"
livrable: "Le tableau des menaces rempli : question, réponse, parade, sens probable du biais."
termine_quand: "Chaque ligne du tableau a une réponse écrite."
validation_requise: false
couverture: "Documentée"
prealables: [6, 7, 8, 9, 10, 11]
section_du_projet: 12
ressources: ["fiches/fiche_12.md", "fiches/fiche_17.md", "fiches/fiche_15.md"]
---

# 12. Passer en revue les menaces à l'inférence

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/11_cas_echantillon.md`. Carte suivante : `cartes/13_devis.md`.

## But

Passer le devis au crible avant de le rédiger : pour chaque menace à l'inférence, une réponse écrite, la parade prévue et le sens probable du biais. Ce qui ne peut pas être écarté ira dans les limites.

## Ce qu'il faut avoir avant

- Les sections 6 à 11 de `documentation/projet_de_recherche.md`, validées.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

`documentation/projet_de_recherche.md`, section 12 « Menaces à l'inférence ».

## Outil et justification

- **Fichier `documentation/projet_de_recherche.md`** : document du projet, versionné dans le dépôt.
- Aucun outil d'analyse : c'est une revue du devis, avant les données.

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Conduire la carte, poser les questions, remplir le tableau (étapes 1 à 4, 8 à 10) | Sonnet |
| Juger le sens du biais, contester les « ne s'applique pas » (étapes 5 à 7) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 6 à 11. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Composer la liste des menaces.**
   - Toujours : les douze menaces du tableau général (`fiches/fiche_12.md`).
   - Si l'étude estime un effet sur des données d'observation : les cinq lignes du tableau d'Arel-Bundock (variable omise, sélection dans l'analyse, sélection dans le traitement, mesure, simultanéité) et les trois postulats (indépendance, stabilité et non-interférence, positivité).
   - Si le devis repose sur une régression ou une comparaison classique : les cinq relations causales qu'elles manquent, selon Hall.
3. **Passer les menaces une à une.** Poser la question à l'auteur. La réponse s'appuie sur ce qui est déjà écrit : le graphe (section 9), la stratégie (section 10), la sélection (section 11), les définitions (section 8). L'agent cite la section ; il ne répond pas à la place de l'auteur.
4. **Pour chaque menace réelle, faire écrire la parade.** Changer le devis, mesurer la variable manquante, ajouter une vérification, ou accepter la menace et le dire.
5. **Faire dire le sens et l'ampleur probables du biais.** Surestime-t-il ou sous-estime-t-il l'effet, et de combien, grossièrement ? Si on ne peut pas le dire, l'écrire, et prévoir de présenter les résultats avec plus d'incertitude. Ne pas supposer par réflexe qu'une erreur de mesure atténue l'effet.
6. **Avant d'invoquer la simultanéité**, demander une théorie claire et vérifier que la temporalité est décrite assez finement.
7. **Contester chaque « ne s'applique pas ».** Pour chaque menace que l'auteur écarte, demander la raison et l'écrire. Aucune ligne du tableau ne reste vide.
8. **Répercuter.** Si une menace oblige à changer le graphe, la stratégie ou les cas, rouvrir la carte correspondante plutôt que corriger ici.
9. **Préparer les limites.** Dresser la liste des menaces non écartées, et dire à quelle population les résultats pourront s'étendre. Cette liste servira à `cartes/13_devis.md` et à `fiches/fiche_15.md`.
10. **Écrire et s'arrêter.** Reporter dans la section 12, noter au journal des décisions les menaces acceptées, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Déclarer qu'une menace ne s'applique pas.
- Deviner le sens d'un biais sans raisonnement écrit.
- Minimiser une menace pour que le devis paraisse plus solide.
- Proposer de mémoire un remède que la documentation ne couvre pas.

## Fichiers du dépôt à consulter

- `fiches/fiche_12.md`, pour le tableau des douze menaces.
- `fiches/fiche_17.md`, pour les biais sur données d'observation, leur sens et leurs remèdes.
- `fiches/fiche_15.md`, pour la façon d'écrire les limites.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations reprises des fiches et des relevés vérifiés. Les questions du tableau sont un ajout du workflow ; chacune renvoie à sa source.

**Pourquoi cette revue, et quand**

> "Une des premières étapes de toute analyse causale devrait être de réfléchir sérieusement à la sélection des cas d’étude et à la possibilité que l’assignement au traitement dépende des autres variables du modèle. Cette réflexion doit passer par l’analyse d’un GOA (chapitre 6) ou par un argument explicite concernant l’indépendance entre le traitement et les résultats potentiels (chapitre 7)." (Arel-Bundock 2021, p. 167-168)

**Étape 2, ce que la régression suppose**

> "It assumes that all the relevant interaction effects among the causal variables have been captured by interaction terms in the regression. It assumes that the cases are fully independent, such that the values of the causal variables in one case are unaffected by the value of the causal variables or outcomes in other cases." (Hall 2003, p. 382)

Les cinq relations causales que la régression et la comparaison classique manquent : Hall 2003, p. 383 (liste de l'auteur, résumée dans `fiches/fiche_12.md`). Les trois postulats : Arel-Bundock 2021, p. 143-144 (résumé, sans citation).

**Étape 3, la variable omise et la sélection**

> "Une relation observée entre deux variables peut être factice si elle est causée par une troisième variable ignorée par notre modèle statistique. Dans ce cas, on dit que notre estimé de l’effet causal souffre d’un biais par variable omise." (Arel-Bundock 2021, p. 147)

> "Le chercheur qui observe une corrélation entre deux variables doit faire preuve d’imagination scientifique afin de penser aux tiers facteurs pertinents. C’est là un travail créatif et théorique qui doit être soutenu par notre connaissance qualitative de l’objet d’étude ainsi que par les études antérieures." (Arel-Bundock 2021, p. 148)

> "En sciences sociales, cette expression peut faire référence à deux problèmes distincts, qui impliquent des solutions distinctes." (Arel-Bundock 2021, p. 156, à propos du « biais de sélection »)

> "La variable S est encadrée pour représenter une intuition importante : lorsqu’une analyste exclut des observations de son échantillon en fonction de S, c’est comme si elle « conditionnait » ou si elle « contrôlait » cette variable." (Arel-Bundock 2021, p. 157)

**Étape 5, le sens du biais**

> "If bias is unavoidable, we should at least try to understand its direction and likely order of magnitude. If all else fails—that is, if we know there is bias but cannot determine its direction or magnitude—our research will be better if we at least increase the level of uncertainty we use in describing our results." (King, Keohane et Verba 1994, p. 199)

> "En règle générale, la force du biais est proportionnelle à la taille de l’erreur de mesure. Par contre, la taille ou la direction du biais de mesure est très difficile à anticiper en pratique, surtout lorsque les erreurs sont dépendantes et/ou différentielles." (Arel-Bundock 2021, p. 173)

**Étape 6, la simultanéité**

> "Ce GOA motive une mise en garde : avant de postuler qu’une relation entre deux variables est bidirectionnelle et que l’analyse souffre d’un biais de simultanéité, l’analyste doit offrir une théorie claire à cet effet et s’assurer que la supposée simultanéité n’est pas simplement due au fait que le mécanisme causal est mal spécifié ou que la temporalité du phénomène n’est pas spécifiée avec suffisamment de granularité." (Arel-Bundock 2021, p. 179)

**Étape 9, les limites**

> "Si cette analyse théorique mène à la conclusion que nos résultats souffrent de biais de sélection, il est important de faire preuve de transparence et de décrire clairement l’échantillon et la population à laquelle on peut généraliser." (Arel-Bundock 2021, p. 168)

**Passages du livre à ne pas citer** : p. 159 (figure 9.1, panneau de droite) et p. 174-175 (voir `fiches/fiche_17.md`).

**Sans source dans la documentation (choix à confirmer)**

- La règle « aucune ligne vide » et la contestation de chaque « ne s'applique pas » (étape 7).
- La composition de la liste selon le type de devis (étape 2).

**Références complètes**

- Arel-Bundock, Vincent. 2021. *Analyse causale et méthodes quantitatives : une introduction avec R, Stata et SPSS*. Montréal : Presses de l'Université de Montréal.
- Büthe, Tim. 2002. « Taking Temporality Seriously: Modeling History and the Use of Narratives as Evidence ». *American Political Science Review* 96 (3) : 481-493.
- Collier, David. 1995. « Translating Quantitative Methods for Qualitative Researchers: The Case of Selection Bias ». *American Political Science Review* 89 (2) : 461-466.
- Dessler, David et John Owen. 2005. « Constructivism and the Problem of Explanation: A Review Article ». *Perspectives on Politics* 3 (3) : 597-610.
- Geddes, Barbara. 1990. « How the Cases You Choose Affect the Answers You Get: Selection Bias in Comparative Politics ». *Political Analysis* 2 : 131-150.
- George, Alexander L. et Andrew Bennett. 2005. *Case Studies and Theory Development in the Social Sciences*, ch. 1. Cambridge, MA : MIT Press.
- Hall, Peter A. 2003. « Aligning Ontology and Methodology in Comparative Research ». Dans James Mahoney et Dietrich Rueschemeyer (dir.), *Comparative Historical Analysis in the Social Sciences*. Cambridge : Cambridge University Press, 373-404.
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Lieberson, Stanley. 1991. « Small N's and Big Conclusions: An Examination of the Reasoning in Comparative Studies Based on a Small Number of Cases ». *Social Forces* 70 (2) : 307-320.
- Lustick, Ian S. 1996. « History, Historiography, and Political Science: Multiple Historical Records and the Problem of Selection Bias ». *American Political Science Review* 90 (3) : 605-618.

## Gabarit : section 12 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 11. « rec. » : page du recueil de textes.

```markdown
## 12. Menaces à l'inférence

### Tableau général (toujours)
| Menace | Question | Source | Réponse de l'auteur (section à l'appui) | Parade, ou « acceptée » | Sens et ampleur probables du biais |
| --- | --- | --- | --- | --- | --- |
| Devis indéterminé | Ai-je plus d'inférences à faire que d'observations ? Deux variables explicatives sont-elles indissociables dans mes cas ? | KKV, p. 119 | | | |
| Variable omise | Y a-t-il un facteur qui influence le résultat et qui est lié à ma cause ? | KKV, p. 170 | | | |
| Contrôle d'une conséquence | Est-ce que je contrôle une variable qui découle de ma cause ? | KKV, p. 173 ; King 2006, p. 124 | | | |
| Contrôles inutiles | Est-ce que j'ajoute des contrôles sans effet, qui coûtent en précision ? | KKV, p. 183-184 | | | |
| Endogénéité | Le résultat influence-t-il la cause ? | KKV, p. 185 | | | |
| Erreur de mesure | Ma cause principale est-elle mesurée avec du bruit ? | KKV, p. 158 | | | |
| Biais de sélection | Ma règle de sélection est-elle liée au résultat ? | Geddes 1990, p. 134-135 ; Collier 1995, p. 462 | | | |
| Hétérogénéité causale | L'effet est-il le même dans tous mes cas ? | Hall 2003, p. 382-383 ; KKV, p. 93 | | | |
| Dépendance entre cas | Mes cas s'influencent-ils (diffusion, apprentissage) ? | George et Bennett 2005, p. 292 rec. ; Büthe 2002, p. 489 | | | |
| Hasard | Mon résultat pourrait-il être une coïncidence, vu le nombre de cas ? | Lieberson 1991, p. 315 | | | |
| Circularité | Est-ce que je mesure la cause par l'effet ? | Dessler et Owen 2005, p. 602 et 606 | | | |
| Sources | Ai-je retenu les sources qui vont dans mon sens ? | Lustick 1996, p. 608 | | | |

### Données d'observation (si l'étude estime un effet)
Pages d'Arel-Bundock 2021.
| Biais | Question | Réponse de l'auteur | Parade | Sens probable |
| --- | --- | --- | --- | --- |
| Variable omise | Y a-t-il un tiers facteur lié à la cause et à l'effet ? (p. 147, 153) | | | |
| Sélection dans l'analyse | Mon échantillon exclut-il des cas selon une variable liée à la cause ou à l'effet ? (p. 156-157) | | | |
| Sélection dans le traitement | Sans traitement, les traités auraient-ils eu le même résultat que les autres ? (p. 165-166) | | | |
| Mesure | L'erreur est-elle liée à la cause, à l'effet, ou à l'autre erreur ? Un contrôle est-il mal mesuré ? (p. 171-173) | | | |
| Simultanéité | L'effet cause-t-il aussi la cause ? (p. 177) | | | |

Postulats (p. 143-144) : indépendance / stabilité et non-interférence / positivité. Pour chacun, pourquoi il tient ici :

### Régression ou comparaison classique (Hall 2003, p. 383)
Laquelle des cinq relations pourrait s'appliquer ici, et qu'est-ce qui est prévu :

### Pour les limites
Menaces non écartées :
Population à laquelle les résultats pourront s'étendre :
Cartes rouvertes à la suite de cette revue :
```
