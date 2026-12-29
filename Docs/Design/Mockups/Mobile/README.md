# Maquettes mobiles — session 02.6

Version : 0.1.14  
Date : 2026-12-29  
Statut : session 02.6 clôturée au niveau conception ; huit compositions mobiles v0.1 et composants communs validés, bilan et report des contrôles complémentaires approuvés.

Références : [maquettes desktop validées](../Desktop/README.md), [design system v0.1.1](../../Design-System.md), [session 02](../../../Session-02-Visual-Design.md).

## Déroulement

| Étape | Livraison | État |
| --- | --- | --- |
| 02.6.1 | Fondations et composants communs | v0.1 validée sans modification |
| 02.6.2 | Accueil | v0.1 validée sans modification |
| 02.6.3 | Catalogues Jeu vidéo et Web | v0.1 validées sans modification |
| 02.6.4 | Étude fédératrice et fiche individuelle | v0.1 validées sans modification |
| 02.6.5 | Parcours et Contact | v0.1 validées sans modification |
| 02.6.6 | Page introuvable | v0.1 validée sans modification |
| 02.6.7 | Contrôles et clôture des maquettes mobiles | Rapport v0.1.2 validé, clôture 02.6 approuvée |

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
- Chromium système : exécutable manquant ; Chromium Playwright : binaire absent dans l'environnement de travail. Essai local du HTML signalé concluant par le propriétaire, couverture non précisée. Les contrôles systématiques du rendu et des débordements (320/360/390/768/1024/1440), zoom, clavier, focus visible, contrastes en situation et comportement tactile restent à effectuer sur navigateur, puis à l'intégration. Aucune certification d'accessibilité.

Les exemples sont explicitement illustratifs, pas des preuves réelles ni des données métier validées. Aucun nom de projet non public, source privée, image de jeu, coordonnées supplémentaires ou contenu confidentiel n'est ajouté. Aucune modification du site ni de GitHub Pages.

### Validation finale — 02.6.1

Le propriétaire valide explicitement les six points : en-tête mobile fermé et déplié, actions et hiérarchie des boutons, carte projet, sommaire intégré, pied de page compact et cohérence visuelle générale. Aucune modification demandée. Essai local du prototype HTML rapporté concluant par le propriétaire ; navigateur, dimensions et couverture exacte des essais non précisés. Les contrôles exhaustifs multi-largeurs, clavier, focus, contraste et accessibilité restent à effectuer. Les deux sources SVG et HTML restent inchangées. Prochaine étape : 02.6.2 — accueil mobile. La validation de conception ne vaut pas recette de la future interface.

## 02.6.2 — Accueil mobile v0.1

- [Planche vectorielle SVG](accueil-mobile.svg) : composition complète à 360 × 3566 px, menu fermé dans la planche fixe.
- [Prototype HTML autonome](accueil-mobile.html) : menu dépliable fonctionnel au niveau du prototype, sans chargement réseau, ancres locales illustratives et non les routes réelles du portfolio ; certains accès de fiche renvoient à leur titre dans la même page, pour représenter la destination sans inventer une autre page. Les polices sont locales si disponibles, sinon repli système. La planche n’est pas une capture de navigateur ni une équivalence pixel à pixel du HTML.

### Six orientations validées par le propriétaire

1. Introduction : intitulé professionnel et accroche desktop préservés, jeu vidéo primaire puis web secondaire, actions empilées pleine largeur.
2. Projet phare : média neutre 16:9 au-dessus de la nature, de l'état, du titre, du texte et du lien vers l'étude de cas ; ambre éditorial réservé au titre de section.
3. Réalisations : prototype de jeu puis application RPG web ; une colonne mobile, deux à 768 px, pas de carrousel.
4. Profil et compétences : synthèse et lien vers Parcours, suivis des trois groupes (systèmes de jeu, outils/conception et développement web), avec liens contextuels, sans accordéons.
5. Contact : invitation professionnelle et action dominante, pied de page commun compact. Ni formulaire, ni CV ni nouvelles coordonnées.
6. Rythme : sections espacées de 48 px en mobile, marges de 16 px, cartes rembourrées de 16 px, éléments non tronqués et défilement dans le flux. Repli à 320/390 px et adaptation tablette préparés par CSS, sans validation de rendu.

