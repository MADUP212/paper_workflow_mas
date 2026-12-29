---
ordre: 7
fichier: "cartes/07_theorie_hypotheses.md"
phase: "02 Devis"
tache: "Écrire la théorie et les hypothèses"
livrable: "Le modèle théorique, les hypothèses, ce qui les réfuterait, les explications rivales et les implications observables."
termine_quand: "Chaque hypothèse dit ce qui la réfuterait et son domaine d'application ; les rivales retenues ont été réellement proposées par quelqu'un."
validation_requise: false
couverture: "Documentée"
prealables: [3, 5, 6]
section_du_projet: 7
ressources: ["fiches/fiche_03.md", "fiches/principes.md"]
---

# 07. Écrire la théorie et les hypothèses

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/06_but_type_devis.md`. Carte suivante : `cartes/08_concepts.md`.

## But

Écrire le modèle théorique, en tirer les hypothèses et leurs implications observables, dire ce qui réfuterait chacune, et montrer où elles se séparent des explications rivales.

## Ce qu'il faut avoir avant

- Les sections 3 (question), 5 (revue narrative, avec le tableau des explications rivales) et 6 (but et type de devis) de `documentation/projet_de_recherche.md`, validées.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

`documentation/projet_de_recherche.md`, section 7 « Théorie et hypothèses ».

## Outil et justification

- Fichier `documentation/projet_de_recherche.md` : document du projet, versionné dans le dépôt.
- **Zotero (API)**, pour relire les fiches des textes qui portent les théories rivales (`CLAUDE.md`).

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Conduire la carte, faire écrire le modèle, remplir les tableaux (étapes 1 à 4, 9 et 10) | Sonnet |
| Poser les quatre questions à chaque hypothèse, confronter aux rivales, chercher les pièges (étapes 5 à 8) | Opus |
| Relire la section avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, puis les sections 3, 5 et 6. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Adapter au but.** Si le but est d'expliquer, la carte s'applique telle quelle. Si le but est de décrire ou d'interpréter, remplacer « hypothèse » par « attente » : ce qu'on s'attend à trouver et ce qui surprendrait. Les étapes 5 à 7 se font alors sans vocabulaire causal.
3. **Faire écrire le modèle.** En quelques phrases, par l'auteur : la source (ce qui cause), le processus (par quel mécanisme) et l'effet. Un schéma suffit ; le modèle n'a pas à être formel.
4. **Déduire les implications observables.** Lister tout ce qu'on devrait observer si le modèle est juste : le résultat final, mais aussi les actions attendues des acteurs, ce qu'ils diraient, et l'ordre des événements. En chercher le plus possible.
5. **Formuler chaque hypothèse et lui poser quatre questions.**
   - Comment saurait-on qu'elle est fausse ?
   - Quelle implication a le moins de chances de se vérifier si la théorie est fausse ?
   - Où sa prédiction diffère-t-elle de celle des rivales ?
   - Dans quel domaine s'applique-t-elle (lieux, périodes, populations) ?
6. **Confronter aux explications rivales.** Reprendre le tableau de la section 5. Ne garder que les rivales que quelqu'un a réellement proposées, avec la référence. Pour chacune, écrire l'observation qui départagerait. Si aucune observation ne départage, le dire.
7. **Passer les cinq règles de King, Keohane et Verba.** Théorie réfutable ; cohérente ; variable dépendante bien choisie ; concrète ; aussi englobante que possible. Pour la dernière, rappeler que la portée se paie en précision (Sartori) et laisser l'auteur trancher.
8. **Chercher trois pièges.**
   - La cause est-elle repérée par l'effet qu'elle doit expliquer ?
   - Y a-t-il des exceptions ajoutées pour sauver la théorie ?
   - L'hypothèse a-t-elle été resserrée après avoir vu les données qui serviront à la tester ?
9. **Faire écrire la section par l'auteur.** Le modèle, les hypothèses et le choix des rivales sont ceux de l'auteur. Pour le texte qui les relie, l'auteur écrit, ou demande à l'agent de rédiger selon la règle de rédaction de `CLAUDE.md`, un paragraphe à la fois. L'agent critique et propose des objections dans les deux cas.
10. **Écrire et s'arrêter.** Reporter dans la section 7, noter au journal des décisions les hypothèses retenues et les rivales gardées, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Proposer une théorie ou une hypothèse à la place de l'auteur.
- Inventer une explication rivale que personne n'a défendue, ou lui attribuer une référence non lue.
- Affaiblir une rivale pour qu'elle soit plus facile à écarter.
- Définir les concepts ou choisir les mesures : ce sont les cartes suivantes.

## Fichiers du dépôt à consulter

- `fiches/fiche_03.md`, pour la séquence, les cinq règles et les questions.
- `fiches/principes.md`, pour les principes sur la théorie et la réfutation.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés. « rec. » : page d'un recueil de textes.

**La séquence d'ensemble (étapes 3 à 5)**

> "As natural scientists have long understood (see Hempel, 1966), inference proceeds most efficiently by three complementary routes: (1) making clear the essential model, or process, that one hypothesizes to be at work; (2) teasing out the deductive implications of that model, focusing particularly on the implications that seem *a priori* least plausible; and (3) rigorously testing those least plausible implications against empirical reality." (Rogowski 1995, p. 467)

**Étape 3, ce qu'est un modèle**

> "I take a model to be a schematic statement of a theoretical argument, a hypothesized parsimonious abstraction or simplification of “reality” that depicts a deductively sound, systematic, regular relationship between specified aspects of reality and helps to explain that relationship." (Büthe 2002, p. 482)

Gabarit « source, processus, effet » : Dessler et Owen 2005, p. 602 (schéma à propos de Crawford ; résumé, sans citation).

**Étape 4, les implications observables**

> "every theory, to be worthwhile, must have implications about the observations we expect to find if the theory is correct. These observable implications of the theory must guide our data collection, and help distinguish relevant from irrelevant facts." (King, Keohane et Verba 1994, p. 28-29)

> "we strongly recommend that researchers routinely list all possible observable implications of their hypothesis that might be observed in their data or in other data." (King, Keohane et Verba 1994, p. 30)

> "In general, this means predictions not only about ultimate outcomes and the general shape of processes but about the specific actions expected from various types of actors, statements that might reveal their motivation, and the sequences in which actions should occur." (Hall 2003, p. 394)

**Étape 5, les quatre questions**

> "How would we know if this theory were wrong?" (Dessler et Owen 2005, p. 602)

> "First, we should consider which of our theories' implications are least likely to be confirmed if the theory is not true. This is another way of asking what the most distinctive explanatory-predictive content of the theory is." (Caporaso 1995, p. 458)

> "The researcher should isolate the set of implications that has the greatest nonoverlap in competing explanations. If a theory holds across highly diverse settings, this is more impressive than confirmation under similar conditions." (Caporaso 1995, p. 458)

> "We should always try to specify the bounds of applicability of the theory or hypothesis." (King, Keohane et Verba 1994, p. 103)

**Étape 6, quelles rivales retenir**

> "The pragmatic (but necessarily incomplete) approach we and others suggest to this problem is that researchers limit themselves to testing alternative theories, which individuals have proposed, rather than worrying over the infinite number of potential theories that lack any proponent." (George et Bennett 2005, p. 288 rec.)

> "The theory should be rendered as “brittle” as possible against observations and other theories, that is, it should be formed so as to yield predictions that could be shown to be false by available data and that are distinguishable from the predictions of rival theories. As usual, the analyst should seek as many and as diverse a set of predictions and observations as possible." (Hall 2003, p. 394)

**Étape 7, les cinq règles** (King, Keohane et Verba 1994, p. 100-113)

> "Rule 1: Construct Falsifiable Theories" (p. 100)

> "Rule 2: Build Theories That Are Internally Consistent" (p. 105)

> "Rule 3: Select Dependent Variables Carefully" (p. 107)

> "Rule 4: Maximize Concreteness" (p. 109)

> "Rule 5: State Theories in as Encompassing Ways as Feasible" (p. 113)

La tension entre portée et précision : Sartori 1970, p. 1053 (voir `cartes/08_concepts.md`).

**Étape 8, les trois pièges**

> "Crawford writes that after an argument wins the day, behavior should conform to it; but she supplies no way for us to know that an argument “won” without referring to the very behavior it is supposed to explain." (Dessler et Owen 2005, p. 602)

> "We must avoid stretching the theory beyond all plausibility by adding numerous exceptions and special cases." (King, Keohane et Verba 1994, p. 104)

> "we can make the theory less restrictive (so that it covers a broader range of phenomena and is exposed to more opportunities for falsification), but we should not make it more restrictive without collecting new data to test the new version of the theory." (King, Keohane et Verba 1994, p. 22)

**Sans source dans la documentation (choix à confirmer)**

- L'étape 2 : remplacer « hypothèse » par « attente » quand le but est de décrire ou d'interpréter.

**Références complètes**

- Büthe, Tim. 2002. « Taking Temporality Seriously: Modeling History and the Use of Narratives as Evidence ». *American Political Science Review* 96 (3) : 481-493.
- Caporaso, James A. 1995. « Research Design, Falsification, and the Qualitative-Quantitative Divide ». *American Political Science Review* 89 (2) : 457-460.
- Dessler, David et John Owen. 2005. « Constructivism and the Problem of Explanation: A Review Article ». *Perspectives on Politics* 3 (3) : 597-610.
- George, Alexander L. et Andrew Bennett. 2005. *Case Studies and Theory Development in the Social Sciences*, ch. 1. Cambridge, MA : MIT Press.
- Hall, Peter A. 2003. « Aligning Ontology and Methodology in Comparative Research ». Dans James Mahoney et Dietrich Rueschemeyer (dir.), *Comparative Historical Analysis in the Social Sciences*. Cambridge : Cambridge University Press, 373-404.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Rogowski, Ronald. 1995. « The Role of Theory and Anomaly in Social-Scientific Inference ». *American Political Science Review* 89 (2) : 467-470.
- Sartori, Giovanni. 1970. « Concept Misformation in Comparative Politics ». *American Political Science Review* 64 (4) : 1033-1053.

## Gabarit : section 7 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 6.

```markdown
## 7. Théorie et hypothèses

### Modèle (écrit par l'auteur)
Source (ce qui cause) :
Processus (par quel mécanisme) :
Effet :
Schéma :

### Implications observables
| Si le modèle est juste, on devrait observer... | Type (résultat, action d'un acteur, propos, ordre des événements) | Où l'observer |
| --- | --- | --- |

### Hypothèses (ou attentes, si le but est de décrire ou d'interpréter)
| Hypothèse | Ce qui la réfuterait | Implication la moins probable si elle est fausse | Domaine d'application |
| --- | --- | --- | --- |

### Explications rivales
| Rivale | Proposée par (référence lue) | Ce qu'elle prédit | Observation qui départagerait |
| --- | --- | --- | --- |

Rivales écartées, et pourquoi :

### Cinq règles (King, Keohane et Verba)
- [ ] Réfutable
- [ ] Cohérente
- [ ] Variable dépendante bien choisie
- [ ] Concrète
- [ ] Portée : aussi large que possible, sans perdre en précision (choix de l'auteur : ...)

### Trois pièges
- [ ] La cause n'est pas repérée par l'effet qu'elle explique
- [ ] Aucune exception ajoutée pour sauver la théorie
- [ ] Aucune hypothèse resserrée après avoir vu les données de test
```
