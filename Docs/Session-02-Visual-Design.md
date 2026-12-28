# Session 02 — Design et identité visuelle

Version : 0.1.4  
Statut : direction artistique validée (02.1) ; monogramme v0.2, déclinaisons, favicon compact et clôture de l'étape validés (02.2)  
Date : 2026-12-28  
Référence de départ : 624a9b324eb6302d21d988e6aa84dc84ff14e22f

## 1. Objectif et cadre

Développer une identité visuelle originale, professionnelle et adaptée aux deux domaines, à partir de la [vision validée](Project-Vision.md) et du [cahier des charges v1.0.0](Functional-Requirements.md). Le cahier des charges et les décisions de la [session 01](Session-01-Functional-Design.md) priment sur les hypothèses fonctionnelles historiques de la vision.

Le jeu vidéo est prioritaire, le web reste visible. La direction générale hybride tech moderne et studio créatif ainsi que la modernisation du monogramme BM sont déjà approuvées. Le design détaillé reste à valider. Le portfolio ne doit ni imiter l'identité d'un studio existant, ni devenir une interface de jeu ou un tableau de bord au détriment de la lecture.

Ne pas modifier le site, créer le socle React, publier des médias privés ou changer l'hébergement pendant cette session. Les visuels temporaires servant à explorer une composition sont identifiés comme tels ; ils ne sont pas des captures ou des preuves.

## 2. Déroulement

| Étape | Sujet | Livrable / critère de sortie | État |
| --- | --- | --- | --- |
| 02.1 | Direction artistique | Ambiance, langage visuel, hiérarchie et règles de référence approuvés | Terminée — validée par le propriétaire |
| 02.2 | Monogramme BM | Variantes originales, lisibilité à petite taille et choix de direction | Terminée — v0.2 et clôture validées par le propriétaire |
| 02.3 | Palette et typographies | Couleurs sémantiques, familles, hiérarchie, contrastes et licences vérifiés | À faire |
| 02.4 | Design system | Espacements, grilles, composants, états focus/hover/actif, médias et interactions | À faire |
| 02.5 | Maquettes desktop | Accueil, catalogues, fiche fédératrice, fiche individuelle, parcours et contact ; état introuvable | À faire |
| 02.6 | Maquettes mobile | Adaptations des pages et de la navigation ; vérification aux largeurs cibles | À faire |
| 02.7 | Validation et clôture | Charte et maquettes approuvées, contrôles documentés et point de reprise pour le socle | À faire |

## 3. Étape 02.1 — Direction artistique validée

Trois interprétations de l'hybride déjà validé. Les codes couleurs sont des échantillons de travail, non des jetons définitifs. Les références sont des familles graphiques générales et des compositions originales, non des reproductions de sites existants.

| Piste | Ambiance et références | Traitement proposé | Risque à éviter |
| --- | --- | --- | --- |
| A — Atelier logiciel | Documentation technique contemporaine, interfaces d'outillage créatif | Graphite bleuté, cyan, typographie sans-serif nette, surfaces structurées, médias cadrés | Aspect trop proche d'un tableau de bord ou d'une documentation |
| B — Éditorial créatif | Dossiers de conception, portfolios d'art et de production numérique | Anthracite chaud, ivoire et accent cuivre, titres expressifs, grandes respirations et médias éditoriaux | Identité trop orientée art ou présentation du jeu plutôt que du développeur |
| C — Studio logiciel (retenue) | Édition numérique et outils de création, avec une base technique claire | Bleu nuit/graphite, texte clair, cyan discret pour les actions, ambre chaud en accent secondaire, titres sobres et visuels de projets généreux | Accumulation d'accents et d'effets décoratifs ; rester lisible |

Échantillons indicatifs :
- A : fond #101820, surface #1C2934, texte #EAF2F6, accent #55D8E9.
- B : fond #201C1A, surface #302824, texte #F5EBDD, accent #DCA777.
- C : fond #111720, surface #1A2532, texte #F2F4F7, action #62D9E8, accent secondaire #DBAC70.

### Principes visuels retenus

- Une identité unique pour les deux domaines ; le jeu vidéo se distingue par la hiérarchie, les médias et les contenus, non par un autre site.
- Accueil orienté profil professionnel et projet phare, espace généreux, lecture facile, visuels de projet plus importants que les décorations. Utiliser une grille cohérente de cartes ; éviter le vocabulaire graphique de RPG dans la navigation générale.
- Thème sombre unique validé pour la première version, sans sélecteur lumineux. La palette définitive et les contrastes réels seront confirmés en 02.3. Les accents n'ont pas vocation à coder seuls un état.
- Style original, traits fins et coins modérément arrondis, iconographie cohérente, labels explicites et typographie lisible. Les détails sont réservés aux sessions suivantes.
- Mouvement discret et optionnel (états de transition et de focus), sans animation de chargement bloquante, vidéo automatique ou effet qui gêne la lecture. Respect de la préférence de réduction de mouvement.
- Captures authentiques et schémas validés, cadrages généreux, légendes utiles. Les emplacements de composition peuvent rester neutres en attendant les médias réels. Éviter les illustrations générées qui pourraient être prises pour des réalisations ou du gameplay.