### Contrôles et limites

- SVG analysé en XML, rendu Inkscape à 360 × 3566 px et relu visuellement. La hauteur est indicative et dépend des vrais contenus, polices et médias.
- HTML analysé : identifiants uniques, ancres locales vers des éléments focalisables, un H1, trois cartes et trois groupes de compétences ; en-tête, pied de page et JavaScript communs identiques au prototype 02.6.1. Syntaxe JS valide et vérification isolée de la logique du menu dans un DOM simulé (ouverture, fermeture, Échap, restitution du focus et basculement de largeur).
- Tentative de lancement Chromium Playwright : binaire absent ; aucun contrôle de rendu HTML, clavier réel, focus visible, dimensions, zoom, tactile ou performance revendiqué. Tests à mener lors de la validation mobile et de l'intégration.
- Reprise des textes et désignations génériques du desktop public, sans nouveau nom non autorisé, média inventé, preuve, statut affirmé ou donnée privée. Les emplacements de médias, libellés de travail et ancres de démonstration sont à retirer/remplacer lors de l'intégration. Aucun changement de code applicatif ni de déploiement.

### Validation finale — 02.6.2

Le propriétaire valide explicitement les six points : introduction et accès aux domaines, composition du projet phare, réalisations sélectionnées, profil et compétences, contact et pied de page, cohérence visuelle et rythme vertical. Aucune modification demandée. Les sources SVG et HTML restent inchangées. Aucun nouvel essai HTML n’est rapporté pour cette étape ; les contrôles de rendu navigateur, responsive, clavier et accessibilité restent à effectuer. Prochaine étape : 02.6.3 — catalogues Jeu vidéo et Web.

## 02.6.3 — Catalogues mobiles v0.1

| Catalogue | Planche SVG (360 px) | Prototype HTML autonome |
| --- | --- | --- |
| Jeu vidéo | [360 × 3189](catalogue-jeu-video-mobile.svg) | [HTML](catalogue-jeu-video-mobile.html) |
| Web | [360 × 3040](catalogue-web-mobile.svg) | [HTML](catalogue-web-mobile.html) |

### Six orientations validées par le propriétaire

1. Structure commune : introduction reprise du desktop, projet phare, quatre autres cartes, en-tête et pied de page communs.
2. Jeu vidéo : projet RPG fédérateur, puis prototype, outil de conception de données, travaux de conception technique et application RPG web.
3. Web : application RPG web principale, puis Alpine, Cagnotte, Météo, Drum-Pad ; technologies déclarées reprises des maquettes desktop publiques, à revérifier.
4. Cartes : même composant, média supérieur 16:9 si disponible, nature et état distincts, description, technologies pertinentes et lien de fiche. Une colonne mobile, deux dès 768 px ; marges 16 px, cartes espacées de 16 px, étiquettes flexibles, pas de filtre, tri dynamique ni carrousel. Sans média autorisé, carte textuelle en production.
5. Application RPG web transversale : carte standard marquée « Transversal · Web » côté Jeu vidéo et carte principale côté Web, une seule fiche et une source de données à l’intégration ; neuf fiches prévues au total, sans duplication. Les liens de fiche des prototypes renvoient à leur titre local, non à une fiche réelle.
6. Navigation et rythme : menu commun statique en mobile, destination courante exacte, pied de page compact, sections à 48 px ; navigation entre les deux catalogues HTML et l’accueil mobile du même dossier, Parcours/Contact pointent vers leurs sections illustratives sur l’accueil. Les liens de démonstration ne sont pas les routes du futur site.

### Contrôles et limites

