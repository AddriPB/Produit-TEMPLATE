# Contrôle final du template

Date : 2026-09-24. Nature : ANALYSE ; fraîcheur : ACTUELLE pour l’état local contrôlé ; validation : NON_APPLICABLE (aucune validation produit) ; gate : WARN.

## Périmètre et méthode

Lecture du contenu documentaire local, inventaire hors `.git/`, contrôle ad hoc des références, parsing JSON/Canvas, lecture des CSV et revue du fil fictif. Aucun programme de contrôle n’est livré dans le template. Aucun service distant ni test applicatif n’a été exécuté.

Le dépôt de travail possède son propre historique Git. L’exclusion de `.git/` concerne une future archive documentaire de migration. Le contrôle du 2026-09-09 est historique : ses garanties d’absence de Git ne décrivent plus le dépôt de travail. Sa version antérieure reste consultable dans l’historique Git ; ses affirmations non revérifiées ne sont pas reprises comme résultats actuels. Le dépôt produit de référence a été lu sans exécuter ses scripts ni ses flows ; son état Git n’a pas été modifié par cette intervention.

## Résultats exécutés le 2026-09-24

| Contrôle | Résultat constaté | Portée et limite |
|---|---|---|
| Inventaire | 199 fichiers, 87 dossiers hors `.git/` ; aucun dossier sans README | État local après ajouts documentaires ; le dépôt conserve son historique Git |
| Liens Markdown | 132 cibles locales contrôlées, aucune manquante | Ancres non vérifiées par moteur Markdown complet |
| Coffre | 7 wikilinks et 4 cibles fichier du Canvas résolus ; extrémités des relations du Canvas valides | Vérification des chemins, sans ouverture dans Obsidian |
| JSON | Tous les JSON du dépôt et 1 Canvas parsés sans erreur | Syntaxe ; pas de validation d’une intégration |
| Encodage | Fichiers textuels lus en UTF-8 sans erreur | Compatibilité d’affichage sur poste cible non testée |
| Fil fictif | Deux features, trois besoins/US, jeu de trois équipements, décisions et scénarios contrôlés | États fournis uniquement ; aucun calcul de disponibilité, persistance ou exécution |
| Couverture flow | 5 jobs planifiés, 9 routes à la demande et 1 méthode de soutien référencent leurs documents | Chaque entrée désactivée, `write_scope: none`; aucun moteur ni scheduler installé |
| Manifestes et exemples | Tous les documents et exemples référencés par le manifeste existent ; 11 lignes de matrice QA pointent vers des scénarios/résultats existants | Le parsing et les chemins ne prouvent pas une exécution réelle |
| Adaptateurs | Variantes ticketing Azure DevOps/Jira et design live/export daté décrites | Champs, versions et permissions de toute instance cible restent à vérifier |
| Cas flows | Match unique/ambigu, note, design, contradiction, dette, décision remplacée et absence de changement relus comme simulations | Aucun vrai ticket, outil, scheduler ou agent n’a été interrogé |
| Modèles et qualification | Nature, fraîcheur, validation et gate distingués dans les modèles enrichis ; index des sources aligné | Les modèles vierges portent NON_EVALUE, aucun PASS anticipé |
| Image | JPEG affiché et relu : EXEMPLE FICTIF, Projecteur polyvalent, Disponible, période 10–13, action Valider la réservation | Visuel pédagogique inchangé, aucune preuve d’usage ou règle déduite de l’image |
| Métadonnées JPEG | Signatures JPEG présentes ; aucun marqueur EXIF ou Photoshop détecté | Pas d’audit exhaustif des métadonnées ni des attributs du système |
| Confidentialité textuelle | Aucun motif recherché de chemin utilisateur absolu, clé privée, jeton Git ou nom du produit source détecté ; URL HTTP(S) détectées limitées aux domaines .invalid | Recherche ciblée des noms et contenus textuels, pas une garantie exhaustive d’absence de secret |
| Contenu local | Aucun lien symbolique de fichier détecté ; chemins cachés documentaires limités à .gitignore et au dossier .obsidian avec son README | `.git/` exclu du scan de contenu ; aucun runtime ajouté |
| Périmètre | Aucun moteur, connecteur ni fichier de code ajouté ; aucune entrée manifeste active ; `AGENTS.md` du template reflète désormais le périmètre étendu | Sources brutes et dépôt produit de référence inchangés ; sans commit ni push |
| Diff | Contrôle des espaces et erreurs de patch sans anomalie | Contrôle local, non validation métier |

## Cas sensibles relus

Les [trois scénarios documentaires](MIGRATION_ENVIRONNEMENT/06_validation/scenarios-controle-documentaire.md) couvrent source manquante, décision remplacée et exigence modifiée affectant la recette. La revue confirme les dispositions attendues : blocage ciblé, conservation de l’antérieur et réexamen de la couverture. Les deux derniers cas sont hypothétiques ; aucune règle n’a été remplacée et aucun résultat QA n’a été produit.

## Contrôles restant à réaliser

- Compatibilité Windows, gestion de la casse, noms avec espaces et accents, fins de ligne et ouverture réelle du coffre Obsidian.
- Création puis inspection d’une archive de migration : exclusion de `.git/`, fichiers locaux ignorés, métadonnées et attributs du système source.
- Validation des sources, rôles, règles, identifiants et correspondances d’outils dans le produit cible, via la [checklist de démarrage](MIGRATION_ENVIRONNEMENT/00_pilotage/checklist-demarrage-produit.md).
- Toute installation, connexion, intégration, CI ou utilisation cloud : hors périmètre et non vérifiée.

Le gate WARN reflète ces limites de portabilité. Le socle documentaire est contrôlé localement ; aucune aptitude d’un environnement cible n’est déclarée par anticipation.

## Complément de couverture documentaire — 2026-09-24

La [matrice des flows](portable/flows/MATRICE-COUVERTURE.md) sépare 5 créneaux planifiés, 9 routes à la demande (incluant les deux fondations déjà présentes) et la méthode de consignation à la demande de changement qualifié. L’intégrité documentaire partage une procédure entre son mode planifié et son mode demandé. Le [modèle d’agents](portable/AGENTS-ET-CRONS.md) décrit les rôles et signale Claude Code comme extension future non implémentée. Les deux exemples d’adaptateurs sont documentaires.

Les calendriers sont des illustrations seulement. Fréquence, fuseau, agent d’exécution, scheduler, outils, permissions et toute écriture sont à requalifier dans le projet cible. Les traitements ne sont pas exécutés. Windows, installation ou fonctionnement d’Hermès/Codex/Claude Code, connecteurs et rétention de crons restent non vérifiés.
