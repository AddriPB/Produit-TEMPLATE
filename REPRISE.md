# Reprendre le template sur un autre appareil

État du chantier au 2026-09-25. Ce document conserve le contexte utile indépendamment de la conversation et du dépôt professionnel de référence.

## Objectif immédiat et périmètre

Publier tous les fichiers du template sur le dépôt GitHub personnel autorisé, puis cloner ce dépôt sur le nouvel appareil. Les fichiers internes de Git et les données de session de l'application ne sont pas des fichiers documentaires à ajouter au commit. Le clone transporte les fichiers suivis et l'historique Git.

Le chantier d'amélioration reste décrit dans le [plan avec suivi](EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md). Les corrections des lots 1 à 3 et le cadrage Hermès/Codex ne sont pas exécutés pendant cette publication. Les modifications documentaires antérieures présentes sur le disque font partie de la livraison.

## Sur le nouvel appareil

Prérequis : Git et accès au dépôt personnel ; Codex pour reprendre le travail assisté. Aucune installation d'outil métier ni copie du dépôt professionnel n'est nécessaire.

Dans un dossier parent choisi sur l'appareil, cloner vers un nouveau dossier, sans écraser une copie existante. Les mêmes commandes Git conviennent au terminal macOS et à PowerShell :

```sh
git clone https://github.com/AddriPB/Produit-TEMPLATE.git "PRODUIT - TEMPLATE"
cd "PRODUIT - TEMPLATE"
git status --short
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

`git status --short` doit être vide et les deux révisions doivent correspondre. Ouvrir ensuite ce dossier comme projet local dans Codex. Ne pas utiliser un ancien worktree ni une copie du produit professionnel.

Le clone Git ne transporte pas la conversation interne de Codex. La reprise documentaire ci-dessous permet de continuer dans une nouvelle tâche locale si la conversation d'origine n'est pas disponible sur l'autre appareil. Le transfert de la tâche d'origine est une opération distincte de l'application ; il n'est pas attesté par le push Git. Ne pas déposer les sessions ou identifiants de connexion dans GitHub.

## Message de reprise à fournir à Codex

> Lis AGENTS.md, README.md, REPRISE.md puis le plan EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md. Inspecte l'état Git avant d'écrire. Ce template doit être amélioré sans accès au dépôt professionnel de référence. Les constats utiles sont conservés ci-dessous. Ne prétends pas relire une source absente. Avant d'exécuter les corrections, confirme le périmètre demandé dans cette nouvelle tâche ; la dernière intervention était limitée à la publication Git. Conserve l'avancement, les contrôles, commits et prochaines actions dans le plan pour résister à une interruption de quota.

## Décisions à conserver pour les prochaines corrections

- Produit fictif : consultation du catalogue et demande de réservation d'équipements ; pas de stock, facturation, notifications, persistance ou calcul de disponibilité.
- Agents retenus : Hermès et Codex uniquement. Codex reste permanent ; seul Hermès peut être remplacé dans le futur. Maintenir les rôles, droits et relais distincts. Cette décision doit encore être propagée dans les documents anciens qui mentionnent d'autres agents.
- Corriger uniquement les lots 1 à 3 validés : fidélité documentaire, exemples complets, adaptation mission/laptop. Pas de runtime, installation, activation, export ni validation Windows dans ces lots.
- Tous les contenus livrables du template sont suivis par Git ; les recommandations de futur ignore sont [documentaires](MIGRATION_ENVIRONNEMENT/guide-futur-gitignore.md).

## Constats d'audit disponibles sans le dépôt de référence

Ces constats proviennent de l'audit local précédent ; ils ne constituent pas une nouvelle lecture du produit réel sur cet appareil.

- La référence distinguait tâche → US ou Bug et US/Bug → fonctionnalité. Le template a confondu ces niveaux en décrivant tâche → Feature : utiliser un parent admissible configurable et une tâche fictive concrète.
- Les chemins structurés des handoffs mélangent plusieurs bases ; retenir la racine du dépôt, ajouter rôle relecteur, prochaine action et traçabilité de phase. Les liens Markdown restent relatifs au fichier qui les contient.
- La dette résolue et la décision remplacée sont surtout hypothétiques ; les illustrer avec historique et reçu, sans changer les règles courantes du produit fictif.
- Le rapport QA ne fixe pas les versions des exigences/scénarios ; lier un résultat à la version lue et conserver les anciens résultats comme historiques après évolution.
- Des fragments de liens vers EXEMPLES-flows.md ne correspondent pas aux titres accentués ; vérifier ancres et chemins.
- Le contexte ne décrit que Disponible malgré la présence d'Indisponible dans le catalogue. Le coffre reste centré sur la réservation.
- Le bug de date de fin absente doit référencer le scénario 003 qui couvre ce cas. Vérifier aussi les compteurs/champs du handoff toolkit et les identifiants abrégés EX-US.
- Prévoir trois reprises renseignées : poste seul, autre produit/outils, mission hors ligne. Distinguer identité technique et clé affichée des tickets ; ne pas présumer une clé Jira immuable.
- Le template est conçu pour la portabilité ; Windows et les intégrations n'ont pas été validés. Les contrôles historiques ne dispensent pas d'une vérification du clone cible.

Si une correction exige une information absente, noter précisément l'inconnue au lieu d'inventer le comportement de référence. Les futures corrections doivent rester génériques et fictives.

## État de transfert

Le contenu du template a été commité et poussé sur la branche main du dépôt personnel. Vérifier à nouveau les révisions local/distant sur le nouvel appareil : la présence de ce document dans le clone ne prouve pas une reprise de session Codex ni une validation du laptop.
