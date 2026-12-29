# Feuille de route — refonte du portfolio

Version : 0.1.39  
Statut : feuille de route initiale validée ; détail des sessions à préciser progressivement  
Date : 2026-12-29

Les sessions décrivent des livrables et des points de validation, pas des échéances ni des estimations de temps.

| Session | Objectif | Livrable / critère de passage | État |
| --- | --- | --- | --- |
| 00 — Initialisation | Auditer, fixer la vision et organiser les travaux | Audit, décisions, documentation, validation du cadre | Terminée — clôture validée par le propriétaire |
| 01 — Conception fonctionnelle | Structurer les parcours, les contenus et la navigation | Arborescence et exigences v1 approuvées ; sélection des contenus et suivi des autorisations | Terminée — clôture validée par le propriétaire |
| 02 — Design | Définir l'identité et les composants visuels | Maquettes desktop/mobile, palette, typographie, monogramme, états et interactions validés | En cours — 02.6.6 produite, validation finale attendue |
| 03 — Socle et implémentation | Initialiser React/Vite/Tailwind, configurer routage, composants et pages | Build local reproductible, pages principales et navigation opérationnelles | À faire |
| 04 — Intégration des réalisations | Présenter les projets et les preuves techniques disponibles | Fiches et médias approuvés, statuts exacts, liens et contenus réels | À faire |
| 05 — Validation | Tester le site, ses parcours et le build de production | Rapport des tests, anomalies, contrôles responsive/accessibilité/performance et liens | À faire |
| 06 — Publication | Préparer et effectuer la migration autorisée | Workflow testé, stratégie de retour arrière, validation explicite, site public vérifié | À faire |
| 07 — Maintenance | Mettre à jour le portfolio après publication | Processus simple de mise à jour et de validation | À faire |

## Session 00 — clôture

- 00.1 : environnement et publication actuelle vérifiés.
- 00.2 : audit statique réalisé.
- 00.3 : audit bureau initial réalisé, limites documentées.
- 00.4 : cinq orientations validées ; détails fonctionnels et visuels encore ouverts.
- 00.5 : documentation structurante rédigée et cadre initial validé.
- 00.6 : clôture approuvée par le propriétaire ; point de reprise consigné pour la session 01.

## Session 01 — conception fonctionnelle

Voir [le plan détaillé de conception fonctionnelle](Session-01-Functional-Design.md). Les étapes 01.1 à 01.6 sont terminées : parcours utilisateurs, arborescence, navigation, accueil, catalogues, fiches, parcours professionnel, contact et sélection des contenus validés. Le CV et le lore détaillé restent privés. L'étape 01.7 est terminée : [cahier des charges v1.0.0](Functional-Requirements.md), critères d'acceptation, périmètre et clôture approuvés par le propriétaire. Les médias et autorisations exactes restent à préparer et vérifier avant intégration.

## Session 02 — design

Voir [le plan détaillé de la session et les pistes de direction artistique](Session-02-Visual-Design.md). L'étape 02.1 est terminée : direction Studio logiciel, thème sombre et principes visuels validés. L'étape 02.2 est terminée : direction C — Emblème ouvert, monochrome clair avec accent cyan facultatif, déclinaisons, favicon compact, géométrie et espacement corrigé de la [planche vectorielle v0.2](Design/Monogram/bm-preview.svg) validés ; clôture approuvée par le propriétaire. 02.3 terminée au niveau conception : palette B cyan et ambre, Space Grotesk + Inter, hiérarchie et hébergement local validés ; contrastes calculés, intégration et vérifications des fichiers de polices à réaliser. 02.4 terminée au niveau conception : [design system v0.1.1](Design/Design-System.md) validé (fondations, grille éditoriale A, navigation sticky bureau/statique mobile, composants et variantes, états et médias). 02.5 terminée au niveau conception : [accueil desktop v0.1 validé au niveau conception (02.5.1)](Design/Mockups/Desktop/README.md), planche rendue et relue ; 02.5.2 terminée au niveau conception — catalogues Jeu vidéo et Web v0.1 validés, structure, ordres, carte transversale avec fiche unique et présentation des cartes approuvés ; planches rendues et relues. 02.5.3 terminée au niveau conception — étude fédératrice et fiche individuelle v0.1 validées, cinq choix approuvés ; planches rendues et relues. 02.5.4 — cinq orientations préliminaires validées ; Parcours et Contact v0.1 réalisés, planches rendues et relues, deux compositions validées sans modification ; prochaine étape : 02.6 — maquettes mobile. Maquettes mobile en 02.6. Tests de rendu et d'intégration à venir.

## Dépendances

Les maquettes dépendent des parcours et contenus. L'implémentation ne débute qu'après approbation des choix structurants et de la stratégie de routage. La collecte de captures peut avancer indépendamment. Les dates, contenus privés et éventuelles démarches externes ne sont pas inclus dans ce dépôt public.


02.5.5 : cinq orientations préliminaires validées (composition centrée, code 404 typographique, message neutre, retour accueil prioritaire, accès aux deux catalogues). Maquette v0.1 SVG 1440 × 900 et HTML autonome ; conteneur 720 px, navigation commune sans état actif. Liens illustratifs. Revue statique des sources uniquement ; rendu SVG et navigateur, focus et routage non testés. Composition validée sans modification par le propriétaire.


