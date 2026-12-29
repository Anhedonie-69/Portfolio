# Session 02 — Design et identité visuelle

Version : 0.1.35  
Statut : session 02 clôturée au niveau conception ; étapes 02.1–02.7, huit compositions desktop, huit compositions mobiles, composants communs et Design-Handoff validés par le propriétaire  
Date : 2026-12-29  
Référence de départ : 624a9b324eb6302d21d988e6aa84dc84ff14e22f

## 1. Objectif et cadre

Développer une identité visuelle originale, professionnelle et adaptée aux deux domaines, à partir de la [vision validée](Project-Vision.md) et du [cahier des charges v1.0.0](Functional-Requirements.md). Le cahier des charges et les décisions de la [session 01](Session-01-Functional-Design.md) priment sur les hypothèses fonctionnelles historiques de la vision.

Le jeu vidéo est prioritaire, le web reste visible. La direction générale hybride tech moderne et studio créatif ainsi que la modernisation du monogramme BM sont déjà approuvées. Le design détaillé est validé au niveau conception. Le portfolio ne doit ni imiter l'identité d'un studio existant, ni devenir une interface de jeu ou un tableau de bord au détriment de la lecture.

Ne pas modifier le site, créer le socle React, publier des médias privés ou changer l'hébergement pendant cette session. Les visuels temporaires servant à explorer une composition sont identifiés comme tels ; ils ne sont pas des captures ou des preuves.

## 2. Déroulement

| Étape | Sujet | Livrable / critère de sortie | État |
| --- | --- | --- | --- |
| 02.1 | Direction artistique | Ambiance, langage visuel, hiérarchie et règles de référence approuvés | Terminée — validée par le propriétaire |
| 02.2 | Monogramme BM | Variantes originales, lisibilité à petite taille et choix de direction | Terminée — v0.2 et clôture validées par le propriétaire |
| 02.3 | Palette et typographies | Couleurs sémantiques, familles, hiérarchie, contrastes et licences vérifiés | Terminée — choix de conception validés par le propriétaire ; intégration à faire |
| 02.4 | Design system | Espacements, grilles, composants, états focus/hover/actif, médias et interactions | Terminée — choix de conception validés par le propriétaire |
| 02.5 | Maquettes desktop | Accueil, catalogues, fiche fédératrice, fiche individuelle, parcours et contact ; état introuvable | Terminée au niveau conception — huit compositions v0.1 validées |
| 02.6 | Maquettes mobile | Adaptations des pages et de la navigation ; vérification aux largeurs cibles | Terminée au niveau conception — clôture validée par le propriétaire ; contrôles complémentaires reportés à l’intégration |
| 02.7 | Validation et clôture | Charte et maquettes approuvées, contrôles documentés et point de reprise pour le socle | Terminée — Design-Handoff v0.1.1 et clôture validés |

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

Le propriétaire a validé : option C — Studio logiciel ; thème sombre uniquement ; équilibre créatif et professionnel ; animations légères et discrètes ; captures authentiques et schémas. La géométrie du monogramme est validée en 02.2 ; la palette exacte et les typographies ont été validées en 02.3.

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

