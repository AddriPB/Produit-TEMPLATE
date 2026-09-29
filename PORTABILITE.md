# Portabilité du template

Ce document décrit ce que le template transporte réellement et ce qui doit être préparé après migration. Il ne constitue pas une recette d’installation et ne contient aucun secret, chemin de poste ou fournisseur imposé.

## Principe

Le contenu documentaire est conçu pour être portable entre macOS et Windows : ses liens visent des chemins relatifs, ses exemples sont fictifs et ses outils sont décrits par responsabilité. Le transfert Git de ce dépôt a été contrôlé sur le laptop macOS cible ; l’ouverture complète du coffre et le fonctionnement sous Windows restent non vérifiés. La portabilité d’un connecteur, d’un navigateur, d’un compte ou d’un service cloud doit être validée séparément dans la mission réelle.

La validation de migration doit utiliser la fiche [`MIGRATION_ENVIRONNEMENT/06_validation/MODELE-controle-portabilite.md`](MIGRATION_ENVIRONNEMENT/06_validation/MODELE-controle-portabilite.md). Elle contrôle une copie ou une archive de test, les encodages, les fins de ligne, les noms avec espaces ou accents, les liens, les fichiers cachés et les attributs du système source.

Les dossiers `HERMES_OUTPUTS/` et `PO/01_sources/prototype_figma/` sont des noms d’exemple hérités, pas des dépendances de l’organisation cible. Lors d’une migration, choisir un emplacement générique de relais d’agents et des responsabilités design/ticketing ; renommer ou mapper les chemins et liens seulement après contrôle de leurs références. Aucun nom de fournisseur ne définit une règle produit.

## Matrice des environnements

| Élément | Laptop macOS | Laptop Windows | CI | Cloud / espace partagé |
|---|---|---|---|---|
| Fichiers Markdown, CSV, JSON et images fictives | Disponible hors ligne | Disponible hors ligne | Versionné ou importé selon la politique | Stocké dans le dépôt ou l’espace autorisé |
| Liens et chemins | Liens relatifs avec `/` | Liens relatifs avec `/` dans Markdown ; adapter les chemins système des commandes | Racine de workspace injectée | Racine de volume ou de dépôt injectée |
| Shell | Terminal compatible POSIX si nécessaire | PowerShell ou terminal approuvé | Shell de l’image CI à documenter | Commandes interdites tant que l’image et les droits ne sont pas validés |
| Outil de ticketing | Adaptateur local ou connecteur approuvé | Même contrat, installation propre au poste | Jeton fourni par le gestionnaire de secrets de la CI | Compte de service ou connexion fédérée selon la plateforme |
| Outil de design | Référence documentaire ou intégration autorisée | Même contrat | Export contrôlé ou accès CI explicitement autorisé | Accès et conservation à valider avec la gouvernance |
| Outil de test | Futur runner choisi par la mission | Futur runner choisi par la mission | Image et navigateurs à figer | Environnement de test isolé à définir |
| Coffre de connaissance | Optionnel | Optionnel | Ne pas en faire une dépendance | Optionnel, avec contrôle des droits |
| Secrets et sessions | Hors du dossier | Hors du dossier | Variables protégées, jamais dans les artefacts | Gestionnaire de secrets, jamais dans le dépôt |
| Sorties | Dossier de travail autorisé | Dossier de travail autorisé | Artefacts de build ou de rapport | Espace de sortie approuvé et rétention définie |

## Paramètres à prévoir après migration

Pour chaque outil réel, créer une fiche dans `tools/migratable/adapters/` avec les paramètres suivants :

| Paramètre | Exemple fictif | Règle |
|---|---|---|
| `provider` | `ticketing-example` | Nom du fournisseur choisi pour la mission ; ne pas le déduire du template. |
| `base_url` | `https://ticketing.example.invalid` | URL illustrative uniquement dans un exemple ; l’URL réelle reste dans la configuration autorisée du projet. |
| `project_key` | `DEMO` | Identifiant du projet réel, à renseigner uniquement après migration. |
| `read_scope` | `tickets,attachments` | Liste minimale des données consultées. |
| `write_scope` | `none` | `none` par défaut ; toute écriture doit être explicitement autorisée et relue. |
| `secret_ref` | `secret://mission/ticketing` | Référence conceptuelle vers un gestionnaire de secrets ; aucune valeur dans le dossier. |