- Deux SVG analysés comme XML, rendus à 360 × 3189 et 360 × 3040 px avec Inkscape et relus visuellement. Les hauteurs dépendent des contenus et polices finaux. Les planches ne sont pas des captures de navigateur.
- Deux HTML analysés : titres, identifiants uniques, ordre des cinq cartes par catalogue égal aux références desktop, repère de page courant, résolution des ancres et liens de fichiers locaux ; aucun chargement réseau. CSS des composants communs repris de l’accueil mobile, menu et pied de page adaptés pour les destinations. Script JS identique au prototype 02.6.1 ; syntaxe vérifiée et logique du menu testée isolément sur DOM simulé pour les deux pages (ouverture, fermeture, Échap, restitution du focus et basculement de largeur).
- Chromium Playwright indisponible (binaire absent) ; aucun contrôle de rendu HTML, dimensions calculées, débordements, navigation réelle, clavier natif, zoom, tactile, accessibilité ou performance revendiqué. À compléter en 02.6.7 et à l’intégration.
- Désignations génériques publiques reprises et médias neutres explicitement libellés, aucune preuve ni contribution nouvelle affirmée. Technologies existantes à vérifier ; aucun lien externe, média non autorisé, contenu privé ou changement de code applicatif / déploiement.

### Validation finale — 02.6.3

Le propriétaire valide explicitement les six points : maquette mobile du catalogue Jeu vidéo, maquette mobile du catalogue Web, présentation et ordre des projets, adaptation des cartes et de la grille, application RPG web transversale, navigation et cohérence visuelle. Aucune modification demandée. Les quatre sources SVG et HTML restent inchangées. Aucun nouvel essai HTML n’est rapporté pour cette étape ; les contrôles de rendu navigateur, responsive, clavier et accessibilité restent à effectuer. Prochaine étape : 02.6.4 — étude fédératrice et fiche individuelle.

## 02.6.4 — Étude fédératrice et fiche individuelle mobiles v0.1

| Page | Planche SVG (360 px) | Prototype HTML autonome |
| --- | --- | --- |
| Étude fédératrice | [360 × 3553](etude-federatrice-mobile.svg) | [HTML](etude-federatrice-mobile.html) |
| Fiche individuelle type | [360 × 3731](fiche-individuelle-mobile.svg) | [HTML](fiche-individuelle-mobile.html) |

### Six orientations validées par le propriétaire

1. Étude fédératrice : retour vers le catalogue, nature/état, titre et synthèse, action vers les réalisations puis média 16:9 neutre. Hiérarchie de page distincte de celle d’une carte catalogue.
2. Vision et objectifs, axes de travail, quatre cartes textuelles (prototype, outil de données, travaux de conception, application RPG web), démarche et preuves, état et perspectives. Pas de duplication des médias ni de la fiche de l’application transversale.
3. Fiche type prototype : retours contextuels, introduction, métadonnées nature/état/technologies, sommaire entièrement visible inséré avant les cinq sections. Sommaire statique en mobile/tablette, latéral sticky préparé par CSS à partir de 1024 px.
4. Présentation des systèmes : boucle conceptuelle Exploration → Combat → Progression et retour vers l’exploration, orientation verticale lisible sans défilement horizontal. Légende indiquant qu’il ne s’agit pas d’une preuve d’implémentation. Blocs et questions techniques adaptés au prototype ; adapter à chaque projet à l’intégration.
5. Preuves, limites et perspectives : emplacement 16:9 pour une future vidéo autorisée, légende et périmètre à vérifier ; pas d’allégation de qualité, performance ou couverture complète. Contribution et état à confirmer.
6. Navigation contextuelle et rythme : liens de retour, liens du sommaire vers les sections, marge 16 px et grandes sections espacées de 48 px ; carte et panneau rembourrés de 16 px. Accès locaux entre l’étude et la fiche prototype et retours vers les catalogues/accueil. Les trois autres liens individuels illustrent leurs destinations en renvoyant aux titres locaux ; les prototypes précédemment validés restent inchangés. Ces liens ne sont pas un routage du futur site.

### Contrôles et limites

