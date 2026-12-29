---
ordre: 42
fichier: "cartes/42_proposition_communication.md"
phase: "10 Présentation"
tache: "Soumettre une proposition de communication"
livrable: "Proposition envoyée avant la date limite du congrès."
termine_quand: "La proposition ne dit rien de plus que ce que le projet soutient à ce jour, les coauteurs l'ont approuvée, et l'accusé de réception est reçu."
validation_requise: false
couverture: "Partielle"
prealables: [14]
section_du_projet: 42
ressources: ["cartes/36_references_resume_titre.md", "fiches/fiche_13.md", "fiches/fiche_01.md"]
---

# 42. Soumettre une proposition de communication

Phase 10 « Présentation ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/41_evaluateurs.md`. Carte suivante : `cartes/43_expose.md`.

## But

Choisir un congrès avec la direction et les coauteurs, puis écrire une proposition de communication qui dit honnêtement où en est le projet : ce qui est établi, ce qui sera présenté, et rien de plus.

## Quand

Cette carte n'attend pas la fin de l'article. Les appels à communications ferment souvent des mois avant le congrès : elle peut se faire dès que le devis est approuvé (section 14), et se refait pour chaque congrès. Ce qu'elle peut annoncer dépend de l'état du projet à ce moment.

## Ce qu'il faut avoir avant

- Le devis approuvé, au minimum (section 14 de `documentation/projet_de_recherche.md`).
- Le tableau d'état du projet : quelles sections sont validées à ce jour.
- Le texte de l'appel à communications, déposé par l'auteur dans `communication/AAAA_nom-du-congres/`, avec son adresse et la date.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 42 « Proposition de communication », une par congrès.
- `communication/AAAA_nom-du-congres/` : l'appel, la proposition envoyée, l'accusé de réception.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Site du congrès et appel à communications, lus par l'auteur | Dates, formats, consignes | Seule source valable ; l'agent n'y a accès que si l'hôte est autorisé (`mise_en_place.md`), sinon l'auteur colle le texte |
| Gabarit de résumé de Gilardi | Structure de la proposition | Gabarit retenu en priorité pour les résumés (`cartes/36_references_resume_titre.md`) |
| Slack ou courriel, par l'auteur | Consulter la direction et les coauteurs | L'agent ne prépare qu'un brouillon ; il n'envoie rien |
| Fichier `documentation/projet_de_recherche.md` | Section 42 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Transcrire l'appel en liste à cocher ; compter les mots ; vérifier la proposition contre cette liste (étapes 4 et 8) | Haiku |
| Conduire la carte, dresser le tableau des congrès, remplir le gabarit avec l'auteur, rédiger ou critiquer (étapes 1 à 3, 5 à 7, 9 et 10) | Sonnet |
| Vérifier que la proposition n'annonce aucun résultat que le projet n'a pas (étape 7) | Opus |
| Relire avant la demande d'accord | Fable |

## Instructions pour l'agent

1. **Ouvrir et faire le point.** Lire `documentation/journal_de_recherche.md` et le tableau d'état du projet. Écrire en trois lignes où en est le projet : ce qui est validé, ce qui est en cours, ce qui n'existe pas encore (données, résultats). C'est ce qui borne la proposition.
2. **Dresser le tableau des congrès.** Les congrès viennent de la direction, de l'équipe de recherche, des coauteurs et de l'auteur ; l'agent n'en propose aucun de mémoire. Pour chacun, à partir de l'appel : dates et lieu ; date limite ; formats offerts (communication, affiche, atelier) ; longueur et langue de la proposition ; ce qui est exigé ensuite (texte complet, à quelle date) ; frais d'inscription et de déplacement ; aide financière possible ; publication d'actes. Chaque case porte l'adresse et la date de consultation.
3. **Faire choisir, avec la direction.** Quel congrès, quel format, qui présente, qui paie. Si le congrès publie des actes, demander à l'auteur de vérifier avec sa direction que cela ne gêne pas la publication de l'article dans la revue visée. Si l'article est déjà en évaluation, vérifier que la revue permet de le présenter. Noter les décisions.
4. **Transcrire les consignes de l'appel** en liste à cocher, dans ses mots : longueur, langue, rubriques exigées, thème ou section à choisir, renseignements sur les auteurs, anonymat.
5. **Écrire la proposition au gabarit de Gilardi**, une phrase par fonction, chacune reprise d'une section validée : importance ; lacune ; angle ; devis, données et méthode ; résultats ; portée. La cinquième phrase dépend de l'état du projet :
   - résultats validés (section 29) : les dire, avec leur réserve ;
   - analyses en cours : dire « résultats préliminaires », et lesquels ;
   - pas encore de données : dire ce que la communication présentera (le devis, la stratégie, les premiers résultats attendus à telle date) et ce que chaque résultat possible voudrait dire. Aucun résultat n'est annoncé d'avance.

   Si l'appel impose ses propres rubriques, elles priment, et les six fonctions s'y répartissent.
6. **Choisir le titre, les mots-clés et la section du congrès.** Le titre dit le point, ou la question si les résultats manquent encore. Il peut différer de celui de l'article.
7. **Vérifier contre le projet.** Chaque affirmation de la proposition renvoie à une section validée. Le langage causal suit la section 10. Rien n'est promis que le calendrier du projet ne permette de livrer avant le congrès : comparer avec les échéances du Kanban.
8. **Vérifier contre l'appel.** Chaque ligne de la liste de l'étape 4 est cochée ; la limite de mots est respectée ; la version est anonyme si l'appel le demande.
9. **Faire approuver et remettre.** Tous les auteurs nommés approuvent la proposition par écrit. L'auteur soumet. Déposer dans `communication/` la proposition telle qu'envoyée et l'accusé de réception.
10. **Noter la suite et s'arrêter.** Inscrire dans le Kanban les échéances qui en découlent : date de la réponse, inscription, dépôt du texte complet, date du congrès. Reporter dans la section 42, ajouter une entrée à `documentation/journal_de_recherche.md`, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Annoncer un résultat que le projet n'a pas, ou écrire comme acquis ce qui est attendu.
- Proposer un congrès de mémoire, ou affirmer une date limite, des frais ou un format sans l'appel sous les yeux.
- Soumettre la proposition, créer un compte, s'inscrire ou payer quoi que ce soit.
- Engager un coauteur à présenter ou à se déplacer.
- Reprendre le résumé de l'article sans l'adapter à la limite et aux rubriques de l'appel.

## Fichiers du dépôt à consulter

- `cartes/36_references_resume_titre.md`, pour le gabarit de Gilardi et la vérification du résumé contre l'article.
- `fiches/fiche_13.md` et `fiches/fiche_01.md`, pour ce qu'un lecteur de propositions cherche.
- `cartes/40_revue_dossier.md`, pour la politique de la revue visée.
- `CLAUDE.md`, pour la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

**Étape 5, ce qu'un évaluateur de propositions cherche**

Przeworski et Salomon écrivent pour des demandes de financement, lues en grand nombre par un comité ; un comité de congrès lit de la même façon (extension du workflow).

> "[...] every proposal reader constantly scans for clear answers to three questions: • What are we going to learn as the result of the proposed project that we do not know now? • Why is it worth knowing? • How will we know that the conclusions are valid?" (Przeworski et Salomon 1995, p. 1)

> "So, say what you have to say immediately, crisply, and forcefully. The opening paragraph, or the first page at most, is your chance to grab the reviewer's attention. Use it." (Przeworski et Salomon 1995, p. 1)

> "But even if you adopt this strategy, do not fail to leave the reviewer with something to remember: some message that will remain after reading many other proposals and discussing them for hours and hours." (Przeworski et Salomon 1995, p. 1)

**Étape 5, le gabarit**

> "Everyone agrees that this issue is really important. But we do not know much about this specific question, although it matters a great deal, for these reasons. We approach the problem from this perspective. Our research design focuses on these cases and relies on these data, which we analyze using this method. Results show what we have learned about the question. They have these broader implications." (Gilardi 2021)

**Étape 5, dire ce qu'on fera, précisément**

> "Be as specific as you possibly can be about the activities you plan to undertake to collect information, about the techniques you will use to analyze it, and about the tests of validity to which you commit yourself. Most proposals fail because they leave reviewers wondering what the applicant will actually do. Tell them! Specify the archives, the sources, the respondents, and the proposed techniques of analysis." (Przeworski et Salomon 1995, p. 3)

**Étape 6, le titre**

> "Your title should convey *your* key point by summarizing clearly your argument or angle. An appropriate title is not a list of topics or “the effect of A on B.”" (King 2006, p. 122)

**Étape 7, ne rien annoncer d'avance**

> "we should avoid forging sweeping conclusions from weak data." (King, Keohane et Verba 1994, p. 32)

> "A negative result is as useful as a positive one; both can provide just as much information about the world." (King, Keohane et Verba 1994, p. 105, note 15)

**Pourquoi présenter**

King place le colloque après les commentaires écrits et la révision, comme une des deux sorties d'un article, avec la revue (King 2006, p. 121, résumé sans citation exacte).

**Sans source dans la documentation (choix à confirmer)**

- Tout ce qui touche au choix d'un congrès : les colonnes du tableau, le format, le financement, les actes. La documentation n'en dit rien ; ce sont les usages de la discipline et de l'équipe de recherche, à demander à la direction.
- Les trois cas de la cinquième phrase, selon l'état des résultats : ajout du workflow.
- La comparaison avec les échéances du Kanban (étape 7).
- La règle sur la présentation d'un article en cours d'évaluation : elle dépend de chaque revue.

**Références complètes**

- Gilardi, Fabrizio. 2021. « Good Abstracts: A Template ». 24 février 2021. [https://fabriziogilardi.org/media/files/good-abstracts.pdf](https://fabriziogilardi.org/media/files/good-abstracts.pdf)
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.

## Gabarit : section 42 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 41. Une section par congrès.

```markdown
## 42. Proposition de communication : (congrès, année)

