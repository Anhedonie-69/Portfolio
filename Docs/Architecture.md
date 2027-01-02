# Architecture de l'application — Portfolio

Version : 0.1.3  
Statut : 03.2.1 et 03.2.2 A clôturées ; 03.2.2 B à ouvrir  
Date : 2027-01-02  
Branche : `feature/portfolio-redesign`  
Référence examinée : `c8246aeb59c978e374632e3444053dcc2da8592c`

## 1. Objet et références

Traduire le [cahier des charges v1.0.0](Functional-Requirements.md) et le [Design-Handoff v0.1.1](Design/Design-Handoff.md) en une application maintenable, compréhensible et reproductible. Voir [ADR-001](ADR-001-Technology-Stack.md), [plan de la session 03](Session-03-Technical-Implementation.md), [audit initial](Portfolio-Audit.md) et [règles de collaboration](../AGENTS.md). Les exigences fonctionnelles et maquettes approuvées restent les références ; ce document ne valide pas de nouvelles fonctionnalités ni les contenus définitifs.

Le propriétaire approuve explicitement les six choix préliminaires : découpage de 03.2 en cinq sous-étapes ; option C — architecture hybride ; option B — application isolée dans app/ ; arborescence prévisionnelle ; séparation des responsabilités et données communes ; création progressive des fichiers et dossiers. Aucune remarque.

## 2. Décision d'organisation du dépôt

Option C — architecture hybride : catégories techniques pour faciliter la navigation dans les sources, sous-groupes par responsabilité fonctionnelle uniquement lorsque le besoin est réel. Écarter une architecture métier ou des abstractions complexes sans besoin identifié.

Option B — application isolée dans `app/`. Le code historique et les documents à la racine restent distincts de la nouvelle application. Cette isolation évite de remplacer immédiatement l'index et les ressources existantes. L'initialisation, les commandes de développement et la compilation de la refonte cibleront cette application. Le chemin de base de production, la stratégie de routage, la configuration du workflow de déploiement et le traitement définitif des sources historiques restent à valider aux étapes pertinentes. Le nom du dossier de travail ne définit pas l'adresse publique du site.

L'ancien site reste publié depuis main ; aucune modification de main ou de sa configuration Pages sans validation explicite. À l'initialisation, vérifier l'état de la branche et du poste, ne pas lancer une génération qui écraserait des fichiers existants. Avant publication, valider le plan de retour arrière.

## 3. Arborescence prévisionnelle

Arbre cible illustratif et non exhaustif, validé au niveau de l'organisation ; ne pas créer de dossiers vides, ni ajouter de fichiers ou dépendances par anticipation. Les noms précis des modules, la configuration et les tests seront détaillés dans les sous-étapes suivantes.

```text
Portfolio/
├── AGENTS.md
├── Docs/                      # documentation et références visuelles
├── index.html                 # site historique, conservé à ce stade
├── assets/                    # ressources historiques, conservées
├── ...                        # autres fichiers existants, conservés
└── app/                       # future racine de l'application
    ├── public/                # ressources destinées à être servies directement
    ├── src/
    │   ├── assets/            # ressources importées par les sources
    │   ├── components/        # composants communs
    │   ├── pages/             # composition des pages
    │   ├── data/              # données et références de contenu
    │   ├── types/             # modèles et contrats TypeScript
    │   ├── styles/            # styles globaux et jetons
    │   ├── utils/             # fonctions utilitaires si nécessaires
    │   ├── App.tsx            # composition principale
    │   └── main.tsx           # point d'entrée
    ├── index.html
    ├── package.json
    ├── package-lock.json
    ├── vite.config.ts
    ├── tsconfig.json
    └── .gitignore
```

Arbre prévisionnel, non inventaire des fichiers réels. Le fichier de verrouillage sera généré lors de l'installation contrôlée, jamais fabriqué manuellement. Les fichiers d'outillage complémentaires, conventions de tests et éventuels sous-dossiers seront définis avant initialisation. `node_modules/` et les sorties de compilation ne font pas partie des sources à versionner ; préciser l'exclusion et le traitement des artefacts en 03.4 et la stratégie de publication en 03.3/06.

### Responsabilités

