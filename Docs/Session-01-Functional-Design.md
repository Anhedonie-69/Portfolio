# Session 01 — Conception fonctionnelle

Version : 0.1.0  
Statut : session ouverte ; plan détaillé et parcours proposés à validation  
Date : 2026-12-28  
Référence de départ : 6e1a44c612f67275fcc334086d9162f52610de81

## 1. Objectif et limites

Traduire la vision approuvée en parcours, arborescence, contenus et critères d'acceptation. Le jeu vidéo est le domaine prioritaire, le développement web reste visible et directement accessible. Le site demeure un portfolio unique.

Aucun choix de routage, d'architecture React, de palette ou de maquette définitive n'est arrêté ici. Aucun code applicatif n'est modifié. Les projets et documents individuels ne seront publiés qu'après validation de leur contenu et des droits de diffusion.

## 2. Déroulement proposé

| Étape | Sujet | Livrable / critère de sortie | État |
| --- | --- | --- | --- |
| 01.1 | Parcours utilisateurs | Publics, besoins, scénarios prioritaires et critères de réussite validés | Proposition ci-dessous |
| 01.2 | Arborescence et navigation | Plan de site, navigation globale et accès directs approuvés | À faire |
| 01.3 | Accueil | Hiérarchie des sections, accroche et appels à l'action | À faire |
| 01.4 | Catalogue et fiches | Modèle des cartes et fiches, états et liens | À faire |
| 01.5 | Parcours professionnel et contact | Structure, contenus à publier et modes de contact autorisés | À faire |
| 01.6 | Inventaire | Liste des projets, preuves et médias disponibles et autorisés | À faire |
| 01.7 | Validation et clôture | Cahier des charges consolidé, décisions et checkpoint | À faire |

## 3. Étape 01.1 — Parcours utilisateurs proposés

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

## 4. Critères proposés pour valider les parcours

| Critère | Vérification prévue | Exigences liées |
| --- | --- | --- |
| C01 | Depuis l'accueil, repérer le positionnement et un projet pertinent en moins de 30 secondes (objectif, à mesurer) | F01, F03 |
| C02 | Accéder au domaine jeu vidéo et au domaine web depuis l'accueil avec une action chacun | F01, F02, F03 |
| C03 | Depuis l'accueil, atteindre une étude de cas principale en deux actions au maximum ; les liens partagés y accèdent directement | F02, F04, F08 |
| C04 | Chaque fiche principale montre le statut réel, la contribution et une preuve lorsqu'elle existe ; pas de confusion entre projet et sous-projet | F04, F05, F10 |
| C05 | Depuis chaque page principale et chaque fiche, revenir à l'accueil et rejoindre le parcours/contact autorisé sans impasse | F02, F06, F07 |
| C06 | Les parcours restent utilisables au clavier et sur les tailles d'écran prévues ; pas de lien ou contenu essentiel accessible uniquement au survol | Q01, Q02 |

Les actions sont des activations de liens ou boutons, hors défilement. Les scénarios seront vérifiés sur les maquettes, puis sur l'implémentation et l'hébergement cible. Aucun test de cette future interface n'a été exécuté.

## 5. Hypothèses à valider avant l'étape 01.2

- Navigation globale proposée : Accueil, Jeu vidéo, Web, Parcours, Contact (ou regroupement Jeu vidéo et Web sous un catalogue Projets). Le choix des libellés et des pages reste à arbitrer.
- Deux accès directs aux domaines depuis l'accueil ; données de projets communes pour éviter les duplications.
- Une fiche approfondie peut être accessible directement depuis un projet mis en avant ; chaque projet phare a une adresse partageable.
- Pour chaque projet complexe, prévoir une étude de cas reliant les sous-projets, avec des liens vers les fiches techniques individuelles lorsque leur contenu le justifie.
- Accès au parcours et aux informations de contact autorisées depuis toutes les pages importantes, sans imposer de formulaire ni demander des données au visiteur en première version.

## 6. Reprise

Valider U01–U05, C01–C06 et les hypothèses de navigation principales avec le propriétaire. Construire ensuite le plan de site de l'étape 01.2, puis détailler l'accueil et les fiches. Ne pas initialiser React à ce stade.
