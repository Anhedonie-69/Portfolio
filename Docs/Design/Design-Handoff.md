# Design-Handoff — Studio logiciel

Version : 0.1.1  
Date : 2026-12-29  
Statut : document validé par le propriétaire le 2026-12-29 ; session 02 clôturée au niveau conception  
Branche : `feature/portfolio-redesign`  
Référence examinée : `1bba1345ea847591a452b33f989b0838061d51a3`

## 1. Objet et références à utiliser

Ce document est le point d’entrée pour traduire la conception visuelle en application. Il consolide les décisions validées sans créer une nouvelle direction artistique, modifier les maquettes ou décider de l’architecture technique. Les spécifications détaillées restent les références normatives pour leur périmètre.

| Référence | Utilisation |
| --- | --- |
| [Vision du projet v0.1.1](../Project-Vision.md) | Positionnement, publics et objectifs |
| [Conception fonctionnelle v0.1.7](../Session-01-Functional-Design.md) et [cahier des charges v1.0.0](../Functional-Requirements.md) | Arborescence, contenu, exigences et critères d’acceptation |
| [Session 02 — Design et identité visuelle](../Session-02-Visual-Design.md) | Justifications, monogramme, palette et hiérarchie typographique approuvés |
| [Design system v0.1.1](Design-System.md) | Fondations, composants, grilles et comportements attendus |
| [Maquettes desktop](Mockups/Desktop/README.md) et [maquettes mobiles](Mockups/Mobile/README.md) | Compositions validées de référence |
| [Rapport de contrôle v0.1.2](Mockups/Mobile/Validation-Report.md) | Résultats effectivement établis, limites, écarts A01–A05 et vérifications complémentaires |
| [ADR-001](../ADR-001-Technology-Stack.md) | Socle approuvé et choix techniques restant à valider |
| [Registre des décisions](../DecisionLog.md), [feuille de route](../Roadmap.md) et [checkpoint](../DevelopmentCheckpoint.md) | Décisions, ordre des sessions et point de reprise |
| [Règles de collaboration](../../AGENTS.md) | Périmètre des travaux, confidentialité, Git et publication |

En cas d’écart entre une maquette et une exigence approuvée : distinguer comportement illustratif et exigence fonctionnelle ; privilégier le cahier des charges pour les parcours et contenus, le design system pour les conventions visuelles, les maquettes pour la composition, le rapport pour les résultats. Soumettre toute modification structurante au propriétaire, sans écraser les références validées.

## 2. Identité visuelle approuvée

- Positionnement : « Développeur logiciel junior » ; le jeu vidéo en premier, le développement web directement accessible. Identité unique pour les deux domaines ; V1 en français, anglais ultérieurement.
- Direction : Studio logiciel, tech moderne et studio créatif, thème sombre unique, composition éditoriale professionnelle. Pas d’esthétique de jeu pour la navigation générale.
- Monogramme : variante C — Emblème ouvert v0.2 (initiales géométriques, deux angles opposés, espacement vertical corrigé). Monochrome clair recommandé, accent cyan facultatif ; version accentuée dans les maquettes. Conserver les tracés et le favicon compact validé.
- Typographie : Space Grotesk pour titres et signature, Inter pour lecture et interfaces ; monospace système réservé au code.
- Médias : captures authentiques et schémas autorisés ; privilégier réalisations et preuves aux décorations. Les emplacements neutres des maquettes ne doivent pas apparaître comme preuves en production.
- Mouvement : transitions légères et discrètes, respect des préférences de réduction du mouvement ; aucune animation bloquante ni lecture vidéo automatique.

### Sources du monogramme (géométrie validée)

| Source | Usage prévu |
| --- | --- |
| [bm-open-light.svg](Monogram/bm-open-light.svg) | Monochrome clair sur fond sombre |
| [bm-open-accent.svg](Monogram/bm-open-accent.svg) | Angles cyan, variante présente dans les maquettes |
| [bm-open-dark.svg](Monogram/bm-open-dark.svg) | Supports clairs externes, pas un thème clair du site |
| [bm-favicon.svg](Monogram/bm-favicon.svg) | Favicon compact, fond sombre |
| [bm-favicon-mono.svg](Monogram/bm-favicon-mono.svg) | Variante monochrome |
| [bm-lockup.svg](Monogram/bm-lockup.svg) | Signature avec nom, rendu de la police à vérifier |
| [bm-preview.svg](Monogram/bm-preview.svg) | Planche de référence, non destinée à la page d'accueil |

