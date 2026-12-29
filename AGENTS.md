# AGENTS.md — Portfolio

Version : 0.1.3  
Statut : cadre initial validé en session 00 ; approche pédagogique mixte validée en 03.1  
Date : 2026-12-29

## 1. Mission et périmètre

Refondre le portfolio public sur la branche `feature/portfolio-redesign` pour présenter un profil de développeur logiciel junior, avec le jeu vidéo en premier et le développement web toujours visible. Se référer à [la vision](Docs/Project-Vision.md) et à [l'ADR-001](Docs/ADR-001-Technology-Stack.md).

- Socle approuvé : React, Vite, Tailwind CSS, GitHub Pages.
- Français en première version ; anglais ultérieurement.
- Direction : tech moderne et studio créatif ; monogramme BM à moderniser.
- Ne pas considérer les choix de détail proposés comme approuvés.

## 2. Collaboration

- Avant une session : vérifier branche, HEAD, instructions, [checkpoint](Docs/DevelopmentCheckpoint.md) et spécification concernée.
- Respecter le travail du propriétaire et ne pas écraser de changements existants. Si un conflit ou un changement local non publié affecte la tâche, arrêter et clarifier.
- Faire valider les choix structurants (architecture, routage, design, dépendances, contenu public et publication) avant leur mise en œuvre.
- Avancer par changements limités, explicables et vérifiables. Utiliser des messages de commit descriptifs.
- Accompagner l’apprentissage du propriétaire au fil de l’implémentation selon l’approche mixte validée (alternance de code fourni et expliqué, lecture guidée, exercice personnel et revue) : expliquer les objectifs, fichiers, mécanismes et choix du code fourni ; proposer des lectures guidées ou exercices ciblés et laisser le temps de pratiquer. Adapter le format à ses besoins, distinguer sa contribution personnelle du code proposé et ne pas présumer les connaissances acquises ni les résultats des essais. Vérifier l’état du travail local rapporté avant de sauvegarder un lot susceptible de se superposer à ses modifications.
- Le propriétaire garde la maîtrise de la publication ; ne pas modifier main, la configuration Pages, les branches distantes ou les réglages sans accord explicite. Les commits sur la branche de refonte sont autorisés pour les travaux demandés.
- Ne pas utiliser de force push, réécrire l'historique ou supprimer de données sans autorisation.
- La synchronisation du clone local est réalisée par le propriétaire dans GitHub Desktop (Fetch origin puis Pull origin pour récupérer un commit distant).

## 3. Qualité et organisation

- Privilégier des composants simples, réutilisables et accessibles ; éviter les abstractions prématurées et les dépendances sans besoin.
- Séparer la présentation des données des projets. L'arborescence et les conventions précises seront fixées avant initialisation.
- Ne pas ajouter de compte, CMS, back-end, suivi analytique ou autre service hors périmètre sans décision explicite.
- Maintenir une documentation concise et cohérente en français ; utiliser des identifiants de code explicites.
- Vérifier le diff, les liens, le build et les tests pertinents lorsqu'ils existent. Ne pas déclarer un test réussi sans résultat observé. Documenter les contrôles non exécutés.

## 4. Confidentialité et intégrité des contenus

Toutes les branches de ce dépôt sont publiques. Ne pas y ajouter d'informations de candidature confidentielles, de données personnelles supplémentaires, de sources privées, de secrets ou de fichiers sans autorisation de diffusion.
- Vérifier les droits de diffusion des médias, extraits de code et documents avant publication.
- Distinguer proposition, prototype, développement en cours, implémentation et validation.
- Décrire honnêtement les contributions, les limites et les résultats effectivement établis.
- Ne jamais exposer de jetons, secrets, identifiants, fichiers locaux de configuration ou chemins privés dans le dépôt.
- Aucun changement dans les dépôts des projets présentés n'est autorisé par une tâche portant sur le portfolio.

## 5. Checkpoint de session

À chaque étape cohérente, consigner :
- périmètre et décisions validées ;
- fichiers modifiés et état d'avancement ;
- résultats de validation et limites ;
- prochaine étape et décisions ouvertes.

Relire après publication la branche, le commit et les fichiers concernés. En cas de divergence, arrêter et résoudre proprement avec le propriétaire.
