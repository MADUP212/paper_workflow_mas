---
ordre: 39
fichier: "cartes/39_commentaires.md"
phase: "08 Révision"
tache: "Intégrer les commentaires de la direction et des coauteurs"
livrable: "Version approuvée par tous les auteurs."
termine_quand: "Chaque commentaire a une réponse : fait, ou refusé avec sa raison ; tous les auteurs ont approuvé par écrit la même version."
validation_requise: true
couverture: "Partielle"
prealables: [37, 38]
section_du_projet: 39
ressources: ["cartes/14_approbation_devis.md", "cartes/37_relecture_fond.md", "fiches/fiche_14.md"]
---

# 39. Intégrer les commentaires de la direction et des coauteurs

Phase 08 « Révision ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/38_relecture_langue.md`. Carte suivante : `cartes/40_revue_dossier.md`.

## But

Faire lire le manuscrit par la direction, les coauteurs et un ou deux collègues, consigner chaque commentaire, faire décider l'auteur de chacun, réviser, et obtenir l'accord écrit de tous les auteurs sur la version qui sera soumise.

## Ce qu'il faut avoir avant

- Le manuscrit relu sur le fond et sur la langue (sections 37 et 38 de `documentation/projet_de_recherche.md`, validées).
- La liste des auteurs et de leur ordre, ou la décision de la fixer ici.
- `documentation/journal_de_recherche.md` à jour, avec la décision de départ sur l'usage de l'IA et son registre.

## Où ça va

- `documentation/projet_de_recherche.md`, section 39 « Commentaires et approbation des auteurs » : la note d'envoi, le registre des commentaires, les accords.
- `redaction/article.qmd` : les révisions.
- Une copie datée du manuscrit approuvé : `redaction/article_approuve_AAAA-MM-JJ.pdf`.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Slack ou courriel, par l'auteur | Envoyer le manuscrit et recevoir les commentaires | L'outil de messagerie de l'équipe (Slack, par exemple). L'agent ne prépare qu'un brouillon, si l'auteur le demande ; il n'envoie rien (règle de `cartes/04_validation_sujet.md`) |
| Git | Marquer la version envoyée et la version approuvée ; montrer ce que chaque commentaire a changé | Livre d'outils, ch. 8 |
| Quarto | Produire le PDF ou le fichier Word que les lecteurs annoteront | Livre d'outils, ch. 8 : le format de sortie s'adapte à des coauteurs qui n'utilisent pas le balisage |
| Fichier `documentation/projet_de_recherche.md` | Section 39 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Transcrire les commentaires reçus dans le registre, un par ligne, avec leur auteur et leur emplacement (étape 6) | Haiku |
| Conduire la carte, préparer la note d'envoi, classer les commentaires, réviser paragraphe par paragraphe avec l'auteur (étapes 1 à 5, 7 à 11) | Sonnet |
| Examiner les commentaires qui se contredisent ou qui touchent le fond, et dire ce que chaque option change à l'argument (étape 8) | Opus |
| Relire la version révisée et le registre avant la demande d'accord final | Fable |

L'auteur décide de chaque commentaire. Aucun modèle ne tranche entre deux coauteurs.

## Instructions pour l'agent

**Avant l'envoi**

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et les sections 37 et 38. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Faire la liste des lecteurs.** La direction ; chaque coauteur ; un ou deux collègues extérieurs au projet, pour un regard neuf. Pour chacun : ce qu'on lui demande de lire, et pour quand. Si l'article réplique ou critique un travail précis, demander à l'auteur s'il veut l'envoyer à son auteur avant de le rendre public.
3. **Régler la question des auteurs, si elle ne l'est pas.** Qui signe, dans quel ordre, et la contribution de chacun en une phrase. L'agent pose la question et note la réponse ; il ne propose pas d'ordre. Si l'article entre dans un mémoire ou une thèse, rappeler les exigences de la FESP citées plus bas.
4. **Préparer la note d'envoi.** Une demi-page, dans les mots de l'auteur : le point de l'article en une phrase ; ce qui a changé depuis le devis approuvé ; les faiblesses connues, reprises du registre de la section 37 ; trois à cinq questions précises ; la date souhaitée du retour ; la forme souhaitée des commentaires, par écrit. Y joindre ce qui a été convenu sur l'usage de l'IA, si un lecteur ne le sait pas encore.
5. **Remettre à l'auteur et s'arrêter.** Marquer la version dans Git, produire le fichier à annoter, préparer un brouillon de message si l'auteur le demande. L'auteur envoie. Passer la carte à « En attente de validation » dans le Kanban et attendre.

**Après le retour des commentaires**

6. **Consigner chaque commentaire.** Un par ligne : qui, où dans le texte, le commentaire dans ses mots, sans le résumer ni l'adoucir. Un commentaire oral est noté par l'auteur, avec la date. Vérifier avec l'auteur qu'aucun ne manque.
7. **Classer.** Pour chaque commentaire : ce qu'il touche (fond, analyse, structure, langue, forme) et la carte responsable. Signaler les commentaires qui se contredisent entre eux, et ceux qui contredisent une décision déjà notée au journal des décisions.
8. **Faire décider l'auteur, un commentaire à la fois.** Accepté ; accepté en partie ; refusé, avec la raison. Pour un commentaire de fond, dire ce que chaque option change à l'argument, aux analyses et aux limites. Un désaccord entre coauteurs se règle entre eux : l'agent prépare la question, pas la réponse.
9. **Réviser.** Un commentaire qui touche l'analyse rouvre la carte concernée (`cartes/26` à `cartes/31`), puis la relecture de fond. Les autres se corrigent dans le texte, paragraphe par paragraphe, selon la décision de départ. Recompter les mots, recompiler, refaire les vérifications de `cartes/37_relecture_fond.md` que les changements touchent.
10. **Répondre et obtenir l'accord.** Préparer pour chaque lecteur un tableau de réponses : son commentaire, ce qui a été fait, ou pourquoi rien n'a été fait. L'auteur l'envoie avec la version révisée, et demande à chaque coauteur son accord écrit sur la version à soumettre. Noter qui a approuvé, quand, et par quel moyen.
11. **Clore.** Quand tous les auteurs ont approuvé : copie datée du manuscrit, version marquée dans Git, entrée à `documentation/journal_de_recherche.md`, section 39 reportée, résumé en cinq lignes. Sans l'accord de tous, la carte reste ouverte et rien n'est soumis.

## Ce que l'agent ne fait pas

- Envoyer un message, relancer un lecteur ou répondre à sa place.
- Présumer de l'accord d'un coauteur, ou tenir un silence pour un accord.
- Proposer l'ordre des auteurs ou trancher un désaccord entre eux.
- Résumer, adoucir ou regrouper des commentaires au point d'en perdre un.
- Écarter un commentaire sans décision de l'auteur et sans raison écrite.
- Modifier la version approuvée après l'accord : tout changement redemande l'accord.

## Fichiers du dépôt à consulter

- `cartes/04_validation_sujet.md` et `cartes/14_approbation_devis.md`, pour le même déroulement en deux temps et la règle sur les brouillons de message.
- `cartes/37_relecture_fond.md`, pour le registre des constats et les vérifications à refaire.
- `fiches/fiche_14.md`, pour la séquence de diffusion d'un article selon King.
- `CLAUDE.md`, pour la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

**Étapes 2 et 4, demander des commentaires écrits**

> "In addition to coauthoring your paper, get others to give you written comments on a draft version." (King 2006, p. 121)

> "Start early. Begin thinking about your topic well in advance and make it a habit to collect references while you work on other tasks. Write a first draft at least three months in advance, revise it, show it to colleagues. Let it gather a little dust, collect colleagues' comments, revise it again." (Przeworski et Salomon 1995, p. 4)

**Étape 2, l'auteur du travail répliqué ou critiqué**

King l'écrit pour son cours, où l'article part d'une réplication :

> "The procedure is, before you show it to anyone else outside this class, send a copy to the author of the work you’re replicating or critiquing and respectively request comments. When you receive a response, you should revise, being as generous as possible, but only as you think is appropriate. Only at that point should you post the paper on your web site and make it fully public [...]" (King 2006, p. 121)

**Étape 4, dire les faiblesses**

> "Do not try to hide weaknesses in your paper. If you know of a problem with your analysis that you have not solved, clearly delineate the problem. If you think the problem is not that bad, explain why, but do so honestly." (King 2006, p. 122)

**Étape 8, l'auteur décide**

> « En ce sens, l'IA peut être utile afin de revoir, d'évaluer et de faire des suggestions sur ce que le chercheur a produit. Mais le chercheur doit rester au centre des décisions et évaluer si les recommandations faites par l'IA sont utiles et ne dérogent pas du propos et de l'argument qu'il souhaite faire. » (Rivest, Foisy et Cadieux 2026, ch. 9, « Après la recherche »)

**Étapes 3 et 10, si l'article entre dans un mémoire ou une thèse**

Faculté des études supérieures et postdoctorales de l'Université Laval, documents téléchargés le 29 décembre 2026. Sur l'IA, quand l'article est écrit avec la direction (Trousse) :

> « Si vous prévoyez de rédiger un article en collaboration avec votre direction de recherche, veillez également à avoir une compréhension commune et à bien définir les modalités d’utilisation de l’IA générative. À titre de copremiers auteurs ou, exceptionnellement, de coauteurs, vous êtes conjointement responsables du contenu de l’article, notamment en ce qui concerne l’intégrité scientifique et le respect du droit d’auteur. »

Sur le statut d'auteur et l'accord des coauteurs (aide-mémoire pour la rédaction avec insertion d'articles) :

> « Vous avez le statut de premier ou de copremier auteur de l’article, ou, exceptionnellement, de coauteur ayant apporté une contribution significative »

> « L’autorisation de chacune des personnes cosignant un article a été obtenue pendant la rédaction »

L'aide-mémoire demande aussi, au dépôt initial, un formulaire d'autorisation signé par les coauteurs (FES-100) pour chaque article non encore publié, et que l'avant-propos dise le rôle exact de chaque personne. La liste complète est dans `cartes/04_validation_sujet.md`.

**Sans source dans la documentation (choix à confirmer)**

- Le déroulement en deux temps, la note d'envoi et son contenu, le registre des commentaires, le tableau de réponses : repris de `cartes/14_approbation_devis.md`, où ils étaient déjà des ajouts du workflow.
- L'accord écrit de chaque coauteur avant la soumission, et la règle « un silence n'est pas un accord » : ajouts du workflow. La plupart des revues demandent que tous les auteurs aient approuvé la version soumise ; cela se vérifie dans les consignes de la revue visée, à `cartes/40_revue_dossier.md`.
- L'ordre des auteurs et les critères pour signer un article : la documentation n'en dit rien. Ce sont les usages de la discipline, de l'équipe et de la revue qui s'appliquent ; à demander à la direction.
- Les collègues extérieurs comme lecteurs : dans l'esprit de King et de Przeworski et Salomon.

**Références complètes**

- Faculté des études supérieures et postdoctorales, Université Laval. Trousse sur l'IA générative et aide-mémoire pour la rédaction d'un mémoire ou d'une thèse avec insertion d'articles. [https://www.fesp.ulaval.ca/memoires-et-theses](https://www.fesp.ulaval.ca/memoires-et-theses)
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Rivest, Foisy et Cadieux. 2026. « Outils d'intelligence artificielle » (ch. 9). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : section 39 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 38.

```markdown
## 39. Commentaires et approbation des auteurs