La [configuration d'exemple](tools/migratable/examples/configuration-produit.json) ne porte que les paramètres fictifs de mission : produit, fournisseurs, portées et références conceptuelles de secrets. La racine de travail, le shell, les outils installés, les fins de ligne et l'identité Git sont des paramètres du laptop ou de l'environnement CI ; ils sont renseignés séparément après inventaire. Aucun chemin de poste n'est enregistré dans l'exemple de mission.

## Adaptation macOS / Windows

- Conserver les liens Markdown et les chemins de fichiers en relatif.
- Ne pas écrire de chemin utilisateur local, de lettre de lecteur Windows, de nom de compte ou de dossier synchronisé dans un modèle.
- Documenter les commandes dans une section POSIX et une section PowerShell lorsque l’agent futur devra les exécuter.
- Ne pas supposer que Python, Node.js, un navigateur, un plugin ou un gestionnaire de paquets est présent.
- Vérifier l’encodage UTF-8, les accents, les fins de ligne et l’ouverture des images sur les deux systèmes.

## Adaptation CI / cloud

La présence d’un dépôt fictif et de données synthétiques ne suffit pas à conclure que le template est prêt pour le cloud. Avant hébergement, vérifier séparément : identité d’exécution, gestion des secrets, permissions minimales, stockage des artefacts, rétention, journalisation, chiffrement, réseau sortant, règles de partage et suppression des métadonnées locales.

Le template reste utilisable hors ligne si aucun adaptateur réel n’est activé. Les intégrations et les tests applicatifs sont donc des étapes de mission ultérieures.

## Dépôt et archive

Le clone Git complet est le mode principal de reprise du template sur un autre poste. Suivre [REPRISE.md](REPRISE.md) pour récupérer les fichiers et continuer le chantier sans dépôt professionnel. Tous les contenus livrables sont versionnés ; les recommandations pour un futur ignore sont dans le [guide dédié](MIGRATION_ENVIRONNEMENT/guide-futur-gitignore.md).

Pour une mission, importer le template une seule fois directement dans le dossier local dédié. Après vérification de l'état propre et de la révision source, retirer le remote du template avant toute donnée client et consigner la révision dans le brief. Le clone local devient le workspace de mission ; ne pas créer un second clone ni ajouter de remote à l'initialisation. Un éventuel remote de mission n'est configuré qu'à une étape ultérieure, après vérification de sa destination et de ses droits. Les commandes Terminal et PowerShell du guide de reprise ne valent pas preuve d'exécution Windows ; contrôler le clone sur le poste réel.

Le dépôt de travail possède son propre historique Git. Si une archive documentaire est produite plus tard, son exclusion de `.git/` devra être contrôlée sur l'archive réelle ; aucune archive n'est produite ni attestée ici. Le [parcours de démarrage](MIGRATION_ENVIRONNEMENT/00_pilotage/checklist-demarrage-produit.md) sépare les contrôles du poste, du produit et des outils.

## Parcours de mission et reprise

Le parcours central est [REPRISE.md](REPRISE.md). L’agent distingue entretien du template, nouveau produit, reprise et changement de machine. Une mission utilise les destinations du brief ; les exemples et journaux du template restent pédagogiques ou historiques.

- [Copies de modèles et démarrage progressif](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md).
- [Preuve d’import](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-preuve-import.md) et [point de reprise](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-point-reprise.md).
- [Transfert de la même mission](MIGRATION_ENVIRONNEMENT/00_pilotage/TRANSFERT-MISSION.md) et [reçu](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-transfert-mission.md).
- [Clôture](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-cloture-mission.md).
