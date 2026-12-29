---
ordre: 44
fichier: "cartes/44_report_commentaires.md"
phase: "10 Présentation"
tache: "Reporter les commentaires reçus dans le manuscrit"
livrable: "Liste des commentaires et des changements qui en découlent."
termine_quand: "Chaque commentaire a une décision ; chaque commentaire retenu est devenu un changement ou une carte rouverte dans le Kanban."
validation_requise: false
couverture: "Partielle"
prealables: [43]
section_du_projet: 44
ressources: ["cartes/39_commentaires.md", "cartes/37_relecture_fond.md", "cartes/41_evaluateurs.md"]
---

# 44. Reporter les commentaires reçus dans le manuscrit

Phase 10 « Présentation ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/43_expose.md`. Carte suivante : aucune ; le projet retourne à la carte que les commentaires rouvrent.

## But

Ne rien perdre de ce que la salle a dit : consigner les questions et les commentaires reçus à l'exposé pendant qu'ils sont frais, faire décider l'auteur de chacun, et transformer chaque commentaire retenu en un changement dans le manuscrit ou en une carte rouverte.

## Ce qu'il faut avoir avant

- Les notes brutes de l'auteur, prises pendant ou juste après l'exposé, et les commentaires écrits du commentateur s'il y en a.
- `communication/AAAA_nom-du-congres/notes_expose.md`, avec les questions qui avaient été préparées.
- Les registres existants : relecture de fond (section 37), commentaires des auteurs (39), évaluateurs (41) de `documentation/projet_de_recherche.md`.
- L'état de l'article : en rédaction, en relecture, soumis, en révision.

## Où ça va

- `documentation/projet_de_recherche.md`, section 44 « Commentaires reçus à l'exposé », une par exposé.
- Le Kanban : les cartes rouvertes.
- `communication/AAAA_nom-du-congres/notes_expose.md` : les questions réellement posées, pour le prochain exposé.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Notes de l'auteur, dictées ou écrites | Source des commentaires | L'agent n'était pas dans la salle : il ne sait que ce que l'auteur rapporte |
| Zotero (API) | Verser les lectures suggérées, étiquetées « à lire » | `CLAUDE.md` |
| Kanban (Notion) | Rouvrir une carte, lui donner une échéance | Seul usage de Notion : la gestion du projet |
| Slack ou courriel, par l'auteur | Suivis avec les personnes rencontrées | L'agent ne prépare qu'un brouillon ; il n'envoie rien |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Mettre les notes brutes en registre, un commentaire par ligne ; verser les lectures suggérées dans Zotero (étapes 2 et 6) | Haiku |
| Conduire la carte, classer, recouper avec les registres, tenir les décisions, rouvrir les cartes (étapes 1, 3 à 5, 7 à 10) | Sonnet |
| Examiner les objections de fond : ce que chacune change à l'argument si elle est juste (étape 4) | Opus |
| Relire le registre et les cartes rouvertes avant validation | Fable |

## Instructions pour l'agent

1. **Ouvrir, vite.** Dans les deux jours qui suivent l'exposé si possible : la mémoire d'une période de questions s'efface. Lire `documentation/journal_de_recherche.md` et la section 43. Demander à l'auteur ses notes brutes, telles quelles.
2. **Consigner.** Un commentaire par ligne : qui l'a fait, si l'auteur le sait et si la personne s'est exprimée publiquement ; la question ou l'objection, au plus près de ses mots ; la réponse donnée sur le moment. Marquer « de mémoire » ce qui n'a pas été noté sur place. Les commentaires écrits du commentateur sont repris mot pour mot. L'agent ne complète pas un commentaire dont l'auteur ne se souvient qu'à moitié : il note ce qui manque.
3. **Classer et recouper.** Pour chaque commentaire : ce qu'il touche (question, théorie, mesure, analyse, limite, littérature, présentation) et la carte responsable. Le comparer aux registres des sections 37, 39 et 41 : une objection déjà connue qui revient pèse davantage. Comparer aussi aux questions préparées : lesquelles ont été posées, lesquelles n'avaient pas été prévues.
4. **Faire décider l'auteur.** Trois réponses : retenu ; non retenu, avec la raison ; à creuser, avec ce qu'il faut vérifier et pour quand. Pour une objection de fond, dire ce qu'elle change à l'argument si elle est juste, et comment on le saurait. Un commentaire qui montre que la salle n'a pas compris est un défaut de l'exposé, et peut-être du texte.
5. **Transformer chaque commentaire retenu.** Soit un changement précis dans le manuscrit, fait par la carte responsable ; soit une carte rouverte dans le Kanban, avec une échéance. Une analyse suggérée par la salle est un écart au plan : inscrite dans `documentation/plan_analyse.md`, marquée exploratoire, rapportée quel que soit son résultat. Si l'article est déjà soumis, les commentaires retenus attendent la révision (`cartes/41_evaluateurs.md`) ; le manuscrit en évaluation ne change pas.
6. **Verser les lectures suggérées.** Chaque texte suggéré entre dans Zotero à partir de son DOI, étiqueté « à lire » et « suggéré au congrès ». Il n'est cité qu'après avoir été lu.
7. **Noter les suivis.** Les personnes qui ont demandé le texte, proposé des données ou une collaboration : ce que l'auteur a promis, et pour quand. L'auteur écrit ; l'agent prépare un brouillon s'il le demande. Aucun renseignement personnel au-delà du nom et de l'affiliation publique n'est conservé.
8. **Noter les remerciements.** Qui remercier dans l'article (commentateur, participants d'un atelier), si l'auteur le souhaite et si la revue le permet pendant l'évaluation anonyme.
9. **Tirer les leçons.** Mettre à jour la liste des questions dans `notes_expose.md` pour le prochain exposé. Noter ce qui a manqué de temps, ce qui était de trop. Noter aussi ce que les cartes du workflow n'avaient pas prévu : c'est ce qui permet de les corriger pour le prochain article.
10. **Écrire et s'arrêter.** Reporter dans la section 44, ajouter une entrée à `documentation/journal_de_recherche.md`, mettre à jour le tableau d'état du projet, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes : commentaires reçus, retenus, cartes rouvertes.

## Ce que l'agent ne fait pas

- Reconstituer de lui-même ce qui s'est dit dans la salle, ou attribuer un commentaire à quelqu'un sans que l'auteur le confirme.
- Écarter un commentaire sans décision de l'auteur, ou en retenir un à sa place.
- Modifier un manuscrit en cours d'évaluation.
- Lancer une analyse suggérée sans l'inscrire comme écart au plan.
- Citer un texte suggéré avant qu'il ait été lu.
- Écrire aux personnes rencontrées, ou conserver sur elles autre chose que leur nom et leur affiliation publique.

## Fichiers du dépôt à consulter

- `cartes/39_commentaires.md`, pour le registre des commentaires et la façon de décider.
- `cartes/37_relecture_fond.md`, pour les objections déjà relevées.
- `cartes/41_evaluateurs.md`, pour ce qui attend la révision.
- `documentation/plan_analyse.md`, pour les écarts au plan.
- `CLAUDE.md`, pour la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

La documentation ne contient aucun texte sur ce qu'on fait des commentaires reçus à un congrès. Les citations qui suivent portent sur les commentaires en général ; elles avaient été vérifiées dans les cartes précédentes.

**But, les commentaires comme étape de la révision**

> "In addition to coauthoring your paper, get others to give you written comments on a draft version." (King 2006, p. 121)

> "Let it gather a little dust, collect colleagues' comments, revise it again." (Przeworski et Salomon 1995, p. 4)

**Étape 4, réviser avec générosité, mais selon son jugement**

King l'écrit à propos des commentaires de l'auteur dont on réplique le travail ; le workflow l'étend aux commentaires d'une salle.

> "When you receive a response, you should revise, being as generous as possible, but only as you think is appropriate." (King 2006, p. 121)

> "It is easy to ask such questions about the research of others, but it is more important to ask them about our own research." (King, Keohane et Verba 1994, p. 32)

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

**Étape 5, une analyse ajoutée après coup**

> "But until tested with new data, the status of such a theory will remain very uncertain, and it should be labeled as such." (King, Keohane et Verba 1994, p. 22)

**Sans source dans la documentation (choix à confirmer)**

- Tout le déroulement : le délai de deux jours, le registre, le recoupement avec les registres précédents, les trois décisions, la transformation en changement ou en carte rouverte. Ajouts du workflow, dans la suite de `cartes/39_commentaires.md`.
- La règle « un manuscrit en évaluation ne change pas » : pratique courante ; les consignes de la revue priment.
- La règle sur les renseignements personnels (nom et affiliation publique seulement) : précaution du workflow.
- Le retour sur les cartes du workflow (étape 9) : ajout du workflow.

**Références complètes**

- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- King, Gary, Robert O. Keohane et Sidney Verba. 1994. *Designing Social Inquiry: Scientific Inference in Qualitative Research*. Princeton : Princeton University Press.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.

## Gabarit : section 44 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 43. Une section par exposé.

```markdown
## 44. Commentaires reçus à l'exposé : (congrès, date)

Notes consignées le :            État de l'article ce jour-là (rédaction, relecture, soumis, révision) :

### Registre
| N° | Qui (si connu) | Commentaire ou question, au plus près de ses mots | Noté sur place ou de mémoire | Réponse donnée | Touche | Carte responsable | Déjà connu (section 37, 39, 41) | Prévu dans les questions préparées | Décision (retenu, non retenu, à creuser) | Raison |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

### Ce que les commentaires retenus deviennent
| N° | Changement dans le manuscrit (où), ou carte rouverte | Échéance | Fait le |
| --- | --- | --- | --- |

Analyses suggérées, inscrites comme écarts au plan :
Commentaires mis en attente de la révision (article soumis) :

### Lectures suggérées
| Référence | Suggérée par | Dans Zotero le | Lue le |
| --- | --- | --- | --- |

### Suivis
| Personne (nom, affiliation publique) | Ce qui a été promis | Pour quand | Fait le |
| --- | --- | --- | --- |

Remerciements à prévoir dans l'article :

### Leçons
Pour le prochain exposé :
Ce que les cartes du workflow n'avaient pas prévu :
```
