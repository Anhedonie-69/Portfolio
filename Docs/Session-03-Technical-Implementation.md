# Session 03 — Socle et implémentation

Version : 0.1.7  
Statut : 03.1, 03.2.1 et 03.2.2 A clôturées ; 03.2.2 B à ouvrir  
Date : 2027-01-02  
Référence de départ : ac4535960170998c07106d8fecc62560c3c8a7a8

## 1. Objectif et cadre

Transformer les compositions visuelles validées en une application accessible, maintenable et reproductible sur la branche `feature/portfolio-redesign`. Références : [cahier des charges v1.0.0](Functional-Requirements.md), [Design-Handoff v0.1.1](Design/Design-Handoff.md), [ADR-001](ADR-001-Technology-Stack.md), [feuille de route](Roadmap.md) et [règles de collaboration](../AGENTS.md).

Le propriétaire valide les six orientations préliminaires : neuf sous-étapes ; séparation décisions techniques et implémentation ; conservation de React, Vite, Tailwind CSS et GitHub Pages ; intégration des pages à partir des maquettes validées ; report des contenus définitifs à la session 04 ; préservation de main et du site publié.

Les maquettes guident l'implémentation ; le contenu définitif, les médias et preuves autorisés sont intégrés en session 04, la recette exhaustive en 05 et la publication autorisée en 06. Le CV et le lore détaillé restent privés. Pas de modification de main ni de configuration Pages, pas de déploiement, pas de dépendance sans validation. Les points A01–A05 et contrôles reportés du Design-Handoff sont maintenus.

## 2. Plan validé

| Étape | Objet | Livrable / critère de passage | État |
| --- | --- | --- | --- |
| 03.1 | Environnement et choix technologiques | Environnement rapporté, langage et familles technologiques validés, gestionnaire et politique de reproductibilité, validation de l’étape | Terminée — clôture validée ; versions exactes à vérifier avant 03.4 |
| 03.2 | Architecture de l’application | Arborescence, composants, données, conventions et stratégie de tests approuvés | En cours — 03.2.2 A clôturée ; B à ouvrir |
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
| Node.js | 24.11.0 → 24.24.0 | Mise à jour LTS rapportée et ligne 24 validée |
| npm | 11.6.1 → 11.21.3 | Disponible selon le retour local ; gestionnaire de projet validé |
| Git | Fonctionnement des commandes rapporté | Version exacte à communiquer si nécessaire |

Les chemins locaux ne sont pas publiés. Aucun accès indépendant au poste, installation, test de compilation ou audit complet de dépendances n'a été effectué.

## 4. Propositions initiales et décisions (aucune implémentation)

Le tableau ci-dessous rappelle les propositions initiales ; la décision actualisée est consignée ensuite.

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

## 5. Décisions complémentaires 03.1

Le propriétaire valide Node.js 24 LTS actualisée, TypeScript strict, les familles React 19/Vite 8/Tailwind CSS 4 ainsi que la politique de reproductibilité, de qualité et de limitation des dépendances. Il a demandé initialement d'étudier un autre choix de gestionnaire de paquets ; après comparaison, npm est validé.

