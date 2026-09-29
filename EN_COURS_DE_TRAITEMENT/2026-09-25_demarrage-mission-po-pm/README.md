# Suivi — Démarrage d'une mission PO/PM

Date : 2026-09-25. Nature : journal de chantier **non autoritaire**. Objectif initial : rendre le template importable depuis un dépôt source séparé sur Mac ou Windows, puis guider Codex pour constituer une connaissance produit sourcée. Aucun produit professionnel n'a été lu pour ce chantier.

**Clarification du 2026-09-29 :** « clone distinct » désigne le workspace local de mission, distinct du dépôt source du template. Il ne faut pas créer deux clones locaux pour initialiser une même mission : importer une fois le template directement dans le dossier de mission, puis utiliser ce dossier dans Codex.

## État au point de reprise

Ce tableau est une photographie au 2026-09-25. L’action Windows encore ouverte et son statut courant sont suivis dans le [registre central](../../TRAVAIL_A_FAIRE.md).

| Étape | État | Trace et limite |
|---|---|---|
| Import et séparation Git | TERMINÉ | [REPRISE.md](../../REPRISE.md) distingue reprise du template et clone de mission ; le remote du template est retiré avant toute collecte réelle. Instructions Terminal macOS et PowerShell documentées. |
| Brief et droits | TERMINÉ | [Brief modèle](../../MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-brief-mission.md) : rôle PO/PM, périmètre, validateur, sources, classification, droits et révision source. `AGENTS.md` distingue mode template et mode mission. |
| Parcours Codex | TERMINÉ | [Démarrage guidé](../../MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md) et [première livraison](../../MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-livraison-initiale.md) : brouillons locaux sourcés, arbitrage humain avant promotion. |
| Modèles de connaissance | TERMINÉ | Index de sources de mission, contexte produit, processus, parcours UX/UI, outils et ticketing, registre de connaissance et [pilotage PM](../../PM/MODELE-pilotage-produit.md). Les exemples restent fictifs et leur [table de remplacement](../../MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-table-remplacement-exemples.md) est prévue. |
| Vérification statique | TERMINÉ sur ce Mac | 292 liens locaux, 24 fragments, 7 wikilinks, 5 JSON/Canvas et 4 CSV contrôlés ; manifeste inactif et sans écriture. Détails et portée dans [CONTROLE_FINAL.md](../../CONTROLE_FINAL.md). |
| Rejeu fictif | TERMINÉ sur ce Mac | Clone jetable local du commit `2320f0c` ; onze brouillons fictifs, chaîne source → connaissance → processus/UX → question `BLOCK` → exigence `PROPOSEE`. Aucun arbitrage métier réel. |
| Import depuis GitHub | TERMINÉ sur ce Mac | Publication des commits `2320f0c`, `9b79eae` et `719db39` sans force. Le 2026-09-25, `HEAD` local et `origin/main` distant correspondaient à `719db39c7db3254a3c74f1c3563650e59dfd1604`. Un clone GitHub propre de `9b79eae` contenait le guide et le modèle PM ; le retrait d'`origin` y a été contrôlé. |
| Windows | NON VÉRIFIÉ AU 2026-09-25 | Aucun poste Windows n'avait été utilisé à cette date. La suite du contrôle est suivie dans le [registre central](../../TRAVAIL_A_FAIRE.md). Ne pas déclarer Windows validé avant vérification directe. |

## Principes du snapshot initial — à lire avec la clarification du 2026-09-29

- Le dépôt source du template reste séparé du workspace local de mission ; le parcours d'import unique est précisé dans la mise à jour du 2026-09-29 ci-dessous.
- Codex peut rédiger localement des brouillons dans le périmètre confirmé. Une règle, décision ou exigence courante nécessite un arbitrage humain référencé. Aucun `PASS` documentaire ne remplace cette validation.
- `PO/01_sources/index_sources.md` est fictif ; le clone de mission crée `PO/01_sources/index_sources-mission.md`. Un élément `EXEMPLE-` ne prouve rien sur un autre produit.
- Tous les services distants gardent `write_scope: none` et les flows restent désactivés. Le chantier ne livre ni connecteur, ni cron, ni test applicatif.
- PM signifie Product Manager. Le socle de découverte est commun PO/PM ; le pilotage PM complète la chaîne PO/QA.

## Reprendre plus tard

1. Lire `AGENTS.md`, `README.md`, ce suivi et `CONTROLE_FINAL.md` ; vérifier `git status --short`, `git rev-parse HEAD` et `git ls-remote origin refs/heads/main` avant toute écriture ou publication.
2. Pour une mission réelle, importer une seule fois le template directement dans le dossier local de mission, vérifier l'état et la révision, retirer `origin`, puis ouvrir ce même clone dans Codex selon `REPRISE.md`. Ne pas créer de second clone ni copier des brouillons client dans le dépôt source du template.
3. Sur un vrai poste Windows, rejouer le [scénario de reprise](../../MIGRATION_ENVIRONNEMENT/06_validation/scenario-reprise-mission.md), remplir la [fiche de portabilité](../../MIGRATION_ENVIRONNEMENT/06_validation/MODELE-controle-portabilite.md), puis ajouter ici les résultats datés et les écarts. Si Windows échoue, garder le constat `BLOCK` ciblé et corriger sans masquer le résultat initial.

Destination de ce paquet : conserver ici tant que la validation Windows et la première mission autorisée ne sont pas documentées ; ensuite archiver ou intégrer les décisions pérennes à `REPRISE.md` et `PORTABILITE.md`, avec liens revérifiés.

## Mise à jour — 2026-09-29 — import unique d'une mission

- Routage retenu : le dépôt GitHub et ce dépôt source restent fictifs ; sur le poste client, un seul clone direct du template sert de workspace de mission.
- Avant toute donnée client, vérifier l'état propre et la correspondance de `HEAD` avec `main`, noter la révision, retirer `origin` et confirmer l'absence de remotes et d'upstream.
- Les documents de reprise, démarrage Codex, checklist et routage du dépôt sont alignés sur cette séquence. Les réponses de cadrage ne produisent que des points qualifiés et sourcés, sans transcription ; les dossiers existants sont réutilisés et une sous-zone est créée si nécessaire.
- Vérifications locales : `git diff --check` est propre ; 89 liens Markdown locaux résolvent dans les 11 documents mis à jour ; les commandes Terminal et PowerShell sont cohérentes pour l'import, la déconnexion et la reprise du template. Un dépôt Git temporaire propre a été déconnecté avec succès, sans remote ni upstream ; des clones modifiés ou divergents restent détectés avant la déconnexion.
- Portée et limites : aucun accès GitHub ni poste Windows n'a été utilisé pour ce contrôle ; Windows reste NON VÉRIFIÉ et aucune publication distante n'est revendiquée.
