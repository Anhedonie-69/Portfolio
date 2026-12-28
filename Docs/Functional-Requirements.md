# Cahier des charges fonctionnel — Portfolio

Version : 0.2.0  
Statut : consolidation des décisions 01.1–01.6 ; proposition à valider en 01.7 avant version 1.0.0  
Date : 2026-12-28

## 1. Périmètre

Références : [vision](Project-Vision.md), [conception fonctionnelle](Session-01-Functional-Design.md), [registre des décisions](DecisionLog.md) et [ADR-001](ADR-001-Technology-Stack.md).

- Portfolio unique en français, positionnement « Développeur logiciel junior », jeu vidéo prioritaire et web directement accessible. Anglais ultérieurement.
- Navigation : Accueil, Jeu vidéo, Web, Parcours, Contact ; fiches projets partageables et liées, données et composants communs.
- Projet RPG fédérateur, quatre fiches individuelles associées, quatre projets web complémentaires conservés ; Alpine et Cagnotte prioritaires parmi ces derniers. Voir l'inventaire fonctionnel pour les priorités de présentation. Les projets transversaux ont une fiche unique.
- Présentation courte de l'univers ; lore détaillé, prologue, sources privées et CV exclus de la diffusion publique. Refonte du CV et candidatures traitées séparément.
- Site statique React, Vite et Tailwind CSS, hébergement GitHub Pages conservé. Stratégie de routage, versions, architecture précise et déploiement à valider avant leur mise en oeuvre.
- Direction artistique hybride tech moderne et studio créatif, monogramme BM à moderniser ; design précis à définir en session 02.
- Les décisions fonctionnelles sont validées jusqu'à 01.6 ; les critères ci-dessous sont proposés pour approbation en 01.7. Aucune implémentation ni validation de la future interface n'a été effectuée.

## 2. Exigences fonctionnelles

Les identifiants F01–F08 reprennent ceux de la vision. P1 : nécessaire à la première publication ; P2 : amélioration conditionnelle, qui peut être différée. Ces priorités d'exigences sont distinctes des niveaux de mise en avant des réalisations dans l'inventaire. Les médias et liens individuels restent soumis à vérification et autorisation.

| ID | Priorité | Fonction | Critère d'acceptation proposé |
| --- | --- | --- | --- |
| F01 | P1 | Accueil professionnel | Intitulé exact, accroche technique, deux accès directs aux domaines depuis l'introduction, étude fédératrice en premier, sélection courte de réalisations, profil relié aux preuves, accès au parcours et au contact. |
| F02 | P1 | Navigation | Cinq destinations principales disponibles depuis toutes les pages et fiches ; retour accueil via monogramme ; indication de la section courante lorsque pertinente ; navigation clavier et mobile ; liens contextuels et état introuvable utile. |
| F03 | P1 | Réalisations | Deux catalogues distincts en grille simple et ordre manuel, cartes communes comportant titre, résumé, nature, état et technologies pertinentes ; une adresse de fiche unique par réalisation, même si affichée dans les deux domaines. |
| F04 | P1 | Études de cas | Étude fédératrice reliant les réalisations ; fiches à structure commune et blocs adaptés, contexte, contribution réelle, choix techniques, preuves disponibles, état et limites. Distinguer conception, travail effectué et perspectives. |
| F05 | P1 | Médias | Captures authentiques et schémas autorisés ; vidéo du prototype à préparer et intégrer si vérifiée et autorisée. Légendes et alternatives textuelles, contrôle de lecture et résumé ou sous-titres appropriés. En l'absence de média, présentation textuelle honnête, aucun média factice ou lien vide. |
| F06 | P1 | Parcours et compétences | Page dédiée et hybride : qualification vérifiée, synthèse du parcours et des expériences, compétences regroupées et reliées aux réalisations ; distinction formation, expérience et projets personnels. |
| F07 | P1 | Contact et CV | Page Contact dédiée, sans formulaire ; uniquement liens professionnels publics approuvés et vérifiés. Aucun CV public ni lien de téléchargement ; CV réservé aux candidatures. |
| F08 | P1 | Partage et navigation directe | Chaque page et fiche publiées s'ouvrent directement et après rechargement sur l'hébergement cible ; les projets transversaux ont une seule fiche ; destination introuvable traitée utilement. |
| F09 | P2 | Filtres de projets | Différé en première version ; si la taille du catalogue le justifie ultérieurement, filtres accessibles, possibilité de réinitialiser et état vide explicite. |
| F10 | P2 | Démonstrations complémentaires | Liens vers builds, démonstrations web et extraits de code seulement lorsqu'ils fonctionnent et sont autorisés ; sinon absents. Aucun accès à un dépôt privé n'est requis. |

## 3. Exigences non fonctionnelles

