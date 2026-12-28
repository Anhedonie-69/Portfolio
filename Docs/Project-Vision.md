# Portfolio — Vision du projet

Version : 0.1.1  
Statut : orientations de vision validées par le propriétaire ; exigences détaillées, maquettes et architecture à valider  
Date : 2026-12-28  
Périmètre : refonte du portfolio public

## 1. Objectif

Présenter un profil de développeur en début de parcours professionnel dans le logiciel, capable de valoriser ses réalisations en développement web et en programmation de jeux vidéo (Unity/C#).

Le portfolio doit permettre à un recruteur de comprendre rapidement le profil, de consulter des preuves concrètes de compétences et d'approfondir les projets les plus pertinents pour son métier. Il reste généraliste : le jeu vidéo bénéficie de la première place sur l'accueil et dans la sélection des projets, tandis que le développement web reste clairement visible et directement accessible.

## 2. Décisions actées

- Refonte dans la branche `feature/portfolio-redesign`.
- React, Vite et Tailwind CSS ; conservation de GitHub Pages (voir [ADR-001](ADR-001-Technology-Stack.md)).
- Ne pas modifier main ni les paramètres de déploiement avant validation explicite de la migration.
- Documentation et points de reprise versionnés.

### Orientations validées le 2026-12-28 (session 00.4)

| Sujet | Décision |
| --- | --- |
| Positionnement | Développeur logiciel junior |
| Hiérarchie des domaines | Jeu vidéo en premier, développement web toujours visible |
| Direction artistique | Hybride A + B : tech moderne et studio créatif |
| Identité graphique | Moderniser le monogramme BM |
| Langues | Français en première version, anglais ultérieurement |

Ces choix fixent la direction générale, sans valider une maquette, une palette précise, un logo définitif ou une architecture de navigation. Les autres orientations et exigences ci-dessous restent des propositions jusqu'à leur validation.

## 3. Publics et parcours

| Public | Besoin principal | Parcours proposé |
| --- | --- | --- |
| Studio de jeux vidéo | Gameplay, outils, interfaces et qualité technique | Accueil → projets Unity/C# → étude de cas |
| Recruteur web | Technologies, réalisations, qualification | Accueil → projets web → étude de cas |
| Responsable technique | Contribution réelle, architecture, arbitrages, validation | Fiche projet → preuves et limites |
| Recruteur généraliste | Profil professionnel et parcours clair | Accueil → parcours → CV adapté |

Objectif éditorial proposé : comprendre le profil et identifier une réalisation pertinente en moins de 30 secondes. Ce délai est un objectif de conception à vérifier, pas une mesure acquise.

## 4. Arborescence proposée

- Accueil : présentation courte, deux domaines, sélection de réalisations, accès au parcours.
- Projets : catalogue et filtres par domaine (jeu vidéo / web), sélection des projets phares.
- Étude de cas : page individuelle pour chaque réalisation qui le justifie.
- Parcours : formation, expérience et compétences illustrées.
- Contact : moyens de contact et CV approuvés pour publication, sans ajout de données personnelles non nécessaires.

L'accès aux domaines doit être possible depuis l'accueil ; un catalogue commun évite de dupliquer le site. Une adresse directe, partageable et compatible avec GitHub Pages doit exister pour chaque page utile. Le choix du routage reste ouvert.

## 5. Modèle éditorial des projets

Chaque fiche présente, selon les éléments disponibles :
1. Titre, résumé, domaine, statut réel et technologies effectivement utilisées.
2. Objectif et contexte, rôle/contribution précise.
3. Démonstration authentique (captures, courte vidéo ou lien de démo lorsque disponible).
4. Une ou deux problématiques techniques, choix et compromis.
5. Validation : tests, résultats, limites connues et enseignements.
6. Liens vers des sources accessibles et autorisées.

Distinguer explicitement prototype, développement en cours, conception et réalisation achevée. Aucun résultat de test, benchmark ou fonctionnalité non vérifié ne sera présenté comme acquis. Les contenus non disponibles seront préparés hors ligne ou omis de la version publique, sans faux lien ni fausse démonstration.

## 6. Exigences fonctionnelles proposées

| ID | Exigence | Critère d'acceptation proposé |
| --- | --- | --- |
| F01 | Présentation du profil à jour | Titre professionnel, positionnement et accès aux deux domaines visibles sur l'accueil |
| F02 | Navigation globale | Accès aux sections principales depuis chaque page, y compris au clavier et sur mobile |
| F03 | Catalogue des projets | Les deux domaines sont distingués ; chaque projet est identifié et catégorisé |
| F04 | Études de cas | Chaque projet phare dispose d'une page avec contribution, preuves et état réel |
| F05 | Médias | Captures lisibles ; vidéos contrôlables, sous-titres ou résumé textuel si pertinent ; pas de lecture automatique avec son |
| F06 | Parcours et compétences | Les compétences annoncées correspondent à des réalisations ou à une formation identifiées |
| F07 | Contact et CV | Liens fonctionnels vers uniquement les informations autorisées ; aucun formulaire ne nécessitant de backend en première version |
| F08 | Partage | Un lien direct vers chaque page de projet fonctionne après rechargement sur l'hébergement cible |

## 7. Qualité et direction visuelle proposées

- Interface professionnelle, sobre, contemporaine et personnelle ; ne pas transformer le portfolio en jeu ni imiter l'interface d'un studio.
- Direction artistique retenue : associer une esthétique tech moderne à une dimension éditoriale de studio créatif. Explorer une palette sombre, des accents cyan et des tonalités plus chaleureuses ; moderniser le monogramme BM. Palette, typographie et dessin du monogramme restent à définir et valider sur maquettes.
- Utiliser des captures réelles des réalisations plutôt que des visuels décoratifs trompeurs.
- Responsive : vérifier les parcours à 360, 768 et 1440 px, sans débordement horizontal non intentionnel.
- Accessibilité : ordre de tabulation logique, focus visible, contrastes suffisants, textes alternatifs pertinents, respect de la réduction de mouvement ; vérifier les parcours manuellement et avec un outil automatisé.
- Performance : images optimisées, chargement différé approprié, éviter les dépendances inutiles et les vidéos lourdes au chargement initial.
- SEO : titres/descriptions distincts, hiérarchie des titres, liens explicites et partage des pages.
- Langue française en première version (validé) ; version anglaise ultérieurement, hors périmètre initial.
- Ne pas publier de documents privés, sources privées, données confidentielles ou coordonnées personnelles supplémentaires. Vérifier l'autorisation de chaque média, extrait de code et CV avant publication.

## 8. Périmètre de la première publication

Priorité : accueil, catalogue des deux domaines, études de cas principales, parcours et navigation responsive. Les contenus réellement disponibles déterminent les fiches publiées.

Hors périmètre initial proposé : CMS, back-end, compte utilisateur, blog, analytics, multilingue et animations complexes. Ces fonctionnalités ne seront ajoutées que si un besoin concret est validé.

## 9. Questions à trancher

- Formulation détaillée de l'accroche professionnelle et organisation du contenu selon la hiérarchie validée.
- Charte visuelle détaillée : palette, typographie, monogramme modernisé et maquettes.
- Contenus et médias réellement autorisés à paraître, ainsi que choix des CV publics.
- Stratégie de routage, arborescence technique, dépendances et workflow de déploiement.
- Maquettes et critères de validation détaillés.

## 10. Étapes suivantes

Les cinq orientations de vision sont validées. Consolider les règles de collaboration, la feuille de route et les exigences détaillées, puis réaliser et valider les maquettes. Ne pas initialiser le projet React avant accord sur le périmètre et les choix techniques structurants.
