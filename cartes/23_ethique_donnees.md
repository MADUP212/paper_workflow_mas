---
ordre: 23
fichier: "cartes/23_ethique_donnees.md"
phase: "04 Méthode"
tache: "Éthique et plan de gestion des données"
livrable: "Approbation éthique si des personnes participent ; plan de gestion des données ; lieu d'entreposage."
termine_quand: "Les approbations nécessaires sont obtenues avant toute collecte."
validation_requise: true
couverture: "Partielle"
prealables: [11, 14, 21, 22]
section_du_projet: 23
ressources: ["fiches/outils.md"]
---

# 23. Éthique et plan de gestion des données

Phase 04 « Méthode ». Règles communes : `CLAUDE.md`. Carte précédente : `cartes/22_plan_analyse.md`. Carte suivante : `cartes/24_projet_r.md`.

## But

Savoir, avant toute collecte, si le projet exige une approbation éthique, une exemption confirmée, ou rien ; obtenir ce qu'il faut ; et écrire comment les données seront entreposées, protégées, conservées et partagées.

## Ce qu'il faut avoir avant

- Le devis approuvé, et les sections 11 (cas ou échantillon), 21 (mesures) et 22 (plan d'analyse) de `documentation/projet_de_recherche.md`.
- Aucune collecte commencée, et aucun accès à des données déjà recueillies auprès de personnes.
- Le journal de recherche à jour.

## Où ça va

- `documentation/projet_de_recherche.md`, section 23 « Éthique et gestion des données ».
- Les formulaires et leurs pièces : dossier du projet, `ethique/`, hors du dépôt Git s'ils contiennent des renseignements personnels.
- Le plan de gestion des données : dans l'Assistant PGD, avec une copie dans `ethique/`.

## Outils et justification

| Outil | Usage ici | Justification |
| --- | --- | --- |
| Formulaires du CÉRUL : VRR-103 (exemption, étudiants), VRR-106 (approbation, comité plurifacultaire) | Demande d'exemption ou d'approbation | Comités d'éthique de la recherche avec des êtres humains de l'Université Laval |
| Assistant PGD | Rédiger le plan de gestion des données | Outil nommé par le livre d'outils (ch. 4) |
| Espace institutionnel approuvé (OneDrive ou Nextcloud de l'université, serveur de recherche) | Entreposer les données sensibles | Livre d'outils (ch. 4) ; à confirmer auprès de l'université |
| Slack ou Gmail (connecteurs) | Brouillon de message à la direction ou au comité, si l'auteur le demande | `cartes/04_validation_sujet.md` : brouillon seulement, jamais d'envoi |
| Fichier `documentation/projet_de_recherche.md` | Section 23 | Document du projet, versionné dans le dépôt |

## Qui fait quoi

| Tâche | Modèle |
| --- | --- |
| Dresser l'inventaire des données à partir des sections validées (étape 2) | Haiku |
| Conduire la carte, préparer les descriptions et les brouillons de formulaires, rédiger le plan de gestion avec l'auteur (étapes 1, 5 à 7, 9 à 12) | Sonnet |
| Proposer, pour chaque source de données, la situation éthique qui semble s'appliquer, avec ses doutes (étapes 3, 4 et 8) | Opus |
| Relire la section avant validation | Fable |

Aucun modèle ne décide qu'un projet est exempté. Seul le comité le confirme ; l'auteur et sa direction signent et envoient.

## Instructions pour l'agent

1. **Ouvrir.** Lire le journal de recherche et les sections 11, 21 et 22. Demander à l'auteur si une collecte ou un accès à des données a déjà commencé ; si oui, l'écrire et s'arrêter : le comité n'approuve pas après coup.
2. **Dresser l'inventaire des données prévues.** Une ligne par source : ce que c'est, qui la fournit, si elle vient de personnes, si elle contient des renseignements personnels, si elle est sensible, où elle sera entreposée.
3. **Proposer la situation de chaque source.** Quatre cas possibles, à faire confirmer :
   - recrutement de participants (entrevue, questionnaire) ou utilisation de renseignements personnels : approbation requise ;
   - utilisation secondaire de données fournies par Statistique Canada, sans recrutement ni autre source de renseignements personnels : pas d'approbation, selon le CÉRUL ;
   - une des situations du formulaire VRR-103, section A : par exemple une information du domaine public sans attente raisonnable de vie privée, ou des renseignements anonymes qui n'ont jamais porté d'identifiant ;
   - un projet intégré à un projet déjà approuvé (VRR-103, section B), sans changement au recrutement, à la collecte ou au traitement des données.
     Dire pour chaque source ce qui fait douter. Si une seule source exige une approbation, le projet l'exige.
4. **Vérifier la portée de la règle.** Le règlement vise les projets qui mènent à un mémoire ou à une thèse. Si l'article n'en fait pas partie, ou si les données ont été recueillies sur le Web, par un agent ou par un outil d'IA, les pages ne tranchent pas : préparer la question pour le comité, sans y répondre.
5. **Si une exemption semble s'appliquer.** Préparer le formulaire VRR-103 : une seule situation cochée, la description complète du projet, les outils de collecte s'il y en a. L'auteur le fait signer par sa direction et l'envoie au comité de sa faculté, avant de commencer. Attendre la confirmation.
6. **Si une approbation est requise.** Préparer le dossier VRR-106 à partir des sections validées : description, recrutement, consentement, outils de collecte. Lire avec l'auteur le calendrier des dépôts et compter le délai. Rien ne commence avant l'approbation.
7. **Prévoir le consentement et la confidentialité**, s'il y a des participants : le document d'information ; la forme du consentement ; l'enregistrement, annoncé et accepté ; la liste des noms et des codes, gardée à part ; l'engagement de confidentialité de tout tiers qui a accès aux données ; la date de destruction.
8. **Vérifier où iront les données personnelles.** Serveur de l'université d'abord, serveur canadien ensuite ; un service hébergé hors du Canada doit être justifié dans la demande. Cela vaut pour l'outil de sondage, pour le dossier synchronisé, et pour tout outil d'IA qui lirait ces données. Tant que le comité ne s'est pas prononcé, l'agent ne lit aucune donnée qui permet d'identifier une personne.
9. **Rédiger le plan de gestion des données.** Comment les données seront collectées, organisées, documentées, entreposées et partagées ; leur sensibilité ; le lieu d'entreposage pendant le projet ; la date de destruction ou le dépôt final ; la licence. Vérifier si un organisme qui finance l'auteur l'exige.
10. **Fixer les règles d'entreposage.**
    - Aucun fichier seulement en local.
    - Le dépôt Git n'est pas dans un dossier synchronisé par Dropbox, OneDrive ou Google Drive.
    - Aucune donnée sensible dans le dépôt ; un fichier `.gitignore` avant le premier dépôt de version ; les fichiers s'ajoutent nommément.
    - Le dossier Google Drive ou Dropbox du projet ne reçoit que les PDF et les données non sensibles.
11. **Prévoir les modifications.** Tout changement au projet se vérifie auprès du comité avant d'être fait. L'inscrire comme règle dans `documentation/journal_de_recherche.md`.
12. **Écrire et s'arrêter.** Reporter dans la section 23, ajouter une entrée à `documentation/journal_de_recherche.md`, passer la carte à « En attente de validation » dans le Kanban. Elle ne passe à « Terminé » que lorsque l'auteur rapporte la confirmation d'exemption ou l'approbation, avec sa date.

## Ce que l'agent ne fait pas

- Conclure qu'un projet est exempté, ou qu'il n'a besoin de rien.
- Envoyer un formulaire ou un message au comité ou à la direction.
- Lire, traiter ou déplacer des données qui permettent d'identifier une personne.
- Mettre des données sensibles, une clé ou un mot de passe dans le dépôt, dans Notion ou dans le journal.
- Répondre de mémoire à une question que les pages du CÉRUL laissent ouverte.

## Fichiers du dépôt à consulter

- `fiches/outils.md`, pour les outils de gestion des données.
- `CLAUDE.md`, section « Données et PDF », que cette carte précise.
- `cartes/04_validation_sujet.md`, pour la règle du brouillon de message.

## Références et citations

Sources : site des Comités d'éthique de la recherche avec des êtres humains de l'Université Laval (CÉRUL), 23 pages téléchargées le 29 décembre 2026, sans date de mise à jour affichée ; formulaire VRR-103 pour les étudiants (version de mars 2026, texte extrait du PDF) ; livre d'outils du CLESSN, ch. 4, version 0.9.

**Étape 1, avant de commencer**

> « Conformément à l'article 5.40D du Règlement des études, les projets de recherche menant à la rédaction d’un mémoire de maîtrise ou d’une thèse de doctorat et qui font appel à des êtres humains ou qui nécessitent de consulter des renseignements personnels, doivent être examinés par un Comité d’éthique de la recherche rattaché à l’Université Laval, avant de débuter le recrutement, collecter des données, ou consulter les renseignements personnels. » (CÉRUL, formulaire VRR-103 étudiants, p. 1)

> « L’approbation éthique doit être obtenue avant de débuter le recrutement des participants ou d'accéder aux données déjà collectées auprès d'individus. » (CÉRUL, page « Approbation requise ou non? »)

**Étape 3, ce qui exige une approbation**

> « De manière générale, un projet de recherche d’étudiant nécessite une approbation éthique s'il mène à la rédaction d’un mémoire de maîtrise ou à une thèse de doctorat et s'il implique : » « de recruter des participants, directement (entrevue, administration de questionnaires etc.) ou indirectement (consultation de base de données ou d’archives privées, observation de comportements humains en milieu naturel, etc.) » (CÉRUL, page « Approbation requise ou non? »)

**Étape 3, les données de Statistique Canada**

> « L’utilisation secondaire de données fournies par Statistique Canada ou par la Régie de l’assurance maladie du Québec (RAMQ) ne nécessite pas d’approbation éthique puisque ces organismes disposent déjà de mesures visant à s’assurer que les données fournies aux chercheurs ne permettent pas d’identifier les personnes les ayant fournis et, de ce fait, protègent leur vie privée. »

> « Toutefois, si le projet prévoit de recruter des participants ou de consulter d’autres sources de renseignements personnels, en plus d’utiliser les données fournies par ces organismes, celui-ci doit alors faire l’objet d’un examen et d’une approbation par un comité d’éthique. » (CÉRUL, page « Approbation requise ou non? »)

**Étape 3, deux situations du formulaire VRR-103, section A** (le formulaire en compte six ; il cite l'ÉPTC 2)

> « Il n'y a pas lieu de faire évaluer par un CÉR les recherches qui sont fondées exclusivement sur de l'information qui est : a) accessible au public par un mécanisme établi par la loi ou la réglementation et qui est protégée par la loi; b) du domaine du public, et que les personnes concernées n'ont pas d'attente raisonnable en matière de respect de la vie privée (ÉPTC 2, article 2.2). »

> « Veuillez noter que l’utilisation secondaire de renseignements anonymes ou de matériel biologique humain anonyme ne s’applique qu’à des renseignements ou du matériel biologique pour lesquels aucun identificateur n'a jamais été associé. Ce sont des renseignements qui n'ont jamais été codés ou anonymisés. » (CÉRUL, formulaire VRR-103 étudiants, p. 3)

**Étape 3, un projet intégré à un projet approuvé (section B)**

> « Les projets qui s’intègrent dans un projet déjà approuvé par un Comité sectoriel d’éthique de la recherche de l’Université Laval ou par le comité d’éthique d’un établissement affilié à l’Université Laval (voir la liste ci-dessous) peuvent bénéficier d’une exemption à condition qu’ils répondent aux objectifs de recherche du projet déjà approuvé et qu’ils ne nécessitent pas de modifier le recrutement, la collecte de données, ou le traitement prévu des données. » (CÉRUL, formulaire VRR-103 étudiants, p. 4)

**Étape 5, la démarche d'exemption**

> « Veuillez identifier cette situation (une seule), obtenir la signature de votre directeur de recherche, et transmettre le formulaire VRR-103 par courriel au secrétariat du Comité sectoriel d'éthique de la recherche attitré à votre faculté, avant de commencer votre projet. » (CÉRUL, formulaire VRR-103 étudiants, p. 1)

**Étape 6, le comité et les délais**

> « Le Comité plurifacultaire assure l'évaluation des projets de recherche réalisés par des professeurs, des étudiants des facultés, écoles et départements suivants: » « Sciences sociales (à l'exception des projets en psychologie) » (CÉRUL, page « Comités sectoriels »)

