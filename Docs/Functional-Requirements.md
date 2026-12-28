# Cahier des charges fonctionnel — Portfolio

Version : 0.1.1  
Statut : base documentaire acceptée à la clôture de la session 00 ; exigences détaillées et critères à valider en session 01  
Date : 2026-12-28

## 1. Principes

Voir [la vision](Project-Vision.md) pour les orientations approuvées. Le site doit être consultable en français, avec un parcours jeu vidéo prioritaire et un parcours web directement accessible. La première version est statique, sans service back-end. Les éléments ci-dessous précisent le périmètre candidat ; ils ne sont ni implémentés ni testés à ce jour.

## 2. Exigences fonctionnelles

Les identifiants F01–F08 reprennent ceux de la vision. Priorité P1 : nécessaire à la première publication proposée ; P2 : amélioration selon les contenus disponibles.

| ID | Priorité | Fonction | Critère d'acceptation proposé |
| --- | --- | --- | --- |
| F01 | P1 | Accueil professionnel | Le positionnement est immédiatement lisible ; les deux domaines sont accessibles depuis l'accueil ; les projets de jeu vidéo apparaissent en premier. |
| F02 | P1 | Navigation | Accès aux sections principales depuis chaque page, retour à l'accueil et indication de la section courante ; navigation utilisable au clavier et sur mobile. |
| F03 | P1 | Réalisations | Catalogue distinctement catégorisé par domaine ; accès à chaque projet, titre, résumé, statut réel et technologies pertinentes. |
| F04 | P1 | Études de cas | Chaque projet phare publié possède une fiche détaillée avec contexte, contribution, choix techniques, preuves disponibles et limites. |
| F05 | P1 | Médias | Captures réelles autorisées, légendes utiles et textes alternatifs ; vidéos à contrôle utilisateur et résumé ou sous-titres appropriés. Aucun lien vide ni contenu présenté comme réussi sans preuve. |
| F06 | P1 | Parcours et compétences | Formation actualisée, parcours professionnel synthétique, compétences regroupées et reliées à des exemples. |
| F07 | P1 | Contact et CV | Accès aux seules coordonnées et versions de CV approuvées pour diffusion ; retrait des liens non autorisés ou indisponibles. |
| F08 | P1 | Partage et navigation directe | Les pages utiles sont partageables et fonctionnent après navigation directe ou rechargement sur l'hébergement cible. |
| F09 | P2 | Filtres de projets | Si le nombre de projets le justifie, filtre par domaine avec état vide explicite et possibilité de réinitialiser. |
| F10 | P2 | Démonstrations complémentaires | Liens vers builds, démonstrations web et extraits de code uniquement lorsqu'ils sont disponibles et autorisés. |

## 3. Exigences non fonctionnelles

| ID | Sujet | Vérification prévue |
| --- | --- | --- |
| Q01 | Responsive | Parcours testés à 360, 768, 1440 px, sans débordement horizontal non intentionnel ni contenus masqués. |
| Q02 | Accessibilité | Navigation clavier, focus visible, contrastes, titres sémantiques, alternatives textuelles, réduction des animations selon les préférences ; contrôles automatiques et manuels. |
| Q03 | Performance | Images dimensionnées et optimisées, chargement différé adapté ; mesurer les pages principales sur build de production, fixer les budgets après mesure de référence. |
| Q04 | Référencement | Titres et descriptions adaptés, structure sémantique et comportement des liens directs vérifiés. |
| Q05 | Qualité logicielle | Dépendances versionnées, installation et build reproductibles ; tests pertinents et rapport des résultats. |
| Q06 | Confidentialité | Inventaire et validation des contenus à diffuser ; aucun secret, source privée ou donnée personnelle supplémentaire dans les branches publiques. |
| Q07 | Hébergement | Déploiement GitHub Pages validé, navigation après rechargement et plan de retour arrière vérifiés avant changement de configuration. |

## 4. Périmètre et décisions ouvertes

Le choix exact du catalogue, des projets phares, des contenus et médias, de la structure des routes, du design et des critères de performance détaillés reste à valider. Les données de projets seront structurées ; les composants communs seront définis après les maquettes. Hors périmètre initial : CMS, back-end, compte, blog, analytics, multilingue et animations complexes.

## 5. Validation

Pour chaque exigence, consigner la méthode, les données de test, l'environnement, le résultat et les anomalies. Une fonctionnalité n'est pas validée uniquement parce qu'elle est implémentée. Aucune valeur de performance ou de couverture n'est revendiquée à ce stade.
