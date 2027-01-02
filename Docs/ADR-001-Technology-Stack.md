# ADR-001 — Socle technologique

Date : 2026-12-28
Statut : 03.1 clôturée ; architecture générale approuvée et 03.2.1 clôturée le 2027-01-02 ; versions précises, routage, structure détaillée et tests à définir.

## Décision
- React pour l'interface et les composants.
- Vite pour le développement et la compilation.
- Tailwind CSS pour les styles.
- Conservation de GitHub Pages pour l'hébergement statique.

## Motifs
Réutilisation des compétences existantes, composants maintenables et déploiement statique sans serveur applicatif.

## Orientations proposées, à valider
- Modalités d’intégration de Tailwind CSS 4 via le plugin Vite officiel.
- Base de production /Portfolio/.
- Automatisation du build et de la publication via GitHub Actions depuis main.
- Stratégie de routage compatible avec GitHub Pages, y compris les liens directs et les rechargements.
- Versions précises et compatibilités des dépendances, structure détaillée du projet et stratégie de tests à fixer avant initialisation.

## Décisions complémentaires — 03.1 (2026-12-29)

- Node.js 24 LTS actualisée (24.24.0 rapportée par le propriétaire ; npm 11.21.3 disponible).
- TypeScript en mode strict.
- Familles cibles React 19, Vite 8, Tailwind CSS 4.
- Reproductibilité et limitation des dépendances ; fichier de verrouillage unique versionné, installation figée, validation des versions directes exactes avant initialisation ; qualité par analyse statique et contrôle des types.
- npm validé explicitement après comparaison ; npm 11.21.3 rapporté, référence initiale. Versionner package.json et package-lock.json, utiliser npm ci pour une installation reproductible et ne pas versionner node_modules. Voir [Session 03](Session-03-Technical-Implementation.md) pour les détails. Les orientations de base, routage et publication restent à valider.

## Clôture 03.1 — 2027-01-01

Les huit critères ont été validés par le propriétaire sans remarque. Les versions exactes et compatibilités restent à vérifier et faire valider avant initialisation en 03.4 ; l'approbation de cette exigence ne constitue pas un contrôle déjà réalisé. Aucun changement de code ni d'hébergement. Voir [Session 03](Session-03-Technical-Implementation.md). Prochaine étape : 03.2 — architecture.

## Orientations d'architecture approuvées — 03.2.1 (2027-01-02)

- Architecture hybride par catégories techniques avec regroupements fonctionnels justifiés, nouvelle application isolée dans app/ ; anciennes sources conservées à ce stade.
- Arborescence prévisionnelle, séparation des responsabilités, données communes et création progressive approuvées ; aucun fichier applicatif créé. Voir [Architecture.md](Architecture.md). Validation finale des six critères reçue le 2027-01-02 sans remarque ; [Architecture v0.1.1](Architecture.md) approuvée au niveau conception. Modèles, composants, conventions, tests et routage restent à préciser ; prochaine étape 03.2.2 — modélisation des données en TypeScript.

## Contraintes
Ne pas modifier la configuration actuelle de GitHub Pages ni la branche main avant validation de la migration et procédure de publication. Les versions et le workflow ne sont pas encore implémentés.
