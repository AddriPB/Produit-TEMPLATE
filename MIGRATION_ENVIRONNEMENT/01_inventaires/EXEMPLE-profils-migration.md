# Trois profils fictifs de migration

Nature : EXEMPLE FICTIF. Statut : `SIMULATION — NON EXÉCUTÉ`. Ces profils sont des décisions documentaires à rejouer sur une mission autorisée ; ils ne prouvent ni installation, ni accès, ni compatibilité Windows. `CONSERVER` signifie réutiliser après contrôle ; `ADAPTER` modifier avec correspondance ; `RECREER` repartir des sources cibles ; `EXCLURE` ne pas transférer.

## Profil A — même Produit Exemple, nouveau poste Windows

| Axe | Décision fictive et preuve attendue |
|---|---|
| Sources | `CONSERVER` le dépôt Git complet et ses versions courantes ; vérifier HEAD, références et fichiers de la mission selon TRANSFERT-MISSION.md, sans comparaison au template distant. Transférer l’historique par remote autorisé ou bundle et le travail courant par inventaire ; ne pas transférer sessions ou caches. |
| Produit et règles | `CONSERVER` les seuls exemples du Produit Exemple après relecture des décisions v2 et scénarios liés ; aucune règle de disponibilité ajoutée. |
| Rôles | `CONSERVER` Hermès producteur des quatre jobs à modèle et Codex relecteur permanent ; `ADAPTER` les procédures d'exécution propres au poste. |
| Identité et droits | `RECREER` identité Git, accès Codex et éventuels comptes dans les systèmes autorisés ; laisser les flows `enabled: false`, `write_scope: none`. Vérifier séparément le droit de lecture et le droit de publication du dépôt. |
| Paramètres de poste | `ADAPTER` racine de travail, shell, encodage, fins de ligne, casse, noms accentués et outils installés ; aucun chemin absolu dans le template. |
| Capacités indisponibles | `EXCLURE` tout runtime, cron, connecteur, recette applicative et session copiée. L'ouverture Obsidian et le comportement Windows restent non vérifiés. |

Gate illustratif : `BLOCK` pour une conclusion « prêt sur Windows » avant contrôle sur ce poste. Le transfert Git vérifié sur ce Mac ne remplace pas ce contrôle.

## Profil B — nouveau produit et autres outils de ticketing/design

| Axe | Décision fictive et preuve attendue |
|---|---|
| Sources | `RECREER` index des sources, autorités, dates et versions du nouveau produit ; `EXCLURE` les données et règles de Produit Exemple comme preuve du produit cible. |
| Produit et rôles | `CONSERVER` conventions de provenance, gates et chaîne documentaire ; `ADAPTER` les responsabilités Hermès/Codex aux droits réels. Codex demeure permanent, le remplacement futur d'Hermès exige une revalidation des contrats. |
| Ticketing | `ADAPTER` type, identifiant technique, clé affichée, relations, champs, états et droits après lecture de l'instance. `RECREER` les mappings ; ne présumer ni hiérarchie ni clé stable. |
| Design | `ADAPTER` l'adaptateur à l'outil choisi ; distinguer objet effectivement consulté et export daté. `RECREER` les références d'exigence après lecture de l'objet ou vérification de la provenance de l'export. |
| Identités et droits | `RECREER` comptes, rôles et permissions dans l'environnement autorisé ; lecture/écriture/liaison vérifiées séparément. Garder `write_scope: none` avant une autorisation de mission distincte. |
| Capacités indisponibles | `EXCLURE` les anciennes queries, liens, secrets, crons et estimations ; les outils choisis ne sont ni installés ni interrogés dans ce profil. |

Gate illustratif : `BLOCK` pour toute règle, relation ou statut cible sans source courante ni mapping validé.

## Profil C — mission fondée sur des fichiers hors ligne

| Axe | Décision fictive et preuve attendue |
|---|---|
| Sources | `RECREER` un index de fichiers remis, avec provenance, version, date de remise et portée. Un export daté est un instantané, pas une preuve de l'état courant d'un service. |
| Produit et rôles | `CONSERVER` modèles de qualification et relecture indépendante Hermès/Codex ; `ADAPTER` les sorties aux fichiers réellement autorisés. Un humain tranche les questions produit. |
| Ticketing et design | `EXCLURE` accès live, recherche de tickets, liens distants et référence d'objet non consultable. `ADAPTER` la procédure aux exports fournis ; noter les relations et versions manquantes. |
| Identité et droits | `RECREER` identité de la mission et autorisation de lire les fichiers remis. Aucune identité de service à transférer ; `write_scope: none`, et toute proposition reste locale. |
| Capacités indisponibles | `EXCLURE` synchronisation Git planifiée, crons à modèle, écriture ticket, consultation design live et recette applicative si la mission ne les fournit pas. Les scénarios documentaires restent possibles avec `WARN/BLOCK` ciblés. |
| Livraison | `ADAPTER` chemins relatifs, format de reçu et zone de relais ; conserver les fichiers sources intacts, puis faire relire la proposition avant toute promotion. |

Gate illustratif : `WARN` pour une analyse bornée aux exports connus, `BLOCK` pour toute affirmation sur l'état actuel d'un système inaccessible.

Ces trois profils ne modifient pas le [modèle d'inventaire](MODELE-inventaire-migration.md). La [configuration d'exemple](../../tools/migratable/examples/configuration-produit.json) décrit uniquement des paramètres de mission fictifs ; le poste fournit séparément sa racine de travail, son shell et ses outils.
