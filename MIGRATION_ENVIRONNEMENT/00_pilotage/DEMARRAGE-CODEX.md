# Livrables du démarrage guidé

Commencer par [REPRISE.md](../../REPRISE.md) : détection du parcours, vérification d’import et reprise après interruption. AGENTS.md reste l’autorité. Un dossier correspond à un produit ; aucun moteur supplémentaire n’est requis.

## Brief minimal puis confirmation

Après déconnexion prouvée, créer BRIEF-mission.md depuis le modèle, sans écraser un fichier existant. Référencer PREUVE-import.md. Recueillir le minimum volontairement fourni : rôle, objectif, périmètre, sources autorisées, confidentialité et validateur. Poser au maximum trois questions utiles à la prochaine étape, en tenant compte des réponses déjà écrites. Le cadrage minimal est permis avant confirmation ; la collecte métier et les brouillons attendent la confirmation humaine référencée.

## Destinations des copies

Tous les chemins ci-dessous sont relatifs à la racine. Ne pas remplir les MODELE- eux-mêmes. Créer seulement les documents utiles, puis reporter leurs liens dans le brief ; ne pas créer de liens actifs vers des fichiers absents.

| Modèle | Copie de mission |
|---|---|
| MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-brief-mission.md | MIGRATION_ENVIRONNEMENT/00_pilotage/BRIEF-mission.md |
| MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-preuve-import.md | MIGRATION_ENVIRONNEMENT/00_pilotage/PREUVE-import.md |
| MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-point-reprise.md | MIGRATION_ENVIRONNEMENT/00_pilotage/POINT-REPRISE.md |
| PO/01_sources/MODELE-index-sources.md | PO/01_sources/index_sources-mission.md |
| PO/02_metier/00_vue_produit/MODELE-contexte-produit.md | PO/02_metier/00_vue_produit/contexte-mission.md |
| PO/02_metier/01_connaissance/MODELE-registre-connaissance.md | PO/02_metier/01_connaissance/registre-mission.md |
| PO/02_metier/02_processus/MODELE-carte-processus.md | PO/02_metier/02_processus/processus-mission.md |
| PO/04_ux_ui/MODELE-carte-parcours-interfaces.md | PO/04_ux_ui/parcours-mission.md |
| PO/06_outils/MODELE-inventaire-outils-et-droits.md | PO/06_outils/outils-mission.md |
| PM/MODELE-pilotage-produit.md | PM/pilotage-mission.md |
| MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-livraison-initiale.md | MIGRATION_ENVIRONNEMENT/00_pilotage/LIVRAISON-initiale.md |
| MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-table-remplacement-exemples.md | MIGRATION_ENVIRONNEMENT/00_pilotage/remplacement-exemples-mission.md |
| MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-cloture-mission.md | MIGRATION_ENVIRONNEMENT/00_pilotage/CLOTURE-mission.md |
| MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-transfert-mission.md | MIGRATION_ENVIRONNEMENT/00_pilotage/AAAA-MM-JJ_transfert-mission.md |

Pour tout autre modèle : créer AAAA-MM-JJ_sujet.ext dans la zone fonctionnelle correspondante et l’inscrire au brief. Réutiliser une copie pertinente existante ; vérifier les collisions d’identifiants. Une sous-zone nouvelle reçoit un README décrivant son rôle et ses liens.

## Qualifier et alimenter progressivement

Après confirmation, indexer seulement les sources autorisées avec version, date de lecture, portée, droits de copie et limites. Une réponse du demandeur peut être une source datée identifiée par rôle ; ne garder que les éléments durables, sans transcription complète.

Rechercher le point existant avant écriture. Sans delta, aucun duplicata. Une incertitude reste une question ; une contradiction conserve les versions et bloque la conclusion dépendante. Chaque brouillon distingue nature, fraîcheur, validation et gate. Un PASS documentaire ne remplace pas un arbitrage métier.

Préparer les copies utiles de contexte, connaissance, processus, UX, outils et pilotage PM. Ne pas exiger leur remplissage intégral pour travailler. L’index fictif et le coffre Produit Exemple restent pédagogiques ; la navigation de mission suit les liens du brief.

## Livrer et reprendre

La livraison initiale relie les documents réellement créés, questions et arbitrages demandés. Après arbitrage, mettre à jour les seuls points autorisés avec leur preuve et préserver l’historique remplacé. Les actions explicitement confirmées alimentent TRAVAIL_A_FAIRE.md ; les inconnues restent au cadrage.

Actualiser POINT-REPRISE.md à chaque interruption ou livraison. Les exemples restent marqués et exclus des preuves du produit ; renseigner la table de remplacement avant tout retrait. Aucun connecteur, job ou cron n’est activé.

## Message de départ

Utiliser le message unique de [REPRISE.md](../../REPRISE.md), pour un premier démarrage comme pour une reprise. Ne pas déclarer des vérifications que l’agent ou le demandeur n’a pas réellement faites.
