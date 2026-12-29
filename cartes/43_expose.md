---
ordre: 43
fichier: "cartes/43_expose.md"
phase: "10 Présentation"
tache: "Préparer les diapositives et l'exposé"
livrable: "Diapositives, notes d'exposé, réponses aux questions probables."
termine_quand: "L'exposé répété à voix haute tient dans le temps accordé ; chaque chiffre et chaque figure des diapositives viennent du code ; les réponses aux questions probables sont prêtes."
validation_requise: false
couverture: "Partielle"
prealables: [42]
section_du_projet: 43
ressources: ["fiches/fiche_21.md", "fiches/fiche_14.md", "cartes/30_figures.md"]
---

# 43. Préparer les diapositives et l'exposé

Phase 10 « Présentation ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/42_proposition_communication.md`. Carte suivante : `cartes/44_report_commentaires.md`.

## But

Préparer un exposé qui fait passer un seul point dans le temps accordé : des diapositives produites à partir du code du projet, des notes d'exposé, et des réponses prêtes aux questions probables.

## Ce qu'il faut avoir avant

- La proposition acceptée, et les consignes du congrès : durée de l'exposé, durée des questions, format des fichiers, date de dépôt des diapositives ou du texte (section 42 de `documentation/projet_de_recherche.md`).
- L'état du projet à ce jour : sections validées, figures de `resultats/`, limites (section 31) et registre de la relecture de fond (section 37) s'ils existent.
- La décision de départ sur l'usage de l'IA, dans `documentation/journal_de_recherche.md`.

## Où ça va

- `communication/AAAA_nom-du-congres/diapositives.qmd`, et le fichier produit.
- `communication/AAAA_nom-du-congres/notes_expose.md` : le plan minuté, les notes et les questions probables.
- `documentation/projet_de_recherche.md`, section 43 « Exposé ».

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Quarto, format de présentation (`revealjs`, `pptx` ou `beamer`) | Diapositives écrites en texte, où les figures et les chiffres viennent du code | Wickham et al., R for Data Science, ch. « Quarto formats », section « Presentations ». Le format `pptx` sert si le congrès ou un coauteur exige PowerPoint |
| `ggplot2`, scripts de `code/` | Refaire pour l'écran les figures de l'article : moins d'éléments, texte plus gros | `cartes/30_figures.md` ; Chang, R Graphics Cookbook |
| Git | Versionner les diapositives avec le reste du projet | Livre d'outils, ch. 4 |
| Un chronomètre, et un collègue | Répéter à voix haute, devant quelqu'un | Pratique retenue, sans source citée |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Vérifier que chaque chiffre et chaque figure des diapositives viennent du code, et que le texte de chaque diapositive tient en peu de lignes (étape 9) | Haiku |
| Conduire la carte, dresser le plan minuté, écrire les diapositives par petits pas, préparer les notes (étapes 1 à 7, 10 à 12) | Sonnet |
| Jouer la salle : les dix questions les plus probables et les plus dures, à partir du manuscrit seul (étape 8) | Opus |
| Regarder les diapositives produites, à la taille de l'écran, avant la répétition | Fable |

L'auteur présente, et décide de ce qu'il dit. Les notes d'exposé sont dans ses mots.

## Instructions pour l'agent

1. **Ouvrir.** Lire `documentation/journal_de_recherche.md` et la section 42. Relever la durée de l'exposé, celle des questions, le format attendu et les dates. Sans durée connue, la demander avant tout.
2. **Faire dire le point.** Une phrase : ce que la salle doit retenir en sortant. C'est le point de l'article (section 32), ou la question et le devis si les résultats manquent encore. Tout ce qui ne sert pas cette phrase sort de l'exposé.
3. **Connaître la salle.** Qui écoute : spécialistes du sujet, de la méthode, ou public général de la discipline ? Y a-t-il un commentateur, et reçoit-il le texte d'avance ? Cela règle ce qu'il faut définir et ce qu'on peut supposer connu.
4. **Dresser le plan minuté.** Répartir le temps selon ce que chaque partie apporte au point, pas selon la longueur des sections de l'article. Par défaut : la question et pourquoi elle compte ; ce qui manquait ; ce que l'étude fait, brièvement ; les résultats, qui prennent la plus grande part ; les limites ; ce qu'il faut retenir. Compter environ une diapositive par minute, comme repère et non comme règle. Garder une marge.
5. **Écrire les diapositives, une idée par diapositive.** Le titre de chaque diapositive est une phrase qui dit ce qu'elle montre. Peu de texte : la salle écoute ou lit, pas les deux. Pas de paragraphe recopié de l'article. La revue de littérature tient en une ou deux diapositives tournées vers l'écart.
6. **Refaire les figures pour l'écran.** Une figure d'article se lit de près ; une figure projetée se lit de loin, en quelques secondes. Dans le script : texte plus gros, moins de séries, une seule comparaison par figure, le résultat principal mis en évidence, le titre qui dit le constat. Les règles d'intégrité de `cartes/30_figures.md` valent toujours : axes, barres d'incertitude, note sur ce que la figure représente. Un tableau de régression complet ne se projette pas : en tirer une figure, ou les deux ou trois chiffres qui comptent.
7. **Dire l'état des résultats.** Un résultat préliminaire ou exploratoire est marqué tel sur la diapositive. Le langage causal suit la section 10. Les limites principales ont leur diapositive ; elles ne sont pas gardées pour la période de questions.
8. **Préparer les questions.** Un sous-agent qui n'a reçu que le manuscrit ou les diapositives liste les dix questions les plus probables et les plus dures. Y ajouter les objections du registre de la section 37 et les commentaires déjà reçus (section 39). Pour chacune, l'auteur écrit sa réponse en deux ou trois phrases ; l'agent signale celles où la réponse honnête est « je ne sais pas encore », et ce qu'il faudrait pour le savoir. Prévoir quelques diapositives de réserve, après la dernière, pour les analyses de robustesse.
9. **Vérifier.** Chaque chiffre et chaque figure viennent d'un objet du code, et concordent avec l'article. Aucune donnée permettant d'identifier une personne. Les références citées à l'écran sont dans Zotero. Le fichier compile dans le format demandé, et s'ouvre sur un autre ordinateur sans connexion.
10. **Faire répéter.** L'auteur répète à voix haute, chronomètre en main, au moins deux fois, dont une devant un collègue. Noter la durée de chaque partie. Si l'exposé dépasse, on retire du contenu ; on ne parle pas plus vite. Noter ce que le collègue n'a pas compris : c'est un défaut de l'exposé.
11. **Préparer le jour même.** Copie du fichier hors ligne et en PDF ; adaptateur ; notes imprimées ou sur un second écran ; de quoi noter les questions.
12. **Écrire et s'arrêter.** Reporter dans la section 43, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban, résumer en cinq lignes.

## Ce que l'agent ne fait pas

- Écrire le texte que l'auteur dira mot pour mot, sauf s'il le demande et si la décision de départ le permet : par défaut, il propose un plan et des notes brèves.
- Mettre sur une diapositive un chiffre tapé à la main ou une figure retouchée hors du script.
- Présenter comme acquis un résultat préliminaire, ou retirer une limite pour gagner du temps.
- Inventer la réponse à une question probable : il signale ce que le projet ne sait pas encore.
- Ajouter des effets, des images décoratives ou des animations qui ne servent pas le point.
- Déposer les diapositives sur un site ou les envoyer aux organisateurs.

## Fichiers du dépôt à consulter

- `cartes/30_figures.md` et `fiches/fiche_21.md`, pour les règles des figures.
- `fiches/fiche_14.md`, pour le point de l'article et la place à la mesure de l'apport.
- `cartes/37_relecture_fond.md`, pour les objections déjà relevées.
- `CLAUDE.md`, pour la décision de départ sur l'usage de l'IA et le journal de recherche.

## Références et citations

La documentation ne contient aucun texte sur l'exposé oral. Les sources qui suivent portent sur l'article, sur les figures et sur l'outil ; le workflow les applique ici, et le signale.

**Étape 2, un point**

> "Your paper should address a substantive problem in your field of interest and contain one or a few clear points; one point with several supporting points is better than a lot of unrelated points." (King 2006, p. 119)

> "But even if you adopt this strategy, do not fail to leave the reviewer with something to remember: some message that will remain after reading many other proposals and discussing them for hours and hours." (Przeworski et Salomon 1995, p. 1)

**Étape 3, la salle n'a pas votre contexte**

> "Your audience will likely not share your background knowledge and will not be deeply invested in the data." (Wickham et al., R for Data Science, ch. « Communication », introduction)

**Étape 4, le temps à la mesure de l'apport**

King l'écrit pour l'espace dans un article ; le workflow l'étend au temps d'un exposé.

> "Space in your paper should be allocated in proportion to how much of a contribution it makes to changing the minds of someone in the literature about something important." (King 2006, p. 120)

**Étapes 5 et 6, les titres et les figures**

> "The purpose of a plot title is to summarize the main finding." (Wickham et al., ch. « Communication », section « Labels »)

> "Tables and figures should be included to make specific points, and to draw readers’ attention to these points. They are not included to demonstrate that you did something." (King 2006, p. 123)

> « Les grilles trop chargées, les couleurs inutiles ou les effets tridimensionnels décoratifs détournent l'attention du message principal. Un bon graphique va à l'essentiel. » (Bouillon et Cadieux 2026, ch. 7, « Les bonnes pratiques de visualisation graphique »)

> « Un graphique doit représenter fidèlement les données : les choix de mise en forme, comme l'échelle des axes ou le type de graphique retenu, ne doivent pas déformer la réalité ni induire le lecteur en erreur. » (Bouillon et Cadieux 2026, ch. 7, même section)

**Étape 5, l'outil**

> "You get less visual control than with a tool like Keynote or PowerPoint, but automatically inserting the results of your R code into a presentation can save a huge amount of time." (Wickham et al., ch. « Quarto formats », section « Presentations »)

> "Presentations work by dividing your content into slides, with a new slide beginning at each second (`##`) level header." (Wickham et al., même section)