| Élément | Rôle | Limite |
| --- | --- | --- |
| `src/types/` | Définir les contrats de données et types partagés | Ne pas stocker les données éditoriales ni créer de dépendance vers la présentation |
| `src/data/` | Déclarer les réalisations et références, métadonnées et ordres éditoriaux approuvés | Ne pas générer le HTML ni dupliquer les réalisations entre catalogues ; ne stocker que des éléments publics autorisés |
| `src/pages/` | Orchestrer la page, sélectionner les données nécessaires et composer l'affichage | Ne pas dupliquer les données ; extraire une sélection réutilisable lorsque justifiée |
| `src/components/` | Présenter les données reçues et gérer les interactions locales nécessaires | Ne pas embarquer de contenu propre à une réalisation dans un composant commun ; ne pas imposer de bibliothèque globale |
| `src/styles/` | Centraliser styles globaux et jetons issus du design system | Ne pas redéfinir la charte ; éviter les duplications locales |
| `src/assets/` | Ressources importées par les modules (polices, monogrammes et médias autorisés) | Respecter droits et contraintes de médias ; références et fichiers exacts à confirmer |
| `public/` | Ressources qui doivent être servies directement, par exemple un favicon à nom stable si ce choix est retenu | Le contenu est copié tel quel dans la sortie Vite par défaut ; n'y mettre aucun document privé, fichier source confidentiel ni élément non autorisé |
| `src/utils/` | Fonctions réutilisables réellement nécessaires | Pas de regroupement générique de code sans responsabilité claire |
| `main.tsx` / `App.tsx` | Démarrage React et composition de haut niveau | Pas de contenu complet du catalogue ; détail du routage en 03.3 |

Les actifs importés et ceux de public ont des traitements distincts ; privilégier l'import quand il est adapté et réserver public aux fichiers nécessitant un accès direct ou un nom stable. Référence consultée le 2027-01-02 : [Vite — Static Asset Handling](https://vite.dev/guide/assets). La compatibilité des URL et des chemins de base sur GitHub Pages reste un contrôle de 03.3.

## 4. Données communes et circulation des responsabilités

Le modèle de données (contrats TypeScript) est utilisé par les données et les composants ; pas de dépendance inverse des types vers les pages. Les pages sélectionnent et composent des données et composants communs. Les composants de présentation reçoivent les informations dont ils ont besoin ; la logique de sélection partagée peut devenir une fonction dédiée si elle évite une duplication réelle.

```text
types/ ───► data/ ───► pages/
  │                      │
  └──► components/ ◄─────┘
         (types et données transmises par les pages)
```

Les flèches représentent l'utilisation des contrats et la transmission logique des informations, non une carte d'import définitive. Les données ne doivent pas importer les pages ni les composants de présentation.

Exemple : l'application RPG web peut appartenir aux deux catalogues via des références au même enregistrement. Les catalogues conservent leur ordre éditorial manuel distinct ; la carte est réutilisable et ouvre une fiche unique. Ne pas dupliquer titre, résumé, nature, état, technologies ou preuves ; une modification de la réalisation doit être reflétée dans les vues qui l'utilisent. En 03.2.2 A, l'identifiant stable, le modèle Project et les listes de références ordonnées par catalogue ont été approuvés. Les listes constituent la source de l'appartenance et de l'ordre éditorial ; les détails des variantes et des références inconnues restent à préciser. Voir [Data-Model.md](Data-Model.md). Ce modèle doit respecter F03 et F04, puis les liens directs et rechargements F08.

Le site reste statique et sans back-end, compte ou CMS. Pas de gestion d'état globale imposée sans besoin. Les données exactes, liens, médias, statuts et preuves devront être vérifiés et autorisés avant intégration en session 04 ; pas de contenu privé dans une branche publique ni de preuve fictive.

## 5. Contrôles et accompagnement

Au commit c8246aeb59c978e374632e3444053dcc2da8592c, index.html, assets/projects.js et tailwind.config.js ont été vérifiés présents ; app/package.json et app/index.html non trouvés (404). Contrôle limité à ces chemins et aux documents consultés, pas un inventaire exhaustif du répertoire. Aucun fichier applicatif créé, déplacé ou modifié ; aucune installation, compilation, configuration Pages ni publication.

Exercice pédagogique de répartition des responsabilités : le propriétaire identifie correctement data (titre et description), types (contrat TypeScript), components (affichage de la carte) et pages (sélection et composition du catalogue). La logique de sélection peut être extraite ultérieurement si réutilisée ; l’ordre éditorial appartient aux données/configuration et la page orchestre. Réponse conceptuelle correcte, aucune exécution de code ni maîtrise globale attestée.

## 6. Décisions restant ouvertes