Après mise à jour locale, le propriétaire rapporte Node.js v24.24.0 et npm 11.21.3 (fourni par l'installation de Node). Informations rapportées, non vérifiées indépendamment sur le poste ; aucun gestionnaire alternatif ni dépendance applicative installé par l'assistant.

| Sujet | État actuel |
| --- | --- |
| Node | 24 LTS validée ; 24.24.0 rapportée |
| Gestionnaire | npm validé ; 11.21.3 rapporté et retenu comme référence initiale |
| Langage | TypeScript en mode strict validé |
| Socle cible | React 19, Vite 8, Tailwind CSS 4 validés ; versions précises et compatibilités à vérifier |
| Reproductibilité | Versionner le manifeste et un unique fichier de verrouillage ; installation figée avec npm ci ; versions directes à confirmer avant initialisation |
| Qualité | ESLint adapté au langage, contrôle statique TypeScript en plus de la compilation, dépendances limitées ; tests et formatage à détailler en 03.2 |

### Comparaison des gestionnaires — proposition

| Choix | Verrouillage / installation figée | Intérêt et limites pour le portfolio |
| --- | --- | --- |
| npm | package-lock.json ; npm ci | Déjà présent avec Node, conventions courantes, moins de configuration. Installation traditionnelle ; pas de bénéfice particulier du stockage partagé pnpm. |
| pnpm | pnpm-lock.yaml ; pnpm install --frozen-lockfile | Stockage partagé adressé par contenu et accès aux dépendances directes plus strict par défaut ; intéressant pour plusieurs projets, nécessite un outil supplémentaire et un paramétrage cohérent du poste et de la CI. |
| Yarn moderne | yarn.lock ; yarn install --immutable | Installations reproductibles et choix de stratégie de résolution ; Plug'n'Play peut nécessiter un réglage des outils. Plus de notions pour ce projet unique ; retenir une version stable uniquement si choisi. |

Recommandation proposée : npm 11.21.3 pour limiter la charge d'apprentissage et l'outillage d'un portfolio unique ; pnpm est une alternative pertinente si l'apprentissage de ce gestionnaire est explicitement souhaité. Pas de mesure comparative de vitesse ni installation exécutée. Le propriétaire a ensuite validé l'option A — npm ; un seul gestionnaire et un seul fichier de verrouillage dans le projet.

Références : [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/), [pnpm — motivation](https://pnpm.io/motivation), [pnpm install](https://pnpm.io/cli/install), [Yarn — modes de résolution](https://yarnpkg.com/concepts/node-linkers), [Yarn install](https://yarnpkg.com/cli/install). Les pages Yarn consultées signalent une documentation de préversion ; vérifier la documentation de la version stable et la compatibilité effective si ce choix est retenu.

## 6. Accompagnement pédagogique

Le propriétaire demande à travailler et/ou étudier le code parallèlement au développement. L'accompagnement pédagogique devient une règle de collaboration : à chaque lot, expliquer objectif, fichiers, mécanismes TypeScript/React et décisions ; proposer une lecture guidée ou un exercice ciblé, laisser au propriétaire le temps d'expérimenter et poser ses questions ; distinguer code proposé, travail personnel, contrôles et validation. Le format précis peut être adapté selon le lot ; le propriétaire a retenu l'approche mixte (code expliqué et travail personnel suivi d'une revue). Ne pas déclarer une maîtrise ou un test personnel sans retour.

Progression proposée, sans modifier l'ordre du plan : 03.2 — types, interfaces, unions, séparation présentation/données ; 03.3 — routes et paramètres typés ; 03.4 — scripts, manifestes, configuration stricte et diagnostics ; 03.5–03.6 — CSS, props, événements, hooks et accessibilité ; 03.7 — données, rendu conditionnel et composition ; 03.8 — test, débogage et lecture de résultats. Pour un lot, privilégier une explication puis un petit travail autonome adapté ; examiner les changements non publiés avant toute modification distante pour éviter les conflits.

## 7. Choix complémentaires et préparation de la validation finale

Le propriétaire valide explicitement l'option A — npm comme gestionnaire de paquets et l'option B — approche mixte d'apprentissage (alternance de code expliqué, lectures guidées et travail personnel suivi d'une revue). Aucune remarque.

La version npm 11.21.3 rapportée avec Node.js 24.24.0 constitue la référence d'environnement initiale. Un seul gestionnaire et un seul fichier de verrouillage : package.json et package-lock.json versionnés, npm ci pour reproduire une installation existante, node_modules non versionné. Versions directes exactes, moteurs Node et peerDependencies à confirmer et faire valider avant initialisation 03.4, après décisions 03.2–03.3 (routeur, tests, configuration). Consultation partielle du registre npm : métadonnées de react, tailwindcss et typescript obtenues, accès incomplet pour react-dom, plugins Vite et métadonnées détaillées de Vite ; aucun ensemble complet de versions ou compatibilités validé. Vérification préliminaire documentée, pas de mesure de compatibilité effective ni installation. Utiliser npm view pour vérifier les métadonnées et contrôler ensuite l'installation et le build dans le cadre prévu.

Exemple de commande informative (sans installation) : `npm view vite@latest version engines peerDependencies --json`. Avant 03.4, consulter les métadonnées des versions candidates de React et React DOM, Vite et plugin React, Tailwind et plugin Tailwind, TypeScript, types React et outillage retenu, routeur et outils de test. Vérifier la concordance des versions React/React DOM, les contraintes de Node, la compatibilité des plugins avec Vite et de l'analyse statique avec TypeScript. Relever les versions retenues, les faire valider puis seulement initialiser et vérifier le verrouillage. Les tags latest et les familles de versions sont des informations de sélection, pas un verrouillage effectif. Référence : [npm view](https://docs.npmjs.com/cli/v11/commands/npm-view/) et [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/).

