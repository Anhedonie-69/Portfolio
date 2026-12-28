# Session 01 — Conception fonctionnelle

Version : 0.1.7  
Statut : session 01 clôturée ; conception fonctionnelle, périmètre et critères d'acceptation validés par le propriétaire  
Date : 2026-12-28  
Référence de départ : 6e1a44c612f67275fcc334086d9162f52610de81

## 1. Objectif et limites

Traduire la vision approuvée en parcours, arborescence, contenus et critères d'acceptation. Le jeu vidéo est le domaine prioritaire, le développement web reste visible et directement accessible. Le site demeure un portfolio unique.

Aucun choix de routage, d'architecture React, de palette ou de maquette définitive n'est arrêté ici. Aucun code applicatif n'est modifié. Les projets et documents individuels ne seront publiés qu'après validation de leur contenu et des droits de diffusion.

## 2. Déroulement réalisé

| Étape | Sujet | Livrable / critère de sortie | État |
| --- | --- | --- | --- |
| 01.1 | Parcours utilisateurs | Publics, besoins, scénarios prioritaires et critères de réussite définis | Terminée — parcours et principes validés par le propriétaire |
| 01.2 | Arborescence et navigation | Plan de site, navigation globale et accès directs approuvés | Terminée — validée par le propriétaire |
| 01.3 | Accueil | Hiérarchie des sections, accroche et appels à l'action | Terminée — validée par le propriétaire |
| 01.4 | Catalogue et fiches | Modèle des cartes et fiches, états et liens | Terminée — validée par le propriétaire |
| 01.5 | Parcours professionnel et contact | Structure et modes de diffusion approuvés | Terminée — validée par le propriétaire |
| 01.6 | Inventaire | Sélection de réalisations et liste de preuves à préparer ; autorisations suivies séparément | Terminée — périmètre et préparation validés |
| 01.7 | Validation et clôture | Cahier des charges consolidé, décisions et checkpoint | Terminée — clôture validée par le propriétaire |

## 3. Étape 01.1 — Parcours utilisateurs validés

### U01 — Recruteur jeu vidéo (prioritaire)

Besoin : identifier rapidement les compétences Unity/C#, les systèmes de jeu et les outils de développement, puis examiner une réalisation pertinente.
- Accueil : intitulé professionnel, accès visible au domaine jeu vidéo et projet phare avec preuve authentique si disponible.
- Domaine jeu vidéo : distinction entre prototypes, outils en développement, travaux de conception et éventuelles réalisations achevées.
- Fiche : contribution, fonctionnalité démontrée, technologies, choix techniques, validations et limites.
- Suite : explorer un projet lié ou accéder au parcours professionnel et aux moyens de contact approuvés.

### U02 — Recruteur web

Besoin : comprendre la qualification et les compétences web sans parcourir le contenu jeu vidéo au préalable.
- Accueil : accès direct et identifiable au domaine web dès la première zone de navigation.
- Domaine web : projet de formation principal, puis autres réalisations pertinentes, avec technologies et preuves.
- Fiche : contexte, contribution, fonctionnalités, architecture et liens autorisés, selon disponibilité.
- Suite : parcours professionnel et moyens de contact approuvés.

### U03 — Responsable technique

Besoin : comprendre les décisions techniques et vérifier la contribution réelle.
- Accès direct par un lien partagé vers une fiche de projet, sans passage obligé par l'accueil.
- Identifier le statut et les technologies, lire le problème et les arbitrages, consulter les preuves et limites.
- Naviguer vers les autres réalisations ou le parcours du développeur.

### U04 — Recruteur généraliste

Besoin : comprendre le positionnement, la qualification, le parcours et les compétences illustrées.
- Accueil : présentation courte et profil à jour.
- Parcours : formation, expérience synthétique, compétences reliées aux réalisations.
- Moyens de contact et documents uniquement lorsqu'approuvés pour publication.

### U05 — Visiteur sur mobile ou au clavier

