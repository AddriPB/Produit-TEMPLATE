# Reprendre le template sur un autre appareil

État du chantier au 2026-09-25. Ce document conserve le contexte utile indépendamment de la conversation et du dépôt professionnel de référence.

## Objectif et périmètre

Le dépôt GitHub personnel autorisé transporte les fichiers suivis et l'historique Git. Le clone de ce Mac a été vérifié aligné avec `origin/main` avant les corrections du 2026-09-25 ; les [lots 1 à 3 et le cadrage Hermès/Codex](EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md) sont maintenant documentés. Vérifier à nouveau révision distante et état local après toute livraison ou reprise. Les fichiers internes de Git et les données de session de l'application ne sont pas des fichiers documentaires à ajouter au commit.

## Sur le nouvel appareil

Prérequis : Git et accès au dépôt personnel ; Codex pour reprendre le travail assisté. Aucune installation d'outil métier ni copie du dépôt professionnel n'est nécessaire.

Dans un dossier parent choisi sur l'appareil, cloner vers un nouveau dossier, sans écraser une copie existante. Les mêmes commandes Git conviennent au terminal macOS et à PowerShell :

```sh
git clone https://github.com/AddriPB/Produit-TEMPLATE.git Produit-TEMPLATE
cd Produit-TEMPLATE
git status --short
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

`git status --short` doit être vide et les deux révisions doivent correspondre. Ouvrir ensuite ce dossier comme projet local dans Codex. Ne pas utiliser un ancien worktree ni une copie du produit professionnel.

Le clone Git ne transporte pas la conversation interne de Codex. La reprise documentaire ci-dessous permet de continuer dans une nouvelle tâche locale si la conversation d'origine n'est pas disponible sur l'autre appareil. Le transfert de la tâche d'origine est une opération distincte de l'application ; il n'est pas attesté par le push Git. Ne pas déposer les sessions ou identifiants de connexion dans GitHub.

## Créer le clone distinct d'une mission PO/PM

Ce parcours est distinct de la reprise du **template source** ci-dessus. Chaque mission utilise son propre clone, son propre historique ultérieur et, si nécessaire, un dépôt distant autorisé. Le clone contient déjà Git : ne pas lancer `git init`. Choisir d'abord un dossier parent et un nom de dossier de mission disponibles, sans réutiliser le dossier du template.

Le [journal du chantier PO/PM](EN_COURS_DE_TRAITEMENT/2026-09-25_demarrage-mission-po-pm/README.md) consigne ce qui a été vérifié sur ce Mac et ce qui reste à contrôler sur Windows.

### macOS — Terminal

```sh
git clone https://github.com/AddriPB/Produit-TEMPLATE.git Produit-Mission
```

Après succès du clone, examiner son état :

```sh
cd Produit-Mission
git status --short
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

Seulement après comparaison satisfaisante :

```sh
git remote remove origin
git remote -v
```

### Windows — PowerShell

```powershell
git clone https://github.com/AddriPB/Produit-TEMPLATE.git Produit-Mission
```

Après succès du clone, examiner son état :

```powershell
cd Produit-Mission
git status --short
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

Seulement après comparaison satisfaisante :

```powershell
git remote remove origin
git remote -v
```

`Produit-Mission` est un nom de dossier illustratif à remplacer pour chaque mission. Avant le retrait de `origin`, `git status --short` doit être vide et la révision locale doit correspondre à la révision de `main` lue à distance. Après retrait, `git remote -v` doit être vide. Si un de ces contrôles échoue, consigner l'écart et arrêter la collecte. Le retrait d'`origin` conserve les fichiers et l'historique du clone ; il supprime seulement la destination de publication vers le dépôt personnel du template.

Reporter la révision source dans le [brief de mission](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-brief-mission.md). Ouvrir ce clone dans Codex, faire valider le brief, puis suivre le [démarrage guidé](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md). Un nouveau dépôt distant privé peut être ajouté **uniquement** après vérification de sa destination, de sa classification et des droits du projet cible. Sans dépôt autorisé, travailler localement. Aucun push n'est nécessaire pour alimenter les brouillons.

Sur Windows, vérifier réellement l'ouverture du clone, les noms avec espaces ou accents, la casse, les fins de ligne, l'UTF-8 et les outils disponibles. Les commandes ci-dessus sont documentées mais leur exécution sur Windows n'est pas attestée par ce dépôt.

## Message de reprise à fournir à Codex

> Lis AGENTS.md, README.md, REPRISE.md et le suivi EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md. Inspecte Git et les éventuelles modifications locales avant d'écrire. Le dépôt professionnel de référence n'est pas présent : ses constats restent un historique d'audit, non une lecture actuelle. Vérifie les sources du template et les contrôles datés avant toute nouvelle correction ; ne transforme pas les simulations en résultats exécutés.

## Décisions à conserver pour les prochaines corrections

- Produit fictif : consultation du catalogue et demande de réservation d'équipements ; pas de stock, facturation, notifications, persistance ou calcul de disponibilité.
- Agents retenus : Hermès et Codex uniquement. Codex reste permanent ; un remplacement futur d'Hermès requiert l'adaptation et la vérification des contrats. Maintenir rôles, droits et relais distincts ; aucun rapport Hermès ne déclenche une correction automatique.
- Les lots 1 à 3 validés couvrent fidélité documentaire, exemples complets et adaptation mission/laptop. Pas de runtime, installation, activation, export ni validation Windows dans ces lots.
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

La copie de ce Mac et GitHub étaient identiques et propres à la révision `93e2ad6902f674a173b22e48503c1d17670907a6` avant les corrections. Le contrôle final daté et le suivi indiquent ce qui a ensuite été vérifié et livré. Comparer systématiquement `HEAD`, `origin/main` et l'état local : ce document seul ne prouve pas la publication d'une révision ultérieure, la reprise de la conversation Codex ni la validation Windows.