- Deux SVG analysés comme XML, rendus à 360 × 3553 et 360 × 3731 px avec Inkscape et relus visuellement. Les hauteurs dépendent du contenu, des médias et polices finaux. Les planches ne sont pas des captures de navigateur.
- Deux HTML analysés : un H1 chacun, identifiants uniques, quatre cartes liées, cinq ancres de sommaire vers des sections focalisables, liens locaux résolus, aucun faux état de page courante, schéma SVG avec titre et description, figure avec légende. En-tête/pied de page issus de l’accueil mobile, liens adaptés ; script du menu identique. Syntaxe JS vérifiée et logique du menu testée sur DOM simulé pour les deux pages.
- Chromium Playwright indisponible (binaire absent) ; aucun rendu HTML, ni comportement réel du sommaire, focus, clavier, débordements, zoom, tactile, accessibilité/performance revendiqué. À compléter en 02.6.7 et à l’intégration.
- Textes et désignations génériques repris des compositions desktop publiques, preuves et médias neutres à préparer ; pas de lore détaillé, source privée, nouveau statut affirmé, média inventé ni changement de code applicatif / déploiement. La fiche de prototype est un exemple de structure, non un bilan technique vérifié. Les huit fiches individuelles et l’étude fédératrice restent prévues, sans duplication de l’application RPG web.

### Validation finale — 02.6.4

Le propriétaire valide explicitement les six points : étude fédératrice mobile, fiche individuelle mobile, métadonnées et sommaire intégré, schéma vertical et blocs techniques, preuves, limites et perspectives, navigation contextuelle et cohérence visuelle. Aucune modification demandée. Les quatre sources SVG et HTML restent inchangées. Aucun nouvel essai HTML n’est rapporté pour cette étape ; les contrôles de rendu navigateur, responsive, clavier et accessibilité restent à effectuer. Prochaine étape : 02.6.5 — Parcours et Contact.

## 02.6.5 — Parcours et Contact mobiles v0.1

- [Parcours — planche SVG](parcours-mobile.svg) (360 × 3040 px) et [prototype HTML](parcours-mobile.html).
- [Contact — planche SVG](contact-mobile.svg) (360 × 1146 px) et [prototype HTML](contact-mobile.html).

### Orientations validées et composition

1. Introduction et qualification : positionnement développeur logiciel junior, qualification en développement web dans un panneau distinct ; intitulé officiel, organisme et période à confirmer. Aucun CV public.
2. Compétences : quatre groupes (jeu vidéo, web, conception logicielle, méthodes et outils), cartes en colonne unique à 360 px, liens locaux vers les réalisations illustratives. Deux colonnes préparées à partir de 768 px.
3. Chronologie : trois catégories à renseigner (formation, projet personnel, expérience professionnelle), repères et ligne verticale. Il ne s’agit pas d’une chronologie factuelle ; périodes et ordre définitif à vérifier.
4. Contact : introduction courte, trois canaux indicatifs (courriel, profil professionnel, GitHub), sans formulaire, données de contact supplémentaires ni lien externe. Les blocs de canaux sont non interactifs et n'affichent pas de flèche de lien, par choix de conception pour ne pas simuler une action indisponible.
5. Navigation contextuelle et composants : en-tête, pied de page et script du menu communs ; accès locaux aux deux catalogues, parcours, contact, accueil, étude et fiche illustrative. Les autres prototypes validés ne sont pas modifiés ; ce n’est pas le routage final.
6. Rythme et adaptation : marge de 16 px, cartes espacées de 16 px et grandes sections de 48 px ; pile mobile, compositions adaptées par CSS aux largeurs supérieures et contrôles complémentaires prévus.

### Contrôles et limites