Besoin transversal : pouvoir accomplir les parcours U01 à U04 sans interaction dépendante du survol ni navigation masquée.
- Navigation claire, focus visible, menus utilisables, médias contrôlables.
- Accéder aux mêmes informations et fonctions essentielles que sur ordinateur, avec une disposition adaptée.

## 4. Critères de réussite associés aux parcours

| Critère | Vérification prévue | Exigences liées |
| --- | --- | --- |
| C01 | Depuis l'accueil, repérer le positionnement et un projet pertinent en moins de 30 secondes (objectif, à mesurer) | F01, F03 |
| C02 | Accéder au domaine jeu vidéo et au domaine web depuis l'accueil avec une action chacun | F01, F02, F03 |
| C03 | Depuis l'accueil, atteindre une étude de cas principale en deux actions au maximum ; les liens partagés y accèdent directement | F02, F04, F08 |
| C04 | Chaque fiche principale montre le statut réel, la contribution et une preuve lorsqu'elle existe ; pas de confusion entre projet et sous-projet | F04, F05, F10 |
| C05 | Depuis chaque page principale et chaque fiche, revenir à l'accueil et rejoindre le parcours/contact autorisé sans impasse | F02, F06, F07 |
| C06 | Les parcours restent utilisables au clavier et sur les tailles d'écran prévues ; pas de lien ou contenu essentiel accessible uniquement au survol | Q01, Q02 |

Les actions sont des activations de liens ou boutons, hors défilement. Les scénarios seront vérifiés sur les maquettes, puis sur l'implémentation et l'hébergement cible. Aucun test de cette future interface n'a été exécuté.

## 5. Décisions validées en 01.1

Le propriétaire a validé les trois choix suivants :
- Parcours utilisateurs U01–U05.
- Navigation option A : accès distincts et directs aux domaines jeu vidéo et web (jeu vidéo en premier), avec données et composants communs.
- Présentation du projet RPG : une étude de cas fédératrice et des fiches individuelles liées, sans duplication des fiches transversales entre domaines.

C01–C06 sont les objectifs de vérification des parcours ; les critères d'acceptation détaillés ont été validés avec le cahier des charges v1.0.0 en 01.7. Ils restent à mesurer lors des sessions de validation. Le plan fonctionnel est validé en 01.2 ci-dessous ; la structure technique, le routage et le contenu précis ne sont pas encore validés.

## 6. Étape 01.2 — Arborescence et navigation validées