Géométrie principale sur plan 128 unités, marge interne minimale de huit unités ; dégagement vertical de 12 unités entre intérieur des angles et lettres depuis la v0.2. Les deux favicon restent inchangés. Conserver un espace libre autour du signe et vérifier lisibilité à petite taille et rendu du favicon sur le site intégré. Le lien du monogramme doit être correctement nommé « Accueil ».

## 3. Jetons et conventions graphiques

Ces noms et valeurs reprennent la session 02.3, sans préjuger de leur déclaration dans Tailwind ou CSS.

| Jeton | Couleur | Usage |
| --- | --- | --- |
| background | #111720 | Fond général |
| surface | #1A2532 | Cartes et panneaux |
| surface-raised | #223142 | Zones relevées, survol de surface |
| text | #F2F4F7 | Titres et texte |
| text-muted | #B5BFCE | Descriptions et métadonnées |
| accent | #62D9E8 | Liens, actions principales, repères actifs |
| accent-hover | #8BE7F1 | Survol |
| editorial-accent | #DBAC70 | Détails éditoriaux ponctuels |
| border-subtle | #39495A | Séparateurs décoratifs exclusivement |
| border-control | #74889E | Contours fonctionnels |
| success | #82D6A6 | Retours positifs d’interface |
| warning | #F2C879 | Avertissement |
| error | #FF9BA5 | Erreur |
| info | #A8C7FA | Information |

Actions pleines cyan : texte #111720 (10,80:1 de contraste nominal), pas de texte clair sur cyan (1,51:1). Ne jamais coder une nature, un état, une preuve ou une erreur par couleur seule. Les contours décoratifs ne satisfont pas le seuil fonctionnel ; préserver les contours nécessaires. Voir les [calculs de contrastes et limites](Mockups/Mobile/Validation-Report.md).

### Échelle typographique

| Rôle | Bureau | Mobile | Graisse | Interligne |
| --- | ---: | ---: | ---: | ---: |
| H1 | 48 px | 34 px | 700 | 1,15 |
| H2 | 32 px | 26 px | 600 | 1,25 |
| H3 | 24 px | 21 px | 600 | 1,3 |
| Texte | 16 px | 16 px | 400 | 1,65 |
| Introduction | 18 px | 17 px | 400 | 1,6 |
| Navigation/actions | 15–16 px | 15–16 px | 600 | 1,4 |
| Métadonnées/légendes | 14 px | 14 px | 400–500 | 1,5 |

Les tailles de référence supposent une racine à 16 px ; utiliser rem à l’implémentation et respecter la structure sémantique indépendamment du style. Limiter les longs paragraphes à environ 65–75 caractères. Sélectionner les fichiers WOFF2 et versions exactes des polices autorisées, vérifier licences et glyphes FR/EN, inclure les notices et des replis système, prévoir font-display: swap. Aucun fichier de police n’a encore été intégré.

### Espacements, arrondis et responsive

| Règle | Mobile <768 px | Tablette 768–1023 px | Bureau ≥1024 px |
| --- | --- | --- | --- |
| Marges min. | 16 px | 24 px | 32 px |
| Colonnes de composition | 4 | 8 | 12 |
| Gouttières | 16 px | 24 px | 24 px |
| Sections | 48 px | 64 px | 64–96 px |
| Padding carte | 16 px | 24 px | 24 px |
| Cartes par ligne dans un catalogue | 1 | 2 | 2 |
| En-tête | Statique + menu dépliable | Statique + menu dépliable | Horizontal sticky |

Conteneur centré, largeur utile maximale 1248 px. Échelle des espacements : 4/8/12/16/24/32/48/64/96 px. Arrondis : 6 étiquettes, 8 contrôles, 12 cartes/médias, 16 projet phare. Contours 1 px, cibles isolées d’au moins 44 px (exceptions : liens dans le texte). Icônes de trait homogène 20–24 px, libellés indispensables. Transitions de 120–180 ms, couleur/fond/contour, sans déplacement structurel ; focus cyan 2 px avec écart 3 px, à vérifier sur rendu réel.

## 4. Inventaire des compositions et sources