### Critères pour comparer les pistes

- Compréhension rapide du positionnement et accès visibles aux deux domaines (F01, C01, C02).
- Cohérence de l'identité entre accueil, catalogues et fiches (F03, F04).
- Hiérarchie lisible des titres, des informations techniques et des preuves ; navigation clavier et responsive (Q01, Q02).
- Médias réellement disponibles intégrables sans dépendre d'un arrière-plan spectaculaire.
- Faisabilité avec le socle validé et sans animations coûteuses ou dépendances superflues (Q03).

Le propriétaire a validé : option C — Studio logiciel ; thème sombre uniquement ; équilibre créatif et professionnel ; animations légères et discrètes ; captures authentiques et schémas. La palette exacte, le dessin du monogramme et les typographies restent à définir et valider.

## 4. Étape 02.2 — Modernisation du monogramme BM

### Existant

Le fichier `index.html` du site actuel présente les initiales BM entourées des chevrons de code (texte littéral `<BM>`), en caractères gras cyan. Il s'agit d'une construction typographique dans un titre HTML, non d'un fichier de logo dédié. Aucun logo vectoriel dédié n'a été identifié dans l'arborescence actuelle examinée.

### Objectifs

- Garder les initiales BM comme signe personnel, avec une identité plus singulière et adaptée aux deux domaines.
- Rester reconnaissable dans la navigation, sur les maquettes, en favicon et éventuellement dans des documents professionnels.
- Préférer un signe géométrique simple, utilisable sur fond sombre et en monochrome, sans symbole de studio existant, dégradé indispensable ou détails trop fins.
- Préserver un accès à l'accueil correctement nommé et accessible ; le dessin du logotype ne remplace pas le nom accessible du lien.

### Trois directions de dessin à explorer

| Variante | Construction | Intérêt | Point à vérifier |
| --- | --- | --- | --- |
| A — Signature de code | BM lisible, chevrons stylisés et resserrés autour des initiales, géométrie et épaisseur harmonisées | Continuité directe avec l'identité actuelle | Largeur du bloc à petite taille ; ne pas se limiter à un symbole générique de code |
| B — Ligature géométrique (recommandée) | B et M dessinés ensemble, partage d'un montant vertical, B à deux contreformes et M à diagonales franches, sans chevrons externes | Signe compact, personnel et adapté à une identité de studio logiciel | Reconnaissance distincte des deux lettres malgré leur liaison |
| C — Emblème ouvert (retenue) | BM géométrique non fusionné, inscrit dans deux angles ouverts d'un cadre carré discret | Bonne modularité pour les icônes et le favicon, clin d'oeil aux interfaces de création | Éviter la surcharge du cadre et assurer la lisibilité à 16–32 px |

Les variantes sont des pistes à sélectionner puis affiner, non des logos définitifs. Une planche de concepts peut servir à la discussion ; les proportions et la construction vectorielle devront être contrôlées avant intégration. Couleurs d'essai : clair et cyan sur le fond bleu nuit de la direction C ; ambre éventuel en détail non indispensable. La palette définitive appartient à 02.3.

### Déclinaisons et contrôles proposés

- Signe principal pour l'en-tête (avec ou sans libellé de nom selon l'espace).
- Variante compacte pour favicon et petites tailles ; tester 16, 24, 32 et 48 px, en taille réelle, pas seulement sur une grande planche.
- Version monochrome claire sur fond sombre et version sombre sur fond clair pour les supports externes ; le site v1 reste sombre uniquement.
- Consolider ensuite un dessin vectoriel original et des exports adaptés ; conserver un espace de protection et une épaisseur suffisante. Les formats et dimensions exacts seront définis après choix.
- Vérifier les contreformes, alignements, lisibilité BM, contraste et absence de ressemblance volontaire à une marque existante. Aucune recherche d'antériorité juridique ou vérification à petite taille n'a été effectuée à ce stade.

Le propriétaire a choisi la variante C — Emblème ouvert, monochrome clair avec accent cyan facultatif, et l'ensemble des déclinaisons. Les chevrons sont remplacés par deux angles ouverts. Cette décision porte sur la direction, non sur un dessin final déjà validé.

### Construction vectorielle C — v0.2 validée

