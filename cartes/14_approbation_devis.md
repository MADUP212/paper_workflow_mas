---
ordre: 14
fichier: "cartes/14_approbation_devis.md"
phase: "02 Devis"
tache: "Faire approuver le devis"
livrable: "Devis approuvé par la direction."
termine_quand: "L'approbation est reçue et les changements demandés sont faits."
validation_requise: true
couverture: "Partielle"
prealables: [13]
section_du_projet: 14
ressources: ["fiches/fiche_13.md", "fiches/fiche_14.md"]
---

# 14. Faire approuver le devis

Phase 02 « Devis ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/13_devis.md`. Carte suivante : `cartes/15_mise_en_place_revue.md`.

## But

Obtenir l'approbation du devis par la direction, traiter chaque commentaire reçu, et garder en accord le devis et `documentation/projet_de_recherche.md`.

## Ce qu'il faut avoir avant

- Le devis compilé et relu, et la liste de vérification de la section 13 cochée.
- `documentation/journal_de_recherche.md` à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 14 « Approbation du devis » : la note d'envoi, les commentaires, les décisions et l'approbation.
- La version approuvée : une copie datée, `redaction/devis_approuve_AAAA-MM-JJ.pdf`, qui ne se modifie plus.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Fichier `documentation/projet_de_recherche.md` | Note d'envoi et registre des commentaires | Document du projet, versionné dans le dépôt |
| Slack (connecteur) | Brouillon de message à la direction, si l'auteur le demande | L'outil de messagerie de l'équipe (Slack, par exemple) ; l'agent crée un brouillon, il n'envoie jamais |
| Gmail (connecteur) | Brouillon de courriel, quand la direction ne passe pas par Slack | Même règle : brouillon seulement |
| Quarto | Réviser et recompiler le devis | Le livre d'outils |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Préparer la note d'envoi, consigner les commentaires, réviser les paragraphes demandés (étapes 1 à 3, 5 à 9) | Sonnet |
| Juger ce qu'un commentaire change dans le devis de recherche lui-même (étape 6) | Opus |
| Relire la note d'envoi, puis le devis révisé | Fable |

La décision appartient à la direction ; le tri des commentaires appartient à l'auteur. Aucun modèle ne tranche.

## Instructions pour l'agent

**Avant l'envoi**

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et la section 13. Si la liste de vérification n'est pas cochée ou si le devis dépasse 2000 mots, s'arrêter et le dire.
2. **Préparer la note d'envoi, une demi-page au plus.** Ce qui a changé depuis la validation du sujet (section 4) ; les faiblesses connues, telles que la section « Limites » les dit ; trois à cinq questions précises, tirées des menaces acceptées (section 12) et des points sur lesquels l'auteur hésite. La note reprend les mots de l'auteur ou est rédigée selon la règle de rédaction de `CLAUDE.md`.
3. **Faire relire, puis remettre à l'auteur.** L'auteur envoie lui-même le devis et la note. S'il le demande, préparer un brouillon dans Slack ou un brouillon de courriel ; ne jamais l'envoyer.
4. **S'arrêter.** Passer la carte à « En attente de validation » dans le Kanban. Elle y reste jusqu'au retour de l'auteur.

**Après le retour de la direction**

5. **Consigner les commentaires.** De préférence à partir de commentaires écrits. Une ligne par commentaire, dans les mots de la direction autant que possible, avec la section du devis visée.
6. **Faire décider chaque commentaire, et dire ce qu'il touche.** L'auteur choisit : accepté, et ce qui change ; ou refusé, avec la raison. Pour chaque commentaire accepté, dire s'il change seulement le texte, ou aussi le devis de recherche lui-même (question, hypothèses, concepts, cas, stratégie). Dans le second cas, rouvrir la carte correspondante : `documentation/projet_de_recherche.md` est corrigé d'abord, le texte du devis ensuite.
7. **Réviser le devis.** Paragraphe par paragraphe, selon la règle de rédaction de `CLAUDE.md`. Recompter les mots : 2000 au plus. Tenir le tableau « commentaire, changement fait, où ».
8. **Préparer la réponse à la direction.** Une liste courte : pour chaque commentaire, ce qui a été fait, ou pourquoi rien n'a été changé. L'auteur l'envoie.
9. **Clore.** Écrire la décision de la direction telle que l'auteur la rapporte : approuvé, approuvé avec changements, ou à reprendre. Si le devis est approuvé, en faire la copie datée, noter la date au journal des décisions et ajouter une entrée à `documentation/journal_de_recherche.md`. La carte passe à « Terminé » dans le Kanban seulement quand l'auteur confirme l'approbation.

## Ce que l'agent ne fait pas

- Envoyer un message Slack ou un courriel à qui que ce soit.
- Inscrire une approbation que l'auteur n'a pas rapportée.
- Corriger le texte du devis sans corriger la section correspondante de `documentation/projet_de_recherche.md`.
- Trier les commentaires à la place de l'auteur, ou en laisser un sans réponse.
- Modifier la copie approuvée.

## Fichiers du dépôt à consulter

- `fiches/fiche_13.md`, pour l'échéancier de révision.
- `fiches/fiche_14.md`, pour les commentaires écrits et la charge de la clarté.
- `cartes/04_validation_sujet.md`, dont cette carte reprend le déroulement en deux temps.
- `CLAUDE.md`, pour la règle de rédaction, la décision de départ sur l'usage de l'IA et le journal de recherche.

Cette carte est peu couverte par la documentation : les sources parlent de faire relire un texte, pas de l'approbation d'un devis par une direction. Ce qui n'a pas de source est marqué plus bas.

## Références et citations

Citations en langue originale, reprises des fiches et des relevés vérifiés.

**Étape 2, dire les faiblesses**

> "Do not try to hide weaknesses in your paper. If you know of a problem with your analysis that you have not solved, clearly delineate the problem. If you think the problem is not that bad, explain why, but do so honestly." (King 2006, p. 122)

**Étapes 3 à 5, faire lire et obtenir des commentaires écrits**

> "In addition to coauthoring your paper, get others to give you written comments on a draft version." (King 2006, p. 121)

> "Start early. Begin thinking about your topic well in advance and make it a habit to collect references while you work on other tasks. Write a first draft at least three months in advance, revise it, show it to colleagues. Let it gather a little dust, collect colleagues' comments, revise it again." (Przeworski et Salomon 1995, p. 4)

**Étape 6, un commentaire mal compris est un problème du texte**

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

> "our work need not to be beyond criticism to make an important contribution" (King, Keohane et Verba 1994, p. 9 ; « need not to be » est la graphie du livre)

**Étape 6, un commentaire peut toucher le devis de recherche lui-même**

> "A proposed topic that cannot be refined into a specific research project permitting valid descriptive or causal inference should be modified along the way or abandoned." (King, Keohane et Verba 1994, p. 18)

**Sans source dans la documentation (choix à confirmer)**

- La note d'envoi et ses trois à cinq questions.
- Le registre « commentaire, décision, changement fait, où » et la réponse à la direction.
- La règle « corriger d'abord le document, ensuite le texte ».
- La copie datée de la version approuvée.

**Références complètes**

- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry*. Princeton : Princeton University Press.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Bibeau-Gagnon, Alexis, Adrien Cloutier et Yannick Dufresne (dir.). 2026. *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : section 14 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 13.

```markdown
## 14. Approbation du devis

### Note d'envoi (une demi-page au plus)
Ce qui a changé depuis la validation du sujet :
Faiblesses connues :
Questions pour la direction (3 à 5) :
1.
2.
3.

### Envoi
Version envoyée (fichier, nombre de mots) :
Envoyé le :            À :            Par l'auteur (oui / non) :

### Commentaires reçus
| Commentaire (mots de la direction) | Section du devis | Écrit ou oral | Décision de l'auteur (accepté / refusé, raison) | Touche le texte seulement, ou le devis de recherche | Carte rouverte | Changement fait, et où |
| --- | --- | --- | --- | --- | --- | --- |

### Réponse à la direction
Envoyée le :

### Décision de la direction
Approuvé / approuvé avec changements / à reprendre :
Date :
Rapporté par l'auteur le :
Copie approuvée (fichier daté) :
```
