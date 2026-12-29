# Fiche 24 : Analyser du texte

Fiche de référence du workflow. Les cartes y renvoient par son chemin. Références complètes : `references.bib` et la liste en fin de fiche.

## Principes

### Le token et le document sont des choix de méthode

Le format de départ est une table à un token par ligne, et le token se choisit : mot, n-gramme, phrase ou paragraphe.

> "A token is a meaningful unit of text, such as a word, that we are interested in using for analysis, and tokenization is the process of splitting text into tokens." (Silge et Robinson, « The tidy text format », section introduction du chapitre, https://www.tidytextmining.com/tidytext.html)

> "For tidy text mining, the **token** that is stored in each row is most often a single word, but can also be an n-gram, sentence, or paragraph." (Silge et Robinson, « The tidy text format », section introduction du chapitre, https://www.tidytextmining.com/tidytext.html)

### Un score de dictionnaire a une portée bornée

La mesure additionne des scores de mots isolés. Il faut écrire dans le devis ce qu'elle ne voit pas.

> "It is important to keep in mind that these methods do not take into account qualifiers before a word, such as in \"no good\" or \"not true\"; a lexicon-based method like this is based on unigrams only." (Silge et Robinson, « Sentiment analysis with tidy data », section The sentiments datasets, https://www.tidytextmining.com/sentiment.html)

> "Given this information, we may hesitate to apply these sentiment lexicons to styles of text dramatically different from what they were validated on, such as narrative fiction from 200 years ago." (même chapitre et même section)

### Un modèle thématique classe sans catégories fixées d'avance

> "Topic modeling is a method for unsupervised classification of such documents, similar to clustering on numeric data, which finds natural groups of items even when we're not sure what we're looking for." (Silge et Robinson, « Topic modeling », section introduction du chapitre, https://www.tidytextmining.com/topicmodeling.html)

Il ne range pas chaque document dans une seule case :

> "It treats each document as a mixture of topics, and each topic as a mixture of words. This allows documents to \"overlap\" each other in terms of content, rather than being separated into discrete groups" (même chapitre et même section)

### Regarder les mots avant d'interpréter un score

> "This helps remind us that sentiment analysis can be confounded by topic, and that we should always examine the influential words before interpreting it too deeply." (Silge et Robinson, « Case study: analyzing usenet text », section Sentiment analysis by word, https://www.tidytextmining.com/usenet.html)

### Une mesure textuelle est un indicateur

Remarque (non tirée du livre) : un compte de mots, un score de sentiment ou une proportion de thème est un indicateur d'un concept. Il exige le même argument de validité que toute autre mesure : définir le concept, montrer que l'indicateur le couvre, le confronter à d'autres mesures (voir `fiches/fiche_04.md`).

## Avant de coder

Écrire ce qu'est un token, un document et le corpus, et quel concept chaque méthode mesure.

## Étapes, dans l'ordre (tableau établi par le workflow ; les limites viennent des chapitres)

| Étape : fonction | Mesure ou rôle | Décision ou limite |
| --- | --- | --- |
| Nettoyer : `str_detect`, `str_replace_all` | Texte utile | Propre à chaque source |
| Tokeniser : `unnest_tokens` | Table tidy | Unité, casse, traits d'union |
| Mots vides : `anti_join(stop_words)` | Filtrage | Ajustement grossier |
| Compter : `count` | Fréquences | Comparer des proportions |
| Sentiment : `get_sentiments`, `inner_join` | Somme de scores de mots | Négations, domaine, taille du bloc |
| tf-idf : `bind_tf_idf` | Importance d'un mot pour un document | Heuristique ; nul si le mot est partout |
| n-grammes : `unnest_tokens(token = "ngrams")`, `separate` | Mots adjacents | Comptes plus rares |
| Paires : `pairwise_cor` (widyr) | Mots présents ou absents ensemble (phi) | Sections, seuils |
| Matrice : `cast_dtm`, `tidy` | Passage aux modèles | Zéros implicites (`complete`) |
| Thèmes : `LDA`, `tidy`, `augment` | Mélange de thèmes | Stochastique ; étiquettes interprétées |

Sur tf-idf, les auteurs bornent eux-mêmes la mesure :

> "It is a rule-of-thumb or heuristic quantity; while it has proved useful in text mining, search engines, etc., its theoretical foundations are considered less than firm by information theory experts." (Silge et Robinson, « Analyzing word and document frequency: tf-idf », section introduction du chapitre, https://www.tidytextmining.com/tfidf.html)

## Points de décision

- **Lexique** : `bing` pour une polarité, `AFINN` pour une intensité, `nrc` pour des émotions. Vérifier licence et domaine. Sur des textes financiers :
  > "In short, we can see that the AFINN sentiment lexicon is entirely unsuited to the context of financial data (as are the NRC and Bing lexicons)." (Silge et Robinson, « Converting to and from non-tidy formats », section Example: mining financial articles, https://www.tidytextmining.com/dtm.html)
- **Mots vides ajoutés** : `bind_rows`, liste versionnée, puis recalcul des mesures.
- **Négation** : repérer dans les bigrammes les mots niés, puis ignorer ou inverser leur score. La liste diffère entre les chapitres 4 et 9. Remarque (non tirée du livre) : vérifier que le retrait des mots vides ne l'efface pas avant.
- **Nombre de thèmes** : essayer plusieurs `k` ; à la NASA, les auteurs jugent à l'oeil la distribution de gamma. Remarque (non tirée du livre) : pas de métrique formelle dans les chapitres lus.

## Contrôles des auteurs

- [ ] Examiner les mots qui contribuent le plus au score.
- [ ] Devant un terme étrange, revenir au texte brut.
- [ ] Écarter les messages ayant moins de cinq mots porteurs de sentiment.
- [ ] Lire les textes aux scores extrêmes.
- [ ] Ajuster les valeurs p quand on teste beaucoup de mots.
- [ ] Fixer la graine de LDA.
- [ ] Confronter les thèmes à des mots-clés humains.
- [ ] Essayer la méthode sur un cas à réponse connue.

## À éviter

Lire une cooccurrence fréquente comme une association ; confondre sentiment et sujet ; attribuer à l'auteur le texte d'autrui.

## Terminé quand

Unités et corpus sont définis, chaque méthode a sa limite écrite, les choix sont justifiés, les mots influents ont été lus.

## Textes en français : ce qui ne se transpose pas

Le livre ne traite que l'anglais :

> "**Languages other than English:** Some of our users have had success applying tidytext to their text mining needs for languages other than English, but we don't cover any such examples in this book." (Silge et Robinson, « Welcome to Text Mining with R », section Topics this book does not cover, https://www.tidytextmining.com/preface.html)

La suite vient d'une lecture du code, sans exécution.

- Remarque (non tirée du livre) : **mots vides et lexiques** sont anglais ; sur du français, les jointures seraient fortuites ou trompeuses.
- Remarque (non tirée du livre) : **trois motifs de code abîment les accents** : `str_extract(word, "[a-z']+")` au ch. 1 (« élection » devient « lection »), le tokeniseur limité à `A-Za-z` au ch. 7, `str_detect(word, "[a-z']$")` au ch. 9 (élimine « été »).
- Remarque (non tirée du livre) : **racinisation et lemmatisation** ne sont pas traitées ; les flexions fragmenteraient les comptes.
- Remarque (non tirée du livre) : **négation** : « ne ... pas » échappe à la méthode du mot précédent.
- Remarque (non tirée du livre) : **à tester dans R** : le tokeniseur garde-t-il « l'état » en un seul token (avec « ’ » aussi) ? La conversion en latin1, avant la tokenisation en phrases, perd-elle « œ » ?

Remarque (non tirée du livre) : il faudra une source en français ; cette fiche ne la fournit pas.

## Références

- Silge, Julia et David Robinson. *Text Mining with R: A Tidy Approach*. Version en ligne : https://www.tidytextmining.com/ (aussi publié chez O'Reilly). Source lue : dépôt https://github.com/juliasilge/tidy-text-mining, commit `84fd87ef864d179afa545fbba7430be9a74c86bb` du 2025-04-06, fichiers `index.Rmd` et `01` à `09`.
- **Licence** : CC BY-NC-SA 3.0 US (attribution, pas d'utilisation commerciale, partage dans les mêmes conditions).
- **Limites** : le livre ne traite que l'anglais ; il se présente comme une introduction et non comme un tour complet du traitement du langage ; les plongements de mots sont hors de son cadre.
- **Réserves** : les URL de chapitre ont été recoupées par recherche web, sans ouvrir les pages, et les ancres de section ne sont pas données. Aucun code n'a été exécuté. La lecture n'a pas porté sur la classification supervisée ni sur l'inférence causale à partir de texte.