### Auteurs
| Auteur | Ordre | Contribution, en une phrase | Convenu le |
| --- | --- | --- | --- |

L'article entre dans un mémoire ou une thèse (oui / non) :
Usage de l'IA connu de tous les auteurs (oui / non, date) :

### Lecteurs
| Lecteur | Rôle (direction, coauteur, collègue, auteur du travail critiqué) | Ce qu'on lui demande | Envoyé le | Retour souhaité le | Reçu le |
| --- | --- | --- | --- | --- | --- |

Version envoyée (identifiant Git) :

### Note d'envoi (dans les mots de l'auteur)
Le point de l'article, en une phrase :
Ce qui a changé depuis le devis approuvé :
Faiblesses connues :
Questions précises (3 à 5) :

### Registre des commentaires
| N° | De qui | Où | Commentaire, dans ses mots | Touche (fond, analyse, structure, langue, forme) | Carte responsable | Décision de l'auteur | Raison | Fait le |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

Commentaires qui se contredisent, et comment les auteurs ont tranché :
Cartes rouvertes :

### Accord sur la version à soumettre
| Auteur | Version (identifiant Git) | Accord écrit reçu le | Par quel moyen |
| --- | --- | --- | --- |

Copie datée : redaction/article_approuve_AAAA-MM-JJ.pdf
- [ ] Chaque commentaire a une réponse : fait, ou refusé avec sa raison
- [ ] Vérifications de la section 37 refaites pour ce qui a changé
- [ ] Tous les auteurs ont approuvé la même version
```
