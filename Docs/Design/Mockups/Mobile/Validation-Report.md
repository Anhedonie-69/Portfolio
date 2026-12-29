# Rapport de contrôle — Maquettes mobiles (02.6.7)

Version : 0.1.2  
Date : 2026-12-29  
Statut : bilan validé par le propriétaire ; sept cas locaux rapportés réussis sous Firefox ; session 02.6 clôturée au niveau conception  
Référence examinée : `5b48f34d8d7768606cb77737d3fa206aea8b5ae2` — `feature/portfolio-redesign`

Références : [suivi des maquettes mobiles](README.md), [design system](../../Design-System.md), [maquettes desktop](../Desktop/README.md), [cahier des charges](../../../Functional-Requirements.md) (F02, Q01, Q02, C06).

## 1. Périmètre et méthode approuvés

Les six choix préliminaires sont validés : huit compositions mobiles et composants communs ; cohérence visuelle ; matrice à six largeurs ; navigation, interaction et accessibilité ; classement des anomalies ; rapport distinguant les contrôles exécutés et non exécutés. Méthode retenue : analyse statique et essais locaux guidés.

L'audit porte sur les neuf prototypes HTML et leurs neuf planches SVG v0.1. Les huit HTML desktop préalablement approuvés servent de référence pour la structure des contenus, pas de recette exhaustive desktop. Le propriétaire a approuvé les compositions, non un rendu ou un comportement réel vérifié à toutes les tailles. Aucun fichier de maquette n'est modifié.

Les résultats portent exclusivement sur la version de référence. « Réussi (statique) » ne signifie pas « réussi en navigateur ». Les cas planifiés mais non réalisés demeurent « non testé ». Les résultats rapportés par le propriétaire figurent en section 7 ; ils ne sont pas des mesures indépendantes exécutées par l’assistant et n’établissent pas une couverture exhaustive.

## 2. Contrôles réellement effectués

Environnement d'analyse : sources GitHub lues à la référence indiquée, copies de travail, analyse XML/HTML avec lxml, CSS par inspection des déclarations et comparaison, Node.js (syntaxe et simulation DOM), rendus SVG avec Inkscape. Les polices Inter et Space Grotesk sont disponibles localement pour le rendu vectoriel. Aucune mesure de DOM réel ni audit automatisé WCAG en navigateur.

| Réf. | Contrôle | Méthode et résultat | État |
| --- | --- | --- | --- |
| S01 | Inventaire | 9 HTML + 9 SVG présents ; huit pages et une planche de composants | Réussi (statique) |
| S02 | SVG | 9 XML analysés ; rôle image, titre, description, dimensions et viewBox présents ; 9 rendus PNG ouverts/vérifiés | Réussi (statique) |
| S03 | Cohérence graphique | Relecture transversale des rendus : palette sombre, structuration, en-têtes, pieds de page, actions cyan, médias neutralisés ; planche commune relue. Aucun défaut graphique bloquant identifié lors de cette revue, qui ne constitue pas un contrôle pixel à pixel | Réussi (revue visuelle des SVG fixes) |
| S04 | Palette, polices, identité | Déclarations des dix couleurs identiques dans les neuf HTML ; familles Space Grotesk/Inter et repli système ; tracés et remplissages des 18 monogrammes header/footer identiques entre HTML | Réussi (statique) |
| S05 | Hiérarchie et structure | 1 H1, 1 header, 1 main, 1 footer, navigation nommée, lang=fr, viewport mobile, IDs uniques et références ARIA résolues dans chacun ; titres de sections et ordre de contenus desktop comparés, deux H2 additionnels utiles pour informations/sommaire de la fiche mobile | Réussi (statique) |
| S06 | Navigation | 169 occurrences de liens analysées et résolues vers fichiers/identifiants locaux présents ; 5 libellés de menu identiques, état courant conforme au contexte de démonstration ; 404 et fiches sans état courant trompeur | Réussi (résolution statique) |
| S07 | Menu | 9 scripts identiques, syntaxe Node valide ; simulation du menu : ouverture, fermeture, libellé/aria-expanded, Escape et restitution du focus, focus lors d'un clic d'ancre, changement du breakpoint et déplacement du focus | Réussi (DOM simulé) |
| S08 | Responsive | Règles CSS de conteneur 16/24/32 px, grille 1 → 2 colonnes, palier 768 px, menu horizontal sticky à 1024 px, max 1248 px ; largeurs calculées ci-dessous | Réussi (déclarations et calcul) |
| S09 | Accessibilité nominale | Lien d'évitement vers main focalisable, 77 occurrences d'ancres internes à cibles focalisables, contour focus et réduction du mouvement déclarés ; SVG de diagramme nommé, icônes décoratives masquées ; contrastes calculés ci-dessous | Réussi (analyse ciblée, pas de conformité globale) |
| S10 | Dépendances et confidentialité | Aucun chargement distant de script, feuille de style, image ou iframe constaté, aucun média réel ajouté. Contact indicatif non interactif, CV non public | Réussi (statique) |
| B01 | Rendu HTML et interactions réelles par l’assistant | Playwright Chromium : binaire absent ; tentative via Chromium système : lanceur présent mais binaire absent. Aucun navigateur opérationnel pour ces prototypes locaux dans l'environnement de travail. | Non testé par l’assistant ; résultats locaux Firefox en section 7 |