**Clôture 02.5 —** 02.5.5 : maquette 404 desktop v0.1 validée sans modification. Les huit compositions desktop sont approuvées. Prochaine étape : 02.6 — maquettes mobile. Les sources SVG/HTML restent inchangées ; rendu 404, tests navigateur, accessibilité et routage restent à vérifier. Aucun changement applicatif ni publication.

**02.6 — maquettes mobiles.** 02.6.1 : les sept orientations préliminaires sont validées par le propriétaire ; composants communs v0.1 (planche SVG et prototype HTML autonome) validés sans modification : en-tête, actions, carte, sommaire, pied de page et cohérence générale. Référence 360 px, contrôles complémentaires 320/390/768 px ; navigation statique dans le flux, cartes en colonne, sommaire intégré, pied de page compact, échelle et marges validées. SVG rendu et relu ; HTML et JS analysés, ancres locales contrôlées et logique du menu vérifiée sur DOM simulé. Rendu HTML et interactions navigateur non contrôlés par l'assistant (Chromium indisponible). Essai local du prototype HTML rapporté concluant par le propriétaire ; navigateur, dimensions et couverture exacte des essais non précisés. Les contrôles exhaustifs multi-largeurs, clavier, focus, contraste et accessibilité restent à effectuer. Aucun code du site modifié. [Maquettes mobiles](Design/Mockups/Mobile/README.md). Séquence : 02.6.1 composants ; 02.6.2 accueil ; 02.6.3 catalogues ; 02.6.4 fiches ; 02.6.5 parcours/contact ; 02.6.6 404 ; 02.6.7 contrôles et clôture. Prochaine étape : 02.6.2.

02.6.2 : les six orientations préliminaires sont validées par le propriétaire ; accueil mobile v0.1 validé sans modification sur les six points de composition. Introduction et deux actions empilées, projet phare avec média supérieur, deux cartes en colonne (prototype puis application RPG web), profil et trois groupes de compétences liés, contact et pied de page, rythme vertical de 48 px. Planche SVG 360 × 3566 rendue et relue ; HTML autonome à ancres illustratives, en-tête, pied de page et script du menu réutilisés à l’identique. Structure, ancres et logique isolée vérifiées ; aucun rendu navigateur effectué (Chromium indisponible). Désignations génériques et médias neutres, aucun contenu privé ni changement du site. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.3.

02.6.3 : les six orientations préliminaires sont validées par le propriétaire ; deux catalogues mobiles v0.1 validés sans modification sur les six points de composition. Introduction et projet phare, quatre cartes complémentaires dans l’ordre desktop approuvé, grille 1 colonne mobile / 2 tablette, application RPG web transversale sans nouvelle fiche, navigation et rythme communs. SVG 360 × 3189 (Jeu vidéo) et 360 × 3040 (Web) rendus et relus ; deux HTML autonomes avec navigation locale inter-maquettes et ancres de fiche illustratives. Structure, ordre, liens locaux et logique isolée du menu vérifiés ; rendu navigateur non effectué (Chromium indisponible). Désignations génériques, médias neutres, technologies déclarées à revérifier ; aucun changement du site. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.4.

02.6.4 : les six orientations préliminaires sont validées par le propriétaire ; étude fédératrice et fiche individuelle mobiles v0.1 validées sans modification sur les six points de composition. Introduction puis média, vision et quatre cartes textuelles ; fiche type prototype, métadonnées et sommaire dans le flux, schéma conceptuel vertical, systèmes, décisions, preuves et perspectives. SVG 360 × 3553 et 360 × 3731 rendus et relus ; deux HTML autonomes avec sommaire à ancres et navigation locale. Structure, ancres, liens locaux et logique isolée du menu vérifiés ; rendu navigateur non effectué (Chromium indisponible). Désignations génériques, médias neutres, aucun contenu privé ni changement du site. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.5.

02.6.5 : Les six orientations préliminaires sont validées par le propriétaire ; pages Parcours et Contact mobiles v0.1 validées sans modification sur les six points de composition. Parcours : introduction et qualification, quatre groupes de compétences liés aux réalisations en une colonne, chronologie verticale de trois catégories illustratives, accès aux catalogues et au contact. Contact : trois canaux indicatifs sans liens externes ni formulaire, accès au parcours et aux catalogues. SVG 360 × 3040 et 360 × 1146 rendus et relus ; deux HTML autonomes avec navigation locale, structure, ancres et logique isolée du menu vérifiées. Rendu navigateur non effectué (Chromium indisponible). Informations et dates à confirmer, CV réservé aux candidatures ; aucun nouveau contenu privé ni changement du site. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape : 02.6.6.

02.6.6 : Les six orientations préliminaires sont validées par le propriétaire ; page introuvable mobile v0.1 produite, en attente de validation finale. Panneau centré avec angles cyan, code 404 à 96 px à 360 px, titre 34 px et message neutre, retour à l’accueil pleine largeur, deux liens secondaires empilés, en-tête et pied de page communs sans état de page active. SVG 360 × 891 rendu et relu ; HTML autonome, liens locaux, structure et logique isolée du menu vérifiés. Rendu navigateur non effectué (Chromium indisponible). Aucun changement de site, routage ou déploiement. Voir [Maquettes mobiles](Design/Mockups/Mobile/README.md). Prochaine étape après validation finale : 02.6.7.
