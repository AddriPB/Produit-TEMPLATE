# Plan de corrections du template — reprise

Date : 2026-09-25. Nature : plan de travail. État : LOT GIT TERMINÉ SUR LE POSTE SOURCE ; CORRECTIONS DES LOTS 1 À 3 NON EXÉCUTÉES.

Ce paquet conserve le périmètre demandé et l'avancement pour permettre une reprise sans dépendre du chat ou du quota. Il ne constitue pas une source métier du produit fictif. Destination : conserver ce suivi ici jusqu'à clôture, avec liens depuis les points d'entrée du dépôt.

## Périmètre retenu

Appliquer uniquement les annotations validant les corrections des lots 1 à 3 de l'audit, le suivi Git complet et la publication sur le GitHub personnel du propriétaire, ainsi que le cadrage Hermès + Codex. Le dépôt produit de référence reste strictement en lecture seule. Préserver les modifications locales existantes.

Ne pas construire de runtime, créer d'archive, installer de dépendance, activer de flow ou de cron, connecter de service métier ni réaliser de validation Windows dans ce chantier. Les intégrations du manifeste restent DOCUMENTATION_ONLY, enabled: false et write_scope: none. La publication Git du template est une opération de livraison explicitement demandée, distincte de ces flows inactifs.

## Lot 0 — suivi et Git

- [x] Relever branche, révision, état local et distant ; vérifier que fetch et push visent exclusivement le dépôt GitHub personnel attendu. Ne pas modifier le distant silencieusement.
- [x] Inventorier tous les fichiers suivis, non suivis et ignorés. Inclure tous les contenus livrables du template, y compris les ajouts antérieurs et ce plan.
- [x] Retirer du .gitignore actif les exclusions préventives visant des runtimes absents. Déplacer ces pistes dans un guide Markdown pour la future mission ; elles ne doivent pas masquer des contenus du template.
- [x] Expliquer que le dépôt complet versionné est le mode de livraison de référence. Retirer les formulations faisant du suivi Git une option ou de l'archive sans historique le parcours principal. Une éventuelle archive reste un export secondaire, non produit ici.
- [x] Contrôler le contenu à publier : ne pas ajouter de secret, session, dépendance installée ou donnée professionnelle sous prétexte de suivi complet. Tout élément inattendu doit être identifié et traité explicitement, sans suppression automatique.

## Lot 1 — fidélité et cohérence

- [ ] Séparer tâche → parent admissible et US/Bug → fonctionnalité. Pour l'exemple, créer une tâche fictive rattachée à une US ; ne plus imposer Feature comme parent universel d'une tâche.
- [ ] Aligner procédures, manifeste, matrice et exemples. Corriger les ancres et les identifiants abrégés incohérents.
- [ ] Fixer la racine du dépôt comme base des chemins structurés de handoff/JSON ; conserver les liens Markdown relatifs à leur fichier. Ajouter relecteur, prochaine action, phase précédente et références d'entrée/sortie aux exemples de handoff.
- [ ] Aligner le contrat toolkit et son exemple : findings doit être une liste, counts.findings un compteur concordant.
- [ ] Réaligner contexte produit, glossaire et coffre avec le catalogue Disponible/Indisponible ; corriger le rattachement du bug de date de fin absente au scénario qui le couvre.
- [ ] Remplacer la garantie de portabilité par « conçu pour être portable ». Séparer contrôle statique effectué, transfert non testé et Windows non vérifié.
- [ ] Identifier dans les résultats les versions d'exigences et de scénarios. Maintenir SIMULATION — NON EXÉCUTÉ sur tous les résultats pédagogiques.

## Lot 2 — exemples complets

- [ ] Fournir une tâche sans parent avec candidat unique et une autre situation ambiguë, avec entrées, traitement attendu, sortie simulée et limite.
- [ ] Fournir un paquet Poker Planning : sélection des US fictives, besoin, dépendances, inconnues et questions ; aucune estimation ni décision inventée.
- [ ] Fournir un cycle de rédaction contrôlée : état initial, sources, proposition, autorisation fictive distincte, reçu simulé et relecture concordante ; variante de divergence sans nouvelle écriture.
- [ ] Fournir une dette documentaire avec identifiant, ouverture, preuve de résolution et clôture. Utiliser une clarification déjà couverte par les règles fictives, sans introduire un calcul de disponibilité.
- [ ] Fournir une décision historique fictive remplacée, son successeur courant et le reçu associé. Isoler les versions historiques ; conserver les règles courantes de période et de motif.
- [ ] Montrer une ancienne version d'AC, son scénario et son résultat simulé, puis la version courante : l'ancien résultat reste historique et ne valide pas la nouvelle exigence. Utiliser la clarification existante du motif non blanc plutôt qu'ajouter une règle métier.
- [ ] Pour chaque capacité des lots retenus, lier un exemple exploitable ou expliciter l'exclusion ; ne pas considérer une simple mention d'US comme un exemple complet.

## Lot 3 — adaptation mission et poste

- [ ] Renseigner trois profils fictifs : même produit sur un nouveau laptop Windows ; nouveau produit avec ticketing/design différents ; mission basée sur des fichiers hors ligne.
- [ ] Pour chaque profil, préciser ce qui est conservé, adapté, recréé ou exclu, les sources, rôles, identités, permissions et capacités indisponibles.
- [ ] Compléter les correspondances ADO/Jira sans champ personnalisé universel. Distinguer identité technique, clé affichée modifiable, hiérarchie et version de relecture.
- [ ] Décrire les deux variantes design, référence par objet et export daté, avec limites de fraîcheur et de précision.
- [ ] Rendre la configuration de mission distincte des paramètres du laptop. Aucun profil fictif ne prouve une installation ou un accès ; aucun moteur ni schéma runtime complet n'est construit.