Dessin original construit avec des tracés géométriques déterministes, sans dépendance de police pour les initiales. Le B comporte deux contreformes et des angles coupés ; le M conserve ses deux diagonales. Le cadre ouvert est formé de deux angles opposés. Les marques principales ont un plan de construction carré de 128 unités et au moins huit unités de marge interne ; prévoir un espace libre supplémentaire autour du signe lors de sa mise en page. Les couleurs (#F2F4F7, #62D9E8, #111720) ont été conservées et validées en 02.3 ; les tracés et couleurs des signes n'ont donc pas à être modifiés.

Le propriétaire a validé les déclinaisons et le favicon compact de la v0.1, et demandé de rapprocher les angles opposés des lettres verticalement, conformément à la capture de référence. La v0.2 conserve exactement les tracés BM, les positions horizontales et l'épaisseur des angles. Chaque angle est déplacé de 13 unités vers le centre vertical : le dégagement entre l'intérieur des barres horizontales et les lettres passe de 25 à 12 unités de chaque côté ; la hauteur du signe passe de 112 à 86 unités pour une largeur inchangée de 112 unités. La grille d'export reste carrée. Le propriétaire a explicitement validé cet espacement corrigé en v0.2 et la clôture de l'étape 02.2 le 2026-12-28 ; les deux sources favicon sont inchangées.

[Planche des déclinaisons](Design/Monogram/bm-preview.svg)

| Fichier de travail | Usage |
| --- | --- |
| [bm-open-light.svg](Design/Monogram/bm-open-light.svg) | Monochrome clair sur fond sombre, signe principal recommandé |
| [bm-open-accent.svg](Design/Monogram/bm-open-accent.svg) | Accent cyan sur les deux angles, usage alternatif |
| [bm-open-dark.svg](Design/Monogram/bm-open-dark.svg) | Monochrome foncé pour supports clairs externes |
| [bm-favicon.svg](Design/Monogram/bm-favicon.svg) | Favicon optimisé, grille 32 unités et fond sombre autonome |
| [bm-favicon-mono.svg](Design/Monogram/bm-favicon-mono.svg) | Favicon alternatif sans cyan |
| [bm-lockup.svg](Design/Monogram/bm-lockup.svg) | Signature avec nom, texte éditable, Space Grotesk avec repli sans-serif (rendu final à vérifier) |

Le favicon utilise des proportions optiquement adaptées : lettres plus grandes relativement au cadre et angles raccourcis. Le bloc avec nom reprend uniquement le nom déjà affiché dans le portfolio public, sans information supplémentaire. La famille Space Grotesk a été validée en 02.3 pour la signature ; le rendu effectif et l'ajustement du bloc avec nom restent à contrôler après installation de la police.

### Contrôles effectués sur les brouillons

- Tous les SVG ont été analysés comme XML ; planche et favicon ont été rendus avec Inkscape. Le favicon accentué a été exporté aux dimensions 16, 24, 32 et 48 px ; la version monochrome à 16 px. Les dimensions ont été vérifiées. La planche a été relue visuellement.
- Observation : lettres distinctes dans les grandes tailles et silhouette compacte ; à 16 px, les contreformes et l'encadrement sont nécessairement très réduits. Le propriétaire a depuis validé le favicon compact et les déclinaisons. La correction verticale du signe principal ne touche pas aux favicon.
- Contrastes calculés à partir des couleurs provisoires : clair sur bleu nuit 16,33:1 ; cyan sur bleu nuit 10,80:1 ; clair sur surface #1A2532 14,07:1 ; cyan sur cette surface 9,31:1. Ces rapports concernent les couleurs seules, pas une validation complète d'accessibilité du site futur.
- Révision v0.2 : les sept SVG ont été analysés comme XML, la planche corrigée a été rendue à 960 px et relue visuellement. Les deux sources favicon sont conservées sans modification.
- Aucun test de rendu dans le site, sur appareil réel, de recherche d'antériorité de marque ou de validation de la typographie définitive n'a été exécuté.

Les SVG sont stockés comme **références de design à géométrie validée**, avec couleurs validées et famille de signature choisie (rendu effectif à vérifier) dans `Docs/Design/Monogram/`, non intégrés au site ni utilisés comme favicon actuel. Aucun code du site n'est modifié. La planche rasterisée de contrôle reste un aperçu de travail ; la planche SVG et les sources sont les références versionnées.

### Validation et clôture de 02.2

Le propriétaire valide la géométrie du monogramme C v0.2, y compris son espacement vertical corrigé, ainsi que la clôture de 02.2. Les déclinaisons et le favicon compact ont déjà été approuvés. Les sources SVG demeurent inchangées lors de cette clôture ; la planche conserve son libellé de proposition d'origine. Les couleurs exactes et la famille du bloc avec nom ont depuis été confirmées en 02.3. L'intégration et les tests en situation restent à réaliser.

## 5. Étape 02.3 — Palette et typographies (choix v0.1 validés)

### Palette — continuité Studio logiciel

Conserver le socle de la direction C et les trois couleurs déjà utilisées dans les SVG du monogramme. Une seule identité pour les projets jeu vidéo et web ; la différence vient de leur hiérarchie et de leurs médias. Les couleurs ci-dessous sont des jetons de conception validés, non encore intégrés à Tailwind.

| Jeton | Couleur | Rôle |
| --- | --- | --- |
| background | #111720 | Fond général bleu nuit |
| surface | #1A2532 | Cartes, sections et navigation selon les maquettes |
| surface-raised | #223142 | Zones mises en relief, survol de surface selon contexte |
| text | #F2F4F7 | Titres et texte principal |
| text-muted | #B5BFCE | Descriptions, légendes, métadonnées lisibles |
| accent | #62D9E8 | Liens, actions principales, repères actifs, accent facultatif du logo |
| accent-hover | #8BE7F1 | Survol des liens et actions accentuées |
| editorial-accent | #DBAC70 | Détails éditoriaux ponctuels (facultatif, pas de code par domaine) |
| border-subtle | #39495A | Séparateurs décoratifs uniquement |
| border-control | #74889E | Contours nécessaires pour identifier un contrôle |
| success | #82D6A6 | Retour positif et états à signification explicite |
| warning | #F2C879 | Avertissement |
| error | #FF9BA5 | Erreur |
| info | #A8C7FA | Information |

Actions pleines cyan : texte #111720, non blanc ; liens cyan sur surface sombre, soulignement dans les paragraphes. Focus visible cyan sur les surfaces sombres ; sur un contrôle cyan, prévoir un contour sombre séparé du fond sombre par un anneau cyan (à valider en 02.4). Ne pas utiliser la couleur seule pour indiquer un état, une preuve ou la nature d'un projet ; associer libellés, forme et/ou icône. Ne pas traiter un prototype comme un avertissement par défaut. Les contours subtils et différences entre surfaces ne suffisent pas à identifier un contrôle. Les jetons d'état désignent des retours d'interface ; leur usage dans les fiches sera défini en 02.4. L'ambre éditorial est distinct de l'avertissement par son contexte et son libellé, non par la couleur seule.

Traitement retenu par le propriétaire : option B — palette complète avec cyan principal et ambre éditorial ponctuel. La variante sans ambre n'est pas retenue. Le cyan n'est pas destiné à colorer toutes les zones de l'interface.

### Contrastes calculés

Calcul par luminance relative sRGB et rapport (Lclaire + 0,05) / (Lsombre + 0,05), sans arrondir pour la décision de conformité ; valeurs affichées à deux décimales. Référence WCAG 2.2 AA : 4,5:1 pour texte ordinaire, 3:1 pour grand texte, 3:1 pour informations visuelles non textuelles nécessaires aux contrôles et états.

| Couleur | Fond | Surface | Surface relevée |
| --- | ---: | ---: | ---: |
| text (#F2F4F7) | 16.33 | 14.07 | 12.02 |
| muted (#B5BFCE) | 9.69 | 8.35 | 7.13 |
| accent (#62D9E8) | 10.80 | 9.31 | 7.95 |
| hover (#8BE7F1) | 12.68 | 10.92 | 9.33 |
| warm (#DBAC70) | 8.69 | 7.49 | 6.40 |
| border (#39495A) | 1.95 | 1.68 | 1.43 |
| control (#74889E) | 4.93 | 4.25 | 3.63 |
| success (#82D6A6) | 10.38 | 8.95 | 7.64 |
| warning (#F2C879) | 11.41 | 9.83 | 8.39 |
| error (#FF9BA5) | 8.98 | 7.74 | 6.61 |
| info (#A8C7FA) | 10.46 | 9.02 | 7.70 |

Texte sombre sur cyan : 10,80:1 ; sur cyan de survol : 12,68:1. Texte clair sur cyan : 1,51:1, à proscrire. Le contour décoratif ne satisfait pas le seuil non textuel et reste strictement décoratif ; le contour fonctionnel proposé dépasse 3:1 sur chacune des surfaces testées. Ces calculs ne constituent pas une certification d'accessibilité du site : les combinaisons définitives, états, focus, superpositions, textes sur images, zoom et mobile seront contrôlés après conception et intégration. Les textes sur médias sont à placer sur fond opaque ou séparés de l'image plutôt que de supposer un contraste suffisant.

Références : [W3C — contraste minimum (1.4.3)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum) ; [W3C — contraste non textuel (1.4.11)](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast).

### Typographies — trois options

| Option | Titres et signature | Lecture, navigation, interface | Intention |
| --- | --- | --- | --- |
| A — Studio logiciel (retenue) | Space Grotesk, 600–700 | Inter, 400–600 | Géométrie technique des titres en écho au BM, lecture neutre des études de cas |
| B — Atelier technique | IBM Plex Sans, 600–700 | IBM Plex Sans, 400–600 | Une famille cohérente au caractère technique et humaniste |
| C — Sobriété fonctionnelle | Inter, 600–700 | Inter, 400–600 | Neutralité maximale, un seul système de police |

Code et identifiants techniques : pile monospace système (ui-monospace, SFMono-Regular, Consolas, monospace), réservée au code, pas aux métadonnées systématiquement. La famille de titres Space Grotesk s'applique au libellé du nom de la signature BM, sans retoucher les tracés du monogramme ni le favicon.

Les sources des trois familles indiquent une licence SIL Open Font License 1.1 ; les familles candidates couvrent le latin étendu ou proposent une couverture multilingue. Liens vers les sources et spécimens officiels : [Space Grotesk](https://github.com/floriankarsten/space-grotesk/blob/master/README.md), [Inter](https://rsms.me/inter/), [IBM Plex](https://www.ibm.com/design/language/typography/typeface/) et [licence IBM Plex Sans](https://github.com/IBM/plex/blob/master/packages/plex-sans/LICENSE.txt). Avant intégration, choisir les versions exactes, vérifier les fichiers de licence et les glyphes français/anglais (é, è, ê, ç, œ, É, Œ, guillemets, apostrophe), conserver les notices, privilégier les WOFF2 locaux et les graisses nécessaires, avec polices de repli système et font-display: swap. Aucun fichier de police n'a été installé dans le projet à ce stade ; les spécimens des éditeurs servent à comparer les dessins. L'impact réseau, les changements de mise en page et le rendu effectif seront à mesurer.

### Hiérarchie de texte validée

Taille en px à racine 16 px (équivalents rem à utiliser en implémentation) ; adaptation fluide ou paliers à fixer en 02.4 et maquettes. Les titres gardent un ordre sémantique H1/H2/H3 indépendant du style.

| Rôle | Bureau | Mobile | Graisse | Interligne |
| --- | --- | --- | --- | --- |
| H1 — titre de page / accroche | 48 px | 34 px | 700 | 1,15 |
| H2 — section | 32 px | 26 px | 600 | 1,25 |
| H3 — titre de fiche/carte | 24 px | 21 px | 600 | 1,3 |
| Texte courant | 16 px | 16 px | 400 | 1,65 |
| Introduction | 18 px | 17 px | 400 | 1,6 |
| Navigation, boutons | 15–16 px | 15–16 px | 600 | 1,4 |
| Métadonnées, légendes | 14 px | 14 px | 400–500 | 1,5 |

Limiter les longues lignes à environ 65–75 caractères, ne pas forcer les majuscules ni justifier les paragraphes. Taille et poids ne remplacent pas les états visibles et la structure. Les visuels authentiques restent prioritaires ; aucun exemple de capture de gameplay n'est inventé.

### Validation des choix (2026-12-28)

1. Palette Studio logiciel : option B — cyan principal et ambre éditorial ponctuel, jetons et rôles validés.
2. Typographies : Space Grotesk pour les titres et la signature, Inter pour la lecture et les interfaces ; pile monospace système pour le code.
3. Hiérarchie typographique validée, à éprouver dans les maquettes.
4. Hébergement local des polices validé, notices de licence incluses, fichiers exacts et contrôles à l'intégration.

Les quatre choix de conception sont validés par le propriétaire ; 02.3 est terminée au niveau conception. Les couleurs du monogramme sont déjà celles de la palette validée. Les sources SVG de la signature et de la planche indiquent désormais Space Grotesk avec repli sans-serif pour le nom ; aucun fichier de police n'est embarqué et aucun changement des tracés ou du favicon n'est effectué. Les deux SVG modifiés ont été contrôlés comme XML, rendus avec Inkscape et relus visuellement avec une version de Space Grotesk présente dans l'environnement de travail. La correspondance exacte de graisse et le rendu final avec les fichiers WOFF2 sélectionnés restent à vérifier après installation dans le projet. La planche indique désormais le statut validé de la géométrie. 02.4 traitera le design system, les grilles, composants et états. Aucun code applicatif ni configuration de déploiement n'est modifié.

## 6. Étape 02.4 — Design system

La [spécification Design system v0.1.1](Design/Design-System.md) est validée au niveau conception par le propriétaire : fondations (échelle d'espacement, dimensions, rayons, contours), grille éditoriale option A (2 cartes bureau/tablette, 1 mobile), en-tête sticky bureau et statique mobile/tablette, composants communs et cartes standard/phare, distinction nature/état/preuve, états d'interaction, médias et mouvement. Elle reprend la charte validée sans modification ; aucune maquette finale ni implémentation. Les contrôles de rendu et d'accessibilité restent à réaliser.

## 7. Étape 02.5 — Maquettes desktop

Voir [les maquettes desktop et le suivi](Design/Mockups/Desktop/README.md). Accueil v0.1 validé au niveau conception à 1440 px : [planche SVG](Design/Mockups/Desktop/accueil-desktop.svg) et [maquette HTML](Design/Mockups/Desktop/accueil-desktop.html). La planche a été rendue et relue visuellement ; rendu HTML navigateur non testé (exécutable indisponible). Désignations génériques et cadres de média neutres ; aucun contenu exact privé ni preuve fictive. Le propriétaire a validé l'introduction et les deux accès, la mise en avant du projet fédérateur, la sélection de deux réalisations, le profil/compétences et le contact (02.5.1). Les sources de la maquette restent inchangées ; la validation porte sur la composition, non les contenus exacts ou l'intégration. 02.5.2 : catalogues Jeu vidéo et Web v0.1 validés au niveau conception ; deux planches 1440 × 2240 rendues et relues, HTML autonomes analysés sans test de rendu navigateur. Projet fédérateur et application RPG web respectivement en vedette ; carte web transversale validée dans les deux domaines avec fiche unique ; structure commune, ordre des projets dans les deux catalogues et présentation des cartes validés par le propriétaire. Les sources SVG et HTML restent inchangées. Voir le [suivi des maquettes](Design/Mockups/Desktop/README.md) pour les décisions et limites.

02.5.3 : [étude fédératrice et fiche individuelle v0.1 validées](Design/Mockups/Desktop/README.md#0253--étude-de-cas-fédératrice-et-fiche-individuelle-v01). Deux planches et HTML autonomes ; étude d’ensemble avec quatre réalisations liées, fiche type illustrée par le prototype et sommaire latéral. SVG rendus et relus ; HTML analysés, sans rendu navigateur testé. Contenus exacts et preuves à vérifier/autoriser. Les cinq choix sont explicitement validés par le propriétaire : composition de l'étude fédératrice, structure commune des fiches, sommaire latéral desktop, présentation des systèmes et choix techniques, preuves, limites et navigation contextuelle. Les sources SVG et HTML restent inchangées ; contrôles à l'intégration.

02.5.4 : [Parcours et Contact v0.1](Design/Mockups/Desktop/README.md#0254--parcours-et-contact-v01). Cinq orientations préliminaires validées : composition Parcours, quatre groupes de compétences liés aux réalisations, chronologie verticale, Contact épuré, navigation contextuelle. Deux planches et HTML autonomes produits ; SVG rendus et relus, HTML analysés mais non testés dans un navigateur. Contenus exacts et canaux à vérifier/autoriser, CV privé et absence de formulaire maintenus. Les deux compositions sont validées sans modification par le propriétaire.

## 8. Clôture desktop et reprise historique

02.1 à 02.4 terminées au niveau conception. 02.5 terminée au niveau conception : 02.5.1 — accueil desktop v0.1 validé. 02.5.2 terminée au niveau conception : catalogues Jeu vidéo et Web v0.1 validés. 02.5.3 terminée au niveau conception — étude fédératrice et fiche individuelle type v0.1 validées ; 02.5.4 terminée au niveau conception — Parcours et Contact v0.1 validés sans modification ; reprendre par 02.6 — maquettes mobile. Soumettre les maquettes à validation ; médias temporaires neutres uniquement lorsque les contenus autorisés manquent. Les choix chromatiques et typographiques validés constituent le socle. Le monogramme C v0.2 et ses déclinaisons restent acquis ; la signature indique la famille retenue mais son rendu avec la police réelle reste à vérifier. Le site reste inchangé. Ne pas intégrer les éléments dans le site avant les validations de design et d'implémentation prévues.


02.5.5 : cinq orientations préliminaires validées (composition centrée, code 404 typographique, message neutre, retour accueil prioritaire, accès aux deux catalogues). Maquette v0.1 SVG 1440 × 900 et HTML autonome ; conteneur 720 px, navigation commune sans état actif. Liens illustratifs. Revue statique des sources uniquement ; rendu SVG et navigateur, focus et routage non testés. Composition validée sans modification par le propriétaire.


**Clôture 02.5 —** 02.5.5 : maquette 404 desktop v0.1 validée sans modification. Les huit compositions desktop sont approuvées. Prochaine étape : 02.6 — maquettes mobile. Les sources SVG/HTML restent inchangées ; rendu 404, tests navigateur, accessibilité et routage restent à vérifier. Aucun changement applicatif ni publication.

## 9. Étape 02.6 — Maquettes mobiles

02.6.1 : les sept orientations préliminaires sont validées par le propriétaire ; composants communs v0.1 (planche SVG et prototype HTML autonome) validés sans modification : en-tête, actions, carte, sommaire, pied de page et cohérence générale. Référence 360 px, contrôles complémentaires 320/390/768 px ; navigation statique dans le flux, cartes en colonne, sommaire intégré, pied de page compact, échelle et marges validées. SVG rendu et relu ; HTML et JS analysés, ancres locales contrôlées et logique du menu vérifiée sur DOM simulé. Rendu HTML et interactions navigateur non contrôlés par l'assistant (Chromium indisponible). Essai local du prototype HTML rapporté concluant par le propriétaire ; navigateur, dimensions et couverture exacte des essais non précisés. Les contrôles exhaustifs multi-largeurs, clavier, focus, contraste et accessibilité restent à effectuer. Aucun code du site modifié. Voir les [Maquettes mobiles](Design/Mockups/Mobile/README.md) pour les sept sous-étapes, les valeurs détaillées et les sources. Prochaine étape : 02.6.2 — accueil mobile. La session 02.6 reste ouverte ; les vérifications responsive et accessibilité sont à poursuivre.

02.6.2 : les six orientations préliminaires sont validées par le propriétaire ; accueil mobile v0.1 validé sans modification sur les six points de composition. Introduction et deux actions empilées, projet phare avec média supérieur, deux cartes en colonne (prototype puis application RPG web), profil et trois groupes de compétences liés, contact et pied de page, rythme vertical de 48 px. Planche SVG 360 × 3566 rendue et relue ; HTML autonome à ancres illustratives, en-tête, pied de page et script du menu réutilisés à l’identique. Structure, ancres et logique isolée vérifiées ; aucun rendu navigateur effectué (Chromium indisponible). Désignations génériques et médias neutres, aucun contenu privé ni changement du site. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.3 — catalogues.

02.6.3 : les six orientations préliminaires sont validées par le propriétaire ; deux catalogues mobiles v0.1 validés sans modification sur les six points de composition. Introduction et projet phare, quatre cartes complémentaires dans l’ordre desktop approuvé, grille 1 colonne mobile / 2 tablette, application RPG web transversale sans nouvelle fiche, navigation et rythme communs. SVG 360 × 3189 (Jeu vidéo) et 360 × 3040 (Web) rendus et relus ; deux HTML autonomes avec navigation locale inter-maquettes et ancres de fiche illustratives. Structure, ordre, liens locaux et logique isolée du menu vérifiés ; rendu navigateur non effectué (Chromium indisponible). Désignations génériques, médias neutres, technologies déclarées à revérifier ; aucun changement du site. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.4.

02.6.4 : les six orientations préliminaires sont validées par le propriétaire ; étude fédératrice et fiche individuelle mobiles v0.1 validées sans modification sur les six points de composition. Introduction puis média, vision et quatre cartes textuelles ; fiche type prototype, métadonnées et sommaire dans le flux, schéma conceptuel vertical, systèmes, décisions, preuves et perspectives. SVG 360 × 3553 et 360 × 3731 rendus et relus ; deux HTML autonomes avec sommaire à ancres et navigation locale. Structure, ancres, liens locaux et logique isolée du menu vérifiés ; rendu navigateur non effectué (Chromium indisponible). Désignations génériques, médias neutres, aucun contenu privé ni changement du site. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.5.

02.6.5 : Les six orientations préliminaires sont validées par le propriétaire ; pages Parcours et Contact mobiles v0.1 validées sans modification sur les six points de composition. Parcours : introduction et qualification, quatre groupes de compétences liés aux réalisations en une colonne, chronologie verticale de trois catégories illustratives, accès aux catalogues et au contact. Contact : trois canaux indicatifs sans liens externes ni formulaire, accès au parcours et aux catalogues. SVG 360 × 3040 et 360 × 1146 rendus et relus ; deux HTML autonomes avec navigation locale, structure, ancres et logique isolée du menu vérifiées. Rendu navigateur non effectué (Chromium indisponible). Informations et dates à confirmer, CV réservé aux candidatures ; aucun nouveau contenu privé ni changement du site. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.6.

02.6.6 : Les six orientations préliminaires sont validées par le propriétaire ; page introuvable mobile v0.1 validée sans modification sur les six points de composition. Panneau centré avec angles cyan, code 404 à 96 px à 360 px, titre 34 px et message neutre, retour à l’accueil pleine largeur, deux liens secondaires empilés, en-tête et pied de page communs sans état de page active. SVG 360 × 891 rendu et relu ; HTML autonome, liens locaux, structure et logique isolée du menu vérifiés. Rendu navigateur non effectué (Chromium indisponible). Aucun changement de site, routage ou déploiement. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.7.

02.6.7 : Les six axes de contrôle et la méthode analyse statique + essais locaux guidés sont validés par le propriétaire. Audit transversal des huit compositions mobiles et du prototype commun : neuf HTML et neuf SVG analysés, neuf SVG rendus à leurs dimensions, 169 liens locaux résolus (77 ancres internes, 73 liens de fichiers seuls, 19 liens de fichiers avec fragment), neuf scripts identiques vérifiés et testés sur DOM simulé ; palette, monogramme, titres, menus et contrastes nominaux cohérents. Comparaison des huit HTML desktop concernant les titres et l’ordre des catalogues. Écarts et limites documentés ; aucun défaut bloquant constaté dans le périmètre statique, aucune maquette modifiée. Chromium indisponible : contrôles navigateur, matrice des largeurs, clavier réel, tactile, zoom, focus visible et débordements non exécutés. Essais locaux guidés reçus ensuite (voir résultats rapportés ci-dessous), bilan et clôture validés par le propriétaire. Voir [rapport de contrôle](Design/Mockups/Mobile/Validation-Report.md). Clôture explicite reçue ; prochaine étape : 02.7.

02.6.7 — Retour des essais locaux : Le propriétaire rapporte sept cas d’essai local L01–L07 réussis sous Firefox, sans remarque ni anomalie, aux dimensions déclarées 320 × 480, 834 × 1210, 393 × 851 et 360 × 768 px (largeur × hauteur). Résultats agrégés par cas, sans ventilation par fichier et dimension ; version de Firefox, système, zoom exact, dispositif tactile et tests de lecteur d’écran/réduction du mouvement non précisés. Les largeurs 320 et 360 sont celles de la matrice, 393 et 834 sont des dimensions complémentaires ; 390, 768, 1024 et 1440 de largeur ne sont pas explicitement rapportées. Aucun nouvel essai navigateur indépendant par l’assistant. Aucun écart nouveau signalé ; conservation des sources v0.1, report des contrôles complémentaires à l’intégration et maintien des points A01–A05 validés par le propriétaire. Voir [rapport v0.1.1](Design/Mockups/Mobile/Validation-Report.md).

**Clôture 02.6 —** Le propriétaire valide explicitement les six points : bilan des contrôles statiques, résultats des sept cas d’essai locaux rapportés réussis sous Firefox, conservation sans modification des maquettes et composants v0.1, report des contrôles complémentaires à l’intégration, maintien des points de vigilance A01–A05 et clôture de la session 02.6. La session 02.6 est close au niveau conception ; les limitations du rapport restent applicables. Aucune couverture exhaustive, certification d’accessibilité ni recette du futur site n’est revendiquée. Les vérifications non documentées (largeurs exactes restantes, transition desktop, zoom/focus détaillés, tactile, technologies d’assistance et contrastes réels) sont reportées à l’intégration et à la recette. Les huit compositions desktop, huit compositions mobiles, composants communs et leurs sources sont préservés. Aucun changement de site, routage ou déploiement. Prochaine étape : 02.7 — validation et clôture de la conception visuelle. Voir [rapport v0.1.2](Design/Mockups/Mobile/Validation-Report.md).

## 10. Étape 02.7 — Transmission et validation générale

Les six orientations préliminaires 02.7 sont validées par le propriétaire : consolidation de l’identité et conservation du design system, des seize compositions et composants v0.1 sans modification ; création du document de transmission ; maintien des points A01–A05 et report des contrôles complémentaires ; préparation de la session 03. Le Design-Handoff v0.1.0 rassemble les références, jetons, conventions, inventaire, exigences d’intégration, résultats et limites, et décisions techniques ouvertes. Les 41 fichiers de référence (sept SVG de monogramme, 32 SVG/HTML des seize compositions et deux sources de composants mobiles) ont été vérifiés présents au commit de référence, sans modification ni nouveau test de rendu. Aucun code applicatif, dépendance, route, paramètre de déploiement ou contenu privé ajouté. Validation finale du document et clôture de la session 02 reçues le 2026-12-29 (voir décision de clôture ci-dessous).

Voir [Design-Handoff.md](Design/Design-Handoff.md). Les documents de conception et les sources SVG/HTML sont inchangés ; le rapport de contrôle v0.1.2 reste la référence pour les résultats et limites. La validation explicite du propriétaire est reçue ; 02 est clôturée, 03 reste à ouvrir afin de déterminer le socle détaillé avant d’initialiser l’application.

**Validation finale 02.7 et clôture de la session 02 — 2026-12-29 :** Le propriétaire valide explicitement les six points : synthèse de l’identité visuelle et références graphiques ; conservation du design system et des seize compositions ; document Design-Handoff.md ; transfert des points de vigilance A01–A05 et des contrôles complémentaires ; point de reprise et décisions ouvertes pour la session 03 ; clôture générale de la session 02. Aucune remarque ni modification demandée. La session 02 est officiellement clôturée au niveau conception. Le Design-Handoff v0.1.1 consigne cette validation ; ses prescriptions techniques et visuelles sont inchangées. Les seize compositions, composants communs et autres sources graphiques restent inchangés. Aucun nouveau contrôle de rendu ou essai navigateur, build, code applicatif, dépendance, route ni paramètre de déploiement n’est ajouté. Les limites du rapport de contrôle v0.1.2 et les points A01–A05 restent applicables à l’intégration. Prochaine session : 03 — socle et implémentation ; ouverture et décisions structurantes à valider avant initialisation.
