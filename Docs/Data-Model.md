# Modèle de données — Portfolio

Version : 0.1.1  
Statut : 03.2.2 A clôturée ; modèle de base validé sans modification de fond ; parties B–D à définir  
Date : 2027-01-02  
Branche : `feature/portfolio-redesign`  
Référence examinée : `ac3103664e8428766b4725c64fa501ff0b57d1c0`

## 1. Objet et cadre

Définir progressivement les contrats TypeScript de l’application, en distinguant données, présentation et contrôles de cohérence. Références : [Architecture v0.1.3](Architecture.md), [cahier des charges v1.0.0](Functional-Requirements.md), [conception fonctionnelle](Session-01-Functional-Design.md), [Design-Handoff](Design/Design-Handoff.md), [session 03](Session-03-Technical-Implementation.md) et [règles de collaboration](../AGENTS.md). Les contrats dans ce document ne sont pas des fichiers source compilés. TypeScript strict est approuvé ; pas d'initialisation avant 03.4.

Le propriétaire approuve cinq choix préliminaires : découpage de 03.2.2 en quatre parties A–D ; identifiant unique et stable par réalisation ; modèle de base Project ; séparation nature/état ; option B — catalogues constitués de références ordonnées.

| Partie | Objet | État |
| --- | --- | --- |
| A | Identité et classification des réalisations | Clôturée — validation finale reçue le 2027-01-02 |
| B | Fiches détaillées, médias et preuves | À ouvrir |
| C | Parcours, compétences et relations | À instruire |
| D | Consolidation des modèles et validation | À instruire |

## 2. Contrats de base — partie A

Le modèle de base distingue les informations communes aux cartes et fiches des futurs champs spécifiques aux études de cas. Les identifiants et libellés de code sont en anglais ; la présentation publique est en français. Aucune valeur réelle de statut ou technologie n'est fixée pour une réalisation par ce document.

```typescript
type ProjectId = string;

type ProjectDomain = "game" | "web";

type ProjectKind =
  | "umbrella-project"
  | "prototype"
  | "tool"
  | "application"
  | "design-study";

type ProjectStatus =
  | "in-progress"
  | "completed"
  | "paused"
  | "archived";

interface Project {
  id: ProjectId;
  title: string;
  summary: string;
  kind: ProjectKind;
  status: ProjectStatus;
  technologies: readonly string[];
}

type Catalogs = Record<
  ProjectDomain,
  readonly ProjectId[]
>;
```

| Propriété | Rôle et règle |
| --- | --- |
| id | Identifiant unique, stable et non vide dans la collection ; indépendant du titre affiché. Convention exacte et relation avec les URL à préciser en 03.2.4/03.3. |
| title | Titre de la réalisation, renseigné et autorisé. |
| summary | Résumé court, distinct des contenus détaillés. |
| kind | Nature de la réalisation : fédératrice, prototype, outil, application ou étude de conception ; labels français de présentation à définir sans confondre nature et statut. |
| status | État réel confirmé : en cours, terminé, en pause ou archivé. Un état non vérifié ne doit pas être publié comme confirmé. |
| technologies | Tableau de noms de technologies effectivement utilisées ; ne pas présenter une technologie envisagée comme implémentée. |

Une union littérale restreint les valeurs acceptées à la vérification des types ; les valeurs ne sont pas une enum générée à l'exécution. Le type `ProjectId` est un alias de `string`, pas une contrainte d'unicité ni une preuve d'existence. `readonly` interdit les mutations du tableau à travers la référence typée ; il ne rend pas les données immuables à l'exécution. `Record<ProjectDomain, readonly ProjectId[]>` impose les clés game et web et leurs valeurs tableaux d'identifiants.

## 3. Catalogues — option B validée

Les listes d'identifiants par domaine constituent la référence pour l'appartenance et l'ordre manuel distinct des catalogues. Les objets de la collection commune ne répètent pas une propriété domains ; les domaines présentés dans une fiche sont déduits des listes. Les pages sélectionnent et composent des données et composants communs. Les fonctions de sélection peuvent être réutilisées si le besoin est réel ; les chemins et noms exacts des fichiers restent à confirmer.

Exemple fictif, exclusivement pédagogique : deux enregistrements (un prototype et une application) ; l'application apparaît dans les deux domaines. Ce n'est pas un inventaire de réalisations ni une autorisation de publier un contenu.