### Inventaire détaillé

| Prototype HTML / SVG (même nom de base) | Dimensions SVG | Liens | Ancres internes | Fichiers seuls | Fichiers + fragment |
| --- | --- | ---: | ---: | ---: | ---: |
| composants-mobile | 792 × 1130 (spécimens 360 px) | 21 | 21 | 0 | 0 |
| accueil-mobile | 360 × 3566 | 22 | 22 | 0 | 0 |
| catalogue-jeu-video-mobile | 360 × 3189 | 17 | 8 | 5 | 4 |
| catalogue-web-mobile | 360 × 3040 | 17 | 8 | 5 | 4 |
| etude-federatrice-mobile | 360 × 3553 | 20 | 5 | 11 | 4 |
| fiche-individuelle-mobile | 360 × 3731 | 22 | 6 | 12 | 4 |
| parcours-mobile | 360 × 3040 | 19 | 3 | 13 | 3 |
| contact-mobile | 360 × 1146 | 16 | 3 | 13 | 0 |
| 404-mobile | 360 × 891 | 15 | 1 | 14 | 0 |
| **Total** | **9 rendus** | **169** | **77** | **73** | **19** |

Les deux catalogues conservent exactement l'ordre des cinq cartes desktop, dont l'application RPG web présente dans les deux domaines ; le routage définitif devra utiliser une fiche unique. Les huit SVG de pages ont une largeur fixe de 360 px ; leur rendu n'établit rien aux autres dimensions.

## 3. Contrastes nominaux recalculés

Rapport de luminance relative sRGB (couleurs opaques), arrondi à deux décimales. Seuils de référence de la charte : 4,5:1 pour texte ordinaire ; 3:1 pour éléments non textuels fonctionnels selon leur usage. Voir les références W3C déjà consignées dans la session 02.3. Les valeurs sont des calculs de palette, sans mesure du rendu, des états superposés ou des médias finaux.

| Couleur / fond | Fond #111720 | Surface #1A2532 | Surface élevée #223142 |
| --- | ---: | ---: | ---: |
| Texte #F2F4F7 | 16,33:1 | 14,07:1 | 12,02:1 |
| Secondaire #B5BFCE | 9,69:1 | 8,35:1 | 7,13:1 |
| Cyan #62D9E8 | 10,80:1 | 9,31:1 | 7,95:1 |
| Ambre #DBAC70 | 8,69:1 | 7,49:1 | 6,40:1 |
| Contour fonctionnel #74889E | 4,93:1 | 4,25:1 | 3,63:1 |
| Contour décoratif #39495A | 1,95:1 | 1,68:1 | 1,43:1 |

Texte sombre sur bouton cyan : 10,80:1 ; sur cyan de survol #8BE7F1 : 12,68:1. Texte clair sur cyan : 1,51:1, à proscrire. Le contour décoratif est réservé à la séparation visuelle non essentielle et ne satisfait pas le seuil fonctionnel. Le focus cyan nécessite la vérification réelle de son contraste, de son dégagement, de l'écrêtage et de l'obstruction par le header sticky.

## 4. Matrice responsive de référence et couverture