L'approche mixte est retenue pour toute l'implémentation : conception commune, lot de code fourni et expliqué ou exercice ciblé confié au propriétaire, lecture/pratique, revue et contrôles, puis sauvegarde après validation. Alterner selon le lot et laisser le temps à la pratique, sans prétendre à une maîtrise acquise ni écraser un changement local non publié.

## 8. Validation finale et point de reprise

**Validation finale et clôture 03.1 — 2027-01-01 :** Le propriétaire valide explicitement les huit points : vérification de l'environnement local et actualisation de Node.js ; npm ; TypeScript strict ; socle technologique cible ; confirmation des versions exactes avant initialisation en 03.4 ; qualité et reproductibilité ; méthode d'apprentissage mixte ; clôture de la session 03.1. Aucune remarque ni modification demandée. La session 03.1 est clôturée au niveau des choix technologiques et du cadre de travail. Référence d'environnement rapportée : Node.js 24.24.0 LTS et npm 11.21.3 ; familles React 19/Vite 8/Tailwind CSS 4 et TypeScript strict retenues. La confirmation des versions exactes et des compatibilités avant toute initialisation en 03.4 est validée comme exigence, non comme contrôle déjà effectué. Aucun nouveau contrôle du poste, installation applicative, build, modification de code, de main ou déploiement. L'approche mixte et les points A01–A05 restent applicables. Prochaine étape : 03.2 — architecture de l'application, à ouvrir ; 03.3 — routage à traiter ensuite avant initialisation.

À l'ouverture de 03.2, proposer et valider l’organisation des sources, les responsabilités des composants, la modélisation TypeScript des données (fiche unique pour les projets transversaux), les conventions et la stratégie de tests. Prévoir lecture guidée ou exercice personnel et revue. Traiter le routage et la préservation des sources existantes avant initialisation.

## 9. Session 03.2 — Architecture de l'application

Le propriétaire approuve explicitement les six choix préliminaires : découpage de 03.2 en cinq sous-étapes ; option C — architecture hybride ; option B — application isolée dans app/ ; arborescence prévisionnelle ; séparation des responsabilités et données communes ; création progressive des fichiers et dossiers. Aucune remarque.

| Sous-étape | Objet | État |
| --- | --- | --- |
| 03.2.1 | Architecture générale et arborescence | Terminée — Architecture.md v0.1.1, clôture validée |
| 03.2.2 | Modélisation des données en TypeScript | En cours — A clôturée ; B à ouvrir |
| 03.2.3 | Organisation des composants et responsabilités | À faire |
| 03.2.4 | Conventions de développement et stratégie de tests | À faire |
| 03.2.5 | Consolidation, documentation et clôture | À faire |

Le document Architecture.md v0.1.0 consigne ces orientations : application React/TypeScript dans app/ et documentation Docs/ à la racine ; organisation par catégories techniques et regroupements fonctionnels lorsque justifiés, src/assets, components, pages, data, types, styles et utils si nécessaire ; point d'entrée et composition principale ; sources anciennes préservées, une source de données par réalisation et fiche unique pour les projets transversaux. Les règles de sélection et d'ordre éditorial, modèles TypeScript, composantisation précise, conventions, tests et routage restent à détailler. La stratégie de compilation et le traitement des sources historiques seront validés avant implémentation/publication. Voir [Architecture.md](Architecture.md).

Au commit c8246aeb59c978e374632e3444053dcc2da8592c, index.html, assets/projects.js et tailwind.config.js ont été vérifiés présents ; app/package.json et app/index.html non trouvés (404). Contrôle limité à ces chemins et aux documents consultés, pas un inventaire exhaustif du répertoire. Aucun fichier applicatif créé, déplacé ou modifié ; aucune installation, compilation, configuration Pages ni publication.

Exercice pédagogique de répartition des responsabilités : le propriétaire identifie correctement data (titre et description), types (contrat TypeScript), components (affichage de la carte) et pages (sélection et composition du catalogue). La logique de sélection peut être extraite ultérieurement si réutilisée ; l’ordre éditorial appartient aux données/configuration et la page orchestre. Réponse conceptuelle correcte, aucune exécution de code ni maîtrise globale attestée.

Validation finale de 03.2.1 reçue le 2027-01-02 ; ensuite 03.2.2 — modélisation des données TypeScript. Versions exactes à confirmer avant 03.4. Points A01–A05 maintenus.

