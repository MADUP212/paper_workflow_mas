---
ordre: 38
fichier: "cartes/38_relecture_langue.md"
phase: "08 Révision"
tache: "Relecture de langue et de structure"
livrable: "Manuscrit relu, journal des erreurs à jour."
termine_quand: "Chaque passe est faite, un type de problème à la fois ; chaque changement proposé par l'agent a été accepté ou refusé par l'auteur ; le journal des erreurs est à jour."
validation_requise: false
couverture: "Documentée"
prealables: [32, 37]
section_du_projet: 38
ressources: ["fiches/langue_de_la_recherche.md", "fiches/fiche_14.md", "documentation/journal_des_erreurs.md"]
---

# 38. Relecture de langue et de structure

Phase 08 « Révision ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/37_relecture_fond.md`. Carte suivante : `cartes/39_commentaires.md`.

## But

Relire le manuscrit pour la structure et la langue, en plusieurs passes qui ne cherchent chacune qu'un type de problème, sans changer ce que le texte affirme. L'auteur accepte ou refuse chaque changement, et note ses erreurs récurrentes pour les prochains textes.

## Ce qu'il faut avoir avant

- La relecture de fond terminée (section 37 de `documentation/projet_de_recherche.md`, validée) : aucun constat bloquant ouvert.
- La décision de départ sur l'usage de l'IA, dans `documentation/journal_de_recherche.md` : elle dit si l'agent peut proposer des reformulations, ou seulement signaler.
- Les consignes de la revue visée (langue, orthographe, longueur, mise en forme), relevées à la section 32.

## Où ça va

- `redaction/article.qmd` : les corrections acceptées.
- `documentation/journal_des_erreurs.md` : les erreurs récurrentes de l'auteur, d'un texte à l'autre.
- `documentation/projet_de_recherche.md`, section 38 « Relecture de langue et de structure » : le suivi des passes.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Git | Déposer une version avant chaque passe ; l'auteur voit chaque changement ligne par ligne | Les langages de balisage n'ont pas de suivi des modifications : Git le remplace (livre d'outils, ch. 8) |
| Correcteur de l'éditeur de texte, réglé sur la langue de l'article | Orthographe et grammaire, par l'auteur | Pratique retenue, sans source citée |
| Antidote, si l'auteur l'utilise | Correction ; sa fonction de reformulation est une IA générative, à déclarer | FESP, foire aux questions de la page sur l'IA générative |
| Skill de style de l'auteur, s'il en a un | Garder sa voix dans les reformulations proposées | `CLAUDE.md` : l'agent demande à l'auteur s'il en a un, et l'ajoute |
| `fiches/langue_de_la_recherche.md` | Repères de langue | Documentation sur la langue de la recherche |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Passes mécaniques : termes, acronymes, renvois aux tableaux et aux figures, mise en forme, références (passes 5 et 6) | Haiku |
| Conduire la carte ; passes de structure, de paragraphe et de phrase ; tenir le suivi et le journal des erreurs (étapes 1 à 5, 8 à 10) | Sonnet |
| Vérifier qu'aucune correction n'a changé le sens, un chiffre, une réserve ou le langage causal (étape 7) | Opus |
| Relire le texte final avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md`, la section 37 et, s'il existe, `documentation/journal_des_erreurs.md`. Si un constat bloquant reste ouvert, s'arrêter et le dire. Relire la décision de départ : si elle ne permet pas à l'agent de reformuler, il signale les problèmes et l'auteur corrige.
2. **Préparer.** L'auteur laisse reposer le texte, au moins une nuit. Il dépose la version dans Git. Demander à l'auteur s'il a un skill de style, et l'ajouter si c'est le cas. Relever les consignes de la revue : variété de langue et d'orthographe, limite de mots, style des titres.
3. **Faire les passes, une à la fois, dans cet ordre.** Chaque passe ne cherche qu'un type de problème ; les autres sont laissés pour leur tour.
   - **Passe 1, structure d'ensemble.** La liste des titres se lit-elle comme un résumé de l'argument ? Les sections vont-elles du général au précis ? Les idées sont-elles traitées dans l'ordre où elles sont annoncées, chacune finie avant la suivante ?
   - **Passe 2, paragraphes.** Une idée par paragraphe, annoncée dans sa première phrase. Le paragraphe mène-t-il à quelque chose (« et alors ? ») ? Le passage d'un paragraphe au suivant est-il visible ? Un mot de liaison ne crée pas le lien logique : vérifier que le lien existe.
   - **Passe 3, phrases.** Phrases trop longues, sujet loin du verbe, voix passive qui cache qui fait quoi, nominalisations, mots de remplissage, répétitions, jargon sans définition.
   - **Passe 4, précision.** Affirmations vagues (« plusieurs études », « un effet important ») remplacées par le fait précis déjà présent dans l'article, ou signalées à l'auteur. Temps des verbes cohérents. Registre : pas de formules familières.
   - **Passe 5, cohérence.** Même mot pour le même concept (section 8), acronymes définis à leur première occurrence, noms de variables identiques dans le texte, les tableaux et les figures, renvois (« tableau 2 », « figure 1 ») exacts.
   - **Passe 6, mise en forme et références.** Consignes de la revue, titres, notes, légendes, bibliographie compilée, orthographe et typographie de la langue de l'article.