| Largeur de fenêtre | Marge par côté (nominale) | Conteneur calculé | Grille catalogues | Header |
| ---: | ---: | ---: | --- | --- |
| 320 | 16 | 288 | 1 colonne | Statique + menu |
| 360 | 16 | 328 | 1 colonne | Statique + menu |
| 390 | 16 | 358 | 1 colonne | Statique + menu |
| 768 | 24 | 720 | 2 × 348 | Statique + menu |
| 1024 | 32 | 960 | 2 × 468 | Sticky horizontal |
| 1440 | 96 (max 1248) | 1248 | 2 × 612 | Sticky horizontal |

Calcul à partir des CSS, sans mesure de scrollbar, zoom, police rendue ni overflow réel. La grille ne concerne que les catalogues ; fiches/sections suivent leurs compositions spécifiques.

Matrice de planification des essais locaux : les 22 cellules prioritaires P couvrent les neuf prototypes à 360 px et des cas ciblés aux autres largeurs. Le total théorique est 54 combinaisons (9 × 6). Après retour du propriétaire, quatre dimensions sont déclarées globalement (voir section 7), sans association explicite entre chaque fichier et chaque dimension. La matrice demeure donc non renseignée cellule par cellule ; elle ne doit pas être interprétée comme une matrice de résultats ni comme 54 essais exécutés.

| Prototype | 320 | 360 | 390 | 768 | 1024 | 1440 |
| --- | --- | --- | --- | --- | --- | --- |
| Composants | P | P | — | — | P | — |
| Accueil | — | P | — | — | — | P |
| Catalogue Jeu vidéo | — | P | — | P | — | — |
| Catalogue Web | — | P | P | — | — | — |
| Étude fédératrice | — | P | — | — | — | — |
| Fiche individuelle | P | P | — | P | P | — |
| Parcours | — | P | — | P | — | — |
| Contact | P | P | P | — | — | — |
| 404 | P | P | — | — | — | P |

P = priorité ; — = complément. Aucune cellule individuelle n'est déclarée réussie faute de ventilation. Le retour agrégé des sept cas est consigné séparément.

## 5. Écarts constatés et points à traiter

