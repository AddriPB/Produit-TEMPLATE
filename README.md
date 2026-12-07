# Cadre de travail produit assisté par IA

**Une méthode de Product Owner pour structurer la connaissance, fiabiliser les exigences et rapprocher le backlog de la recette, avec l'appui d'agents IA.**

Ce dépôt est une version générique et documentaire d'un environnement de travail produit. Il utilise un produit fictif (réservation d'équipements) pour illustrer la méthode sans exposer de données professionnelles.

![Architecture : Nexus, dépôt produit et agents IA](architecture-produit.svg)

## À quoi sert ce cadre ?

- **Capitaliser la connaissance** : conserver les sources, règles métier, décisions et leurs évolutions dans un référentiel versionné.
- **Préparer le backlog** : qualifier les besoins, rédiger des exigences testables, identifier les dépendances et les ambiguïtés avant les échanges avec l'équipe.
- **Relier PO et QA** : associer les critères d'acceptation aux scénarios de test, conserver leur version et identifier les impacts d'un changement.
- **Coordonner humain et agents** : suivre les actions ouvertes dans une to-do list commune et encadrer les analyses, les relectures et les propositions des agents.

## Trois exemples concrets à explorer

### 1. De la demande métier à la recette

Un besoin de réservation génère une exigence, des critères d'acceptation et des scénarios de test. La couverture et les limites de chaque résultat restent explicites.

[User Story](PO/03_exigences/base_par_ecran/reservation_equipement/us/EXEMPLE-US-001.md) · [Matrice de couverture QA](QA/02_couverture/matrice-exemple.csv) · [Exemple d'anomalie](QA/05_bugs/EXEMPLE-BUG-001.md)

### 2. Faire évoluer une règle sans perdre l'historique

Lorsqu'une règle métier change, le système conserve la décision antérieure, identifie les exigences et les scénarios concernés, et distingue les anciens résultats de la couverture courante.

[Décision versionnée](PO/03_exigences/decisions/EXEMPLE-DECISION-002.md) · [Reçu de propagation](PO/02_metier/01_connaissance/EXEMPLE-recu-motif.md)

### 3. Auditer la testabilité d'un backlog avec des agents

Des phases spécialisées identifient les lacunes, évaluent la testabilité et proposent des clarifications. Une relecture indépendante précède l'arbitrage humain ; aucune modification de ticket n'est implicite.

[Workflow d'audit](portable/flows/audit-backlog-testabilite.md) · [Handoffs illustratifs](HERMES_OUTPUTS/README.md)

## Un environnement partagé entre le PO et les agents

Le dépôt Git constitue un espace de travail persistant : la connaissance et les décisions ne reposent pas uniquement sur l'historique d'une conversation avec une IA.

Le [registre des actions ouvertes](TRAVAIL_A_FAIRE.md) centralise le travail à faire. Dans mon environnement de travail, cette to-do list est exploitée par les agents et par **Nexus**, une application personnelle que j'ai développée pour le pilotage quotidien :

- **To-do list en temps réel** : visualisation par tâche et par priorité, directement à partir du fichier `TRAVAIL_A_FAIRE.md`.
- **Raccourcis de flows** : accès rapide aux workflows, avec une sélection personnalisable des flows favoris.

Nexus est un complément au référentiel ; son code n'est pas fourni ici. Le registre ne se substitue pas au backlog officiel de l'équipe.

Les rôles des agents sont séparés : collecte, analyse, vérification et application des actions autorisées. Les décisions métier restent humaines. Les rapports d'un agent ne déclenchent pas automatiquement de corrections.

## Une méthode portable, pas un choix imposé d'outils

Le fonctionnement de référence décrit Codex et Hermès. La structure documentaire, les conventions, les rôles et les workflows sont toutefois conçus pour être adaptés à d'autres agents, notamment **Claude Code**, ainsi qu'à différents outils de ticketing et de design.

Le passage à Claude Code nécessite l'adaptation des instructions, des intégrations et des tâches planifiées propres à l'environnement cible. Aucune migration complète vers Claude Code n'est revendiquée.

[Responsabilités des agents](portable/AGENTS-ET-CRONS.md) · [Catalogue des workflows](portable/flows/MATRICE-COUVERTURE.md) · [Contrats d'adaptation](tools/migratable/README.md)

## Ce que contient le dépôt

| Zone | Contenu |
| --- | --- |
| [PO/](PO/) | Connaissance métier, exigences, UX/UI, décisions et backlog |
| [QA/](QA/) | Protocoles, couverture, scénarios, résultats et anomalies |
| [PM/](PM/) | Modèles de pilotage par objectifs, hypothèses et indicateurs |
| [Coffre Produit Exemple/](Coffre%20Produit%20Exemple/) | Navigation dans la connaissance produit |
| [portable/](portable/) et [HERMES_OUTPUTS/](HERMES_OUTPUTS/) | Workflows, tâches planifiées, contrats et exemples de relais |
| [MIGRATION_ENVIRONNEMENT/](MIGRATION_ENVIRONNEMENT/) | Démarrage, personnalisation et transfert d'une mission |

## Périmètre et limites

- Le produit et les exemples métier sont fictifs ; les résultats QA sont des simulations non exécutées.
- Les workflows et tâches planifiées sont documentés mais inactifs dans ce template. Il ne contient aucun moteur, connecteur actif ou script de recette exécutable.
- Les règles et sources du produit cible, les permissions et les intégrations doivent être définies et validées avant utilisation.
- Ce dépôt illustre une méthode, pas une organisation à imposer à une équipe. Chaque pratique est à adapter aux besoins et aux outils existants.

## Pour approfondir ou reprendre le template

- [Guide d'utilisation complet](GUIDE-UTILISATION.md) — documentation de référence et parcours de reprise.
- [Traçabilité et relations documentaires](RELATIONS.md)
- [Conventions et qualification des informations](CONVENTIONS.md)
- [Consignes générales des agents](AGENTS.md)
- [Détails de l'arborescence](ARBORESCENCE.md)
- [Contrôles documentaires historiques et limites](CONTROLE_FINAL.md)