4. **Partir des erreurs connues.** Avant la passe 3, sortir la liste du journal des erreurs et chercher d'abord celles-là, les plus fréquentes et les plus nuisibles en premier.
5. **Proposer, sans imposer.** Pour chaque passe, l'agent remet la liste des problèmes : où, quel problème, correction proposée. Les corrections mécaniques (une faute, un renvoi) peuvent être groupées ; toute reformulation d'une phrase est présentée une à une, avec l'original. L'auteur accepte, modifie ou refuse.
6. **Faire relire par l'auteur ce que l'agent ne peut pas juger.** Lecture à voix haute des passages clés (résumé, introduction, conclusion) ; relecture sur papier si possible ; un regard neuf, en échangeant un passage avec un collègue.
7. **Vérifier que le sens n'a pas bougé.** Après les passes, comparer la version de départ et la version corrigée : aucun chiffre, aucune citation exacte, aucune réserve, aucun verbe causal, aucune référence n'a changé. Tout changement de sens est annulé, ou renvoyé à l'auteur comme une question de fond.
8. **Recompter et recompiler.** Mots par section contre le budget de la section 32 ; limite de la revue ; le fichier compile ; le résumé respecte toujours sa limite.
9. **Mettre à jour le journal des erreurs.** Noter les erreurs qui reviennent, pas chaque occurrence : la date, un exemple, la correction, et la règle à retenir. Une ou deux par texte suffisent.
10. **Écrire et s'arrêter.** Reporter dans la section 38. L'entrée à `documentation/journal_de_recherche.md` dit quelles passes l'agent a faites, combien de reformulations il a proposées et combien l'auteur en a gardé : c'est ce que demandera une déclaration sur l'usage de l'IA. Passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Reformuler si la décision de départ ne le permet pas.
- Réécrire un paragraphe entier pour l'améliorer : il corrige ce que la passe cherche, rien d'autre.
- Changer un chiffre, une citation exacte, une référence, une réserve ou un verbe causal.
- Appliquer une reformulation sans la montrer à l'auteur avec l'original.
- Lisser la voix de l'auteur vers un style générique, ou ajouter des mots de liaison là où le lien logique manque.
- Rouvrir une question de fond : elle retourne à `cartes/37_relecture_fond.md`.
- Verser le manuscrit dans un autre outil de correction en ligne.

## Fichiers du dépôt à consulter

- `fiches/langue_de_la_recherche.md`, pour la langue de la recherche.
- `fiches/fiche_14.md`, pour la liste de contrôle de rédaction de King.
- `documentation/journal_des_erreurs.md`, pour les erreurs récurrentes de l'auteur.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

**Étape 1, ce que l'université permet et demande**

Faculté des études supérieures et postdoctorales de l'Université Laval, Trousse et page sur l'IA générative, téléchargées le 29 décembre 2026. Ces règles visent les mémoires et les thèses.

> « Déterminez clairement les tâches pour lesquelles l’IA générative peut être utilisée (p. ex. aide à la recherche documentaire, traduction et résumé d’un article avant d’en faire une lecture approfondie, révision linguistique) et celles où elle ne doit pas remplacer l’effort intellectuel (p. ex. analyse critique, construction d’argumentation). »

> « Rédigez d’abord vos idées avant de solliciter ces outils pour la révision linguistique. La rédaction stimule votre engagement dans la réflexion sur le contenu et vous permet de développer votre propre style et votre pensée critique. N’utilisez pas l’IA générative pour rédiger intégralement des sections de votre travail. »

Sur les logiciels de correction, dans la foire aux questions :

> « Si l’on utilise la fonction de reformulation, la déclaration serait obligatoire. »

Sur le texte confié à un outil :

> « Par ailleurs, notez que votre propre droit d’auteure ou d’auteur peut être mis à risque lorsque vous alimentez un outil d’IA générative non sécurisé avec des textes que vous avez rédigés, par exemple en vue d’une révision linguistique. Ils serviront alors de données d’apprentissage et pourront contribuer à générer de nouveaux contenus dans lesquels votre travail intellectuel ne sera pas reconnu. »

