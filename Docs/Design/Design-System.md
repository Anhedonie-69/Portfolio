# Design system — Studio logiciel

Version : 0.1.1  
Statut : choix de conception 02.4 validés par le propriétaire ; référence pour les maquettes, intégration et tests à faire  
Date : 2026-12-28

Références : [Session 02](../Session-02-Visual-Design.md) (palette, typographies, monogramme validés), [cahier des charges v1.0.0](../Functional-Requirements.md), [conception fonctionnelle](../Session-01-Functional-Design.md). Cette référence définit des conventions de design, pas une implémentation React ni un choix de dépendances.

## 1. Fondations

La palette sémantique et l'échelle typographique de 02.3 sont reprises sans modification : bleu nuit #111720, surface #1A2532, surface relevée #223142, texte #F2F4F7, secondaire #B5BFCE, cyan #62D9E8, survol #8BE7F1, ambre éditorial #DBAC70 ; autres jetons selon la table 02.3. Space Grotesk pour les titres/signature, Inter pour la lecture et les interfaces, monospace système pour le code. L'ambre reste ponctuel, sans attribuer une couleur à chaque domaine. Les SVG BM et favicon validés restent inchangés.

| Domaine | Convention validée |
| --- | --- |
| Espacements | Échelle 4, 8, 12, 16, 24, 32, 48, 64, 96 px (rem à l'implémentation, base 16 px). 4/8 : détails, 12/16 : éléments groupés, 24/32 : composants, 48/64/96 : sections. |
| Arrondis | 8 px pour boutons et contrôles ; 12 px pour cartes et cadres médias ; 16 px pour bloc projet phare ; étiquettes à 6 px. Pas d'arrondi systématique en capsule. |
| Contours | 1 px décoratif #39495A ; 1 px fonctionnel #74889E quand nécessaire pour reconnaître le contrôle. Aucun texte dans la couleur du contour décoratif. |
| Profondeur | Privilégier les surfaces et contours, ombres discrètes uniquement lorsqu'une séparation supplémentaire est utile. Pas de verre, néon, halo permanent ou dégradé indispensable. |
| Icônes | Trait simple homogène, 20–24 px, stroke cohérent ; accompagnent les libellés, ne portent pas seules une information indispensable. Bibliothèque à décider au socle, aucune dépendance ajoutée. |
| Zones interactives | Hauteur/cible de 44 px minimum (y compris menu, liens d'action isolés) ; exceptions pour liens intégrés au texte, espacés et soulignés. |

## 2. Grille et responsive

| Règle | Mobile <768 px | Tablette 768–1023 px | Bureau >=1024 px |
| --- | --- | --- | --- |
| Marges minimales | 16 px | 24 px | 32 px |
| Grille de composition | 4 colonnes | 8 colonnes | 12 colonnes |
| Gouttières | 16 px | 24 px | 24 px |
| Espacement entre sections | 48 px | 64 px | 64–96 px (96 pour grandes sections) |
| Padding carte | 16 px | 24 px | 24 px |
| Catalogue option A — grille éditoriale (validée) | 1 carte | 2 cartes | 2 cartes |

Conteneur centré, largeur utile maximale 1248 px (hors marges). Exemples calculés : à 360 px, largeur utile 328 px ; à 768 px, 720 px, cartes 348 px ; à 1440 px, 1248 px, cartes 612 px (gouttières 24 px). Les colonnes de structure ne sont pas un nombre imposé de cartes. La fiche de lecture limite les paragraphes à environ 65–75 caractères ; médias grands cadres pleine largeur utile lorsque pertinent. Les sections et titres respectent la hiérarchie validée (H1 48/34 px, H2 32/26, H3 24/21, texte 16) avec paliers mobiles/bureau, à éprouver à 360/768/1440 px et zoom. Le projet phare peut occuper toute la largeur, puis cartes de même famille ; pas de carrousel ni filtres dans les catalogues V1. L'option A retenue laisse plus d'espace aux captures et descriptions et garde les catalogues de quelques projets lisibles ; l'ordre manuel reste inchangé. L'option B à trois cartes desktop n'est pas retenue.

## 3. Navigation et structure commune

- En-tête : monogramme BM avec nom accessible « Accueil », destinations Accueil, Jeu vidéo, Web, Parcours, Contact ; mêmes liens sur chaque page et fiche. Le logo peut être accompagné de la signature si la largeur le permet.
- Bureau : en-tête compact (hauteur indicative 72 px), liens horizontaux ; choix validé : maintenu en haut au défilement (sticky, non superposé au contenu, arrière-plan opaque) à partir de 1024 px, avec réservation de place et scroll-margin pour ancres/focus. L'alternative statique sur toutes les tailles n'est pas retenue.
- Mobile/tablette : en-tête statique (~64 px), bouton « Menu » avec libellé et état aria-expanded, liste de liens verticale dépliable dans le flux. Clavier/Entrée/Espace, Échap referme et rend le focus au bouton ; fermeture après navigation. Aucun piège de focus ni menu disponible uniquement au survol. Si le focus est dans la liste lors de la fermeture, retour au bouton. Repli sous 1024 px (tester à 768).
- Lien d'évitement « Aller au contenu » visible au focus, premier élément navigable ; landmark header/nav/main/footer et titre principal. Lien exact courant avec aria-current=page, repère visuel cyan + soulignement/trait ; pour fiche transversale, pas de fausse destination courante : contexte explicite et liens vers les catalogues concernés.
- Pied de page : accès sobres aux destinations pertinentes et liens professionnels uniquement approuvés. Pas d'adresse personnelle, CV public, formulaire ou lien non vérifié. État introuvable : titre clair et lien Accueil, accès aux catalogues via navigation globale.
- Fil d'Ariane court facultatif sur les fiches (Accueil / domaine / réalisation), seulement si chemin cohérent et non ambigu ; pour réalisation transversale, privilégier liens de retour vers les deux catalogues plutôt qu'un faux parent.

## 4. Composants communs

Les noms servent à la discussion ; les interfaces et chemins de fichiers seront définis en session 03. Ne pas multiplier les variantes sans besoin.

| Composant | Variantes et règles |
| --- | --- |
| Action | Primaire : fond cyan, texte sombre #111720, rayon 8, min. 44 px, padding 12/16–20 ; secondaire : fond transparent/surface, texte clair ou cyan et contour fonctionnel #74889E ; lien texte : cyan, soulignement en contexte textuel. Un seul primaire dominant par groupe. Utiliser un lien pour naviguer, un bouton pour une action locale. |
| Carte projet | Une seule structure commune avec variante standard (verticale) et projet phare (composition côte à côte sur grand écran, empilée sinon). Surface, rayon 12/16, bordure décorative, contenu voir ci-dessous. Pas de liens imbriqués ni de boutons de démo sur carte. |
| En-tête de section | H2 et introduction si utile ; lien de destination facultatif, nommé explicitement. Pas de sur-titre générique redondant. |
| Étiquettes | Nature neutre (prototype, outil, application, étude de conception, projet fédérateur), état nommé (en cours, terminé, en pause, archivé), technologies neutres ; ne pas coder un état par couleur seule. Label de preuve distinct dans la fiche. Pas de pseudo-score ou pourcentage de maîtrise. |
| Bloc preuve/média | Figure avec légende, alternative textuelle, source/périmètre si utile, lien autorisé ; image ou vidéo réelle, schéma original validé. |
| Bloc technique | Titre, texte, liste, diagramme ou extrait autorisé ; défilement horizontal local pour code long, pas de débordement page ; nom de langue si utile, bouton copier seulement si implémenté et pertinent. |
| Fiche | En-tête, contribution, contexte, choix techniques, preuves, état/perspectives, liens contextuels, blocs adaptés. Pas de sections vides. |
| Groupe compétences | Intitulé, compétences concrètes et liens vers réalisations vérifiées ; aucun pourcentage fictif. |
| Parcours | Sections de synthèse et chronologie simple si pertinente, qualification/formation/expérience/projet distincts. |
| Contact | Liens professionnels publics autorisés, pas de formulaire ni CV téléchargeable. |

### Carte projet : composition validée

Si média disponible : aperçu 16:9 (prévoir ratio stable, poids maîtrisé) → nature et état libellés distinctement → titre H3 si H2 de section, ou niveau sémantique adapté → résumé (2–4 lignes indicatives, sans couper une information essentielle) → technologies utilisées/explicitement envisagées → lien explicite « Voir la fiche [titre] » (titre accessible, texte visible « Voir la fiche » si contexte clair). Sans média : même surface et contenu textuel, pas d'emplacement vide ni image factice en production. Pas de texte sur capture. Cartes alignées par rangée, lien en bas si espace suffisant, sans hauteur rigide ni troncature forcée. Toute information visible sans survol. Le projet phare reprend les mêmes champs, mais augmente l'espace réservé au média et à la description ; même lien, pas de seconde fiche.

### Statuts et preuves

Exemples génériques (pas d'attribution de statut à un projet réel) :

| Nature | État | Preuve |
| --- | --- | --- |
| Prototype | En cours | Vidéo autorisée vérifiée (périmètre indiqué) |
| Outil | Terminé | Schéma ou capture autorisés (périmètre indiqué) |
| Étude de conception | En pause | Documentation autorisée ; pas de code implémenté revendiqué |

Nature et état sur carte, preuve détaillée sur fiche, éventuellement indication de média disponible si réellement utile et vérifiée. Présentation validée : nature étiquette neutre, état libellé + point/icône neutre ou couleur sémantique utilisée avec prudence ; un prototype n'est ni un échec ni une alerte. Si état non vérifié, ne pas inventer : vérifier avant publication ou limiter/différer le contenu avec décision. La couleur succès d'interface n'est pas preuve d'un état réel. Liens vers dépôts privés, démos indisponibles, médias non autorisés : absents, non remplacés par des boutons désactivés.

## 5. États et mouvement

| État | Action primaire | Action secondaire / lien | Carte |
| --- | --- | --- | --- |
| Repos | Fond #62D9E8, texte #111720 | Contour nécessaire #74889E / cyan souligné | Surface #1A2532, contour décoratif #39495A |
| Survol | Fond #8BE7F1 | Surface relevée ou cyan plus clair, maintien du libellé | Surface #223142 ou contour fonctionnel, lien inchangé et lisible |
| Focus clavier | Anneau cyan 2 px, écart 3 px laissant voir le fond sombre, pas d'écrêtage | Même anneau (soulignement conservé) | Focus sur lien/action ; pas de tabulation supplémentaire sur article non interactif |
| Activation | Fond cyan principal + retour immédiat, sans déplacement de mise en page | Variation de surface et soulignement | Activation du lien ; pas d'action concurrente |
| Courant | Uniquement navigation/choix concernés : libellé, trait + attribut adapté | Idem | Pas d'état de sélection artificiel |
| Indisponible | Seulement contrôle réellement temporaire avec explication pertinente ; pas de lien sans destination | Idem | Omettre les actions externes non disponibles |

Transitions 120–180 ms, couleur, fond et contour ; pas de décalage structurel ni d'apparition essentielle au survol. Respect prefers-reduced-motion : retirer transitions non nécessaires et tout déplacement décoratif. Aucun autoplay vidéo, parallaxe ou animation d'entrée bloquante. Les ratios 02.3 couvrent les combinaisons nominales : texte sombre/cyan 10,80:1, texte sombre/cyan clair 12,68:1 ; cyan sur surface relevée 7,95:1, contour fonctionnel sur surface relevée 3,63:1. Anneau séparé du contrôle cyan par le fond sombre visible ; vérifier contraste réel, clipping et obstruction, notamment en-tête sticky, zoom et mobile. Pas de certification WCAG avant tests.

## 6. Médias

- Captures authentiques et autorisées uniquement. Carte : ratio 16:9 par défaut, recadrage modéré sans perte d'information essentielle ; fiche : ratio d'origine, object-fit contain pour interfaces/diagrammes/captures à lire, possibilité de voir un média plus grand via lien seulement si pertinent. Ne pas recadrer du texte technique pour remplir une carte.
- Figure avec légende utile, texte alternatif adapté, informations techniques lisibles et description textuelle de schémas complexes. Éviter les textes sur image ; fond opaque si nécessaire. Vidéo du prototype avec contrôle natif, affiche vérifiée si disponible, sous-titres ou résumé approprié, pas d'autoplay ; expliquer version, périmètre et limites de la preuve.
- Images dimensionnées (width/height ou ratio), formats optimisés adaptés, chargement différé hors écran lorsque pertinent. Pas de budget ni de mesure inventés.
- Maquettes 02.5/02.6 : blocs neutres explicitement libellés « emplacement de média, non preuve » si nécessaire ; production, présentation textuelle si aucune preuve visuelle autorisée. Pas de visuels générés présentés comme une réalisation.
- Les sources privées, le lore détaillé et le CV restent exclus ; preuves et liens à vérifier individuellement avant diffusion.

## 7. Validation des choix (2026-12-28)

Le propriétaire a validé les cinq choix de la session 02.4 :

1. Fondations : échelle 4/8, marges et largeur utile, arrondis modérés, surfaces et contours, cible 44 px.
2. Catalogues : option A — grille éditoriale (2 cartes bureau, 2 tablette, 1 mobile), projet phare plus large dans la même famille.
3. En-tête : sticky bureau uniquement, statique avec menu dépliable en mobile/tablette ; navigation globale et états accessibles.
4. Composants et variantes : actions, cartes commune et phare, sections/fiches adaptées, distinction nature/état/preuve, parcours et contact.
5. États interactifs, animations et médias : règles validées au niveau conception, contrôles sur maquettes puis interface réelle.

Sortie de 02.4 : choix approuvés ; cohérence avec F01–F07, C02–C06 et Q01–Q02 vérifiée par revue documentaire. Les maquettes desktop/mobile (02.5–02.6), vérifications à 360/768/1440, clavier, focus, zoom, licences/fichiers de polices et mesures réelles restent à faire. La grille validée repose sur des largeurs calculées, pas un test de rendu. Aucun build, composant React, Tailwind ni dépendance n'a été ajouté. Prochaine étape : 02.5 — maquettes desktop. La version 0.1.1 est une référence de conception validée, non une charte finale ni une implémentation testée.
