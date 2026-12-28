# Point de reprise — refonte du portfolio

Date : 2026-12-28
Branche de travail : feature/portfolio-redesign
Commit de référence initial : d1a4297179c4a787b91a51acc4a28c82dc881d28

## Avancement
- 00.1 — environnement : vérifié. Dépôt cloné et branche de travail publiée par le propriétaire. GitHub Pages publie main, à la racine.
- 00.2 — audit statique du code : réalisé.
- 00.3 — audit fonctionnel et visuel initial : parcours bureau vérifié ; contrôles mobile, accessibilité, performances et liens externes à planifier.
- Choix technique validé : React + Vite + Tailwind CSS ; conservation de GitHub Pages.
- 00.4 — vision : cinq orientations validées par le propriétaire, document v0.1.1. Les exigences détaillées et maquettes restent à valider.
- 00.5 — règles et documentation structurante : cadre initial rédigé et validé par le propriétaire.
- 00.6 — clôture : validée par le propriétaire. La session 00 est close.

## Session 01 — conception fonctionnelle
- Session clôturée sur la branche de refonte après validation explicite du propriétaire.
- 01.1 : parcours U01–U05 validés ; navigation option A avec données et composants communs ; projet RPG fédérateur et fiches individuelles liées, validés par le propriétaire. C01–C06 sont les objectifs de vérification, non encore testés.
- 01.2 : arborescence, navigation principale, accès directs et liens contextuels validés ; page Contact dédiée.
- 01.3 : structure de l'accueil validée ; accroche A technique ; priorité au projet fédérateur ; sélection courte et compétences reliées aux réalisations.
- 01.4 : catalogues en grille simple et ordre manuel, cartes communes, fiches à structure commune et blocs adaptés, étude de cas fédératrice, distinction nature/état/preuves et publication de médias et liens vérifiés et autorisés validés.
- 01.5 : page Parcours validée, approche hybride, CV principal et adaptations ciblées, diffusion réservée aux candidatures (option A), page Contact dédiée sans formulaire.
- 01.6 : cinq fiches prioritaires, quatre projets web complémentaires conservés (Alpine et Cagnotte prioritaires), captures, schémas et vidéo du prototype, présentation sommaire de l'univers (lore privé), préparation progressive validés. Autorisations des contenus exacts en attente.
- 01.7 : cahier des charges, critères d'acceptation et périmètre de la première version explicitement validés ; cahier des charges officialisé en v1.0.0. Clôture de la session 01 approuvée.

## Session 02 — design
- Session ouverte sur la branche de refonte à partir du cahier des charges v1.0.0.
- 02.1 : direction C — Studio logiciel, thème sombre uniquement, équilibre créatif et professionnel, animations légères et discrètes, captures authentiques et schémas validés.
- 02.2 : direction C — Emblème ouvert choisie ; monochrome clair avec accent cyan facultatif et toutes déclinaisons validés comme orientations. Dessin vectoriel v0.1 préparé dans Docs/Design/Monogram ; rendus favicon 16/24/32/48 px vérifiés (16 px pour monochrome), planche contrôlée ; déclinaisons et favicon compact validés par le propriétaire. V0.2 : les angles du signe principal sont rapprochés verticalement (25 à 12 unités de dégagement), lettres et favicon inchangés ; espacement corrigé et clôture de l'étape explicitement validés par le propriétaire. Couleurs et typographie provisoires. Sources SVG inchangées lors de la clôture.
- 02.3 : ouverte. Proposition v0.1 de palette Studio logiciel (cyan principal, ambre éditorial facultatif), trois options typographiques dont A — Space Grotesk + Inter recommandée, hiérarchie et hébergement local proposés ; contrastes calculés et licences candidates consultées. Choix à valider ; rendu réel des polices et interface non testés.
- 02.4 à 02.7 : à faire selon le plan détaillé de la session.

## Documents
- [Audit initial](Portfolio-Audit.md)
- [ADR-001 — Socle technologique](ADR-001-Technology-Stack.md)
- [Vision du portfolio — orientations validées](Project-Vision.md)
- [Règles de collaboration](../AGENTS.md)
- [Feuille de route](Roadmap.md)
- [Cahier des charges fonctionnel](Functional-Requirements.md)
- [Registre des décisions](DecisionLog.md)
- [Session 01 — conception fonctionnelle](Session-01-Functional-Design.md)
- [Session 02 — design et identité visuelle](Session-02-Visual-Design.md)

## Reprise
**Session 02.3 — palette et typographies, selon Session-02-Visual-Design.md.** Valider la proposition v0.1 : couleurs et rôle de l'ambre, option typographique, échelle et stratégie d'hébergement des polices ; compléter les contrôles d'intégration ultérieurement. Le monogramme C v0.2 est validé et 02.2 est close. Les couleurs et la typographie de la signature restent provisoires ; aucun logo n'est intégré au site. Les preuves et autorisations exactes en attente restent à suivre avant intégration. Les maquettes, le routage, la structure technique et le déploiement restent à définir et valider avant initialisation React/Vite.

La clôture de la session 01 concerne la conception fonctionnelle et le périmètre, non le développement ou la publication du futur site. Les contrôles mobile, accessibilité, performances et liens externes n'ont pas encore été exécutés ; ils restent planifiés. Aucun build React n'a été lancé.

Le dépôt est public : ne pas y consigner de données personnelles supplémentaires, d'éléments privés de projets ni de détails confidentiels. Documenter les décisions techniques et les statuts de validation. Toute publication vers main ou modification du déploiement nécessite une validation explicite du propriétaire.

Aucun code applicatif ni paramètre de déploiement n'est modifié par ce point de reprise.
