# Session 01 — Conception fonctionnelle

Version : 0.1.1  
Statut : parcours et principes de navigation validés (01.1) ; arborescence proposée (01.2)  
Date : 2026-12-28  
Référence de départ : 6e1a44c612f67275fcc334086d9162f52610de81

## 1. Objectif et limites

Traduire la vision approuvée en parcours, arborescence, contenus et critères d'acceptation. Le jeu vidéo est le domaine prioritaire, le développement web reste visible et directement accessible. Le site demeure un portfolio unique.

Aucun choix de routage, d'architecture React, de palette ou de maquette définitive n'est arrêté ici. Aucun code applicatif n'est modifié. Les projets et documents individuels ne seront publiés qu'après validation de leur contenu et des droits de diffusion.

## 2. Déroulement proposé

| Étape | Sujet | Livrable / critère de sortie | État |
| --- | --- | --- | --- |
| 01.1 | Parcours utilisateurs | Publics, besoins, scénarios prioritaires et critères de réussite définis | Terminée — parcours et principes validés par le propriétaire |
| 01.2 | Arborescence et navigation | Plan de site, navigation globale et accès directs approuvés | En cours — proposition ci-dessous |
| 01.3 | Accueil | Hiérarchie des sections, accroche et appels à l'action | À faire |
| 01.4 | Catalogue et fiches | Modèle des cartes et fiches, états et liens | À faire |
| 01.5 | Parcours professionnel et contact | Structure, contenus à publier et modes de contact autorisés | À faire |
| 01.6 | Inventaire | Liste des projets, preuves et médias disponibles et autorisés | À faire |
| 01.7 | Validation et clôture | Cahier des charges consolidé, décisions et checkpoint | À faire |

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

C01–C06 restent les objectifs de vérification des parcours ; les critères d'acceptation détaillés seront consolidés en 01.7. Les choix précis de structure, de routage et de contenu ne sont pas encore validés.

## 6. Étape 01.2 — Proposition d'arborescence et de navigation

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
- Navigation globale proposée : Accueil, Jeu vidéo, Web, Parcours, Contact ; mêmes destinations sur les pages principales et fiches. Le monogramme peut également ramener à l'accueil.
- Sur mobile, une navigation compacte accessible au clavier expose les mêmes destinations. La présentation exacte sera définie en session 02.
- Navigation contextuelle sur les fiches : retour au domaine pertinent et liens vers le projet fédérateur ou les réalisations liées, lorsque cela a du sens.
- Prévoir un état de page introuvable utile et un retour à l'accueil ; les accès directs et rechargements doivent fonctionner sur GitHub Pages. La solution technique reste à valider.
- Les informations de contact et documents ne seront affichés que s'ils sont approuvés ; aucun formulaire n'est requis en première version.

| Destination | Rôle proposé |
| --- | --- |
| Accueil | Présentation du profil et accès direct aux domaines et au projet phare |
| Jeu vidéo | Catalogue prioritaire des réalisations jeu vidéo |
| Web | Catalogue des réalisations web |
| Étude de cas fédératrice | Synthèse du projet majeur, contribution et liens vers ses réalisations |
| Fiche individuelle | Détails d'une réalisation, état réel et preuves autorisées |
| Parcours | Formation, compétences et expérience |
| Contact | Moyens de contact et documents approuvés |

À valider : (1) cinq destinations principales, (2) fiches uniques accessibles depuis plusieurs catalogues, (3) accès direct au projet fédérateur depuis l'accueil et liens contextuels, (4) page de contact dédiée ou section intégrée au parcours. Aucun nom de route ni mécanisme technique n'est arrêté ici.

## 7. Reprise

01.1 validée. Confirmer l'arborescence proposée de 01.2 avant de détailler l'accueil (01.3) et les fiches (01.4). Les projets, preuves et contenus précis feront l'objet d'une validation de diffusion. Ne pas initialiser React à ce stade.
