# Suivi des corrections du template — 2026-09-25

Nature : suivi de chantier documentaire. Périmètre : Produit Exemple fictif, lots 1 à 3 et cadrage Hermès/Codex. Le dépôt Logistique n'est pas présent sur ce Mac : les constats antérieurs sont un historique d'audit non revérifié, sans autorité métier sur un produit réel.

État initial vérifié sur ce laptop : dépôt propre, `main` et `origin/main` alignés sur `93e2ad6902f674a173b22e48503c1d17670907a6`. Le transfert Git entre appareils a été vérifié sur ce Mac ; la conversation Codex et la compatibilité Windows n'ont pas été transférées ni testées par ce fait. Les révisions historiques `37067f52b23f89c53782c1db8a4c9e89be919583` et `cb121f5308f213790c61f0e1e6eb6082d177000e` concernent la publication antérieure, pas les corrections présentes.

Le template ne construit ni runtime, ni connecteur, ni archive, ni intégration. Les exemples restent `SIMULATION — NON EXÉCUTÉ`. Les cinq jobs, neuf routes à la demande et une méthode de soutien du [manifeste](../../portable/flows/manifest.json) restent `enabled: false`, `write_scope: none`. La publication Git de ce dépôt personnel est une livraison explicitement demandée, distincte de ces flows inactifs.

## Lot 1 — relations, contrat et produit fictif

- [x] La chaîne [tâche → parent admissible US/Bug](../../portable/flows/cron-rattachement-taches.md) puis [US/Bug → feature](../../portable/flows/cron-rattachement-tickets.md) est distinguée dans les procédures, la [matrice](../../portable/flows/MATRICE-COUVERTURE.md), le manifeste et l'[adaptateur ticketing](../../portable/adaptateurs-exemples/ticketing.md). Les cas unique et ambigu ont des ancres explicites.
- [x] Le [contrat de handoff](../../HERMES_OUTPUTS/CONTRAT-HANDOFF.md) et les trois relais fictifs fixent producteur, relecteur, phase précédente, prochaine action et références structurées depuis la racine ; les liens Markdown restent relatifs. L'exemple JSON contient `findings: []` et `counts.findings: 0`.
- [x] Le contexte, le glossaire et le coffre indiquent trois équipements et deux états fournis, sans calcul de disponibilité. Le [bug fictif](../../QA/05_bugs/EXEMPLE-BUG-001.md) de date de fin absente pointe vers le scénario 003.
- [x] L'US 001 et la décision de motif courantes portent v2, le scénario 003 courant v2 ; les autres scénarios affichent v1. La [couverture](../../QA/02_couverture/matrice-exemple.csv) et le [rapport simulé](../../QA/04_executions/EXEMPLE-RUN-SIMULATION.md) fixent les deux versions par résultat. La [portabilité](../../PORTABILITE.md) est conçue et bornée par les contrôles réellement faits.

## Lot 2 — cas vérifiables

- [x] [EXEMPLE-TACHE-001 et 002](../../portable/flows/EXEMPLES-flows.md#tache-parent-unique) montrent respectivement un candidat documentaire unique et un `BLOCK` ambigu, sans liaison distante.
- [x] Le [paquet Poker Planning](../../PO/05_backlog/EXEMPLE-paquet-poker-planning.md) prépare US 001 à 003 avec besoins, dépendances, inconnues et questions, sans estimation.
- [x] Le [cycle de rédaction fictif](../../portable/flows/EXEMPLES-flows.md#cycle-redaction-controlee) sépare état initial, proposition, autorisation illustrative, reçu, relecture concordante et variante divergente arrêtée.
- [x] [EXEMPLE-DETTE-001](../../PO/02_metier/01_connaissance/EXEMPLE-dette-motif.md) est ouverte puis clôturée fictivement par EXEMPLE-DECISION-002 v2 et [EXEMPLE-RECU-002](../../PO/02_metier/01_connaissance/EXEMPLE-recu-motif.md).
- [x] Les [archives PO v1](../../PO/90_archives/motif-v1/README.md) et [QA v1](../../QA/90_archives/motif-v1/README.md) conservent l'ancien AC, le scénario 003 v1 et son résultat simulé. Ce résultat ne valide pas la v2 « motif non blanc ».
- [x] Chaque capacité retenue dans la [matrice](../../portable/flows/MATRICE-COUVERTURE.md) renvoie à un cas ou un artefact fictif ; la recette applicative, les services live et les estimations réelles sont explicitement exclus.

## Lot 3 — adaptation de mission et de poste

- [x] Les [trois profils fictifs](../../MIGRATION_ENVIRONNEMENT/01_inventaires/EXEMPLE-profils-migration.md) couvrent Windows avec même produit, nouveau produit avec autres outils, et mission hors ligne. Chaque profil fixe sources, rôles, identités, droits, indisponibilités et décisions conserver / adapter / recréer / exclure.
- [x] L'[adaptateur ticketing](../../portable/adaptateurs-exemples/ticketing.md) sépare identifiant technique et clé affichée modifiable, sans hiérarchie ou champ universel. L'[adaptateur design](../../portable/adaptateurs-exemples/design.md) distingue objet consulté et export daté.
- [x] La [configuration de mission](../../tools/migratable/examples/configuration-produit.json) ne contient plus de racine de travail. Les paramètres du poste sont décrits séparément dans la [portabilité](../../PORTABILITE.md).

## Hermès et Codex

- [x] Les documents courants retiennent Hermès et Codex seulement. Codex est permanent ; un remplacement futur d'Hermès exige adaptation et vérification des contrats.
- [x] Chaque ligne de la matrice donne producteur, relecteur, droits et relais. Hermès porte les quatre jobs à modèle et les trois phases spécialisées séquentielles ; Git reste déterministe sans modèle.
- [x] Les routes générales à la demande restent partageables selon la demande. Codex relit indépendamment et n'applique que les corrections expressément autorisées ; un rapport Hermès ne déclenche jamais une correction automatique.

## Contrôles et livraison

- [x] Vérification statique des liens et ancres Markdown, wikilinks, Canvas, JSON, CSV, identifiants, chemins de handoff, matrice et manifeste. Détails datés dans [CONTROLE_FINAL.md](../../CONTROLE_FINAL.md).
- [x] Revue documentaire des cas unique/ambigu, v1→v2, reçu concordant/divergent et trois profils. Ce ne sont pas des tests d'application.
- [x] Recherche ciblée de secrets, chemins de poste, données professionnelles, troisième agent courant et activation implicite. Windows, Logistique, services et interface Obsidian restent non vérifiés.
- [x] Navigation, arborescence, personnalisation et reprise actualisées ; prompt temporaire supprimé après intégration de son contexte utile.
- [x] Diff documentaire relu ; premier commit cohérent `7f0202a` créé sans écrasement. Navigation et contrôle daté forment le commit de suivi.
- [x] Publication sans force sur `origin/main` du dépôt personnel autorisé : commits `7f0202a` et `bcb8b18`.
- [x] Contrôle post-publication du 2026-09-25 : `HEAD` et `refs/heads/main` distant égaux à `bcb8b189963afd23b34deedee169d53567735a63`, état local vide y compris les fichiers ignorés. Ce suivi fera l'objet d'un dernier commit à vérifier à nouveau après push.

## Reprise en cas d'interruption

Pour toute reprise ultérieure, inspecter `git status`, `HEAD` et le distant. Si une publication future est interrompue, distinguer ce qui est seulement local, commité et poussé ; ne pas déduire le résultat de la présence de ce suivi. Aucun accès au dépôt Logistique ni contrôle Windows n'a été effectué.
