# Maquettes desktop — session 02.5

Version : 0.1.3  
Statut : accueil desktop v0.1 validé au niveau conception (02.5.1) ; catalogues desktop v0.1 validés au niveau conception (02.5.2) ; autres maquettes à concevoir  
Date : 2026-12-28

Références : [design system v0.1.1](../../Design-System.md), [conception fonctionnelle 01.3](../../../Session-01-Functional-Design.md), [cahier des charges v1.0.0](../../../Functional-Requirements.md).

## Séquence de conception

| Maquette | État |
| --- | --- |
| 02.5.1 — Accueil | v0.1 validée |
| 02.5.2 — Catalogues Jeu vidéo et Web | v0.1 validées — grille éditoriale commune |
| 02.5.3 — Étude fédératrice et fiche individuelle | Prochaine étape — structure commune et blocs adaptés |
| Parcours et Contact | À concevoir |
| État introuvable | À concevoir |

Ne pas clôturer 02.5 après validation de l'accueil seul. Réutiliser les composants de l'accueil pour les pages suivantes ; conserver les règles validées de la session 02.4.

## Accueil v0.1 — composition validée

- [Planche vectorielle (SVG), 1440 × 2180](accueil-desktop.svg) : référence visuelle fixe, rendue et relue avec Inkscape. Le bandeau supérieur signale la maquette ; il ne fait pas partie du futur site.
- [Maquette HTML locale](accueil-desktop.html) : document autonome, sans dépendance JavaScript ni chargement distant de polices. Ouvrir dans un navigateur depuis le clone, avec Space Grotesk et Inter installées localement si disponibles ; repli système sinon. Les liens et actions sont illustratifs, pas des routes fonctionnelles. Le HTML traduit la composition avec des dimensions adaptables ; il ne constitue pas un composant React ni une reproduction pixel à pixel de la planche fixe.

### Composition

1. En-tête : BM et signature publique, cinq destinations et repère actif.
2. Introduction en deux colonnes : titre professionnel exact à gauche, accroche technique validée à droite, deux accès aux domaines (jeu vidéo cyan primaire, web secondaire mais immédiatement visible).
3. Projet phare dès la première partie de la page : titre éditorial ambre, carte fédératrice sur toute la largeur, texte et action à gauche, emplacement média 16:9 plus large à droite.
4. Deux cartes sélectionnées (prototype et application RPG web, sélection de composition validée) : deux colonnes de 612 px sur la grille à 1440 px, jeu vidéo d'abord. La synthèse fédératrice et la carte du prototype donnent la priorité au jeu vidéo ; le web reste visible dans les accès et la sélection. Les autres réalisations sont à présenter dans leurs catalogues. Les intitulés, états, technologies, descriptions, contributions et preuves exacts restent à vérifier et autoriser ; ne pas inventer de technologie ou de statut. Les champs non renseignés ne sont pas publiables en l'état.
5. Profil et compétences en deux colonnes : courte synthèse et lien vers Parcours, groupes de compétences avec liens contextuels, sans pourcentage fictif. Qualification précise, texte et dates à vérifier avant diffusion.
6. Invitation Contact puis pied de page, sans formulaire, coordonnées personnelles ni CV public.

Confidentialité : le fichier du dépôt public utilise les désignations fonctionnelles génériques pour les réalisations non publiques, comme l'inventaire 01.6. Aucun média utilisateur ni extrait de projet n'est intégré. Les rectangles de média pointillés sont des emplacements neutres explicitement libellés, non des preuves. En production, les remplacer uniquement par des médias authentiques vérifiés et autorisés ou supprimer les cadres sans média et conserver la présentation textuelle. Le bandeau et les libellés de travail seront retirés avant toute publication. La maquette ne constitue pas une autorisation de diffusion.

### Contrôles effectués et limites

- Cohérence documentaire : ordre des zones conforme à 01.3 ; intitulé et accroche conformes, accès des deux domaines visibles, projet fédérateur prioritaire, cartes en deux colonnes, compétences reliées aux réalisations, contact et navigation globale représentés.
- Dimensions de la planche : 1440 × 2180, largeur utile 1248 et cartes 612 avec gouttière 24 ; XML analysé, rendu raster à 1440 px avec Inkscape et revue visuelle de la planche. Space Grotesk et Inter présentes dans l'environnement de travail en versions locales ; graisses exactes WOFF2 et rendu final à vérifier.
- Tentative de contrôle de l'HTML dans Chromium/Playwright bloquée par l'absence de l'exécutable Chromium dans l'environnement. Aucun résultat de rendu navigateur, navigation, focus, responsive, zoom, performance ou conformité WCAG n'est revendiqué à partir de cette maquette. La planche SVG n'est pas une capture de navigateur. Tests à reprendre en 02.6 et à l'intégration. Aucun changement de code applicatif, ni de configuration Pages.

### Validation des choix (2026-12-28)

Le propriétaire a validé les quatre choix de la session 02.5.1 :

1. Introduction et accès aux deux domaines.
2. Mise en avant du projet RPG fédérateur comme projet phare.
3. Deux projets sélectionnés, dans la composition illustrée (prototype de jeu puis application RPG web).
4. Profil, compétences et contact.