## Cadrage transversal — Hermès et Codex

- [ ] Inscrire dans README, AGENTS et les documents concernés que seuls Hermès et Codex sont retenus. Supprimer les variantes Claude Code et autres agents additionnels.
- [ ] Maintenir Codex comme composant permanent. Un futur remplacement d'Hermès est possible après adaptation et vérification de ses contrats, sans ajout implicite d'un troisième agent ni remplacement de Codex.
- [ ] Documenter par flow le producteur, le relecteur, les droits et le relais. Hermès porte les tâches planifiées et les phases spécialisées explicitement décrites ; ses sorties restent non autoritaires. Codex assure l'analyse indépendante, la préparation des corrections et leur application autorisée avec relecture.
- [ ] Préserver les routes à la demande déjà partagées et les phases séquentielles spécialisées : ne pas interdire une capacité existante au seul motif de simplifier la répartition. Distinguer rôle fonctionnel et agent exécutant.
- [ ] Maintenir les traitements déterministes sans modèle comme tels. Un rapport Hermès ne déclenche jamais de correction automatique par Codex.

## Validation et livraison

- [ ] Vérifier les liens et ancres, wikilinks, Canvas, JSON, références structurées, identifiants et conformité des exemples aux contrats.
- [ ] Relire source → décision → exigence → scénario → résultat, versions historiques et remplacements. Vérifier les cas incomplets ou ambigus sans fabriquer de conclusion.
- [ ] Vérifier absence de contenu professionnel, secret, chemin de poste et activation implicite. Rechercher les variantes d'agents retirées, sauf mention strictement nécessaire d'une exclusion.
- [ ] Actualiser navigation, arborescence, personnalisation et contrôle final avec les seuls contrôles réellement effectués. Laisser Windows et intégrations explicitement non vérifiés.
- [x] Relire le diff complet, inclure tous les livrables dans Git et effectuer les commits par lots cohérents. Ne pas utiliser de reset destructif, amend ou push forcé.
- [x] Publier les commits sur le GitHub personnel vérifié. En cas de divergence distante, préserver les deux côtés et résoudre sans écrasement ; si authentification ou conflit non résolu empêche la publication, consigner le blocage exact.
- [x] Vérifier que la révision locale publiée correspond à la branche distante et qu'aucun contenu livrable ne reste modifié, non suivi ou ignoré. Rapporter séparément « commité » et « poussé » si la livraison est interrompue.

## Reprise après interruption ou reset de quota

Mettre à jour ce bloc après chaque lot et avant chaque arrêt prévisible. Ne cocher une action qu'après sa vérification. Conserver les contrôles partiels et les erreurs ; ne jamais transformer une intention en résultat.

- Dernière étape terminée : suivi Git complet et publication du template sur le dépôt personnel ; reprise autonome documentée dans REPRISE.md.
- Étape suivante : sur le laptop cible, récupérer depuis `origin/main` uniquement ce README en remplaçant sa version locale, puis analyser le dépôt en mode `/plan` avec GPT Sol. Préparer un plan décisionnel avant toute correction des lots 1 à 3. Après validation du plan, revenir en mode exécution pour réaliser ces lots et actualiser ce suivi.
- Fichiers corrigés dans cette intervention : .gitignore et cadrage de livraison ; ajout du guide ignore et de REPRISE.md. Les autres modifications locales antérieures ont été publiées dans le commit de contenu.
- Contrôles réalisés : destination GitHub personnelle vérifiée, inventaire de 200 fichiers avant ajouts de transfert, aucun fichier ignoré ; recherche ciblée de secrets et contenu professionnel sans détection. Les corrections futures ne sont pas validées.
- Révisions déjà publiées et vérifiées : contenu `37067f52b23f89c53782c1db8a4c9e89be919583`, puis reçu de reprise `cb121f5308f213790c61f0e1e6eb6082d177000e`. La présente actualisation sera publiée dans un nouveau commit ; sur l'autre appareil, vérifier la révision effectivement récupérée plutôt que de supposer qu'elle est déjà connue. Les lots de correction 1 à 3 n'ont pas de commit.
- État de publication : les deux commits ci-dessus ont été poussés sur `origin/main` et la révision distante a été relue. La présente actualisation est livrée par un commit distinct ; vérifier sa révision après récupération sur l'autre appareil.
- Blocages : laptop cible inaccessible depuis cette session ; son clone et la disponibilité de la conversation Codex ne sont pas vérifiés. Les autres fichiers potentiellement modifiés sur le laptop cible doivent être préservés ; seul ce README est explicitement à remplacer.
- Périmètre restant : cases non cochées. Le laptop cible est inaccessible depuis la session source ; clonage et reprise à réaliser sur cet appareil. Aucun autre lot ne doit être exécuté pendant la publication Git seule.

À la reprise : lire ce fichier, inspecter Git et le dernier diff, vérifier les preuves des actions déjà cochées puis continuer la première étape incomplète. Ne pas recommencer les lots terminés ni traiter les lots runtime/export/validation cible exclus. Si un arrêt survient avant commit, les changements restent locaux et doivent être décrits ici ; ne pas prétendre qu'ils sont sauvegardés sur GitHub.