**Étape 7, dire les faiblesses**

> "Do not try to hide weaknesses in your paper. If you know of a problem with your analysis that you have not solved, clearly delineate the problem. If you think the problem is not that bad, explain why, but do so honestly." (King 2006, p. 122)

**Étape 10, ce que la salle ne comprend pas**

> "If a referee didn’t read carefully, pay attention, or understand you, or missed or misunderstood something important in your paper, it is your fault." (King 2006, p. 122)

**Sans source dans la documentation (choix à confirmer)**

- Le plan minuté par défaut, le repère d'une diapositive par minute, une idée par diapositive, peu de texte, les diapositives de réserve, la répétition chronométrée devant un collègue : pratique courante, sans source citée.
- Les règles pour refaire une figure pour l'écran (texte plus gros, moins de séries) : ajout du workflow, dans la suite de `cartes/30_figures.md`.
- Le sous-agent qui joue la salle : ajout du workflow, comme l'évaluateur sceptique de `cartes/37_relecture_fond.md`.
- Rien ne couvre l'affiche scientifique, le rôle de commentateur, ni l'exposé dans une langue seconde.
- Le format `revealjs` est à tester au premier usage : à essayer sur une diapositive avant de tout écrire.

**Références complètes**

- Bouillon et Cadieux. 2026. « Outils de visualisation graphique : de l'exploration à la communication scientifique » (ch. 7). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)
- Chang, Winston. *R Graphics Cookbook*, 2e éd. [https://r-graphics.org/](https://r-graphics.org/)
- King, Gary. 2006. « Publication, Publication ». *PS: Political Science & Politics* 39 (1) : 119-125.
- Przeworski, Adam et Frank Salomon. 1995. « The Art of Writing Proposals ». Social Science Research Council.
- Wickham, Hadley, Mine Çetinkaya-Rundel et Garrett Grolemund. *R for Data Science*, 2e éd. [https://r4ds.hadley.nz/](https://r4ds.hadley.nz/)

## Gabarit : `communication/AAAA_nom-du-congres/notes_expose.md`

```markdown
# Notes d'exposé : (congrès, date)

Durée de l'exposé :            Durée des questions :            Format du fichier :
Salle (spécialistes du sujet, de la méthode, public général) :            Commentateur :

## Le point, en une phrase

## Plan minuté
| Partie | Diapositives | Minutes prévues | Minutes à la répétition 1 | Répétition 2 | Ce que je dis, en trois mots |
| --- | --- | --- | --- | --- | --- |
| La question, et pourquoi elle compte | | | | | |
| Ce qui manquait | | | | | |
| Ce que l'étude fait | | | | | |
| Résultats | | | | | |
| Limites | | | | | |
| À retenir | | | | | |
| Total (avec marge) | | | | | |

## Questions probables
| N° | Question | D'où elle vient (sous-agent, section 37, section 39) | Ma réponse, en deux ou trois phrases | Diapositive de réserve |
| --- | --- | --- | --- | --- |

Questions auxquelles la réponse honnête est « pas encore », et ce qu'il faudrait :
```

## Gabarit : section 43 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 42. Une section par exposé.

```markdown
## 43. Exposé : (congrès, date)

Fichiers : communication/AAAA_congres/diapositives.qmd, notes_expose.md
État des résultats présentés (validés / préliminaires / devis seulement) :

### Vérifications
- [ ] Un point, dit en une phrase, sur la première et la dernière diapositive
- [ ] Chaque titre de diapositive dit ce qu'elle montre
- [ ] Chaque chiffre et chaque figure viennent du code et concordent avec l'article
- [ ] Résultats préliminaires ou exploratoires marqués ; limites présentes
- [ ] Aucune donnée permettant d'identifier une personne
- [ ] Le fichier s'ouvre hors ligne, sur un autre ordinateur ; copie PDF

### Répétitions
| Date | Devant qui | Durée | Ce qui n'a pas été compris | Ce qui a été retiré |
| --- | --- | --- | --- | --- |

Diapositives regardées à la taille de l'écran par :
Écrit par (auteur / agent) : plan, diapositives, notes :
```