> « Les demandeurs (étudiants et professeurs) peuvent prévoir un délai moyen de 2 mois entre le jour du dépôt et la date d’émission de l’approbation pour les dépôts de septembre à mai et un délai de 3 mois pour le dépôt de juin. » (CÉRUL, page « Calendrier des réunions »)

**Étape 7, le consentement**

> « Le consentement sous forme passive, qui consiste à considérer l'absence de refus comme un consentement implicite, est refusé par les CÉRUL. » (CÉRUL, page « Consentement »)

**Étape 8, où vont les données personnelles**

> « Conserver une seule copie des données sur un support non mobile (ex.: serveur) et protégé par les lois canadiennes. Sinon, encrypter et protéger l’accès aux fichiers les contenant par un mot de passe. » (CÉRUL, page « Conservation des données de recherche »)

> « Si vous devez utiliser des services de type SurveyMonkey, Google Analytics, Google Docs, etc. il est nécessaire de justifier la pertinence de ces services et de démontrer qu’une recherche a été faite pour trouver des ressources alternatives au Canada. » (CÉRUL, page « Utilisation d'Internet en recherche »)

Les pages du CÉRUL ne disent rien des outils d'IA. La règle « l'agent ne lit aucune donnée qui permet d'identifier une personne tant que le comité ne s'est pas prononcé » est une précaution du workflow.

**Étape 9, le plan de gestion des données**

> « plusieurs organismes subventionnaires exigent maintenant la rédaction d'un plan de gestion des données (PGD) dès la demande de financement. Ce document décrit comment les données seront collectées, organisées, documentées, entreposées et éventuellement partagées tout au long du projet. » (Cloutier et Gilbert 2026, ch. 4)

> « Tout le matériel et les données doivent être détruits lorsqu’ils ne sont plus utiles et une date limite doit être prévue à cet effet (ex.: mois et année). La durée de conservation peut ainsi varier selon le projet, la discipline, l’objet de la recherche et la nature des données. » (CÉRUL, page « Conservation des données de recherche »)

**Étape 10, l'entreposage**

> « Une donnée est considérée comme sensible si elle permet d'identifier directement ou indirectement des individus, ou si elle contient des informations confidentielles ou privées. » (Cloutier et Gilbert 2026, ch. 4)

> « Les principes à respecter pour les données sensibles incluent la minimisation (ne collecter que les données nécessaires), l'anonymisation (retirer ou masquer les identifiants dès que possible), le chiffrement (protéger les fichiers par mot de passe ou chiffrement), l'accès limité (seules les personnes autorisées dans le certificat éthique peuvent accéder aux données) et l'entreposage sécurisé (utiliser des serveurs approuvés, idéalement situés au Canada). » (Cloutier et Gilbert 2026, ch. 4)

> « Il ne faut pas initialiser un dépôt `Git` à l'intérieur d'un dossier synchronisé par un service infonuagique comme *Dropbox* ou *OneDrive*. Ces services tentent de synchroniser les fichiers en continu, ce qui entre en conflit avec les opérations de `Git` et génère des erreurs et des doublons. » (Cloutier et Gilbert 2026, ch. 4)

> « Le dossier `data/` ne devrait contenir que des données *non sensibles*. Les données sensibles restent dans *Nextcloud* ou *OneDrive* institutionnel. » (Cloutier et Gilbert 2026, ch. 4)

> « Avant de choisir une solution pour des données sensibles, il convient de consulter le bureau de soutien à la recherche de son institution pour connaître les options approuvées et les procédures à suivre. » (Cloutier et Gilbert 2026, ch. 4)

À ne pas reprendre du livre : son exemple de `.gitignore` place des données d'entrevues dans le dossier du projet, ce qui contredit sa propre règle.

**Étape 11, les modifications**

> « Si vous décidez de modifier votre projet au cours de votre cheminement académique, vous êtes responsable de vérifier auprès des CÉRUL si cette modification nécessite une évaluation et une approbation éthique et ce, avant même d’opérer le changement. » (CÉRUL, formulaire VRR-103 étudiants, p. 1)

**Questions que les pages laissent ouvertes, à poser au comité**

- Un article qui ne fait pas partie du mémoire est-il soumis à la même règle ?
- Les fichiers de microdonnées à grande diffusion de Statistique Canada demandent-ils quand même le formulaire VRR-103 ?
- Des textes parlementaires ou médiatiques, ou des données recueillies sur le Web, relèvent-ils de l'article 2.2 ?
- Un outil d'IA peut-il traiter des transcriptions d'entrevues ou des réponses de sondage, et à quelles conditions ?

**Sans source dans la documentation (choix à confirmer)**

- L'inventaire des données et ses colonnes.
- La règle sur la lecture de données personnelles par l'agent.
- Le partage entre le dossier synchronisé (PDF et données non sensibles) et l'espace institutionnel (données sensibles).

**Références complètes**

- Comités d'éthique de la recherche avec des êtres humains de l'Université Laval (CÉRUL). Site consulté le 29 décembre 2026. [https://www.cerul.ulaval.ca/](https://www.cerul.ulaval.ca/)
- CÉRUL. 2026. « Exemption de l'obligation d'obtenir une approbation éthique pour les étudiantes et étudiants » (formulaire VRR-103). [https://www.cerul.ulaval.ca/wp-content/uploads/2026/03/VRR-103-etudiants-2026.pdf](https://www.cerul.ulaval.ca/wp-content/uploads/2026/03/VRR-103-etudiants-2026.pdf)
- Cloutier, Adrien et Jérémy Gilbert. 2026. « Outils de gestion de données : de l'entreposage personnel à la science ouverte » (ch. 4). Dans Alexis Bibeau-Gagnon, Adrien Cloutier et Yannick Dufresne (dir.), *Outils de recherche en sciences sociales numériques*, version 0.9, manuscrit soumis. CLESSN. [https://clessn.github.io/livre-outils/](https://clessn.github.io/livre-outils/)

## Gabarit : section 23 de `documentation/projet_de_recherche.md`

À ajouter au fichier, après la section 22.

```markdown
## 23. Éthique et gestion des données

Collecte ou accès déjà commencé ? (non / oui : s'arrêter et consulter le comité) :
L'article fait-il partie du mémoire ou de la thèse ? (oui / non : question posée au comité le ...) :

### Inventaire des données
| Source | Fournie par | Vient de personnes ? | Renseignements personnels ? | Sensible ? | Situation proposée (approbation / Statistique Canada / VRR-103 A, article ... / VRR-103 B) | Doutes | Lieu d'entreposage |
| --- | --- | --- | --- | --- | --- | --- | --- |

### Démarche
Exemption (VRR-103) : situation cochée :            envoyé par l'auteur le :            confirmé par le comité le :
Approbation (VRR-106) : dépôt visé :            déposé le :            approuvé le :            numéro :
Questions posées au comité, et réponses :

### Participants (s'il y en a)
Document d'information et forme du consentement :
Enregistrement annoncé et accepté :
Liste des noms et des codes, gardée où :
Tiers ayant accès aux données, engagement de confidentialité signé :
Date de destruction annoncée :

### Services et serveurs
| Service (sondage, entreposage, transcription, outil d'IA) | Pays d'hébergement | Données personnelles ? | Justifié dans la demande ? |
| --- | --- | --- | --- |

### Plan de gestion des données
Rédigé dans l'Assistant PGD le :            Exigé par un organisme (lequel) :
Collecte / organisation / documentation / entreposage / partage :
Dépôt final prévu (Borealis ou autre), licence :

### Entreposage
- [ ] Aucun fichier seulement en local
- [ ] Le dépôt Git est hors de tout dossier synchronisé
- [ ] Aucune donnée sensible dans le dépôt ; .gitignore en place
- [ ] Données sensibles sur un espace approuvé par l'université :
- [ ] Le dossier Google Drive ou Dropbox ne contient que des PDF et des données non sensibles

### Modifications au projet
| Date | Changement envisagé | Vérifié auprès du comité le | Réponse |
| --- | --- | --- | --- |
```
