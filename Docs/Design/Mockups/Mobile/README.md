# Maquettes mobiles — session 02.6

Version : 0.1.0  
Date : 2026-12-29  
Statut : orientations 02.6.1 validées ; composants v0.1 réalisés, validation finale attendue.

Références : [maquettes desktop validées](../Desktop/README.md), [design system v0.1.1](../../Design-System.md), [session 02](../../../Session-02-Visual-Design.md).

## Déroulement

| Étape | Livraison | État |
| --- | --- | --- |
| 02.6.1 | Fondations et composants communs | v0.1 réalisée, à valider |
| 02.6.2 | Accueil | À faire |
| 02.6.3 | Catalogues Jeu vidéo et Web | À faire |
| 02.6.4 | Étude fédératrice et fiche individuelle | À faire |
| 02.6.5 | Parcours et Contact | À faire |
| 02.6.6 | Page introuvable | À faire |
| 02.6.7 | Contrôles et clôture des maquettes mobiles | À faire |

## 02.6.1 — Composants communs v0.1

- [Planche vectorielle SVG](composants-mobile.svg) : six spécimens à 360 px, feuille de présentation 792 × 1130 px. États fermé et ouvert du même en-tête, actions empilées, carte projet, sommaire de fiche et pied de page. Les libellés de planche ne sont pas des éléments du site.
- [Prototype HTML autonome](composants-mobile.html) : ouvrir localement dans un navigateur. Les deux états du menu se testent au même endroit ; les liens sont des ancres de démonstration locales, pas les routes du portfolio. La carte sans média est aussi illustrée. Aucun chargement réseau, aucune dépendance ou police embarquée. Les polices locales Space Grotesk et Inter sont utilisées si disponibles, sinon repli système. Le HTML ne constitue ni une implémentation React ni une équivalence pixel à pixel de la planche fixe.

### Orientations validées par le propriétaire

1. Découpage 02.6 en sept sous-étapes.
2. Largeur de référence 360 px, marges de 16 px, largeur utile 328 px ; contrôles complémentaires à 320, 390 et 768 px (et transition desktop à 1024 / référence 1440 lorsque pertinente).
3. En-tête statique mobile/tablette (hauteur indicative 64 px), menu vertical déplié dans le flux, pas d'overlay ni menu sticky. Bouton « Menu » / « Fermer », état aria-expanded, Entrée/Espace natifs, Échap referme et restitue le focus ; sélection ferme puis amène à la cible. État courant exact uniquement. Le menu horizontal sticky reprend à 1024 px.
4. Cartes empilées en mobile, deux colonnes en tablette. Un primaire dominant et actions empilées pleine largeur lorsque utile ; médias au-dessus du texte, ratio 16:9 par défaut. Sans média autorisé, carte textuelle ; aucun faux média en production. Nature, état, preuves et technologies ne sont pas confondus.
5. Sommaire de fiche inséré dans le flux avant le contenu détaillé, liens visibles, sans sticky mobile.
6. Pied de page compact : signature existante, liens en deux colonnes lorsque la largeur le permet, sans coordonnées ni CV non autorisé.
7. Hiérarchie mobile : H1 34, H2 26, H3 21 px, texte 16, introduction 17, métadonnées 14 et actions 15–16 px ; sections espacées de 48 px, cartes rembourrées de 16 px, espacements internes selon échelle validée, cibles isolées d'au moins 44 px. Palette et tracés BM v0.2 inchangés.

### Vérifications réellement effectuées

- SVG analysé comme XML, rendu Inkscape à 792 × 1130 px, relu visuellement puis ajusté pour réserver suffisamment de hauteur au lien de fiche.
- HTML analysé : identifiants uniques, ancres locales résolues, bouton et attributs de navigation, landmarks et titre principal présents. Code JavaScript analysé avec Node. Vérification isolée dans un DOM simulé : ouverture/fermeture, libellé et attributs, Échap/retour du focus, sélection/focus de la cible, basculement de largeur. Ce contrôle ne teste ni le DOM réel, ni les événements clavier natifs, ni les dimensions calculées par un navigateur.
- Largeurs calculées selon le design system : 320 → 288 px, 360 → 328 px, 390 → 358 px, 768 → 720 px (deux cartes 348 px), 1440 → 1248 px (deux cartes 612 px).
- Chromium système : exécutable manquant ; Chromium Playwright : binaire absent. Rendu HTML, absence effective de débordement (320/360/390/768/1024/1440), zoom, clavier, focus visible, contrastes en situation et comportement tactile restent à vérifier sur navigateur, puis à l'intégration. Aucune certification d'accessibilité.

Les exemples sont explicitement illustratifs, pas des preuves réelles ni des données métier validées. Aucun nom de projet non public, source privée, image de jeu, coordonnées supplémentaires ou contenu confidentiel n'est ajouté. Aucune modification du site ni de GitHub Pages.

### Validation finale attendue

Valider la composition et les états de l'en-tête, les actions empilées, la carte, le sommaire et le pied de page, ou demander des modifications. Après accord, 02.6.2 — accueil mobile. La validation graphique ne vaut pas validation de rendu navigateur ni d'accessibilité de la future interface.
