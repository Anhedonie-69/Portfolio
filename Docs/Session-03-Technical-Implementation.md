# Session 03 — Socle et implémentation

Version : 0.1.0  
Statut : plan approuvé ; 03.1 en cours, choix technologiques détaillés à valider  
Date : 2026-12-29  
Référence de départ : ac4535960170998c07106d8fecc62560c3c8a7a8

## 1. Objectif et cadre

Transformer les compositions visuelles validées en une application accessible, maintenable et reproductible sur la branche `feature/portfolio-redesign`. Références : [cahier des charges v1.0.0](Functional-Requirements.md), [Design-Handoff v0.1.1](Design/Design-Handoff.md), [ADR-001](ADR-001-Technology-Stack.md), [feuille de route](Roadmap.md) et [règles de collaboration](../AGENTS.md).

Le propriétaire valide les six orientations préliminaires : neuf sous-étapes ; séparation décisions techniques et implémentation ; conservation de React, Vite, Tailwind CSS et GitHub Pages ; intégration des pages à partir des maquettes validées ; report des contenus définitifs à la session 04 ; préservation de main et du site publié.

Les maquettes guident l'implémentation ; le contenu définitif, les médias et preuves autorisés sont intégrés en session 04, la recette exhaustive en 05 et la publication autorisée en 06. Le CV et le lore détaillé restent privés. Pas de modification de main ni de configuration Pages, pas de déploiement, pas de dépendance sans validation. Les points A01–A05 et contrôles reportés du Design-Handoff sont maintenus.

## 2. Plan validé

| Étape | Objet | Livrable / critère de passage | État |
| --- | --- | --- | --- |
| 03.1 | Environnement et choix technologiques | Environnement rapporté, langage et versions/dépendances validés, politique de reproductibilité | En cours — plan approuvé, choix détaillés ouverts |
| 03.2 | Architecture de l’application | Arborescence, composants, données, conventions et stratégie de tests approuvés | À faire |
| 03.3 | Routage et compatibilité GitHub Pages | Stratégie de routes et accès directs/rechargements/404, base et compilation validées | À faire |
| 03.4 | Initialisation du projet | Configuration React/Vite/Tailwind validée et premier build reproductible | À faire |
| 03.5 | Intégration du design system | Jetons, polices locales avec licences, monogramme, favicon, styles globaux et responsive | À faire |
| 03.6 | Composants communs | En-tête, navigation, pied de page, actions, carte, sommaire réutilisables et accessibles | À faire |
| 03.7 | Intégration des pages | Huit compositions de référence avec adaptation responsive, données de démonstration et navigation effective | À faire |
| 03.8 | Vérifications techniques | Installation, build, routes, responsive, accessibilité et tests pertinents documentés ; F02/F08/Q05 | À faire |
| 03.9 | Validation et clôture | Bilan, anomalies et limites, documentation et reprise de 04 approuvés | À faire |

Les sous-étapes peuvent être subdivisées après accord ; leur ordre évite d'initialiser avant la validation des choix structurants.

## 3. Étape 03.1 — état de l’environnement

Le propriétaire rapporte : branche feature/portfolio-redesign, sortie vide de git status --short, HEAD ac45359, Node.js v24.11.0 et npm 11.6.1. La branche et le HEAD distant correspondent à ce retour ; main est inchangée. Version de Git non communiquée ; les commandes Git rapportées fonctionnent. Absence de changements locaux déduite de la sortie rapportée, pas de contrôle indépendant du poste.

| Élément | Valeur constatée ou rapportée | État |
| --- | --- | --- |
| Branche de travail | feature/portfolio-redesign | Rapportée et vérifiée côté GitHub |
| HEAD | ac45359 | Rapporté et vérifié côté GitHub |
| État de travail | sortie git status --short vide | Rapporté |
| Node.js | 24.11.0 | Rapporté ; compatible avec l'exigence Node documentée de Vite, mise à jour de la ligne LTS proposée |
| npm | 11.6.1 | Rapporté ; gestionnaire candidat |
| Git | Fonctionnement des commandes rapporté | Version exacte à communiquer si nécessaire |

Les chemins locaux ne sont pas publiés. Aucun accès indépendant au poste, installation, test de compilation ou audit complet de dépendances n'a été effectué.

## 4. Propositions à valider (aucune implémentation)

| Sujet | Proposition | Motif / condition |
| --- | --- | --- |
| Node.js | Conserver la ligne 24 LTS ; passer à une version corrective récente avant initialisation (au minimum 24.24.0 si toujours appropriée) | La version actuelle satisfait le prérequis Node de Vite ; la version 24.24.0 corrige des problèmes de sécurité. Vérifier la version disponible et relever Node/npm après mise à jour. |
| Gestionnaire de paquets | npm 11, dans une version compatible fournie avec la version de Node choisie | Déjà utilisé sur le poste, pas de nouveau gestionnaire nécessaire. |
| Langage | Option A : TypeScript strict (recommandé) ; option B : JavaScript moderne | TypeScript explicite les données de réalisation et props et permet un contrôle statique. JavaScript réduit la charge initiale. Ne pas imposer TypeScript sans choix du propriétaire. |
| Interface et build | React + React DOM 19, mêmes versions exactes ; Vite 8 et plugin React officiel compatible | Versions stables maintenues, modèle statique ; pas de serveur applicatif ni React Compiler par défaut. |
| Styles | Tailwind CSS 4 avec `@tailwindcss/vite` ; configuration des jetons CSS en 03.5 | Intégration officielle et cohérente avec l’ADR-001. |
| Versions / reproductibilité | Vérifier versions stables, contraintes engines et peerDependencies dans le registre npm ; valider les versions directes exactes avant 03.4. Versionner package.json et package-lock.json ; npm ci pour les installations reproductibles ; noter versions Node/npm. | Éviter les préversions et mises à jour implicites, séparer dépendances applicatives et outillage, ne pas versionner node_modules. |
| Qualité | ESLint adapté au langage ; si TypeScript, contrôle de types explicite en plus du build ; formatage et stratégie de tests à valider en 03.2 | Vite transforme le TypeScript sans vérifier les types. Pas de bibliothèque de state management, kit d’interface, CMS ou service externe par défaut. |

Le choix précis du routeur et des outils de test attend 03.2–03.3. Aucun numéro de version de dépendance n'est définitivement arrêté à cette étape ; les candidats doivent être confirmés au registre par les métadonnées et les choix du propriétaire avant toute installation. Pas de lancement de `npm create vite` dans le dépôt existant sans stratégie approuvée de préservation des sources.

Références officielles consultées le 2026-12-29 :
- [Node.js — calendrier des versions](https://nodejs.org/en/about/previous-releases) ; [24.24.0, version de sécurité](https://nodejs.org/en/blog/release/v24.24.0/).
- [Vite — démarrage et compatibilité Node](https://vite.dev/guide/) ; [versions maintenues](https://vite.dev/releases) ; [contrôle de types](https://vite.dev/guide/features.html#typescript).
- [React — versions](https://react.dev/versions) ; [TypeScript](https://react.dev/learn/typescript).
- [Tailwind CSS — intégration Vite](https://tailwindcss.com/docs/installation/using-vite).
- [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/).

## 5. Point de reprise

Faire valider les propositions de 03.1, confirmer les versions réellement disponibles et les compatibilités et consigner le choix du langage et la politique de dépendances. Puis clôturer 03.1 et ouvrir 03.2. L'architecture, le routage et la stratégie de préservation du site existant doivent être validés avant 03.4. Aucune installation ni initialisation réalisée.
