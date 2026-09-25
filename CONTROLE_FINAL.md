# Contrôle final du template

Date du premier contrôle : 2026-09-24. Nature : ANALYSE ; fraîcheur : HISTORIQUE pour cet ancien état local ; validation : NON_APPLICABLE (aucune validation produit) ; gate : WARN. Le contrôle courant du 2026-09-25 figure plus bas.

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

À cette date, la matrice séparait 5 créneaux planifiés, 9 routes à la demande et une méthode de soutien. L’intégrité partageait une procédure entre job et demande. Une variante future d'agent était alors mentionnée ; elle a été retirée des documents courants le 2026-09-25. Les deux exemples d’adaptateurs étaient documentaires.

Les calendriers étaient des illustrations seulement. Fréquence, fuseau, agent d’exécution, scheduler, outils, permissions et toute écriture restaient à requalifier dans le projet cible. Les traitements n'étaient pas exécutés. Windows, installation ou fonctionnement des agents, connecteurs et rétention des crons restaient non vérifiés.

## Contrôle documentaire effectué le 2026-09-25

Nature : revue statique du template sur ce Mac ; gate documentaire `WARN` du fait des limites ci-dessous. L'état initial de la correction était propre et aligné avec `origin/main` à `93e2ad6902f674a173b22e48503c1d17670907a6`. Les chiffres ci-dessous concernent les fichiers locaux avant livraison Git des corrections, après retrait du prompt temporaire.

| Contrôle réellement effectué | Résultat et portée |
|---|---|
| Inventaire local | 212 fichiers hors `.git/` ; aucun fichier ignoré dans l'inventaire Git. |
| Liens Markdown | 235 références locales résolues ; 24 fragments contrôlés, aucun manquant selon les ancres explicites et titres normalisés. |
| Coffre et Canvas | 7 wikilinks et 4 cibles fichier Canvas résolus ; extrémités des relations Canvas présentes. Vérification structurelle, sans ouverture Obsidian. |
| Formats | 5 JSON/Canvas parsés ; 4 CSV lus avec colonnes régulières. |
| Manifeste | 5 jobs, 9 routes à la demande et 1 méthode de soutien ; toutes les entrées ont procédure et exemple existants, `enabled: false`, `write_scope: none`. Aucun job activé. |
| Handoffs | Champs requis et références structurées des trois exemples résolus depuis la racine ; exemple JSON `findings: []` et compteur 0 concordants. |
| Versions et recette | 12 lignes de couverture `SIMULATION — NON EXÉCUTÉ` reliées à des versions présentes dans le rapport courant ; archive v1 distincte du scénario 003 et de l'US 001 v2. Aucun test applicatif. |
| Revue des cas | Candidat tâche unique, tâche ambiguë `BLOCK`, reçu concordant/divergent, dette et remplacement v1→v2 relus comme récits fictifs ; trois profils de migration renseignés. Aucun service consulté. |
| Recherche ciblée | Pas d'identifiant abrégé `EX-US-`, de variante active de troisième agent, de chemin utilisateur absolu ni de motif recherché de secret dans les documents courants. Les URL des exemples sont en `.invalid` ; l'URL GitHub personnelle de reprise est la destination de livraison autorisée. |
| Diff | `git diff --check` sans anomalie avant commits. |

Ces contrôles ne prouvent ni fonctionnement sous Windows, ni ouverture réelle du coffre, ni exécution d'un flow, ni accès au dépôt Logistique ou à un outil de ticketing/design. Les constats d'audit antérieurs du dépôt Logistique ne sont pas revérifiés sur ce Mac. Aucun runtime, connecteur, archive ou rapport de recette exécutée n'a été créé.

Publication Git contrôlée le 2026-09-25 : les deux commits documentaires `7f0202a` et `bcb8b18` ont été poussés sans force vers le dépôt personnel autorisé. Après ce push, `HEAD` et `refs/heads/main` distant égalaient `bcb8b189963afd23b34deedee169d53567735a63` ; `git status --porcelain=v1 --ignored` était vide. Le dernier commit de suivi, s'il est ajouté, nécessite une nouvelle vérification.

## Contrôle du démarrage PO/PM — 2026-09-25

Nature : revue statique et essai de mission **entièrement fictive** sur macOS. Gate documentaire `WARN` : le parcours Windows, l'ouverture du projet dans l'application Codex sur un autre poste et tout outil professionnel restent non vérifiés. L'essai a utilisé le commit local `2320f0c3e138347354873e3f6ea2d9e8e5921687`, avant publication de cette nouvelle étape.

| Contrôle réellement effectué | Résultat et limite |
|---|---|
| Import local jetable | Nouveau clone Git propre du commit ci-dessus ; révision locale et branche source identiques avant retrait du remote. Après retrait, `git remote -v` était vide. Le clone provenait du dépôt local, pas encore de GitHub. |
| Première livraison fictive | Le clone jetable contenait un brief de simulation, deux sources fictives datées, une carte produit, un registre, un processus, une carte UX/UI, un inventaire d'outils, un brouillon PM, une exigence candidate et une livraison initiale. L'exigence restait `PROPOSEE` et `BLOCK` sur la signification de « Disponible » ; aucun calcul de disponibilité ni arbitrage métier n'a été inventé. |
| Liens et formats du template | 292 liens locaux et 24 fragments Markdown résolus ; 7 wikilinks résolus ; 5 JSON/Canvas parsés et 4 CSV lus sans anomalie de colonnes. Revue structurelle, sans rendu Windows ou Obsidian. |
| Liens de l'essai | 313 liens locaux résolus dans le clone après ajout des brouillons fictifs ; les 11 fichiers de test sont restés non suivis dans ce clone jetable. |
| Droits et confidentialité | Manifeste inchangé : entrées désactivées et `write_scope: none`. Recherche ciblée dans le template des motifs de clé privée, jeton Git, clé AWS et chemins de poste sans occurrence. Aucun accès à un service métier. |
| Diff du template | `git diff --check` et contrôle des fichiers indexés sans anomalie avant le commit d'implémentation. |

Le scénario est reproductible depuis `MIGRATION_ENVIRONNEMENT/06_validation/scenario-reprise-mission.md`. Il vérifie le comportement documentaire attendu de Codex dans une simulation locale, pas la qualité d'une source professionnelle, une validation humaine réelle d'une règle, une exécution applicative ou la compatibilité Windows. La publication Git et un clone depuis GitHub ont été contrôlés séparément ensuite, comme indiqué ci-dessous.

Vérification de publication effectuée ensuite le 2026-09-25 : les commits `2320f0c` et `9b79eae` ont été poussés sans force vers `origin/main`. Un nouveau clone GitHub peu profond était propre à `9b79eae8b55832b5b6bec1a02adcf36b69731b89` et contenait le guide de démarrage et le modèle PM. Après retrait d'`origin` dans ce clone, `git remote -v` était vide et l'état Git restait propre. Le `main` distant relu correspondait à cette révision. Cette preuve concerne l'import GitHub sur macOS ; Windows reste non vérifié.
