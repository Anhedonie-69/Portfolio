# Feuille de route — refonte du portfolio

Version : 0.1.9  
Statut : feuille de route initiale validée ; détail des sessions à préciser progressivement  
Date : 2026-12-28

Les sessions décrivent des livrables et des points de validation, pas des échéances ni des estimations de temps.

| Session | Objectif | Livrable / critère de passage | État |
| --- | --- | --- | --- |
| 00 — Initialisation | Auditer, fixer la vision et organiser les travaux | Audit, décisions, documentation, validation du cadre | Terminée — clôture validée par le propriétaire |
| 01 — Conception fonctionnelle | Structurer les parcours, les contenus et la navigation | Arborescence et exigences v1 approuvées ; sélection des contenus et suivi des autorisations | Terminée — clôture validée par le propriétaire |
| 02 — Design | Définir l'identité et les composants visuels | Maquettes desktop/mobile, palette, typographie, monogramme, états et interactions validés | Prochaine session — à ouvrir |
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

## Session 02 — prochaine étape

Direction artistique et références visuelles, modernisation du monogramme BM, palette et typographie, composants visuels, maquettes desktop et mobile, validation de l'identité. Le plan détaillé et les décisions visuelles seront proposés à l'ouverture ; cette liste ne constitue pas un design validé.

## Dépendances

Les maquettes dépendent des parcours et contenus. L'implémentation ne débute qu'après approbation des choix structurants et de la stratégie de routage. La collecte de captures peut avancer indépendamment. Les dates, contenus privés et éventuelles démarches externes ne sont pas inclus dans ce dépôt public.
