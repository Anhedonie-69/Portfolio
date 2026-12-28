# ADR-001 — Socle technologique

Date : 2026-12-28
Statut : choix du socle validé par le propriétaire ; modalités détaillées à définir.

## Décision
- React pour l'interface et les composants.
- Vite pour le développement et la compilation.
- Tailwind CSS pour les styles.
- Conservation de GitHub Pages pour l'hébergement statique.

## Motifs
Réutilisation des compétences existantes, composants maintenables et déploiement statique sans serveur applicatif.

## Orientations proposées, à valider
- Tailwind CSS 4 et intégration Vite.
- Base de production /Portfolio/.
- Automatisation du build et de la publication via GitHub Actions depuis main.
- Stratégie de routage compatible avec GitHub Pages, y compris les liens directs et les rechargements.
- Versions des dépendances, version Node, structure du projet et stratégie de tests à fixer avant initialisation.

## Contraintes
Ne pas modifier la configuration actuelle de GitHub Pages ni la branche main avant validation de la migration et procédure de publication. Les versions et le workflow ne sont pas encore implémentés.