Dessin original construit avec des tracés géométriques déterministes, sans dépendance de police pour les initiales. Le B comporte deux contreformes et des angles coupés ; le M conserve ses deux diagonales. Le cadre ouvert est formé de deux angles opposés. Les marques principales ont un plan de construction carré de 128 unités et au moins huit unités de marge interne ; prévoir un espace libre supplémentaire autour du signe lors de sa mise en page. Les couleurs (#F2F4F7, #62D9E8, #111720) sont **provisoires** et pourront être répercutées à l'identique après validation de la palette en 02.3.

Le propriétaire a validé les déclinaisons et le favicon compact de la v0.1, et demandé de rapprocher les angles opposés des lettres verticalement, conformément à la capture de référence. La v0.2 conserve exactement les tracés BM, les positions horizontales et l'épaisseur des angles. Chaque angle est déplacé de 13 unités vers le centre vertical : le dégagement entre l'intérieur des barres horizontales et les lettres passe de 25 à 12 unités de chaque côté ; la hauteur du signe passe de 112 à 86 unités pour une largeur inchangée de 112 unités. La grille d'export reste carrée. Le propriétaire a explicitement validé cet espacement corrigé en v0.2 et la clôture de l'étape 02.2 le 2026-12-28 ; les deux sources favicon sont inchangées.

[Planche des déclinaisons](Design/Monogram/bm-preview.svg)

| Fichier de travail | Usage |
| --- | --- |
| [bm-open-light.svg](Design/Monogram/bm-open-light.svg) | Monochrome clair sur fond sombre, signe principal recommandé |
| [bm-open-accent.svg](Design/Monogram/bm-open-accent.svg) | Accent cyan sur les deux angles, usage alternatif |
| [bm-open-dark.svg](Design/Monogram/bm-open-dark.svg) | Monochrome foncé pour supports clairs externes |
| [bm-favicon.svg](Design/Monogram/bm-favicon.svg) | Favicon optimisé, grille 32 unités et fond sombre autonome |
| [bm-favicon-mono.svg](Design/Monogram/bm-favicon-mono.svg) | Favicon alternatif sans cyan |
| [bm-lockup.svg](Design/Monogram/bm-lockup.svg) | Essai de signature avec nom, texte éditable et police sans-serif provisoire |

Le favicon utilise des proportions optiquement adaptées : lettres plus grandes relativement au cadre et angles raccourcis. Le bloc avec nom reprend uniquement le nom déjà affiché dans le portfolio public, sans information supplémentaire. Le choix de la police de la signature reste en attente de 02.3.

### Contrôles effectués sur les brouillons

- Tous les SVG ont été analysés comme XML ; planche et favicon ont été rendus avec Inkscape. Le favicon accentué a été exporté aux dimensions 16, 24, 32 et 48 px ; la version monochrome à 16 px. Les dimensions ont été vérifiées. La planche a été relue visuellement.
- Observation : lettres distinctes dans les grandes tailles et silhouette compacte ; à 16 px, les contreformes et l'encadrement sont nécessairement très réduits. Le propriétaire a depuis validé le favicon compact et les déclinaisons. La correction verticale du signe principal ne touche pas aux favicon.
- Contrastes calculés à partir des couleurs provisoires : clair sur bleu nuit 16,33:1 ; cyan sur bleu nuit 10,80:1 ; clair sur surface #1A2532 14,07:1 ; cyan sur cette surface 9,31:1. Ces rapports concernent les couleurs seules, pas une validation complète d'accessibilité du site futur.
- Révision v0.2 : les sept SVG ont été analysés comme XML, la planche corrigée a été rendue à 960 px et relue visuellement. Les deux sources favicon sont conservées sans modification.
- Aucun test de rendu dans le site, sur appareil réel, de recherche d'antériorité de marque ou de validation de la typographie définitive n'a été exécuté.

Les SVG sont stockés comme **références de design à géométrie validée**, avec couleurs et typographie provisoires dans `Docs/Design/Monogram/`, non intégrés au site ni utilisés comme favicon actuel. Aucun code du site n'est modifié. La planche rasterisée de contrôle reste un aperçu de travail ; la planche SVG et les sources sont les références versionnées.

### Validation et clôture de 02.2

Le propriétaire valide la géométrie du monogramme C v0.2, y compris son espacement vertical corrigé, ainsi que la clôture de 02.2. Les déclinaisons et le favicon compact ont déjà été approuvés. Les sources SVG demeurent inchangées lors de cette clôture ; la planche conserve son libellé de proposition d'origine. Les couleurs exactes et la police du bloc avec nom restent à confirmer en 02.3. L'intégration et les tests en situation restent à réaliser.

## 5. Reprise

02.1 et 02.2 terminées et validées par le propriétaire. Reprendre en 02.3 — palette et typographies : couleurs sémantiques, familles, hiérarchie, contrastes et licences. La géométrie du monogramme C v0.2 et les déclinaisons sont acquises ; les couleurs et la typographie demeurent provisoires. Ne pas intégrer les éléments dans le site avant les validations de design et d'implémentation prévues.
