# Audit initial du portfolio

Date : 2026-12-28
Référence : d1a4297179c4a787b91a51acc4a28c82dc881d28
Périmètre : audit statique du dépôt et observation du site public sur ordinateur.

## Existant
- Deux pages HTML, Tailwind CSS 4 chargé par CDN, catalogue généré par JavaScript natif.
- Quatre projets web affichés, données et rendu réunis dans assets/projects.js.
- Fichier tailwind.config.js vide ; README minimal dont l'encodage semble être UTF-16 LE.
- Sept images présentes, aucune référencée dans les sources examinées.
- GitHub Pages : publication depuis main, dossier racine (configuration confirmée par le propriétaire).

## Vérifications réalisées
- Lecture des fichiers sources et de l'arborescence.
- Ouverture de l'accueil et de la page projets dans un navigateur de bureau.
- Navigation accueil → projets → accueil réussie ; quatre cartes visibles.
- Identité sombre, accent cyan, grille de cartes et typographie lisible sur la vue observée.

## Constats et recommandations
| Priorité | Constat | Orientation proposée |
|---|---|---|
| Haute | Présentation centrée sur la formation et devenue obsolète | Actualiser le profil et mettre les réalisations en premier |
| Haute | Catalogue court, sans captures ni études de cas | Ajouter des pages détaillées et preuves visuelles |
| Haute | Navigation principale masquée sous le breakpoint md sans menu alternatif | Prévoir une navigation mobile accessible |
| Haute | Compétences listées sans lien explicite avec les réalisations | Structurer les domaines de compétence et illustrer par des exemples |
| Moyenne | Identité graphique générique et emojis comme illustrations | Étudier une direction artistique cohérente et des captures authentiques |
| Moyenne | Styles via CDN, métadonnées minimales, aucun build ni test | Industrialiser le socle, ajouter métadonnées et validations |

## Limites
L'audit initial ne comprend pas de test sur mobile réel, de campagne d'accessibilité, de mesure Lighthouse, de vérification des destinations externes ni d'inspection visuelle des images non utilisées. Ces contrôles restent à prévoir. Pas de modification des fichiers du site lors de cette étape.