Plan de site logique (les noeuds représentent des pages ou des familles de pages, non des chemins d'URL définitifs) :

```text
Accueil
├── Jeu vidéo
│   ├── Étude de cas fédératrice
│   └── Fiches projets jeu vidéo
├── Web
│   └── Fiches projets web
├── Parcours
└── Contact
```

- Les fiches individuelles liées au projet fédérateur restent accessibles depuis les catalogues pertinents et depuis son étude de cas.
- Une réalisation transversale peut apparaître dans les deux domaines ; elle conserve une fiche unique et une adresse partageable. Chaque catalogue est une vue distincte sur des données communes.
- L'accueil met directement en avant l'étude de cas fédératrice et offre deux accès distincts aux domaines.
- Navigation globale : Accueil, Jeu vidéo, Web, Parcours, Contact ; mêmes destinations sur les pages principales et fiches. Le monogramme peut également ramener à l'accueil.
- Sur mobile, une navigation compacte accessible au clavier expose les mêmes destinations. La présentation exacte sera définie en session 02.
- Navigation contextuelle sur les fiches : retour au domaine pertinent et liens vers le projet fédérateur ou les réalisations liées, lorsque cela a du sens.
- Prévoir un état de page introuvable utile et un retour à l'accueil ; les accès directs et rechargements doivent fonctionner sur GitHub Pages. La solution technique reste à valider.
- Les informations de contact et documents ne seront affichés que s'ils sont approuvés ; aucun formulaire n'est requis en première version.

| Destination | Rôle fonctionnel |
| --- | --- |
| Accueil | Présentation du profil et accès direct aux domaines et au projet phare |
| Jeu vidéo | Catalogue prioritaire des réalisations jeu vidéo |
| Web | Catalogue des réalisations web |
| Étude de cas fédératrice | Synthèse du projet majeur, contribution et liens vers ses réalisations |
| Fiche individuelle | Détails d'une réalisation, état réel et preuves autorisées |
| Parcours | Formation, compétences et expérience |
| Contact | Moyens de contact et documents approuvés |

Le propriétaire a validé l'arborescence, les cinq destinations de navigation principale, les accès directs et liens contextuels, ainsi qu'une page Contact dédiée. Les fiches transversales uniques restent le principe retenu en 01.1. Aucun nom de route ni mécanisme technique n'est arrêté ici.

## 7. Étape 01.3 — Structure fonctionnelle de l'accueil validée

### Objectif

Présenter le positionnement de développeur logiciel junior, permettre un accès immédiat à chacun des deux domaines et orienter vers une réalisation pertinente sans imposer la lecture d'un long récit. L'accueil résume le portfolio ; il ne remplace ni les catalogues ni les études de cas.

### Hiérarchie validée

| Ordre | Zone | Contenu et rôle | Action principale |
| --- | --- | --- | --- |
| 1 | En-tête | Monogramme, navigation globale, état courant | Accéder aux destinations principales |
| 2 | Introduction | Intitulé professionnel validé, accroche courte évoquant systèmes de jeu, outils et applications web | Deux liens visibles : découvrir les projets jeu vidéo ; découvrir les projets web |
| 3 | Projet phare | Présentation synthétique du projet fédérateur, statut explicite, contribution, aperçu réel autorisé si disponible | Consulter l'étude de cas |
| 4 | Réalisations sélectionnées | Sélection courte de projets individuels, jeu vidéo puis web ; titre, résumé, statut et technologies utiles | Consulter une fiche ou le catalogue correspondant |
| 5 | Profil et compétences | Résumé de la qualification, compétences illustrées par des réalisations ; renvoi au parcours | Consulter le parcours |
| 6 | Contact et pied de page | Invitation professionnelle concise, liens approuvés, accès à la page Contact | Ouvrir la page Contact |

### Principes de présentation

- Le titre principal est « Développeur logiciel junior ». Orientation de l'accroche A — technique, validée : « Je développe des systèmes de jeu, des outils de conception et des applications web. » Texte de référence à intégrer sous réserve de la validation des contenus publics ; aucune expérience non établie n'est revendiquée.
- Le jeu vidéo a la priorité visuelle, mais l'accès Web reste immédiatement identifiable dans l'introduction et la navigation globale. Les deux liens sont accessibles sans survol.
- Le projet fédérateur est la première réalisation mise en avant, avec accès direct à son étude de cas. Les autres cartes conduisent à leurs fiches uniques.
- Préférer une sélection limitée, par exemple deux réalisations jeu vidéo et une web distincte du bloc fédérateur, à une liste exhaustive. Le nombre et la sélection dépendent de l'inventaire et des autorisations.
- Associer les compétences à des preuves disponibles plutôt qu'à des pourcentages arbitraires. Aucune donnée privée, aucun CV ou moyen de contact n'est ajouté avant validation de diffusion.
- Utiliser des médias authentiques autorisés, avec légende et alternative textuelle. En leur absence, conserver une présentation textuelle honnête. Pas de vidéo automatique ou de carrousel indispensable.
- Sur mobile, préserver l'ordre de lecture et les actions essentielles ; vérifier la navigation clavier et les contrastes lors de la conception visuelle.

### Critères associés

- C01 : le titre et les deux domaines sont compris rapidement ; le projet fédérateur est identifiable.
- C02 : un lien direct pour chaque domaine depuis l'introduction.
- C03 : un lien direct pour l'étude de cas fédératrice et les réalisations sélectionnées.
- C04–C06 : statut exact des réalisations, navigation globale, accès au parcours et au contact, mêmes fonctions essentielles au clavier et sur mobile.

Le propriétaire a validé la structure de l'accueil, l'accroche option A — technique, la priorité du projet fédérateur, une sélection courte de réalisations et des compétences reliées aux réalisations. La sélection nominative, les médias, les contenus publics détaillés, la composition visuelle et le routage restent à définir.

## 8. Étape 01.4 — Modèle fonctionnel des catalogues et fiches validé

### Catalogues

Deux pages de catalogue, distinctes dans la navigation, utilisent le même modèle de données et de cartes. La page jeu vidéo met le projet fédérateur en premier, puis des réalisations individuelles sélectionnées et ordonnées manuellement par pertinence. La page web met en avant la réalisation principale du domaine, puis les autres projets pertinents. Une réalisation transversale peut figurer dans les deux pages tout en ouvrant la même fiche.

Choix validé : grille simple et responsive en première version, sans moteur de recherche, filtre ou tri dynamique imposé tant que le nombre de projets ne le justifie pas (F09 reste une amélioration éventuelle).

### Carte de réalisation commune

| Champ | Règle fonctionnelle |
| --- | --- |
| Titre et résumé | Identifier la réalisation et son objectif en quelques mots |
| Nature | Indiquer prototype, outil, application, étude de conception ou projet fédérateur selon le cas |
| État actuel | Distinguer travail en cours, terminé, en pause ou archivé, sur la base de faits confirmés ; ne pas confondre nature et état |
| Technologies | Afficher uniquement les technologies réellement utilisées ou clairement signalées comme envisagées |
| Média | Aperçu réel autorisé si disponible ; présentation textuelle sinon |
| Lien | Accès explicite à la fiche unique, partageable |

Les liens externes ne sont pas nécessaires sur les cartes ; ils figurent dans les fiches lorsqu'ils sont disponibles et autorisés.

### Fiche individuelle : tronc commun et blocs adaptés

| Zone | Contenu |
| --- | --- |
| En-tête | Titre, résumé, nature, état, domaine(s), technologies pertinentes |
| Contexte et objectif | Problème traité, contexte personnel ou formation, périmètre |
| Contribution | Rôle réel, travail réalisé individuellement ou en collaboration, responsabilités |
| Réalisations et choix techniques | Fonctionnalités effectivement réalisées, explication des décisions et des compromis ; distinguer la conception du code |
| Preuves et validation | Médias, démonstrations, extraits ou résultats autorisés ; préciser le périmètre et les limites des vérifications ; ne pas inventer de métriques |
| État et perspectives | Ce qui existe, ce qui reste à faire et les limites constatées ou déclarées |
| Navigation contextuelle | Lien vers le projet fédérateur si pertinent, réalisations liées, accès au catalogue |

Adapter les blocs approfondis à la nature de la réalisation : boucle de jeu et systèmes pour un prototype ; modèle de données, architecture et tests pour un outil ; spécifications et décisions pour une étude de conception ; fonctionnalités, architecture front-end/back-end et échanges de données pour une application web. N'afficher que les blocs pertinents renseignés.

### Étude de cas fédératrice

Une page dédiée présente la vision du projet à haut niveau, ses objectifs techniques, une vue d'ensemble des réalisations liées et leur état réel. Elle explique le rôle de chaque réalisation et renvoie à sa fiche individuelle sans dupliquer les développements techniques. L'étude de cas ne présente pas les travaux de conception comme des fonctionnalités déjà implémentées et n'intègre aucun contenu privé sans autorisation.

### Preuves, états et liens

- Distinguer le type de réalisation de son état de développement et du niveau de preuve disponible ; une démonstration ancienne ou partielle ne valide pas l'ensemble d'un projet.
- Pour chaque affirmation technique importante, privilégier une preuve autorisée (capture, vidéo, schéma original validé, démonstration, résultat de test vérifié). À défaut, préciser le caractère déclaré ou documentaire de l'information, sans inventer de résultat.
- Les dépôts privés ne nécessitent ni ouverture publique ni lien inaccessible au recruteur. Prévoir des éléments de présentation autorisés et indépendants du code privé.
- Les médias restent facultatifs lorsqu'ils ne sont pas disponibles ; ne pas rendre de bouton vide, de lien de démonstration factice ou d'état présenté comme vérifié sans preuve.
- Les cartes et fiches sont accessibles sans survol, avec texte alternatif pertinent et lien explicite ; les vidéos restent contrôlables. Les rechargements et liens directs seront vérifiés sur l'hébergement cible.

Le propriétaire a validé : catalogues en grille simple et ordonnancement manuel, composant de carte commun, tronc commun de fiche avec blocs adaptés, étude de cas fédératrice avec liens vers les fiches, distinction nature/état/preuve, et publication des seuls médias et liens vérifiés et autorisés. Le modèle de données technique, le design, les projets précis et leurs contenus restent ouverts ; aucun code n'est ajouté.

## 9. Étape 01.5 — Parcours professionnel et contact validés

### Page Parcours

Objectif : compléter les réalisations par un profil professionnel synthétique, compréhensible par un recruteur généraliste et cohérent avec le positionnement junior. La page n'est pas une copie intégrale du CV.

| Ordre | Zone | Rôle fonctionnel |
| --- | --- | --- |
| 1 | Profil | Intitulé professionnel validé, présentation courte de la démarche et des deux domaines |
| 2 | Formation et qualification | Qualification obtenue, formations pertinentes ; intitulés et informations exactes à contrôler avant diffusion |
| 3 | Compétences | Groupes jeu vidéo et outils, web, conception et qualité logicielle ; exemples reliés aux fiches |
| 4 | Parcours et expériences | Synthèse des expériences pertinentes et compétences transférables ; distinguer expérience professionnelle, formation et projets personnels |
| 5 | Suite | Renvoi vers Contact et projets ; CV réservé aux candidatures, sans téléchargement public |

Approche hybride validée : parcours orienté compétences et réalisations, avec chronologie synthétique si utile, plutôt qu'une chronologie exhaustive. Ne pas inventer d'expérience professionnelle en studio ni de niveau de maîtrise. Les intitulés, dates et contenus biographiques précis feront l'objet d'une revue privée avant toute diffusion.

### CV

Choix validé : un CV principal cohérent avec le positionnement de développeur logiciel junior, orienté jeu vidéo et développement web, puis des adaptations ciblées si nécessaire pour les candidatures. Une version courte, lisible, à texte sélectionnable est recommandée ; le contenu et la longueur exacte seront travaillés séparément.

Mode de diffusion A validé : CV réservé aux candidatures, page Parcours publique synthétique ; aucun nouveau CV n'est commité dans le dépôt public ni proposé au téléchargement. L'option B de version publique distincte n'est pas retenue.

Un CV déjà fourni n'est pas automatiquement autorisé à la publication. Ne pas publier de coordonnées personnelles, adresse, informations de naissance ou autres données non nécessaires. Ne pas inclure de lien de téléchargement public dans le mode A validé. Toute version de CV doit rester cohérente avec les informations vérifiées du portfolio.

### Page Contact

Page dédiée conforme à 01.2, validée sans formulaire : courte invitation professionnelle, liens vers les profils ou canaux professionnels publics existants lorsqu'ils sont appropriés, vérifiés et explicitement autorisés ; lien vers le parcours, sans accès public au CV. Aucun formulaire de collecte, service back-end ou suivi analytique en première version. Ne pas afficher d'adresse personnelle, de numéro personnel ou d'autres informations identifiantes non nécessaires. Ne pas ajouter de compte, de lien inventé ou de bouton sans destination. Les coordonnées et liens précis ne sont pas demandés ni consignés dans les documents publics à ce stade.

### Vérifications prévues

- F06 : qualification et parcours décrits avec exactitude ; compétences reliées aux réalisations pertinentes ; distinctions explicites entre apprentissage, expérience et projets.
- F07 / Q06 : seuls les documents et liens professionnels approuvés sont accessibles ; aucun fichier personnel, donnée superflue ou contenu confidentiel dans le dépôt public.
- C05 / C06 : accès direct au parcours et au contact depuis la navigation ; mêmes fonctions essentielles au clavier et sur mobile.

Le propriétaire a validé : structure de la page Parcours, organisation hybride, CV principal et adaptations ciblées, diffusion A réservée aux candidatures, page Contact dédiée sans formulaire. Les informations individuelles et liens exacts restent à vérifier et autoriser ; aucune nouvelle donnée personnelle n'est ajoutée.

## 10. Étape 01.6 — Inventaire et préparation des contenus validés

### Périmètre retenu pour la première version

L'inventaire ci-dessous est fonctionnel et public-compatible : les réalisations non publiques sont désignées par leur rôle, sans noms privés ni détails internes. Les projets déjà affichés dans le catalogue public sont repris de la source existante. La sélection est validée ; les contenus exacts restent à vérifier et autoriser.

| Élément | Destination prévue | Nature | Priorité de présentation |
| --- | --- | --- | --- |
| Projet RPG fédérateur | Accueil et jeu vidéo | Étude de cas de synthèse | P1 |
| Prototype de jeu | Jeu vidéo | Prototype | P1 |
| Outil de conception de données | Jeu vidéo | Outil logiciel | P1 |
| Travaux de conception technique | Jeu vidéo | Documentation et conception | P1 |
| Application RPG web | Web et liens depuis l'étude de cas | Application web | P1 |
| Alpine | Web | Réalisation déjà affichée | P2 |
| Cagnotte | Web | Réalisation déjà affichée | P2 |
| Météo | Web | Réalisation déjà affichée | P3 |
| Drum-Pad | Web | Réalisation déjà affichée | P3 |

P1 : noyau prioritaire de cinq fiches. P2 : projets web complémentaires à mettre en avant. P3 : autres projets web complémentaires conservés au catalogue. Ces niveaux décrivent la priorité de présentation, pas l'obligation de publier un contenu non vérifié ou non autorisé. Aucun projet privé n'est rendu public par cet inventaire. Les quatre projets existants figurent dans `assets/projects.js` ; leur fonctionnement, leurs liens, droits et contributions ne sont pas revérifiés ici.

### Preuves à préparer et collecte

| Élément | Contenus à préparer ou vérifier |
| --- | --- |
| Étude fédératrice | Synthèse publique courte, schéma original des réalisations liées, état de chacune, présentation sommaire de l'univers ; lore et prologue détaillés conservés en privé |
| Prototype | Captures réelles des systèmes représentatifs ; courte vidéo de démonstration de la boucle de jeu à préparer ; état et limites |
| Outil | Captures autorisées si interface disponible ; schéma d'architecture ou de données ; résultats de tests seulement après vérification de leur périmètre et de leur référence |
| Conception | Schéma ou aperçu documentaire spécialement préparé pour diffusion ; distinguer explicitement conception et implémentation |
| Application web | Captures réelles, fonctionnalités, architecture et contribution ; URL ou démonstration seulement si accessible et autorisée |
| Réalisations web existantes | Vérifier les destinations, la contribution, les droits et la pertinence ; capturer une vue réelle si retenue |
| Parcours professionnel | Informations essentielles vérifiées et compétences reliées aux réalisations ; CV réservé aux candidatures et non publié |
| Contact et identité | Canaux professionnels publics approuvés ; monogramme et médias d'identité à concevoir en session 02 |

Objectif de préparation : une description vérifiée et au moins une preuve pertinente lorsqu'elle existe pour chaque réalisation prioritaire ; média optionnel si indisponible. La préparation progressive des preuves en parallèle de la refonte est validée ; la conception visuelle peut utiliser des emplacements neutres et temporaires sans les présenter comme des captures réelles.

### Suivi des contenus et autorisation

Pour chaque réalisation ou média, distinguer trois dimensions indépendantes :
- Disponibilité : à préparer, existant à récupérer ou disponible.
- Vérification : non vérifié, déclaré, documentaire ou vérifié (indiquer la portée et la référence appropriées).
- Diffusion : en attente, autorisée pour le contenu exact ou exclue.

La revue nominative des contenus non publics se fait hors dépôt public. L'autorisation porte sur l'élément précis, pas sur l'intégralité d'un dépôt, d'un document ou d'une archive. Seuls les contenus effectivement vérifiés et explicitement approuvés sont intégrés dans le portfolio. Les fichiers sources privés, archives de travail, CV et métadonnées sensibles sont conservés hors dépôt. Les liens externes déjà présents doivent également être revérifiés avant réutilisation.

Collecter les médias sans publier de données personnelles, de chemins privés, de secrets, de contenus tiers non autorisés ni de détails confidentiels. Pour les captures vidéo : vérifier aussi les notifications, l'audio et les éléments visibles ; prévoir légendes et alternatives adaptées. Aucun média n'a été collecté, importé ni validé pour diffusion lors de cette étape.

### Décisions validées

- Les cinq fiches prioritaires sont retenues ; les quatre projets web existants sont conservés, Alpine et Cagnotte prioritaires parmi eux.
- Captures, schémas et vidéo du prototype sont à préparer ; les médias précis restent à vérifier et autoriser.
- Présentation sommaire de l'univers uniquement ; lore détaillé, prologue, CV et sources privées restent hors dépôt public.
- Préparation progressive des contenus en parallèle du design, intégration en session 04 et contrôle avant publication.

La fin de 01.6 valide le périmètre et la préparation des contenus, pas une autorisation générale de diffusion. Les éléments exacts en attente restent exclus jusqu'à vérification et approbation. Il n'est pas nécessaire de produire toutes les captures avant 01.7 ; les contenus manquants doivent être explicitement suivis.

## 11. Étape 01.7 — Consolidation et clôture validées

Le propriétaire a explicitement validé le cahier des charges fonctionnel, ses critères d'acceptation, le périmètre de la première version et la clôture de la session 01. Le [cahier des charges fonctionnel](Functional-Requirements.md) est officialisé en version 1.0.0 : exigences F01–F10, Q01–Q07 et critères C01–C06. Le contenu substantiel soumis en v0.2.0 est conservé.

### Contrôle de sortie

| Livrable | État |
| --- | --- |
| Parcours U01–U05 et objectifs C01–C06 | Parcours et critères de réussite validés ; résultats à mesurer |
| Plan de site, navigation et pages principales | Décisions validées |
| Modèles de cartes, fiches et étude fédératrice | Décisions validées |
| Parcours professionnel, contact et CV | Décisions validées ; CV réservé aux candidatures |
| Sélection et préparation des réalisations | Périmètre validé ; collecte et autorisations précises encore à effectuer |
| Cahier des charges consolidé | Version 1.0.0 validée |
| Clôture de la session 01 | Accord explicite du propriétaire reçu ; session 02 prête à être ouverte |

Les contrôles réalisés à ce stade sont documentaires. Aucun build, test de la future interface, vérification des liens externes ni validation de médias n'a été exécuté. La clôture de la conception fonctionnelle ne signifie ni que le site est développé, ni qu'il est prêt à être publié.

### Conditions de passage à la session 02

- Exigences consolidées et cadre d'acceptation validés ; les tests réels seront menés aux étapes pertinentes.
- Reporter les choix visuels (monogramme, palette, typographie, maquettes, états responsive et interactions) à la session 02.
- Reporter les choix techniques détaillés (routage, versions de dépendances, build, stratégie de déploiement) à la préparation de la session 03.
- Suivre la préparation et l'autorisation des contenus sans bloquer la conception visuelle sur des médias encore absents. Utiliser uniquement des emplacements temporaires neutres dans les maquettes, pas des preuves factices.

## 12. Reprise

01.1 à 01.7 validées et session 01 close. Prochaine session : 02 — Design, en commençant par la direction artistique et les références visuelles, puis le monogramme, la palette et les typographies, les composants visuels, les maquettes desktop/mobile et la validation de l'identité. Le détail du déroulement sera proposé à l'ouverture de la session 02. Les contenus exacts restent à vérifier et autoriser. Ne pas initialiser React ou modifier main à ce stade.