- SVG analysés comme XML, rendus à 360 px avec Inkscape, relus visuellement. Les planches ne sont pas des captures du HTML ; hauteurs dépendantes du contenu et des polices finales.
- HTML analysés : un H1 chacun, identifiants uniques, état courant dans la navigation, liens locaux et ancres résolus, quatre groupes de compétences, trois catégories de chronologie, trois canaux non interactifs, aucun formulaire. Syntaxe JS et logique du menu vérifiées sur DOM simulé ; script identique à l’accueil mobile.
- Chromium Playwright indisponible (binaire absent) : aucun rendu HTML, test réel clavier/focus/tactile, ni vérification multi-largeurs, contrastes, zoom et débordements revendiqués. Contrôles à compléter en 02.6.7 et à l’intégration.
- Contenus de référence génériques, aucun CV, coordonnées, dates factuelles, sources privées ni changements applicatifs ajoutés. Polices locales préférées si disponibles, repli système ; aucune dépendance réseau ajoutée.

### Validation finale — 02.6.5

Le propriétaire valide explicitement les six points : maquette mobile Parcours, maquette mobile Contact, compétences et qualification professionnelle, chronologie verticale, navigation contextuelle et composants communs, cohérence visuelle et rythme vertical. Aucune modification demandée. Les quatre sources SVG et HTML restent inchangées. Aucun nouvel essai HTML n’est rapporté pour cette étape ; les contrôles de rendu navigateur, responsive, clavier et accessibilité restent à effectuer. Prochaine étape : 02.6.6 — page introuvable.

## 02.6.6 — Page introuvable mobile v0.1

- [Planche vectorielle SVG](404-mobile.svg), 360 × 891 px.
- [Prototype HTML autonome](404-mobile.html), à ouvrir localement avec les autres maquettes du dossier.

### Orientations validées et composition

1. Composition centrée et épurée : panneau de la version desktop adapté à la largeur utile de 328 px, marges de 16 px, angles cyan opposés rappelant le monogramme, hauteur naturelle et défilement dans le flux. Le libellé de travail en haut de la planche n’est pas destiné au site.
2. Code 404 : traitement typographique Space Grotesk, cyan, 96 px à 360 px ; adaptation à la largeur disponible, sans illustration de remplacement. Taille progressive jusqu’au palier desktop.
3. Message explicatif et hiérarchie : libellé d’erreur ambre repris de la version desktop, H1 « Page introuvable » à 34 px et introduction neutre à 17 px.
4. Retour à l’accueil : bouton primaire cyan, largeur disponible du panneau et hauteur minimale de 48 px ; lien local vers le prototype d’accueil.
5. Les deux accès secondaires aux catalogues restent des liens distincts, empilés sur mobile, de hauteur minimale 44 px ; regroupement horizontal possible à partir de 768 px. Aucun changement de destination ni redirection automatique.
6. Navigation et responsive : en-tête statique et menu dépliable dans le flux, pied de page commun, aucun élément marqué comme page courante. Panneau et contenu sans hauteur fixe ; adaptation CSS aux largeurs supérieures et menu horizontal sticky à partir de 1024 px. Il s’agit d’un prototype local, pas d’une gestion des routes introuvables.

### Contrôles et limites

- SVG analysé comme XML, rendu à 360 × 891 px avec Inkscape et relu visuellement. La planche n’est pas une capture du HTML ; hauteur et retours à la ligne peuvent varier avec les polices et dimensions du navigateur.
- HTML analysé : un H1, identifiants uniques, aucune page active, un lien primaire suivi des deux liens secondaires, liens locaux et ancres résolus, aucune redirection automatique. En-tête/pied de page issus de Contact mobile avec liens adaptés ; script identique à l’accueil mobile. Syntaxe JS vérifiée et logique du menu testée sur DOM simulé.
- Chromium Playwright indisponible (binaire absent) : aucun rendu HTML, test réel clavier/focus/tactile, ni vérification multi-largeurs, contrastes, zoom et débordements revendiqués. Contrôles à compléter en 02.6.7 et à l’intégration ; comportement des routes réelles à traiter à l’implémentation.
- Aucun nouveau contenu privé, changement du site, code applicatif, routage ou paramètre de déploiement ; les maquettes précédemment validées restent inchangées.

### Validation finale — 02.6.6