**Étape 5, l'agent propose, l'auteur juge**

> « En ce sens, l'IA peut être utile afin de revoir, d'évaluer et de faire des suggestions sur ce que le chercheur a produit. Mais le chercheur doit rester au centre des décisions et évaluer si les recommandations faites par l'IA sont utiles et ne dérogent pas du propos et de l'argument qu'il souhaite faire. » (Rivest, Foisy et Cadieux 2026, ch. 9, « Après la recherche »)

> « Produire, c'est demander à l'IA ce qu'on n'aurait pas su faire soi-même. Peaufiner, c'est lui demander d'améliorer ce qu'on a déjà fait. La différence ne tient pas à la taille de la tâche mais à la capacité de juger le résultat, qui suppose d'avoir fait le chemin une première fois. » (Rivest, Foisy et Cadieux 2026, ch. 9, « L'IA et la science »)

**Passe 1, les titres**

> "Heading titles should be clear, contain no acronyms, and should summarize the key point you are making in the section." (King 2006, p. 121)

> "While writing, keep revising the list of section headings until it looks like a table of contents that conveys your key point well even if one does not read the paper." (King 2006, p. 122)

**Passes 2 à 4, la clarté est à la charge de l'auteur**

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

Peu de jargon, et le matériel technique en annexe (Przeworski et Salomon 1995, p. 2, résumé sans citation exacte).

**Étape 2, laisser reposer**

> "Let it gather a little dust, collect colleagues' comments, revise it again." (Przeworski et Salomon 1995, p. 4)

**Sans source dans la documentation (choix à confirmer)**

- Les six passes, leur ordre et leur contenu ; un seul type de problème par passe ; les erreurs les plus fréquentes d'abord ; la lecture à voix haute et sur papier ; le journal des erreurs : pratique retenue, sans source citée.
- La règle « toute reformulation est montrée avec l'original » et la comparaison finale des deux versions (étape 7) : ajouts du workflow.
- Le compte des reformulations proposées et gardées, pour la déclaration : ajout du workflow, à partir de ce que la FESP demande de pouvoir retracer.
- La documentation ne couvre pas la révision d'un texte écrit dans une langue seconde par un réviseur professionnel ; la revue visée peut en recommander un.

**Références complètes**

- Faculté des études supérieures et postdoctorales, Université Laval. « Utilisation responsable de l'intelligence artificielle générative dans les mémoires et les thèses » et Trousse d'accompagnement. [https://www.fesp.ulaval.ca/memoires-et-theses](https://www.fesp.ulaval.ca/memoires-et-theses)
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Rivest, Foisy et Cadieux. 2026. « Outils d'intelligence artificielle » (ch. 9). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : `documentation/journal_des_erreurs.md`

Fichier de l'auteur, qui sert d'un texte à l'autre. Créé à la première relecture.

```markdown
# Journal des erreurs

Erreurs qui reviennent, pas chaque occurrence. Les plus nuisibles d'abord.

| Date | Texte | Exemple (phrase entière) | Correction | Règle à retenir | Revue depuis (oui / non) |
| --- | --- | --- | --- | --- | --- |
```

## Gabarit : section 38 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 37.

```markdown
## 38. Relecture de langue et de structure

Reformulation permise à l'agent par la décision de départ (oui / non, limites) :
Skill de style de l'auteur (nom, ou aucun) :
Consignes de la revue (langue et orthographe, limite de mots, titres) :
Texte laissé au repos du ... au ... :            Version de départ (identifiant Git) :

### Suivi des passes
| Passe | Faite par | Problèmes signalés | Corrections acceptées | Refusées | Version Git après la passe |
| --- | --- | --- | --- | --- | --- |
| 1. Structure d'ensemble | | | | | |
| 2. Paragraphes | | | | | |
| 3. Phrases | | | | | |
| 4. Précision | | | | | |
| 5. Cohérence | | | | | |
| 6. Mise en forme et références | | | | | |

Reformulations proposées par l'agent :            Gardées par l'auteur :

### Relectures de l'auteur
- [ ] Résumé, introduction et conclusion lus à voix haute
- [ ] Relecture sur papier
- [ ] Passage relu par un collègue (qui, quand) :

### Le sens n'a pas bougé
- [ ] Aucun chiffre changé
- [ ] Aucune citation exacte ni référence changée
- [ ] Aucune réserve retirée, aucun verbe causal ajouté
Changements de sens trouvés, et ce qui en a été fait :

### Clôture
Mots par section contre le budget (section 32) :
Limite de la revue respectée (oui / non) :            Le fichier compile (oui / non) :
Erreurs ajoutées au journal des erreurs :
```