**Validation finale et clôture 03.2.1 — 2027-01-02 :** Le propriétaire valide explicitement les six points : architecture hybride et séparation des responsabilités ; isolation de la nouvelle application dans app/ ; arborescence prévisionnelle et création progressive ; mutualisation des données et composants ; document Architecture.md v0.1.0 ; bilan pédagogique et clôture de la session 03.2.1. Aucune remarque ni modification demandée. La session 03.2.1 est clôturée au niveau conception. Architecture.md v0.1.1 consigne la validation sans modification de fond. L'exercice de répartition des responsabilités a été correctement résolu conceptuellement (4/4) ; aucun nouveau test de code ni contrôle du poste n'est réalisé. Aucun fichier applicatif créé ou modifié, aucune installation, compilation, modification de configuration Pages, de main ni publication. Les modèles de données, composants précis, conventions, tests et routage restent à définir ; versions exactes à confirmer avant 03.4. Points A01–A05 et approche pédagogique mixte maintenus. Prochaine étape : 03.2.2 — modélisation des données en TypeScript, à ouvrir.

## 10. Étape 03.2.2 — Modélisation des données en TypeScript

Le propriétaire approuve cinq choix préliminaires : découpage de 03.2.2 en quatre parties A–D ; identifiant unique et stable par réalisation ; modèle de base Project ; séparation nature/état ; option B — catalogues constitués de références ordonnées.

| Partie | Objet | État |
| --- | --- | --- |
| A | Identité et classification des réalisations | Clôturée — Data-Model v0.1.1, validation finale reçue |
| B | Fiches détaillées, médias et preuves | À ouvrir |
| C | Parcours, compétences et relations | À faire |
| D | Consolidation des modèles et validation | À faire |

Le document Data-Model.md v0.1.0 consigne le contrat de base Project et les unions ProjectDomain, ProjectKind, ProjectStatus, ProjectId alias de string, et Catalogs = Record<ProjectDomain, readonly ProjectId[]>. Une collection unique de réalisations ; les listes ordonnées par domaine constituent la source de l'appartenance et de l'ordre éditorial, sans duplication d'une propriété domains. Une réalisation transversale peut être référencée dans chacun des deux catalogues et conserve une fiche unique. Les domaines affichés sont dérivés des listes. Unicité, stabilité des identifiants, existence et absence de doublons des références au sein d'un catalogue sont des exigences à vérifier par contrôles de cohérence : le contrat ne les garantit pas statiquement. Les routes, modèles détaillés, preuves et contenu restent ouverts. Voir [Data-Model.md](Data-Model.md) et [Architecture.md](Architecture.md).

Exercice TypeScript n°1 reçu et relu statiquement : structure générale de l'objet, identifiant distinct, deux technologies et déclaration de Catalogs cohérents. Correction à effectuer : guillemet ouvrant manquant sur summary ; nature application et état completed exigés par l'énoncé mais non utilisés ; second-project doit figurer dans game et web. Le parallèle de l'union littérale avec une enum C# est pertinent, préciser que l'union restreint les valeurs à la vérification des types ; finished est refusé pour ProjectStatus (réponse correcte) ; réponse sur les références inexistantes à corriger, ProjectId étant un alias de string, le compilateur n'établit pas l'existence dans la collection. Exemple corrigé et clarification fournis ; aucune compilation ni réussite pratique indépendante attestée. Ne pas publier le code d'exercice erroné comme source applicative.

**Validation finale et clôture de 03.2.2 A — 2027-01-02 :** Le propriétaire valide explicitement les sept points : modèle de base Project ; identifiants stables et séparation de la nature et de l’état ; catalogues à références ordonnées ; contrôles de cohérence des données à prévoir ; correction et bilan pédagogique ; Data-Model.md v0.1.0 ; clôture de la partie A. Aucune remarque ni modification de fond demandée. La réponse de consolidation est correcte : un doublon de référence dans un même catalogue est accepté par le contrat TypeScript actuel (tableau de chaînes) et entraînerait deux cartes si la liste est parcourue sans contrôle. Il s’agit d’une violation de cohérence fonctionnelle, distincte d’une erreur de typage ; une référence commune à deux catalogues reste autorisée. Un contrôle d’intégrité doit détecter les doublons et références inexistantes, à définir en 03.2.4. Réponse conceptuelle relue, aucune compilation ou exécution attestée. Le modèle de base reste inchangé ; Data-Model.md v0.1.1 enregistre la clôture. Partie A clôturée au niveau conception ; partie B — fiches détaillées, médias et preuves — à ouvrir, puis C et D. Aucun fichier applicatif créé, aucune dépendance installée, compilation, modification de main ou déploiement. Points A01–A05 maintenus ; versions exactes à confirmer avant 03.4.
