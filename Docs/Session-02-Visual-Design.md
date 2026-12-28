# Session 02 — Design et identité visuelle

Version : 0.1.0  
Statut : session ouverte ; plan et pistes de direction artistique proposés (02.1)  
Date : 2026-12-28  
Référence de départ : 624a9b324eb6302d21d988e6aa84dc84ff14e22f

## 1. Objectif et cadre

Développer une identité visuelle originale, professionnelle et adaptée aux deux domaines, à partir de la [vision validée](Project-Vision.md) et du [cahier des charges v1.0.0](Functional-Requirements.md). Le cahier des charges et les décisions de la [session 01](Session-01-Functional-Design.md) priment sur les hypothèses fonctionnelles historiques de la vision.

Le jeu vidéo est prioritaire, le web reste visible. La direction générale hybride tech moderne et studio créatif ainsi que la modernisation du monogramme BM sont déjà approuvées. Le design détaillé reste à valider. Le portfolio ne doit ni imiter l'identité d'un studio existant, ni devenir une interface de jeu ou un tableau de bord au détriment de la lecture.

Ne pas modifier le site, créer le socle React, publier des médias privés ou changer l'hébergement pendant cette session. Les visuels temporaires servant à explorer une composition sont identifiés comme tels ; ils ne sont pas des captures ou des preuves.

## 2. Déroulement

| Étape | Sujet | Livrable / critère de sortie | État |
| --- | --- | --- | --- |
| 02.1 | Direction artistique | Ambiance, langage visuel, hiérarchie et règles de référence approuvés | En cours — proposition ci-dessous |
| 02.2 | Monogramme BM | Variantes originales, lisibilité à petite taille et choix de direction | À faire |
| 02.3 | Palette et typographies | Couleurs sémantiques, familles, hiérarchie, contrastes et licences vérifiés | À faire |
| 02.4 | Design system | Espacements, grilles, composants, états focus/hover/actif, médias et interactions | À faire |
| 02.5 | Maquettes desktop | Accueil, catalogues, fiche fédératrice, fiche individuelle, parcours et contact ; état introuvable | À faire |
| 02.6 | Maquettes mobile | Adaptations des pages et de la navigation ; vérification aux largeurs cibles | À faire |
| 02.7 | Validation et clôture | Charte et maquettes approuvées, contrôles documentés et point de reprise pour le socle | À faire |

## 3. Étape 02.1 — Pistes de direction artistique

Trois interprétations de l'hybride déjà validé. Les codes couleurs sont des échantillons de travail, non des jetons définitifs. Les références sont des familles graphiques générales et des compositions originales, non des reproductions de sites existants.

| Piste | Ambiance et références | Traitement proposé | Risque à éviter |
| --- | --- | --- | --- |
| A — Atelier logiciel | Documentation technique contemporaine, interfaces d'outillage créatif | Graphite bleuté, cyan, typographie sans-serif nette, surfaces structurées, médias cadrés | Aspect trop proche d'un tableau de bord ou d'une documentation |
| B — Éditorial créatif | Dossiers de conception, portfolios d'art et de production numérique | Anthracite chaud, ivoire et accent cuivre, titres expressifs, grandes respirations et médias éditoriaux | Identité trop orientée art ou présentation du jeu plutôt que du développeur |
| C — Studio logiciel (recommandation) | Édition numérique et outils de création, avec une base technique claire | Bleu nuit/graphite, texte clair, cyan discret pour les actions, ambre chaud en accent secondaire, titres sobres et visuels de projets généreux | Accumulation d'accents et d'effets décoratifs ; rester lisible |

Échantillons indicatifs :
- A : fond #101820, surface #1C2934, texte #EAF2F6, accent #55D8E9.
- B : fond #201C1A, surface #302824, texte #F5EBDD, accent #DCA777.
- C : fond #111720, surface #1A2532, texte #F2F4F7, action #62D9E8, accent secondaire #DBAC70.

### Principes communs proposés

- Une identité unique pour les deux domaines ; le jeu vidéo se distingue par la hiérarchie, les médias et les contenus, non par un autre site.
- Accueil orienté profil professionnel et projet phare, espace généreux, lecture facile, visuels de projet plus importants que les décorations. Utiliser une grille cohérente de cartes ; éviter le vocabulaire graphique de RPG dans la navigation générale.
- Thème sombre unique proposé pour la première version, sans imposer un sélecteur lumineux. La décision et les contrastes réels seront confirmés en 02.3. Les accents n'ont pas vocation à coder seuls un état.
- Style original, traits fins et coins modérément arrondis, iconographie cohérente, labels explicites et typographie lisible. Les détails sont réservés aux sessions suivantes.
- Mouvement discret et optionnel (états de transition et de focus), sans animation de chargement bloquante, vidéo automatique ou effet qui gêne la lecture. Respect de la préférence de réduction de mouvement.
- Captures authentiques et schémas validés, cadrages généreux, légendes utiles. Les emplacements de composition peuvent rester neutres en attendant les médias réels. Éviter les illustrations générées qui pourraient être prises pour des réalisations ou du gameplay.

### Critères pour comparer les pistes

- Compréhension rapide du positionnement et accès visibles aux deux domaines (F01, C01, C02).
- Cohérence de l'identité entre accueil, catalogues et fiches (F03, F04).
- Hiérarchie lisible des titres, des informations techniques et des preuves ; navigation clavier et responsive (Q01, Q02).
- Médias réellement disponibles intégrables sans dépendre d'un arrière-plan spectaculaire.
- Faisabilité avec le socle validé et sans animations coûteuses ou dépendances superflues (Q03).

À valider : piste principale A/B/C (ou combinaison précisée), thème initial sombre ou autre organisation, intensité de l'expression créative, principes d'animation et de présentation des médias. Le choix du monogramme précis, de la palette et des typographies n'est pas arrêté ici.

## 4. Reprise

Valider la direction artistique de 02.1 avec le propriétaire, puis explorer le dessin original du monogramme BM (02.2). Les couleurs ci-dessus et les compositions de démonstration sont uniquement indicatives. Les contrastes, la lisibilité et les maquettes restent à tester et valider ; aucun code applicatif, média privé ou paramètre de déploiement n'est modifié.
