# Portabilité du template

Ce document décrit ce que le template transporte réellement et ce qui doit être préparé après migration. Il ne constitue pas une recette d’installation et ne contient aucun secret, chemin de poste ou fournisseur imposé.

## Principe

Le contenu documentaire est portable entre macOS et Windows parce que ses liens sont relatifs, ses exemples sont fictifs et ses outils sont décrits par responsabilité. La portabilité d’un connecteur, d’un navigateur, d’un compte ou d’un service cloud doit être validée séparément dans la mission réelle.

La validation de migration doit utiliser la fiche [`MIGRATION_ENVIRONNEMENT/06_validation/MODELE-controle-portabilite.md`](MIGRATION_ENVIRONNEMENT/06_validation/MODELE-controle-portabilite.md). Elle contrôle une copie ou une archive de test, les encodages, les fins de ligne, les noms avec espaces ou accents, les liens, les fichiers cachés et les attributs du système source.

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
| `path_root` | `<workspace-root>` | Variable injectée par le poste, la CI ou le cloud. |

## Adaptation macOS / Windows

- Conserver les liens Markdown et les chemins de fichiers en relatif.
- Ne pas écrire de chemin utilisateur local, de lettre de lecteur Windows, de nom de compte ou de dossier synchronisé dans un modèle.
- Documenter les commandes dans une section POSIX et une section PowerShell lorsque l’agent futur devra les exécuter.
- Ne pas supposer que Python, Node.js, un navigateur, un plugin ou un gestionnaire de paquets est présent.
- Vérifier l’encodage UTF-8, les accents, les fins de ligne et l’ouverture des images sur les deux systèmes.

## Adaptation CI / cloud

La présence d’un dépôt fictif et de données synthétiques ne suffit pas à conclure que le template est prêt pour le cloud. Avant hébergement, vérifier séparément : identité d’exécution, gestion des secrets, permissions minimales, stockage des artefacts, rétention, journalisation, chiffrement, réseau sortant, règles de partage et suppression des métadonnées locales.

Le template reste utilisable hors ligne si aucun adaptateur réel n’est activé. Les intégrations et les tests applicatifs sont donc des étapes de mission ultérieures.