| Étape | Travaux à instruire et valider |
| --- | --- |
| 03.2.2 | Modèles des réalisations, affiliation et ordre des catalogues, étude fédératrice, métadonnées, preuves, liens, profil et compétences ; exercice TypeScript guidé |
| 03.2.3 | Organisation détaillée des composants, composition des pages, props, interactions et accessibilité ; responsabilités selon Design-Handoff |
| 03.2.4 | Conventions de nommage et de code, configuration du typage strict, stratégie de tests et d'analyse statique, fichiers d'outillage |
| 03.2.5 | Consolidation des décisions, contrôles et clôture |
| 03.3 | Routage, comportement 404 et liens directs, base et compilation pour GitHub Pages |
| 03.4 | Compatibilité et versions exactes des dépendances approuvées avant initialisation, génération contrôlée, installation, build et tests prévus |

Validation finale de 03.2.1 reçue le 2027-01-02 ; ensuite 03.2.2 — modélisation des données TypeScript. Versions exactes à confirmer avant 03.4. Points A01–A05 maintenus.

## 7. Validation finale 03.2.1

**Validation finale et clôture 03.2.1 — 2027-01-02 :** Le propriétaire valide explicitement les six points : architecture hybride et séparation des responsabilités ; isolation de la nouvelle application dans app/ ; arborescence prévisionnelle et création progressive ; mutualisation des données et composants ; document Architecture.md v0.1.0 ; bilan pédagogique et clôture de la session 03.2.1. Aucune remarque ni modification demandée. La session 03.2.1 est clôturée au niveau conception. Architecture.md v0.1.1 consigne la validation sans modification de fond. L'exercice de répartition des responsabilités a été correctement résolu conceptuellement (4/4) ; aucun nouveau test de code ni contrôle du poste n'est réalisé. Aucun fichier applicatif créé ou modifié, aucune installation, compilation, modification de configuration Pages, de main ni publication. Les modèles de données, composants précis, conventions, tests et routage restent à définir ; versions exactes à confirmer avant 03.4. Points A01–A05 et approche pédagogique mixte maintenus. Prochaine étape : 03.2.2 — modélisation des données en TypeScript, à ouvrir.

## 8. Modélisation — 03.2.2, partie A

Le propriétaire approuve cinq choix préliminaires : découpage de 03.2.2 en quatre parties A–D ; identifiant unique et stable par réalisation ; modèle de base Project ; séparation nature/état ; option B — catalogues constitués de références ordonnées. Le document Data-Model.md v0.1.0 consigne le contrat de base Project et les unions ProjectDomain, ProjectKind, ProjectStatus, ProjectId alias de string, et Catalogs = Record<ProjectDomain, readonly ProjectId[]>. Une collection unique de réalisations ; les listes ordonnées par domaine constituent la source de l'appartenance et de l'ordre éditorial, sans duplication d'une propriété domains. Une réalisation transversale peut être référencée dans chacun des deux catalogues et conserve une fiche unique. Les domaines affichés sont dérivés des listes. Unicité, stabilité des identifiants, existence et absence de doublons des références au sein d'un catalogue sont des exigences à vérifier par contrôles de cohérence : le contrat ne les garantit pas statiquement. Les routes, modèles détaillés, preuves et contenu restent ouverts. Voir [modèle de données v0.1.1](Data-Model.md).

**Validation finale et clôture de 03.2.2 A — 2027-01-02 :** Le propriétaire valide explicitement les sept points : modèle de base Project ; identifiants stables et séparation de la nature et de l’état ; catalogues à références ordonnées ; contrôles de cohérence des données à prévoir ; correction et bilan pédagogique ; Data-Model.md v0.1.0 ; clôture de la partie A. Aucune remarque ni modification de fond demandée. La réponse de consolidation est correcte : un doublon de référence dans un même catalogue est accepté par le contrat TypeScript actuel (tableau de chaînes) et entraînerait deux cartes si la liste est parcourue sans contrôle. Il s’agit d’une violation de cohérence fonctionnelle, distincte d’une erreur de typage ; une référence commune à deux catalogues reste autorisée. Un contrôle d’intégrité doit détecter les doublons et références inexistantes, à définir en 03.2.4. Réponse conceptuelle relue, aucune compilation ou exécution attestée. Le modèle de base reste inchangé ; Data-Model.md v0.1.1 enregistre la clôture. Partie A clôturée au niveau conception ; partie B — fiches détaillées, médias et preuves — à ouvrir, puis C et D. Aucun fichier applicatif créé, aucune dépendance installée, compilation, modification de main ou déploiement. Points A01–A05 maintenus ; versions exactes à confirmer avant 03.4.