Le propriétaire valide explicitement les six points : composition générale de la maquette mobile 404, traitement typographique du code 404, message explicatif et hiérarchie visuelle, retour à l’accueil comme action principale, présentation des accès secondaires, navigation commune et cohérence visuelle. Aucune modification demandée. Les deux sources SVG et HTML restent inchangées. Aucun nouvel essai HTML n’est rapporté pour cette étape ; les contrôles de rendu navigateur, responsive, clavier et accessibilité restent à effectuer. Prochaine étape : 02.6.7 — contrôles et clôture des maquettes mobiles.

Les huit compositions mobiles sont validées au niveau conception. La clôture de la session 02.6 reste conditionnée au bilan des contrôles et à la validation du propriétaire.

## 02.6.7 — Contrôles et clôture des maquettes mobiles

Les six axes de contrôle et la méthode analyse statique + essais locaux guidés sont validés par le propriétaire. Audit transversal des huit compositions mobiles et du prototype commun : neuf HTML et neuf SVG analysés, neuf SVG rendus à leurs dimensions, 169 liens locaux résolus (77 ancres internes, 73 liens de fichiers seuls, 19 liens de fichiers avec fragment), neuf scripts identiques vérifiés et testés sur DOM simulé ; palette, monogramme, titres, menus et contrastes nominaux cohérents. Comparaison des huit HTML desktop concernant les titres et l’ordre des catalogues. Écarts et limites documentés ; aucun défaut bloquant constaté dans le périmètre statique, aucune maquette modifiée. Chromium indisponible : contrôles navigateur, matrice des largeurs, clavier réel, tactile, zoom, focus visible et débordements non exécutés. Essais locaux guidés reçus ensuite (voir résultats rapportés ci-dessous), bilan et clôture validés par le propriétaire.

Voir le [rapport de contrôle v0.1.2 et le protocole local](Validation-Report.md) : résultats statiques, matrice responsive, écarts, priorités et cas d’essai. Les 18 sources des maquettes mobiles restent inchangées. Les résultats d’essais réels sont consignés ci-dessous ; clôture explicite de 02.6 sans validation d’accessibilité ou de fonctionnement du futur site.

### Retour des essais locaux

Le propriétaire rapporte sept cas d’essai local L01–L07 réussis sous Firefox, sans remarque ni anomalie, aux dimensions déclarées 320 × 480, 834 × 1210, 393 × 851 et 360 × 768 px (largeur × hauteur). Résultats agrégés par cas, sans ventilation par fichier et dimension ; version de Firefox, système, zoom exact, dispositif tactile et tests de lecteur d’écran/réduction du mouvement non précisés. Les largeurs 320 et 360 sont celles de la matrice, 393 et 834 sont des dimensions complémentaires ; 390, 768, 1024 et 1440 de largeur ne sont pas explicitement rapportées. Aucun nouvel essai navigateur indépendant par l’assistant. Aucun écart nouveau signalé ; conservation des sources v0.1, report des contrôles complémentaires à l’intégration et maintien des points A01–A05 validés par le propriétaire.

### Validation finale 02.6.7 et clôture 02.6

Le propriétaire valide explicitement les six points : bilan des contrôles statiques, résultats des sept cas d’essai locaux rapportés réussis sous Firefox, conservation sans modification des maquettes et composants v0.1, report des contrôles complémentaires à l’intégration, maintien des points de vigilance A01–A05 et clôture de la session 02.6. La session 02.6 est close au niveau conception ; les limitations du rapport restent applicables. Aucune couverture exhaustive, certification d’accessibilité ni recette du futur site n’est revendiquée. Les vérifications non documentées (largeurs exactes restantes, transition desktop, zoom/focus détaillés, tactile, technologies d’assistance et contrastes réels) sont reportées à l’intégration et à la recette. Les huit compositions desktop, huit compositions mobiles, composants communs et leurs sources sont préservés. Aucun changement de site, routage ou déploiement. Prochaine étape : 02.7 — validation et clôture de la conception visuelle.