Les seize compositions de pages v0.1 ont été approuvées au niveau conception. Les SVG sont les références fixes, les HTML sont des prototypes autonomes de composition et d’interaction illustrative, non des composants React. Préserver ces sources ; reconstruire les interfaces à partir de composants et données communs, sans importer chaque prototype tel quel.

| Composition | Desktop | Mobile | Contenu structurant |
| --- | --- | --- | --- |
| Accueil | [SVG](Mockups/Desktop/accueil-desktop.svg) · [HTML](Mockups/Desktop/accueil-desktop.html) | [SVG](Mockups/Mobile/accueil-mobile.svg) · [HTML](Mockups/Mobile/accueil-mobile.html) | Positionnement, projet phare, sélection et accès aux deux domaines |
| Catalogue Jeu vidéo | [SVG](Mockups/Desktop/catalogue-jeu-video-desktop.svg) · [HTML](Mockups/Desktop/catalogue-jeu-video-desktop.html) | [SVG](Mockups/Mobile/catalogue-jeu-video-mobile.svg) · [HTML](Mockups/Mobile/catalogue-jeu-video-mobile.html) | Projet fédérateur puis quatre réalisations liées |
| Catalogue Web | [SVG](Mockups/Desktop/catalogue-web-desktop.svg) · [HTML](Mockups/Desktop/catalogue-web-desktop.html) | [SVG](Mockups/Mobile/catalogue-web-mobile.svg) · [HTML](Mockups/Mobile/catalogue-web-mobile.html) | Application RPG web puis projets web complémentaires dans l’ordre approuvé |
| Étude fédératrice | [SVG](Mockups/Desktop/etude-federatrice-desktop.svg) · [HTML](Mockups/Desktop/etude-federatrice-desktop.html) | [SVG](Mockups/Mobile/etude-federatrice-mobile.svg) · [HTML](Mockups/Mobile/etude-federatrice-mobile.html) | Vision, réalisations liées, démarche, preuves, état |
| Fiche individuelle type | [SVG](Mockups/Desktop/fiche-individuelle-desktop.svg) · [HTML](Mockups/Desktop/fiche-individuelle-desktop.html) | [SVG](Mockups/Mobile/fiche-individuelle-mobile.svg) · [HTML](Mockups/Mobile/fiche-individuelle-mobile.html) | Métadonnées, contribution, technique, preuves, limites, sommaire |
| Parcours | [SVG](Mockups/Desktop/parcours-desktop.svg) · [HTML](Mockups/Desktop/parcours-desktop.html) | [SVG](Mockups/Mobile/parcours-mobile.svg) · [HTML](Mockups/Mobile/parcours-mobile.html) | Qualification, compétences reliées, chronologie |
| Contact | [SVG](Mockups/Desktop/contact-desktop.svg) · [HTML](Mockups/Desktop/contact-desktop.html) | [SVG](Mockups/Mobile/contact-mobile.svg) · [HTML](Mockups/Mobile/contact-mobile.html) | Canaux vérifiés, sans formulaire |
| Page introuvable | [SVG](Mockups/Desktop/404-desktop.svg) · [HTML](Mockups/Desktop/404-desktop.html) | [SVG](Mockups/Mobile/404-mobile.svg) · [HTML](Mockups/Mobile/404-mobile.html) | Code 404, retour accueil prioritaire et accès catalogues |

Composants communs mobiles : [planche SVG](Mockups/Mobile/composants-mobile.svg) et [prototype HTML](Mockups/Mobile/composants-mobile.html). Deux états d’en-tête, actions empilées, carte projet, sommaire dans le flux et pied de page compact. Ce spécimen s’ajoute aux seize compositions, sans être une dix-septième page du portfolio.

La fiche individuelle type sert de référence pour les études adaptées aux réalisations. Neuf fiches de réalisation sont prévues (étude fédératrice + huit individuelles), et non seize fiches ; l’application transversale figure dans les deux catalogues avec une adresse de fiche unique. Les désignations des maquettes sont des exemples publics à vérifier avant diffusion. Aucun nouveau nom non autorisé, preuve, média ou renseignement de contact n'est ajouté dans ce document.

## 5. Composants communs à traduire lors de l’implémentation

Les groupes suivants décrivent des responsabilités de conception, pas des noms de composants ni une arborescence de code arrêtée.