### État du projet au (date)
Validé :
En cours :
Pas encore :

### Congrès envisagés
| Congrès | Proposé par | Dates, lieu | Date limite | Formats | Longueur, langue | Exigé ensuite (texte complet, date) | Frais | Aide possible | Actes publiés | Adresse et date de consultation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

### Décisions (avec la direction, le ...)
Congrès et format :
Qui présente :            Qui paie :
Actes : compatible avec la revue visée (oui / non, vérifié comment) :
Article en évaluation : présentation permise par la revue (oui / non / sans objet) :

### Consignes de l'appel (dans ses mots)
| N° | Exigence | Fait |
| --- | --- | --- |

### Proposition au gabarit de Gilardi
| Phrase | Fonction | Reprend la section | Mon texte |
| --- | --- | --- | --- |
| 1 | Importance | 1 | |
| 2 | Lacune | 2 | |
| 3 | Angle | 3, 7 | |
| 4 | Devis, données, méthode | 13, ou 33 | |
| 5 | Résultats : validés / préliminaires / ce qui sera présenté | 29, ou 22 | |
| 6 | Portée | 34, ou 1 | |

Titre :            Mots-clés :            Section ou thème du congrès :
Mots :            Écrite par (auteur / agent) :            Changée par l'auteur :

### Vérifications
- [ ] Chaque affirmation renvoie à une section validée
- [ ] Aucun résultat annoncé d'avance ; « préliminaire » écrit là où c'est le cas
- [ ] Ce qui est promis tient dans le calendrier du projet
- [ ] Consignes de l'appel cochées ; limite de mots respectée

### Accord et envoi
| Auteur | Accord écrit reçu le |
| --- | --- |

Soumise par l'auteur le :            Accusé de réception reçu le :
Échéances reportées au Kanban (réponse, inscription, texte complet, congrès) :
```
