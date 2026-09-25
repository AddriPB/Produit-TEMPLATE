# Suivi — Démarrage d'une mission PO/PM

Date : 2026-09-25. Nature : journal de chantier **non autoritaire**. Objectif : rendre le template importable dans un clone distinct sur Mac ou Windows, puis guider Codex pour constituer une connaissance produit sourcée. Aucun produit professionnel n'a été lu pour ce chantier.

## État au point de reprise

| Étape | État | Trace et limite |
|---|---|---|
| Import et séparation Git | TERMINÉ | [REPRISE.md](../../REPRISE.md) distingue reprise du template et clone de mission ; le remote du template est retiré avant toute collecte réelle. Instructions Terminal macOS et PowerShell documentées. |
| Brief et droits | TERMINÉ | [Brief modèle](../../MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-brief-mission.md) : rôle PO/PM, périmètre, validateur, sources, classification, droits et révision source. `AGENTS.md` distingue mode template et mode mission. |
| Parcours Codex | TERMINÉ | [Démarrage guidé](../../MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md) et [première livraison](../../MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-livraison-initiale.md) : brouillons locaux sourcés, arbitrage humain avant promotion. |
| Modèles de connaissance | TERMINÉ | Index de sources de mission, contexte produit, processus, parcours UX/UI, outils et ticketing, registre de connaissance et [pilotage PM](../../PM/MODELE-pilotage-produit.md). Les exemples restent fictifs et leur [table de remplacement](../../MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-table-remplacement-exemples.md) est prévue. |
| Vérification statique | TERMINÉ sur ce Mac | 292 liens locaux, 24 fragments, 7 wikilinks, 5 JSON/Canvas et 4 CSV contrôlés ; manifeste inactif et sans écriture. Détails et portée dans [CONTROLE_FINAL.md](../../CONTROLE_FINAL.md). |
| Rejeu fictif | TERMINÉ sur ce Mac | Clone jetable local du commit `2320f0c` ; onze brouillons fictifs, chaîne source → connaissance → processus/UX → question `BLOCK` → exigence `PROPOSEE`. Aucun arbitrage métier réel. |
| Import depuis GitHub | TERMINÉ sur ce Mac | Publication des commits `2320f0c`, `9b79eae` et `719db39` sans force. Le 2026-09-25, `HEAD` local et `origin/main` distant correspondaient à `719db39c7db3254a3c74f1c3563650e59dfd1604`. Un clone GitHub propre de `9b79eae` contenait le guide et le modèle PM ; le retrait d'`origin` y a été contrôlé. |
| Windows | À FAIRE | Aucun poste Windows n'a été utilisé. Vérifier réellement clone, PowerShell, UTF-8, casse, noms accentués ou espacés, liens, ouverture Codex et, si utilisée, Obsidian. Ne pas déclarer Windows validé avant ce contrôle. |

## Décisions à préserver

- Chaque mission part d'un **clone distinct** ; le dépôt personnel du template ne reçoit aucune donnée de mission.
- Codex peut rédiger localement des brouillons dans le périmètre confirmé. Une règle, décision ou exigence courante nécessite un arbitrage humain référencé. Aucun `PASS` documentaire ne remplace cette validation.
- `PO/01_sources/index_sources.md` est fictif ; le clone de mission crée `PO/01_sources/index_sources-mission.md`. Un élément `EXEMPLE-` ne prouve rien sur un autre produit.
- Tous les services distants gardent `write_scope: none` et les flows restent désactivés. Le chantier ne livre ni connecteur, ni cron, ni test applicatif.
- PM signifie Product Manager. Le socle de découverte est commun PO/PM ; le pilotage PM complète la chaîne PO/QA.

## Reprendre plus tard

1. Lire `AGENTS.md`, `README.md`, ce suivi et `CONTROLE_FINAL.md` ; vérifier `git status --short`, `git rev-parse HEAD` et `git ls-remote origin refs/heads/main` avant toute écriture ou publication.
2. Pour une mission réelle, créer un clone distinct selon `REPRISE.md` et suivre le guide Codex. Ne pas réutiliser le clone jetable fictif ni copier ses brouillons dans le template.
3. Sur un vrai poste Windows, rejouer le [scénario de reprise](../../MIGRATION_ENVIRONNEMENT/06_validation/scenario-reprise-mission.md), remplir la [fiche de portabilité](../../MIGRATION_ENVIRONNEMENT/06_validation/MODELE-controle-portabilite.md), puis ajouter ici les résultats datés et les écarts. Si Windows échoue, garder le constat `BLOCK` ciblé et corriger sans masquer le résultat initial.

Destination de ce paquet : conserver ici tant que la validation Windows et la première mission autorisée ne sont pas documentées ; ensuite archiver ou intégrer les décisions pérennes à `REPRISE.md` et `PORTABILITE.md`, avec liens revérifiés.