| ID | Priorité | Observation | Proposition / échéance | État |
| --- | --- | --- | --- | --- |
| A01 | Importante pour le parcours réel | L'accueil et les premières maquettes emploient des ancres illustratives ; plusieurs menus renvoient à une section de l'accueil au lieu des pages Parcours/Contact créées plus tard. Liens résolus mais pas un parcours inter-pages homogène. | Préserver les sources v0.1 ; unifier les routes et destinations via les composants communs durant la session 03. Ne pas présenter ces ancres comme navigation finale. | Limite connue à traiter |
| A02 | Mineure (amélioration d'usage) | Plusieurs liens « Voir la fiche » sont identiques dans accueil, catalogues, étude et spécimen. Le contexte de carte les distingue visuellement mais une liste de liens isolée pourrait être ambiguë. | Associer un nom accessible contextualisé au projet à l'intégration, sans modifier inutilement le libellé visuel. | À prévoir ; comportement lecteur d'écran non testé |
| A03 | Importante pour fidélité finale | Les prototypes utilisent les familles locales si installées, sinon repli système ; pas de `@font-face` embarqué. | Héberger les véritables fichiers de police autorisés dans le futur site et vérifier repli, licences et métriques. | Limite volontaire des prototypes |
| A04 | Importante pour le contrôle | Chromium indisponible : absence de vérification navigateur indépendante par l’assistant. | Sept cas locaux Firefox rapportés réussis ; compléter les dimensions exactes non rapportées et les contrôles détaillés lors de l’intégration et de la recette du site intégré, conformément à la validation finale. | Partiellement documenté par le retour local ; couverture exhaustive non établie |
| A05 | Importante pour diffusion | Emplacements neutres de médias, désignations/qualifications et canaux de contact indicatifs ; le CV n'est pas public. | Remplacer uniquement avec les contenus et preuves vérifiés et autorisés lors de l'intégration ; ne pas inventer de preuves ni données. | Limite volontaire |

Aucun défaut bloquant constaté **dans le périmètre exécuté**. Le maintien des points A01–A05 et le report des contrôles complémentaires à l’intégration ont été validés par le propriétaire ; aucune correction des maquettes validées n'est effectuée ici.

## 6. Protocole d'essais locaux guidés

1. Dans GitHub Desktop, sélectionner `feature/portfolio-redesign`, Fetch origin puis Pull origin. Ouvrir `Docs/Design/Mockups/Mobile` dans le clone local. Garder les fichiers dans le même dossier.
2. Ouvrir un fichier HTML directement dans un navigateur local (Chrome/Edge ou équivalent), sans serveur ni build. Indiquer navigateur, zoom et système ; ne pas transmettre de données personnelles ou contenus privés.
3. Pour les largeurs : ouvrir les outils de développement (F12), activer la barre d'appareils (Ctrl+Maj+M sous Chrome/Edge), mode Responsive, régler la largeur en pixels. À chaque cellule P, vérifier à zoom normal que le texte et les actions restent visibles, que le panneau de navigation est adapté et qu'aucun défilement horizontal global inattendu n'apparaît. Indiquer les cellules réellement vérifiées.
4. Si anomalie : relever le nom du fichier, la largeur, l'action, le résultat observé et attendu. Capture facultative, sans contenu personnel.

| Cas prioritaire | Fichier / configuration | Manipulation | Résultat attendu | Résultat local |
| --- | --- | --- | --- | --- |
| L01 — Menu | composants-mobile.html, 320/360/1024 px | Tab jusqu'au lien d'évitement et menu ; Entrée/Espace pour ouvrir ; Tab dans le menu ; Escape ; sélectionner une ancre. Redimensionner de mobile à desktop puis inversement. | Menu dans le flux sans recouvrir, focus visible, retour bouton lors d'Escape, fermeture et cible atteinte, bascule correctement ; cinq destinations au palier desktop | Réussi (rapporté par le propriétaire ; couverture détaillée non précisée) |
| L02 — Accueil | accueil-mobile.html, 360/1440 px | Lire la page entière, utiliser les deux actions, le projet phare et le footer. | Actions visibles, ancre illustrative locale atteinte, aucun chevauchement ni débordement | Réussi (rapporté par le propriétaire ; couverture détaillée non précisée) |
| L03 — Catalogues | catalogue-jeu-video-mobile.html à 360/768 px ; catalogue-web-mobile.html à 360/390 px | Parcourir les cinq cartes, boutons et étiquettes ; navigation entre catalogues. | Une colonne mobile, deux selon le palier tablette prévu ; ordre préservé, médias et libellés non rognés, liens locaux atteints | Réussi (rapporté par le propriétaire ; couverture détaillée non précisée) |
| L04 — Étude et fiche | etude-federatrice-mobile.html à 360 px ; fiche-individuelle-mobile.html à 320/360/768/1024 px | Passer de l'étude au prototype, cliquer les cinq lignes du sommaire, Tab et retour ; inspecter schéma et preuve. | Liens directs lorsqu'illustrés, sections atteintes, focus non masqué, sommaire dans le flux sous 1024 puis latéral, schéma sans débordement | Réussi (rapporté par le propriétaire ; couverture détaillée non précisée) |
| L05 — Parcours et contact | parcours-mobile.html à 360/768 px ; contact-mobile.html à 320/360/390 px | Lire chronologie et compétences, activer les liens contextuels, revenir à l'accueil. | Contenu lisible, liens locaux, canaux Contact indicatifs non cliquables (comportement attendu), pas de formulaire | Réussi (rapporté par le propriétaire ; couverture détaillée non précisée) |
| L06 — 404 | 404-mobile.html à 320/360/1440 px | Lire message, activer retour accueil puis liens secondaires ; vérifier menu sans page active. | Panneau sans hauteur fixe imposée, actions visibles, destinations correctes, pas de redirection automatique | Réussi (rapporté par le propriétaire ; couverture détaillée non précisée) |
| L07 — Zoom et tactile | composants et fiche, largeur 360 px ; zoom navigateur normal puis 200 % hors émulation si nécessaire. Sur appareil tactile si disponible | Augmenter zoom, naviguer au clavier, toucher boutons et liens ; si possible activer préférence réduction du mouvement. | Contenus et cibles restent accessibles ; aucun focus obstrué, aucun déplacement/animation essentiel ; noter le dispositif et les limites de l'essai | Réussi (rapporté par le propriétaire ; couverture détaillée non précisée) |

Ne pas cocher « réussi » pour un comportement non exécuté (notamment lecteur d'écran, tactile réel, zoom ou réduction du mouvement). Les ancres illustratives peuvent renvoyer dans le même document ; A01 explique cette limite connue.

### Modèle de retour

- Navigateur / système : …
- Zoom normal : … ; essai zoom 200 % : réussi / échec / non testé.
- Largeurs réellement contrôlées par fichier : …
- Cas L01–L07 : réussi / échec / non testé (détails en cas d’essai partiel).
- Anomalies : fichier, largeur, action, résultat attendu/observé.
- Tactile réel / lecteur d'écran / réduction du mouvement : résultats ou non testés.

## 7. Résultats des essais locaux rapportés

Retour explicite du propriétaire : navigateur Firefox ; aucune remarque.

| Dimensions déclarées (largeur × hauteur, px) | Lecture vis-à-vis de la matrice |
| --- | --- |
| 320 × 480 | Largeur de référence 320 |
| 834 × 1210 | Largeur tablette complémentaire, différente de 768 |
| 393 × 851 | Largeur mobile complémentaire, proche mais différente de 390 |
| 360 × 768 | Largeur de référence 360 (768 est la hauteur) |

| Cas | Résultat rapporté |
| --- | --- |
| L01 — Menu mobile et clavier | Réussi |
| L02 — Accueil | Réussi |
| L03 — Catalogues et grille | Réussi |
| L04 — Étude fédératrice, fiche et sommaire | Réussi |
| L05 — Parcours et Contact | Réussi |
| L06 — Page 404 | Réussi |
| L07 — Zoom, focus et tactile | Réussi |

Bilan : 7/7 cas déclarés réussis, aucune anomalie signalée. Les dimensions sont rapportées globalement, sans ventilation par fichier, cas ni manipulation ; la version du navigateur, le système, le niveau de zoom, le type d’essai tactile et les contrôles spécifiques de lecteur d’écran/réduction du mouvement ne sont pas précisés. Les largeurs exactes 390, 768, 1024 et 1440 px, dont les paliers desktop, ne sont pas explicitement rapportées ; ne pas assimiler 360 × 768 à un essai à 768 px de largeur. Le résultat L07 est enregistré comme déclaré, sans attribuer de réussite séparée à un sous-test non décrit. Aucun nouvel essai navigateur indépendant par l’assistant. Aucun changement des maquettes.

## 8. Clôture et reprise

Audit statique terminé et résultats locaux reçus. Aucun nouvel écart signalé ; aucun défaut bloquant constaté dans le périmètre statique.

### Validation finale du propriétaire

- Bilan des contrôles statiques : validé.
- Résultats des essais locaux sous Firefox : validés tels que rapportés.
- Conservation des maquettes et composants v0.1 : validée sans modification.
- Report des contrôles complémentaires à l’intégration : validé.
- Maintien des points de vigilance A01–A05 : validé.
- Clôture de la session 02.6 : validée.

Le propriétaire valide explicitement les six points : bilan des contrôles statiques, résultats des sept cas d’essai locaux rapportés réussis sous Firefox, conservation sans modification des maquettes et composants v0.1, report des contrôles complémentaires à l’intégration, maintien des points de vigilance A01–A05 et clôture de la session 02.6. La session 02.6 est close au niveau conception ; les limitations du rapport restent applicables. Aucune couverture exhaustive, certification d’accessibilité ni recette du futur site n’est revendiquée. Les vérifications non documentées (largeurs exactes restantes, transition desktop, zoom/focus détaillés, tactile, technologies d’assistance et contrastes réels) sont reportées à l’intégration et à la recette. Les huit compositions desktop, huit compositions mobiles, composants communs et leurs sources sont préservés. Aucun changement de site, routage ou déploiement. Prochaine étape : 02.7 — validation et clôture de la conception visuelle.

La clôture de 02.6 ne constitue ni une recette du site intégré ni une certification d'accessibilité. Le routage, la gestion réelle de la 404, les médias, les polices embarquées, le build, les performances et les tests d'intégration restent à réaliser aux sessions 03–05.

Point de reprise : 02.7, avant l’implémentation. La validation générale de la session 02 reste à obtenir.
