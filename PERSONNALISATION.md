# Personnaliser le template

## Préparer un nouveau projet

Pour une mission réelle, importer une seule fois le template directement dans le dossier local de mission, puis suivre [REPRISE.md](REPRISE.md), le [brief confirmé](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-brief-mission.md) et le [démarrage Codex](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md). Le dépôt du template doit être retiré des destinations Git avant toute donnée ou collecte client ; aucun remote de mission n'est ajouté à l'initialisation.

1. Orienter la navigation vers les copies de mission définies dans le brief ; conserver le coffre fictif comme exemple pédagogique. Un renommage éventuel attend le contrôle de ses références.
2. Définir la hiérarchie réelle des sources avant de remplir les modèles.
3. Créer et alimenter une copie de `PO/02_metier/00_vue_produit/MODELE-contexte-produit.md` avec les acteurs, droits, capacités, dépendances et inconnues.
4. Créer et compléter une copie de `PO/02_metier/01_connaissance/MODELE-registre-connaissance.md` avec la source, la date, la fraîcheur et l’autorité de chaque fait ou règle.
5. Remplacer les identifiants EXEMPLE- par une convention propre au projet.
6. Créer un index des sources avec leur autorité, leur date de lecture et leurs limites.
7. Remplacer le scénario de réservation par un cas métier réel uniquement dans un environnement professionnel autorisé.
8. Remplacer `OUTIL_TICKETING`, `OUTIL_DESIGN`, `OUTIL_TEST`, `OUTIL_CONNAISSANCE` et `OUTIL_STOCKAGE` par les outils réellement retenus, après vérification de leurs droits et formats d’export.
9. Remplacer le JPEG fictif par une image autorisée, en documentant sa provenance et ses droits.
10. Déclarer la règle de période propre au nouveau produit ; ne pas reprendre automatiquement la règle multi-journée de l’exemple.
11. Recalculer les liens, les matrices et les contrats avant toute utilisation en recette.

La [table de remplacement](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-table-remplacement-exemples.md) relève pour chaque `EXEMPLE-` ses références entrantes, sa décision et sa cible. Ne jamais renommer directement une règle fictive en règle réelle : reconstruire le point depuis une source autorisée et datée. Les anciens exemples peuvent rester pédagogiques seulement s'ils sont explicitement isolés et non cités comme preuve du produit cible.

La première livraison relie l'[index de mission](PO/01_sources/MODELE-index-sources.md), la carte produit, les processus, les parcours UX/UI, l'inventaire des outils et les questions bloquantes. Le [modèle PM](PM/MODELE-pilotage-produit.md) complète les exigences et la recette quand le rôle de Product Manager est retenu. Chaque brouillon local reste non validé avant arbitrage humain.

## Activer une intégration

Les exemples de ce template ne fournissent aucun droit d’écriture. Pour connecter un outil, installer séparément son intégration approuvée, authentifier localement et conserver les secrets hors du dossier. Relire la configuration active et les règles de gouvernance du projet avant de synchroniser ou de modifier une donnée distante.

Pour un changement de laptop, suivre `PORTABILITE.md` et renseigner uniquement les paramètres du poste cible. Pour un changement de produit, repartir du template dans un nouveau dossier, puis renseigner les adaptateurs documentés sous `tools/migratable/adapters/` avant de remplacer les exemples fonctionnels.

Lors du remplacement du produit fictif, utiliser la matrice `portable/flows/MATRICE-COUVERTURE.md` pour qualifier chaque capacité attendue. Déterminer les rôles des agents et outils sans présumer de l’équivalence des flows, puis reconfigurer ou exclure chaque calendrier du manifeste explicitement. Les chemins `HERMES_OUTPUTS/` et `prototype_figma/` sont des noms hérités à mapper ou renommer dans la cible ; leurs références entrantes doivent être vérifiées avant changement.

Le produit cible doit être considéré comme non connu tant que sa carte, ses sources, ses acteurs, ses objets, ses états et ses limites n’ont pas été qualifiés. Cette étape évite de transférer silencieusement une règle du produit d’exemple.

## Conserver la séparation des sources

Ne pas transformer une capture en exigence, une maquette en règle métier ou un résultat de test en preuve de production. Toute décision doit mentionner son décideur, sa date et sa source dans le projet réel.

## Refaire le contrôle final

Après personnalisation, compléter CONTROLE_FINAL.md avec les contrôles réellement exécutés. Retirer les exemples non pertinents, puis vérifier qu’aucun nom, lien, identifiant ou fichier de démonstration ne subsiste par erreur.

## Parcours de reprise vérifiable

Utiliser la [checklist](MIGRATION_ENVIRONNEMENT/00_pilotage/checklist-demarrage-produit.md) et l’[inventaire de migration](MIGRATION_ENVIRONNEMENT/01_inventaires/MODELE-inventaire-migration.md) avant les substitutions. Pour chaque identifiant ou fichier retiré, reporter sa cible et vérifier ses liens entrants. Un nouveau poste ne change pas les règles produit ; un nouveau produit impose de les requalifier ; un nouvel outil impose une correspondance explicite des formats, statuts et droits.

Les [trois profils remplis](MIGRATION_ENVIRONNEMENT/01_inventaires/EXEMPLE-profils-migration.md) montrent les décisions possibles selon le poste, le produit et la disponibilité des services. Lors de la substitution, conserver la séparation entre [versions courantes et archives fictives](PO/90_archives/motif-v1/README.md) ; un ancien résultat simulé ne valide pas la nouvelle version d'une exigence.

Conserver le dépôt Git complet comme support principal de livraison et de reprise ; suivre tous les fichiers documentaires. Exclure `.git/` uniquement d’un éventuel export documentaire secondaire. Ne jamais importer l’historique du produit source. Tester la copie réellement transférée et consigner ce qui reste non vérifié.
