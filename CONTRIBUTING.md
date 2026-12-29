# Contribuer

Toute personne peut proposer une modification par une demande de fusion (PR). Ce dépôt ne contient que le workflow ; aucun projet d'article n'y entre.

## Ce qu'une PR peut changer

- Corriger une erreur dans une carte, une fiche ou une référence.
- Ajouter une source qui comble un trou listé sous « Sans source dans la documentation ».
- Ajouter un parcours, une carte, ou une variante pour une autre discipline ou un autre établissement.
- Signaler une règle institutionnelle qui a changé, avec l'adresse de la page et la date de consultation.
- Rapporter ce qu'une carte n'avait pas prévu, d'après un projet réel (voir l'étape 9 de `cartes/44_report_commentaires.md`).

## Ce qu'une carte doit respecter

1. **Les rubriques, dans cet ordre** : but ; ce qu'il faut avoir avant ; où ça va ; outils et justification ; qui fait quoi ; instructions pour l'agent ; ce que l'agent ne fait pas ; fichiers du dépôt à consulter ; références et citations ; gabarits.
2. **Chaque règle cite sa source**, avec la page ou le chapitre. Une citation exacte est recopiée au caractère près, dans sa langue d'origine. Ce qui n'a pas de source est marqué « pratique retenue, sans source citée » ou listé sous « Sans source dans la documentation (choix à confirmer) ».
3. **L'agent ne décide pas à la place de l'auteur**, n'envoie rien, et s'arrête à la fin de la carte.
4. **La carte est autonome.** Elle renvoie à d'autres fichiers par leur chemin dans le dépôt, jamais à une page privée.
5. **Le bloc de métadonnées en tête est à jour** : ordre, phase, tâche, livrable, critère « terminé », validation requise, couverture, préalables. Après un changement, régénérer `kanban/cartes.csv`.
6. **Toute nouvelle référence entre dans `references.bib`**, vérifiée contre une notice qui fait autorité.

## Ce qu'une PR ne contient jamais

- Du contenu d'un projet : manuscrit, données, journal de recherche, noms de coauteurs, commentaires d'évaluateurs.
- Un secret : clé, jeton, mot de passe.
- Du matériel de cours payant, des PDF d'articles, ou de longs extraits d'œuvres protégées.
- Une référence ou une citation qui n'a pas été vérifiée dans le texte d'origine.

## Avant d'ouvrir la PR

- Dire ce qui change et pourquoi, et quelle source l'appuie.
- Si une citation est ajoutée ou corrigée : dire où elle a été vérifiée (édition, page).
- Si la PR a été préparée avec un outil d'IA, le dire, et dire ce qui a été vérifié par une personne.
- Vérifier qu'aucun renvoi ne pointe vers un fichier qui n'existe pas.

## Langue

Le workflow est en français. Les citations restent dans leur langue d'origine.