La composition de l'accueil v0.1 est donc validée comme référence pour les autres pages. Les sources SVG et HTML restent inchangées ; les statuts, textes exacts, détails techniques, preuves et médias doivent être vérifiés et autorisés avant diffusion. La validation de la composition n'est pas une validation des contrôles navigateur ou de publication. Prochaine étape : 02.5.2 — deux catalogues à partir de la grille éditoriale et des cartes approuvées, sans rouvrir les fondations sauf décision motivée.


## Catalogues desktop v0.1 — 02.5.2, composition validée

| Catalogue | Planche 1440 × 2240 | Maquette HTML locale |
| --- | --- | --- |
| Jeu vidéo | [SVG](catalogue-jeu-video-desktop.svg) | [HTML](catalogue-jeu-video-desktop.html) |
| Web | [SVG](catalogue-web-desktop.svg) | [HTML](catalogue-web-desktop.html) |

Reprise de l'accueil approuvé : signature, en-tête et repère de page courante, introduction en deux colonnes, en-tête éditorial ambre, grande carte phare, cartes standard en grille éditoriale 2 colonnes de 612 px (gouttière 24 px), fond/surfaces, typographies, navigation de pied de page. Chaque carte conserve un accès illustratif à sa fiche ; pas de bouton de démonstration externe, filtre, tri dynamique ni carrousel. Les planches sont des références visuelles fixes, les HTML autonomes une traduction de la composition ; aucun code React, routage ou CSS du site actuel n'est modifié.

### Jeu vidéo — ordre validé

1. Projet RPG fédérateur, à la une, accès à l'étude de cas.
2. Prototype de jeu.
3. Outil de conception de données.
4. Travaux de conception technique.
5. Application RPG web (carte transversale, libellé Web).

La quatrième carte individuelle transversale est validée pour rendre visible le lien entre le projet jeu vidéo et le développement web, et équilibrer la grille 2 × 2. La première version n'ajoute pas une nouvelle réalisation : l'application est la même que celle du catalogue Web, avec une seule fiche et une seule source de données à l'implémentation. L'alternative sans carte transversale n'est pas retenue. Les noms privés restent désignés par leur rôle dans le dépôt public.

### Web — ordre validé

1. Application RPG web, mise en avant dans une carte large, accès à sa fiche unique.
2. Alpine.
3. Cagnotte.
4. Météo.
5. Drum-Pad.

La disposition met les deux compléments prioritaires Alpine et Cagnotte sur la première rangée, puis Météo et Drum-Pad. Les noms, descriptions sommaires et technologies de ces quatre réalisations proviennent de l'inventaire public existant (assets/projects.js, relu sur la branche au commit de départ). Leurs technologies sont reprises comme données déclarées à revérifier, sans nouvelle allégation de contribution, fonctionnement, état ou preuve. Aucun lien externe n'est ajouté. Le nombre de fiches prévues reste neuf selon l'inventaire 01.6, dont une réalisation transversale non dupliquée.

### Contrôles et limites

- Cohérence de composition vérifiée par revue documentaire conformément à 01.4, F02–F05 et 02.4 : premier projet en vedette, cartes communes, ordre manuel, nature et état distincts, technologie lorsqu'elle est renseignée, accès illustratif à la fiche.
- Les deux SVG ont été analysés comme XML, rendus à 1440 × 2240 px avec Inkscape et relus visuellement. Les deux HTML ont été analysés avec un parseur HTML ; l'exécutable Chromium reste indisponible dans l'environnement, donc aucun test de rendu navigateur, navigation, focus, responsive ou accessibilité n'est revendiqué. Les polices locales présentes sont utilisées pour la planche, les fichiers WOFF2 définitifs restent à sélectionner et contrôler.
- Aucun média de projet, source privée, lien non vérifié ou contenu de preuve n'a été publié. Les rectangles pointillés sont des emplacements de composition explicitement signalés, à remplacer uniquement avec des médias authentiques autorisés ou à supprimer en production. Les états à confirmer ne sont pas publiables en l'état. Les noms exacts non publics ne sont pas inscrits dans les sources du dépôt.
- La validation de 02.5.2 porte sur la composition, pas sur les performances, le fonctionnement des liens, les contenus exacts/technologies ou le build.

### Validation des choix (2026-12-28)

Le propriétaire a validé les cinq choix de la session 02.5.2 :

1. Structure commune : introduction, projet mis en avant, grille de cartes et navigation.
2. Jeu vidéo : projet fédérateur phare et ordre des réalisations proposé.
3. Application RPG web transversale : présente dans les deux catalogues avec une seule fiche et une seule source de données à l'implémentation.
4. Web : application RPG web principale, ordre Alpine puis Cagnotte, Météo puis Drum-Pad.
5. Cartes communes : état et nature distincts, technologies à vérifier, médias autorisés ou présentation textuelle.

Les deux compositions v0.1 sont validées ; les fichiers SVG et HTML restent inchangés. Cette validation ne vaut pas autorisation de diffusion des contenus exacts ni contrôle de rendu navigateur. Prochaine étape : 02.5.3 — étude fédératrice et fiche individuelle. Les autres maquettes desktop restent à concevoir.