| Groupe | Règles à préserver |
| --- | --- |
| Structure commune | Lien d’évitement en premier, header/nav/main/footer et un H1 ; en-tête et pied de page partagés ; marque accessible |
| Navigation | Accueil, Jeu vidéo, Web, Parcours, Contact ; mêmes destinations ; état courant exact uniquement ; menu dans le flux, Entrée/Espace, Échap et retour du focus, pas de piège clavier |
| Actions | Primaire dominant par groupe ; secondaire et lien texte ; lien pour naviguer, bouton pour action locale ; focus et hover lisibles, cibles adaptées |
| Carte projet | Données communes, variante standard/phare ; média 16:9 si autorisé, nature, état, titre, résumé, technologies pertinentes et lien nommé ; pas de troncature d’information essentielle ni lien imbriqué |
| Catalogue | Ordre manuel, grille éditoriale 1/2/2, accès directs aux fiches ; pas de filtre, tri dynamique ni carrousel en V1 |
| Fiche, étude et sommaire | Structure commune adaptée, contexte, contribution réelle, systèmes et choix, preuves, état et perspectives ; ancres, sommaire dans le flux mobile/tablette puis latéral desktop ; liens de retour cohérents |
| Médias et blocs techniques | Figure et légende, alternative, preuve et limites explicites ; ratio stable, pas de média factice en production, schéma original validé et explication textuelle ; vidéo avec contrôle de lecture et résumé/sous-titres appropriés |
| Parcours et compétences | Synthèse et chronologie verticale, groupes reliés aux réalisations ; qualification et expériences exactes ; aucune note ou pourcentage fictif |
| Contact et 404 | Contact sans formulaire, coordonnées professionnelles autorisées seulement, CV privé ; page introuvable neutre et utile, retour accueil dominant, accès catalogues et aucun faux état actif |

Exigences liées : F01–F08 et Q01–Q02 ; liens et preuves réels restent à vérifier en sessions 03–05 selon le [cahier des charges](../Functional-Requirements.md). Préserver l’information dans tous les états, y compris au clavier et sans survol. Pour les captures d’interface dans les fiches, respecter le ratio d’origine et la lisibilité ; optimiser poids et dimension, pas de performances inventées.

## 6. Bilan et limites transférés

Le [rapport de contrôle v0.1.2](Mockups/Mobile/Validation-Report.md) distingue clairement les résultats statiques, les simulations et les essais locaux rapportés.

- 8/8 compositions desktop et 8/8 mobiles approuvées ; spécimen des composants mobiles approuvé.
- Audit mobile transversal : neuf SVG analysés et rendus, neuf HTML analysés, 169 occurrences de liens résolues, neuf scripts identiques vérifiés et testés sur DOM simulé ; aucun défaut bloquant constaté dans le périmètre statique.
- 7/7 cas locaux L01–L07 déclarés réussis par le propriétaire sous Firefox, sans anomalie, dimensions globales largeur × hauteur : 320 × 480, 834 × 1210, 393 × 851, 360 × 768 px. Pas de ventilation fichier × largeur ni détail des sous-tests L07, aucun essai navigateur indépendant par l’assistant. Ce retour ne valide pas toute la matrice responsive.
- Les contrôles complémentaires ont été explicitement reportés à l’intégration : largeurs exactes restantes 390/768/1024/1440 px, transition desktop, débordements, zoom/focus détaillés, tactile, technologies d’assistance, contraste en situation réelle. Rééprouver aussi 320/360 px sur le site intégré.
- Aucune certification d’accessibilité, recette de l’application, mesure de performance ni validation du déploiement n’est acquise.

### Points A01–A05 (maintenus)

| Réf. | Point de vigilance | Traitement à inscrire dans les travaux |
| --- | --- | --- |
| A01 | Ancres illustratives et navigation inter-prototypes non homogène | Unifier destinations et données, gérer liens directs et rechargements, 404 réelle ; session 03 puis recette |
| A02 | Liens « Voir la fiche » génériques | Nom accessible contextualisé lorsque nécessaire ; implémentation puis contrôle |
| A03 | Polices système de repli / absence de fichiers embarqués dans les prototypes | WOFF2 locaux avec licences, métriques, signature et glyphes à vérifier ; session 03 |
| A04 | Couverture des contrôles réels non exhaustive | Reporter à l’intégration et aux tests de la session 05 ; consigner environnement, cas et résultats |
| A05 | Médias, preuves, informations et canaux provisoires | Ne publier que les contenus et liens vérifiés et autorisés ; session 04 et validation 05 |