```typescript
const exampleProject: Project = {
  id: "example-prototype",
  title: "Exemple de prototype",
  summary: "Prototype utilisé pour apprendre TypeScript.",
  kind: "prototype",
  status: "in-progress",
  technologies: ["C#", "Unity"]
};

const secondProject: Project = {
  id: "second-project",
  title: "Exemple d'application web",
  summary: "Application utilisée pour apprendre TypeScript.",
  kind: "application",
  status: "completed",
  technologies: ["JavaScript", "TypeScript"]
};

const projects: readonly Project[] = [
  exampleProject,
  secondProject
];

const catalogs: Catalogs = {
  game: ["example-prototype", "second-project"],
  web: ["second-project"]
};
```

La collection est unique ; une liste catalogue peut référencer plusieurs projets, et les catalogues peuvent référencer le même projet. La représentation cible doit respecter F03/F04 ; la construction des destinations des fiches uniques sera décidée en 03.3 (F08).

### Invariants et contrôles à prévoir

| Règle | Vérification prévue |
| --- | --- |
| Identité | Chaque projet possède un identifiant non vide, unique au sein de la collection et stable au fil des mises à jour éditoriales. |
| Référence | Chaque identifiant présent dans un catalogue correspond à un enregistrement existant ; contrôler les références inconnues lors de la validation des données. |
| Ordre | L'ordre d'affichage suit chaque liste ; un projet ne doit pas apparaître deux fois dans un même catalogue. |
| Transversalité | Un projet référencé dans game et web reste le même enregistrement et ouvre une seule fiche. Les domaines affichés reflètent les références. |
| Données | Vérifier les champs obligatoires, statuts et technologies, les contenus publics autorisés ; pas de preuve ou technologie inventée. |

Les trois premiers invariants ne sont pas entièrement vérifiables par les types ci-dessus. Exemple de contre-cas statiquement admissible si l'on n'ajoute pas d'autre mécanisme : `{ game: ["identifiant-inexistant"], web: [] }` pour Catalogs. Une validation de cohérence devra détecter cet identifiant. Les règles et outils de tests seront précisées en 03.2.4 ; aucun test exécuté ici. Ne pas remplacer un identifiant inconnu par une fiche factice ; la gestion de l'introuvable sera définie en 03.3.

## 4. Accompagnement pédagogique

Exercice TypeScript n°1 reçu et relu statiquement : structure générale de l'objet, identifiant distinct, deux technologies et déclaration de Catalogs cohérents. Corrections identifiées lors de la revue : guillemet ouvrant manquant sur summary ; nature application et état completed exigés par l'énoncé mais non utilisés ; second-project doit figurer dans game et web. Le parallèle de l'union littérale avec une enum C# est pertinent, préciser que l'union restreint les valeurs à la vérification des types ; finished est refusé pour ProjectStatus (réponse correcte) ; réponse initiale sur les références inexistantes à corriger, ProjectId étant un alias de string, le compilateur n'établit pas l'existence dans la collection. Exemple corrigé et clarification fournis ; aucune compilation ni réussite pratique indépendante attestée. Ne pas publier le code d'exercice erroné comme source applicative.

Les modèles et exemples sont des propositions documentaires fondées sur les orientations approuvées, non du code applicatif installé. La revue distingue syntaxe, conformité à l'énoncé et cohérence des données.

## 5. Point de reprise

**Validation finale et clôture de 03.2.2 A — 2027-01-02 :** Le propriétaire valide explicitement les sept points : modèle de base Project ; identifiants stables et séparation de la nature et de l’état ; catalogues à références ordonnées ; contrôles de cohérence des données à prévoir ; correction et bilan pédagogique ; Data-Model.md v0.1.0 ; clôture de la partie A. Aucune remarque ni modification de fond demandée. La réponse de consolidation est correcte : un doublon de référence dans un même catalogue est accepté par le contrat TypeScript actuel (tableau de chaînes) et entraînerait deux cartes si la liste est parcourue sans contrôle. Il s’agit d’une violation de cohérence fonctionnelle, distincte d’une erreur de typage ; une référence commune à deux catalogues reste autorisée. Un contrôle d’intégrité doit détecter les doublons et références inexistantes, à définir en 03.2.4. Réponse conceptuelle relue, aucune compilation ou exécution attestée. Le modèle de base reste inchangé ; Data-Model.md v0.1.1 enregistre la clôture. Partie A clôturée au niveau conception ; partie B — fiches détaillées, médias et preuves — à ouvrir, puis C et D. Aucun fichier applicatif créé, aucune dépendance installée, compilation, modification de main ou déploiement. Points A01–A05 maintenus ; versions exactes à confirmer avant 03.4.
