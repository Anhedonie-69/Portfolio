# Maquettes desktop — session 02.5

Version : 0.1.0  
Statut : proposition ; accueil v0.1 soumis à validation, autres pages à concevoir  
Date : 2026-12-28

Références : [design system v0.1.1](../../Design-System.md), [conception fonctionnelle 01.3](../../../Session-01-Functional-Design.md), [cahier des charges v1.0.0](../../../Functional-Requirements.md).

## Séquence proposée

| Maquette | État |
| --- | --- |
| Accueil | v0.1 à valider |
| Catalogues Jeu vidéo et Web | À concevoir — grille éditoriale commune |
| Étude fédératrice et fiche individuelle | À concevoir — structure commune et blocs adaptés |
| Parcours et Contact | À concevoir |
| État introuvable | À concevoir |

Ne pas clôturer 02.5 après validation de l'accueil seul. Réutiliser les composants de l'accueil pour les pages suivantes ; conserver les règles validées de la session 02.4.

## Accueil v0.1

- [Planche vectorielle (SVG), 1440 × 2180](accueil-desktop.svg) : référence visuelle fixe, rendue et relue avec Inkscape. Le bandeau supérieur signale la maquette ; il ne fait pas partie du futur site.
- [Maquette HTML locale](accueil-desktop.html) : document autonome, sans dépendance JavaScript ni chargement distant de polices. Ouvrir dans un navigateur depuis le clone, avec Space Grotesk et Inter installées localement si disponibles ; repli système sinon. Les liens et actions sont illustratifs, pas des routes fonctionnelles. Le HTML traduit la composition avec des dimensions adaptables ; il ne constitue pas un composant React ni une reproduction pixel à pixel de la planche fixe.

### Composition

1. En-tête : BM et signature publique, cinq destinations et repère actif.
2. Introduction en deux colonnes : titre professionnel exact à gauche, accroche technique validée à droite, deux accès aux domaines (jeu vidéo cyan primaire, web secondaire mais immédiatement visible).
3. Projet phare dès la première partie de la page : titre éditorial ambre, carte fédératrice sur toute la largeur, texte et action à gauche, emplacement média 16:9 plus large à droite.
4. Deux cartes sélectionnées (prototype et application RPG web, choix de composition provisoire) : deux colonnes de 612 px sur la grille à 1440 px, jeu vidéo d'abord. La synthèse fédératrice et la carte du prototype donnent la priorité au jeu vidéo ; le web reste visible dans les accès et la sélection. Les autres réalisations sont à présenter dans leurs catalogues. Les intitulés, états, technologies, descriptions, contributions et preuves exacts restent à vérifier et autoriser ; ne pas inventer de technologie ou de statut. Les champs non renseignés ne sont pas publiables en l'état.
5. Profil et compétences en deux colonnes : courte synthèse et lien vers Parcours, groupes de compétences avec liens contextuels, sans pourcentage fictif. Qualification précise, texte et dates à vérifier avant diffusion.
6. Invitation Contact puis pied de page, sans formulaire, coordonnées personnelles ni CV public.

Confidentialité : le fichier du dépôt public utilise les désignations fonctionnelles génériques pour les réalisations non publiques, comme l'inventaire 01.6. Aucun média utilisateur ni extrait de projet n'est intégré. Les rectangles de média pointillés sont des emplacements neutres explicitement libellés, non des preuves. En production, les remplacer uniquement par des médias authentiques vérifiés et autorisés ou supprimer les cadres sans média et conserver la présentation textuelle. Le bandeau et les libellés de travail seront retirés avant toute publication. La maquette ne constitue pas une autorisation de diffusion.

### Contrôles effectués et limites

- Cohérence documentaire : ordre des zones conforme à 01.3 ; intitulé et accroche conformes, accès des deux domaines visibles, projet fédérateur prioritaire, cartes en deux colonnes, compétences reliées aux réalisations, contact et navigation globale représentés.
- Dimensions de la planche : 1440 × 2180, largeur utile 1248 et cartes 612 avec gouttière 24 ; XML analysé, rendu raster à 1440 px avec Inkscape et revue visuelle de la planche. Space Grotesk et Inter présentes dans l'environnement de travail en versions locales ; graisses exactes WOFF2 et rendu final à vérifier.
- Tentative de contrôle de l'HTML dans Chromium/Playwright bloquée par l'absence de l'exécutable Chromium dans l'environnement. Aucun résultat de rendu navigateur, navigation, focus, responsive, zoom, performance ou conformité WCAG n'est revendiqué à partir de cette maquette. La planche SVG n'est pas une capture de navigateur. Tests à reprendre en 02.6 et à l'intégration. Aucun changement de code applicatif, ni de configuration Pages.

### Validation demandée

Valider ou retoucher (1) la composition de l'introduction et des accès, (2) la mise en avant du projet fédérateur, (3) le nombre/choix provisoire des cartes sélectionnées, (4) le bloc profil/compétences et le contact. Puis concevoir les catalogues, sans rouvrir les fondations sauf décision motivée.