Les branches sont publiques. Ni CV, ni lore/prologue détaillé, ni sources privées, secrets ou nouvelles données personnelles dans le dépôt. La sélection des contenus n’est pas une autorisation de diffusion.

## 7. Point de reprise technique — session 03

### Choix déjà approuvés

React, Vite, Tailwind CSS et conservation de GitHub Pages ([ADR-001](../ADR-001-Technology-Stack.md)). Données et composants communs, navigation à cinq entrées, une fiche unique pour chaque réalisation transversale. Maquettes et design system servent de référence ; aucun socle React ni nouveau build n’est implémenté par la session 02.

### Décisions à instruire avant initialisation

- Vérifier l’environnement local, versions Node et gestionnaire de paquets ; choisir les versions/dépendances exactes et conventions reproductibles.
- Fixer l’architecture et l’organisation des composants, pages, données, actifs et tests ; séparer présentation et données de réalisation.
- Valider l’intégration Tailwind/Vite (Tailwind 4 est une orientation de l’ADR, pas une version définitivement sélectionnée), la traduction des jetons et la stratégie de polices locales.
- Choisir une stratégie de routage compatible avec GitHub Pages, liens directs, rechargements et état 404, sans figer ici les chemins d’URL. Base /Portfolio/ et automatisation via GitHub Actions sont des orientations à valider selon l’ADR.
- Définir comment vérifier installation/build, et préparer les contrôles responsive/accessibilité, navigation, performances, autorisations de contenu et déploiement.

L’ordre détaillé de la session 03 sera proposé et validé à son ouverture. Aucun changement de code applicatif, dépendance ou configuration Pages à cette étape. Ne pas modifier main, ni déployer avant accord explicite et plan de retour arrière.

### Critères de passage à la suite (rappel de la feuille de route)

| Session | Livrable attendu |
| --- | --- |
| 03 — Socle et implémentation | Build local reproductible, pages principales et navigation opérationnelles ; contrôles F02/F08/Q05 |
| 04 — Intégration des réalisations | Fiches, médias, preuves, statuts et liens vérifiés et autorisés (F03–F07/F10/Q06) |
| 05 — Validation | Parcours C01–C06, exigences fonctionnelles applicables et Q01–Q06 ; rapport des résultats et anomalies, sans allégation non vérifiée |
| 06 — Publication | Validation Q07/F08, migration autorisée, stratégie de retour arrière, vérification du site réellement publié |

## 8. Validation de 02.7

Les six choix préliminaires ont été validés par le propriétaire : consolidation de l’identité visuelle sans modification ; conservation du design system et conventions ; conservation des seize compositions et composants ; création du présent document ; transfert des points de vigilance et des contrôles ; préparation du point de reprise de la session 03.

Vérification de cette synthèse : consultation des documents approuvés et vérification de la présence des 41 fichiers sources référencés au commit de référence (7 monogrammes/planche, 32 SVG/HTML des compositions, 2 sources des composants). Aucun nouveau test de rendu, aucune modification des maquettes ou du code. La synthèse et la clôture définitive de la session 02 ont reçu la validation explicite du propriétaire ; la session 03 reste à ouvrir.

**Validation finale 02.7 et clôture de la session 02 — 2026-12-29 :** Le propriétaire valide explicitement les six points : synthèse de l’identité visuelle et références graphiques ; conservation du design system et des seize compositions ; document Design-Handoff.md ; transfert des points de vigilance A01–A05 et des contrôles complémentaires ; point de reprise et décisions ouvertes pour la session 03 ; clôture générale de la session 02. Aucune remarque ni modification demandée. La session 02 est officiellement clôturée au niveau conception. Le Design-Handoff v0.1.1 consigne cette validation ; ses prescriptions techniques et visuelles sont inchangées. Les seize compositions, composants communs et autres sources graphiques restent inchangés. Aucun nouveau contrôle de rendu ou essai navigateur, build, code applicatif, dépendance, route ni paramètre de déploiement n’est ajouté. Les limites du rapport de contrôle v0.1.2 et les points A01–A05 restent applicables à l’intégration. Prochaine session : 03 — socle et implémentation ; ouverture et décisions structurantes à valider avant initialisation.
