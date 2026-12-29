---
ordre: 4
fichier: "cartes/04_validation_sujet.md"
phase: "01 Sujet et question"
tache: "Valider le sujet avec la direction"
livrable: "Sujet et question approuvés, avec les commentaires reçus."
termine_quand: "La direction a répondu et ses commentaires sont notés sur la carte."
validation_requise: true
couverture: "Partielle"
prealables: [1, 2, 3]
section_du_projet: 4
ressources: ["fiches/fiche_13.md", "fiches/fiche_14.md"]
---

# 04. Valider le sujet avec la direction

Phase 01 « Sujet et question ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/03_question.md`. Carte suivante : `cartes/05_revue_cadrage.md`.

## But

Obtenir l'avis de la direction sur le problème, l'écart et la question avant d'investir dans le devis, et consigner ce qui a été décidé.

## Ce qu'il faut avoir avant

- Les sections 1, 2 et 3 de `documentation/projet_de_recherche.md`, validées par l'auteur.

## Où ça va

- `documentation/projet_de_recherche.md`, section 4 « Validation du sujet » : la fiche sujet envoyée, les questions posées, les commentaires reçus et la décision.
- Les changements qui en découlent vont dans les sections 1 à 3, par leurs cartes (`cartes/01_probleme.md`, `cartes/02_ecart.md`, `cartes/03_question.md`).

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Fichier `documentation/projet_de_recherche.md` | Fiche sujet et registre des commentaires | Document du projet, versionné dans le dépôt |
| Gmail (connecteur) ou slack | Préparer un brouillon de courriel à la direction, si l'auteur le demande | L'outil de messagerie de l'équipe (Slack, par exemple) ; Gmail sert quand la direction ne passe pas par Slack. Vérifier que les connecteurs sont installés. L'agent crée un brouillon ; il n'envoie jamais |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Assembler la fiche sujet à partir des sections 1 à 3 (étape 2) | Haiku |
| Conduire la carte, préparer les questions, consigner les commentaires (étapes 1, 3 à 8) | Sonnet |
| Relire la fiche sujet avant envoi | Fable |

La décision appartient à l'auteur et à sa direction. Aucun modèle ne tranche.

## Instructions pour l'agent

**Avant la rencontre**

1. **Ouvrir.** Lire les sections 1 à 3. Si l'une n'est pas validée, s'arrêter et le dire.
2. **Assembler la fiche sujet, une page au plus.** Reprendre les mots de l'auteur, sans les réécrire : le problème ; les trois réponses d'une phrase ; le paragraphe d'écart ; la question finale, son but et la comparaison ; les objections restées sans réponse. La première phrase dit de quoi il s'agit. Aucun jargon qu'un lecteur d'un autre sous-champ ne comprendrait pas.
3. **Préparer trois à cinq questions précises pour la direction.** Partir de ce qui est resté ouvert : objections sans réponse (section 1), écarts non retenus ou « aucune étude » non vérifié (section 2), tests non passés (section 3). Une question appelle une réponse utilisable ; « Qu'en pensez-vous ? » n'en est pas une. Demander aussi à l'auteur si l'article fera partie d'un mémoire ou d'une thèse ; si oui, passer la liste de vérification FESP plus bas et ajouter aux questions ce qui relève de la direction de programme.
4. **Faire relire, puis remettre à l'auteur.** L'auteur envoie la fiche lui-même. S'il le demande, préparer un brouillon dans Slack, ou un brouillon de courriel ; ne jamais l'envoyer.
5. **S'arrêter.** Passer la carte à « En attente de validation » dans le Kanban. Elle y reste jusqu'au retour de l'auteur.

**Après la rencontre**

6. **Consigner les commentaires.** Demander à l'auteur ce que la direction a dit, de préférence à partir de commentaires écrits. Une ligne par commentaire, dans les mots de la direction autant que possible.
7. **Faire décider chaque commentaire.** Pour chacun, l'auteur choisit : accepté, et ce qui change ; ou refusé, avec la raison. Si un changement touche le problème, l'écart ou la question, rouvrir la carte correspondante plutôt que corriger ici.
8. **Clore.** Écrire la décision de la direction telle que l'auteur la rapporte : approuvé, approuvé avec changements, ou à reprendre. Noter la date au journal des décisions. La carte passe à « Terminé » dans le Kanban seulement quand l'auteur confirme l'approbation.

## Liste de vérification FESP : l'article fait-il partie d'un mémoire ou d'une thèse ?

Si non, passer cette liste. Si oui, l'article doit répondre aux critères de la Faculté des études supérieures et postdoctorales (FESP) de l'Université Laval. Ne figurent ici que les points à régler dès maintenant ; ceux qui touchent le manuscrit et le dépôt iront sur les cartes des phases 07 à 09. Source : pages et documents de la FESP téléchargés le 28 décembre 2026 ; chaque question renvoie à sa citation plus bas.

**À vérifier auprès de la direction de programme, avant de rédiger**

- [ ] Le mémoire sera-t-il par articles (chaque chapitre est un article) ou de type mixte ? (F1)
- [ ] La direction de programme autorise-t-elle la rédaction par articles, et quelles sont ses règles particulières ? (F2)
- [ ] Les revues visées sont-elles admissibles selon la direction de programme ? (F3)
- [ ] Si l'article est écrit dans une autre langue que le français : l'autorisation a-t-elle été demandée avant le début de la rédaction (formulaire FES-101) ? (F4)

**L'article**

- [ ] Est-il préparé en cours d'études et pour le grade visé ? (F5)
- [ ] Est-il destiné à une publication scientifique revue par les pairs, ou déjà publié avant le dépôt initial ? (F6)

**Statut d'auteur**

- [ ] L'auteur est-il premier ou copremier auteur ? (F7)
- [ ] S'il n'est que coauteur : sa contribution est-elle significative, et l'exception sera-t-elle justifiée dans l'avant-propos ? (F8)
- [ ] Le mémoire contiendra-t-il au moins un article où il est premier ou copremier auteur ? (F9)

**Autorisations à obtenir tôt**

- [ ] Si l'article est cosigné : chaque coauteur donnera-t-il son autorisation écrite (formulaire FES-100, remis au dépôt initial) ? (F10)
- [ ] La revue visée permet-elle l'intégration de l'article dans le mémoire et sa diffusion ? (F11)
- [ ] Si le même article doit aller dans deux mémoires ou thèses : l'autorisation provisoire écrite du programme est-elle obtenue au début de la rédaction ? (F12)

**À prévoir pour l'avant-propos**

- [ ] L'usage de l'IA générative est-il consigné au fur et à mesure, pour la déclaration obligatoire ? (F13)
- [ ] Le rôle exact de l'auteur dans chaque article est-il noté au fur et à mesure ? (F14)

**Ce que les pages de la FESP ne disent pas**, à demander à la direction de programme : si le programme de science politique autorise le mémoire par articles ; le nombre minimal d'articles ; les revues admissibles ; ce qu'il faut faire si une revue impose un embargo.

## Ce que l'agent ne fait pas

- Envoyer un message Slack ou un courriel à qui que ce soit.
- Présumer de l'avis de la direction, ou inscrire une approbation que l'auteur n'a pas rapportée.
- Embellir la fiche sujet : les objections sans réponse y figurent.
- Trier les commentaires à la place de l'auteur.

## Fichiers du dépôt à consulter

- `fiches/fiche_13.md`, pour l'ouverture, la clarté et l'échéancier de révision.
- `fiches/fiche_14.md`, pour les commentaires écrits et la charge de la clarté.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

Cette carte est peu couverte par la documentation : les sources parlent de faire relire un texte, pas de la relation avec une direction de recherche. Ce qui n'a pas de source est marqué plus bas.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés.

**Étape 2, une page claire dès la première phrase**

> "So, say what you have to say immediately, crisply, and forcefully. The opening paragraph, or the first page at most, is your chance to grab the reviewer's attention. Use it." (Przeworski et Salomon 1995, p. 1)

> "You should avoid jargon as much as you can, and when technical language is really needed, restrict yourself to those new words and technical terms that truly lack equivalents in common language. Also, keep the spotlight on ideas." (Przeworski et Salomon 1995, p. 2)

Si le lecteur ne comprend pas, la charge est à l'auteur :

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

**Étape 2, ne pas cacher ce qui reste ouvert**

> "Do not try to hide weaknesses in your paper. If you know of a problem with your analysis that you have not solved, clearly delineate the problem. If you think the problem is not that bad, explain why, but do so honestly." (King 2006, p. 122)

**Étapes 4 à 6, faire lire tôt et obtenir des commentaires écrits**

> "Start early. Begin thinking about your topic well in advance and make it a habit to collect references while you work on other tasks. Write a first draft at least three months in advance, revise it, show it to colleagues. Let it gather a little dust, collect colleagues' comments, revise it again." (Przeworski et Salomon 1995, p. 4)

> "In addition to coauthoring your paper, get others to give you written comments on a draft version." (King 2006, p. 121)

Faire commenter l'objectif par la direction (pratique retenue, sans source citée).

**Étape 7, la critique fait partie du travail**

> "our work need not to be beyond criticism to make an important contribution" (King, Keohane et Verba 1994, p. 9 ; « need not to be » est la graphie du livre)

> "The difficulty of discussion between people brought up in different frameworks is to be admitted. But nothing is more fruitful than such a discussion; than the culture clash which has stimulated some of the greatest intellectual revolutions." (Popper 1970, p. 56-57)

Un sujet peut devoir changer à ce stade :

> "A proposed topic that cannot be refined into a specific research project permitting valid descriptive or causal inference should be modified along the way or abandoned." (King, Keohane et Verba 1994, p. 18)

**Liste de vérification FESP**

Citations textuelles des pages de la FESP, Université Laval, téléchargées le 28 décembre 2026. Pages : « Types de mémoires et de thèses » ([https://www.fesp.ulaval.ca/memoires-et-theses/types-de-memoires-et-de-theses](https://www.fesp.ulaval.ca/memoires-et-theses/types-de-memoires-et-de-theses)), « Contenu des sections », « Outils, synthèse et langue de rédaction », et le document « Balises : un article dans deux mémoires ou thèses » (septembre 2026).

F1. Deux formes (page « Types de mémoires et de thèses ») :

> « Chaque chapitre est constitué d’un article. »

> « Il comporte un ou des chapitres sous forme traditionnelle et un ou des chapitres sous forme d’article. »

F2. Autorisation du programme (même page, « Conditions particulières ») :

> « Si une rédaction par articles vous intéresse, vérifiez d'abord auprès de votre direction de programme si elle l’autorise et connaître les règles particulières à respecter pour l'insertion d'articles et la présentation de votre mémoire ou de votre thèse. »

F3. Revues (même page, « Soumission des articles ») :

> « Vérifiez auprès de votre direction de programme à quelles revues soumettre vos articles afin qu‘ils soient admissibles pour l’intégration dans votre mémoire ou votre thèse. »

F4. Langue (page « Outils, synthèse et langue de rédaction ») :

> « Il y a intégration d'articles rédigés dans une autre langue que le français »

> « La demande d'autorisation doit être faite avant le début de la rédaction »

F5. Préparé pendant les études (page « Types », « Conditions générales ») :

> « Les articles intégrés ont été préparés en cours d'études et dans le cadre de la recherche entreprise expressément pour l'obtention du grade visé. »

F6. États admis (même section) :

> « L’article inséré dans le mémoire ou la thèse peut être intégré sous forme de manuscrit (en préparation, soumis ou accepté) destiné à une publication scientifique revue par les pairs ou être déjà publié avant le dépôt initial. »

F7. Premier ou copremier auteur (même section) :

> « Vous devez avoir le statut de premier auteur ou de copremier auteur des articles. La première auteure ou le premier auteur est la personne à qui le travail a été confié, qui a réalisé la majeure partie du travail scientifique et qui a rédigé les différentes parties de l'article. Une ou des personnes coauteures peuvent avoir contribué à ces articles. »

F8. Exception (même section) :

> « Exceptionnellement, vous pouvez avoir le statut de coauteur d’un ou des articles à la condition d’effectuer une contribution significative. Cette exception devra être clairement justifiée dans l’avant-propos du mémoire ou de la thèse. »

F9. Au moins un article comme premier auteur (même section) :

> « Par ailleurs, le mémoire ou la thèse ne peut être exclusivement composé d’articles rédigés à titre de coauteur et doit inclure minimalement un article à titre de premier ou copremier auteur. En effet, l’étudiante ou l’étudiant doit demeurer le principal contributeur de son mémoire ou de sa thèse. »

F10. Coauteurs (page « Types », « Respect du statut d'auteur et du droit d'auteur ») :

> « Les articles écrits avec des coauteures ou des coauteurs peuvent être intégrés dans le mémoire ou la thèse à condition d’obtenir l'autorisation écrite de chacun d’eux. Cette autorisation devrait être obtenue en cours de rédaction du mémoire ou de la thèse. Les formulaires d'autorisation des coauteures ou des coauteurs (PDF) devront être transmis au moment du dépôt initial. »

F11. Revue (même section) :

> « Vous devez valider auprès du comité éditorial que la publication de votre article n’empêche pas son intégration dans le mémoire ou la thèse et qu’elle n’en restreint pas la diffusion ultérieure. »

F12. Article dans deux mémoires ou thèses (document « Balises », règle 2) :

> « Une autorisation provisoire doit être obtenue par écrit au début de la rédaction de l’article. »

F13. IA générative (page « Contenu des sections », « Avant-propos ») :

> « À compter du 12 janvier 2026, il est obligatoire que l'avant-propos de votre mémoire ou de votre thèse comporte une déclaration sur l'utilisation de l'intelligence artificielle (IA) générative. »

F14. Rôle dans chaque article (même page, « Partie 2 - Intégration d’articles ») :

> « votre rôle exact dans la préparation de chaque article ou pièce du dossier ordonné »

Portée de ces conditions (page « Types », note des conditions générales) :

> « Ces conditions générales ont été adoptées par le Conseil facultaire de la FESP le 4 décembre 2023. Elles entrent en vigueur à la session d'été 2024 et s’appliquent à toutes les étudiantes et tous les étudiants en cheminement dans un programme de maîtrise recherche et de doctorat, à moins que des conditions particulières s’appliquent dans leur programme. »

Non lus : la page « Règles de présentation » et l'« Aide-mémoire pour la rédaction par articles » de la FESP, qui peuvent ajouter des exigences.

**Sans source dans la documentation (choix à confirmer)**

- La fiche sujet d'une page et sa composition.
- Trois à cinq questions précises pour la direction.
- Le registre « commentaire, décision, raison ».
- Le recours à Slack et à Gmail pour un brouillon.

**Références complètes**

- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Popper, Karl. 1970. « Normal Science and its Dangers ». Dans Imre Lakatos et Alan Musgrave (dir.), *Criticism and the Growth of Knowledge*. Cambridge : Cambridge University Press, 51-58.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.

## Gabarit : section 4 de `documentation/projet_de_recherche.md`

À placer dans le fichier créé par `cartes/01_probleme.md`, à la place de la ligne « (carte 4) ».

```markdown
## 4. Validation du sujet

### Fiche sujet (une page, dans les mots de l'auteur)
Titre de travail :
Le problème :
Ce qu'on apprendra / pourquoi c'est utile / comment on saura que c'est valide :
L'écart (paragraphe) :
La question, son but et la comparaison :
Ce qui reste ouvert :

### Questions pour la direction (3 à 5)
1.
2.
3.

### Envoi
Envoyé le :            À :            Par l'auteur (oui / non) :

### Commentaires reçus
| Commentaire (mots de la direction) | Écrit ou oral | Décision de l'auteur (accepté / refusé) | Ce qui change, ou raison du refus | Carte rouverte |
| --- | --- | --- | --- | --- |

### Décision de la direction
Approuvé / approuvé avec changements / à reprendre :
Date :
Rapporté par l'auteur le :
```