| ID | Sujet | Vérification prévue |
| --- | --- | --- |
| Q01 | Responsive | Parcours testés à 360, 768, 1440 px, sans débordement horizontal non intentionnel ni contenus essentiels masqués ; liens et médias accessibles. |
| Q02 | Accessibilité | Navigation clavier complète, focus visible, menus utilisables, contrastes, titres sémantiques, alternatives textuelles, réduction des animations selon les préférences ; contrôles automatiques et manuels. |
| Q03 | Performance | Images dimensionnées et optimisées, chargement différé adapté ; mesurer les pages principales sur build de production et fixer des budgets après mesure de référence, avant publication. |
| Q04 | Référencement | Titres et descriptions adaptés aux pages, structure sémantique et comportement des liens directs vérifiés. |
| Q05 | Qualité logicielle | Dépendances versionnées, installation et build reproductibles ; tests pertinents et rapport des résultats. |
| Q06 | Confidentialité | Inventaire avec disponibilité, vérification et autorisation de diffusion distinctes ; vérifier fichiers, médias, métadonnées et liens avant intégration ; aucun secret, source privée, CV ni donnée personnelle supplémentaire dans les branches publiques. |
| Q07 | Hébergement | Avant migration publique : vérifier la stratégie de déploiement, les liens directs et rechargements sur un environnement de validation autorisé, le plan de retour arrière et l'accord explicite du propriétaire ; vérifier ensuite le site effectivement publié. |

## 4. Critères d'acceptation des parcours

Les parcours U01–U05 sont définis dans [la conception fonctionnelle](Session-01-Functional-Design.md). Les critères C01–C06 sont des objectifs à vérifier, non des résultats déjà obtenus. Une action est l'activation d'un lien ou bouton, le défilement n'étant pas compté.

| ID | Contrôle | Méthode proposée |
| --- | --- | --- |
| C01 | En moins de 30 secondes, repérer le positionnement et un projet pertinent depuis l'accueil | Parcours chronométré à partir de la page d'accueil ; consigner scénario, temps et résultat (objectif, pas mesure acquise). |
| C02 | Accéder à chacun des deux domaines en une action depuis l'accueil | Suivre les liens de l'introduction ; vérifier leurs destinations. |
| C03 | Atteindre une étude de cas principale en deux actions max ; accès direct partageable | Compter les activations depuis l'accueil ; ouvrir une adresse de fiche directement et la recharger sur l'hébergement cible. |
| C04 | Statut réel, contribution et preuve lorsqu'elle existe sur chaque fiche principale | Relire chaque fiche contre l'inventaire de vérification ; contrôler le statut, la contribution, la provenance et les limites de chaque preuve. |
| C05 | Revenir à l'accueil et rejoindre le parcours/contact depuis toute page principale et fiche | Parcourir la navigation globale et les liens contextuels ; vérifier l'absence d'impasse. |
| C06 | Parcours utilisables au clavier et sur les tailles d'écran prévues | Répéter C02–C05 au clavier et aux largeurs Q01 ; vérifier focus, menus, liens, médias et absence d'information essentielle accessible uniquement au survol. |

## 5. Périmètre différé et conditions de publication

- Hors périmètre initial : CMS, back-end, compte, blog, analytics, multilingue et animations complexes ; filtres et démonstrations complémentaires conditionnels.
- Les textes, contributions, statuts, liens et médias exacts demeurent soumis à contrôle et autorisation. La sélection des neuf fiches est validée comme périmètre de travail, non comme permission de publication. Si un contenu ne peut être suffisamment vérifié ou autorisé, le limiter à ce qui est approuvé ou le différer avec décision documentée. Ne jamais publier un emplacement temporaire comme une preuve réelle.
- Les maquettes, le routage, la structure des routes, les dépendances, les budgets de performance et la stratégie de publication et retour arrière restent à préciser et valider aux sessions pertinentes.
- La première version ne sera publiée qu'après validation des exigences P1 et Q01–Q06, des contrôles de parcours, des contenus et des préconditions de migration Q07 ; les contrôles sur le site effectivement publié seront effectués à la suite de la migration autorisée. Toute anomalie bloquante ou dérogation doit être documentée et soumise au propriétaire.

## 6. Plan de validation

| Étape | Contrôle prévu |
| --- | --- |
| 02 — Design | Relire les maquettes desktop/mobile avec F01–F07, C02–C06, Q01–Q02 ; vérifier la cohérence avec les décisions sans déclarer un test logiciel réussi. |
| 03 — Socle | Vérifier installation, build, navigation directe et automatisation de tests pertinentes (F02, F08, Q05). |
| 04 — Intégration | Vérifier chaque fiche et média, contribution, statuts, autorisations, lien et exactitude (F03–F07, F10 si applicable, Q06). |
| 05 — Validation | Exécuter les contrôles C01–C06 et F01–F10 applicables, Q01–Q06 ; consigner environnement, méthode, résultat, anomalies et vérifications non effectuées. |
| 06 — Publication | Valider Q07 et F08 sur l'hébergement cible, vérifier le build déployé, les parcours principaux, les liens et la possibilité de retour arrière. |

Pour chaque exigence, consigner méthode, données de test, environnement, résultat (non testé / réussi / échec / non applicable justifié), anomalies et éventuelle correction. Une fonctionnalité n'est pas validée uniquement parce qu'elle est implémentée. Aucune valeur de performance, de couverture ou de réussite de test n'est revendiquée à ce stade.

L'approbation du présent cahier des charges porte sur le périmètre et les critères de vérification, pas sur les résultats de tests futurs ni sur l'autorisation de publier les contenus individuels.
