# Arborescence et décisions de reproduction

Cette arborescence conserve les fonctions documentaires retenues par l'audit historique du dépôt de référence, non relu sur ce laptop. Elle regroupe les variantes métier et exclut les données de mission, les historiques d’exécution et les configurations personnelles.

## Zones racines

| Zone | Décision | Rôle |
|---|---|---|
| PO/ | Recréer | Référentiel de méthodes, sources, métier, exigences, UX/UI, backlog, outils et archives. |
| PM/ | Adapter selon rôle | Pilotage produit : problèmes, objectifs, indicateurs, hypothèses et feuille de route proposés, sans engagement implicite. |
| QA/ | Recréer | Préparation, scénarios, simulations de recette, anomalies, campagnes et modèles. |
| EN_COURS_DE_TRAITEMENT/ | Généraliser | Paquet fictif temporaire avec destination et conditions de sortie. |
| outputs/ | Généraliser | Livrables dérivés non autoritaires et traçables. |
| HERMES_OUTPUTS/ | Généraliser | Exemples de relais séquentiels Hermès, à relire indépendamment par Codex ; aucune exécution active. |
| Coffre Produit Exemple/ | Recréer | Coffre Obsidian neuf, sans configuration personnelle. |
| MIGRATION_ENVIRONNEMENT/ | Généraliser | Inventaire, trois profils fictifs et validation, sans inventaire de machine réel. |
| portable/ | Généraliser | Flows documentaires et emplacement conceptuel d’une configuration portable ; aucun runtime actif. |
| bin/ | Documenter | Emplacement conceptuel de wrappers ; aucun script exécutable livré. |
| tools/ | Généraliser | Toolkit documentaire générique, contrats et exemples de configuration ; aucun connecteur ni moteur métier. |
| codex/ | Documenter | Note expliquant pourquoi le runtime caché reste hors template. |
| .codex/ | Exclure | Runtime local à recréer sur le poste cible ; impossible et inutile à exporter avec le template. |

## Arborescence fonctionnelle

    PO/
    ├── 00_methodes/
    │   ├── chaine_documentaire_generique.md
    │   └── modeles/
    ├── 01_sources/
    │   ├── MODELE-index-sources.md
    │   ├── exports/
    │   ├── retours_metier/
    │   ├── ticketing_attachments/
    │   ├── captures_fournies/
    │   ├── prototype_figma/
    │   ├── references_locales/
    │   └── a_qualifier/
    ├── 02_metier/
    │   ├── 00_vue_produit/MODELE-contexte-produit.md
    │   ├── 01_connaissance/MODELE-registre-connaissance.md
    │   ├── 02_processus/MODELE-carte-processus.md
    │   └── features/
    ├── 03_exigences/
    │   ├── scope/
    │   ├── base_par_ecran/00_index/
    │   ├── base_par_ecran/catalogue/us/
    │   ├── base_par_ecran/reservation_equipement/
    │   └── decisions/
    ├── 04_ux_ui/
    │   ├── MODELE-carte-parcours-interfaces.md
    │   ├── analyses/
    │   └── catalogue_sources_visuelles/MODELE-fiche-source-visuelle.md
    ├── 05_backlog/
    │   ├── evolutions/
    │   ├── propositions/
    │   └── MODELE-paquet-travail.md
    ├── 06_outils/
    │   ├── MODELE-inventaire-outils-et-droits.md
    │   └── modeles_entree_sortie/
    └── 90_archives/
    PM/
    └── MODELE-pilotage-produit.md
    QA/
    ├── 00_protocoles/
    ├── 01_donnees/
    ├── 02_couverture/
    ├── 03_scenarios/reservation/
    ├── 04_executions/
    ├── 05_bugs/
    ├── 06_campagnes/
    ├── 07_modeles/
    ├── 08_automatisation/
    ├── 09_outils/
    └── 90_archives/
    outputs/
    └── MODELE-manifeste-livrable.md
    HERMES_OUTPUTS/
    ├── MODELE-handoff.md
    └── ...
    QA/08_automatisation/
    └── MODELE-manifest-run.json
    tools/
    ├── controle-structure.md
    └── migratable/
        ├── README.md
        ├── adapters/README.md
        ├── contrats/README.md
        │   ├── MODELE-adaptateur.md
        │   └── MODELE-capacite.md
        └── examples/
            ├── README.md
            ├── configuration-produit.json
            └── handoff.json
    portable/
    ├── README.md
    ├── AGENTS-ET-CRONS.md
    ├── adaptateurs-exemples/
    │   ├── ticketing.md
    │   └── design.md
    ├── flows/
    │   ├── README.md
    │   ├── MODELE-flow.md
    │   ├── manifest.json
    │   ├── MATRICE-COUVERTURE.md
    │   ├── procédures planifiées et à la demande
    │   └── EXEMPLES-flows.md
    └── hermes-home/README.md
    codex/
    ├── README.md

Chaque dossier livré contient un README expliquant son usage, ses entrées, ses sorties, ses exclusions et ses relations. Les fichiers d’exemple sont repérables par EXEMPLE-, SIMULATION ou FICTIF.

Le toolkit et les flows sont volontairement documentaires. Ils reprennent les responsabilités observées dans le dossier de référence, sans reprendre ses scripts, ses intégrations, ses profils, ses paramètres de poste ni ses fournisseurs.

La [matrice de couverture](portable/flows/MATRICE-COUVERTURE.md) relie procédures, exemples, adaptations et limites ; [AGENTS-ET-CRONS.md](portable/AGENTS-ET-CRONS.md) décrit les responsabilités portables. Les procédures et calendriers du manifeste restent désactivés et sans écriture. Les [variantes d’adaptateurs](portable/adaptateurs-exemples/) montrent des formes ticketing et design à revalider dans la cible.

Les [archives fictives du motif v1](PO/90_archives/motif-v1/README.md), le [paquet Poker Planning](PO/05_backlog/EXEMPLE-paquet-poker-planning.md) et les [trois profils de migration](MIGRATION_ENVIRONNEMENT/01_inventaires/EXEMPLE-profils-migration.md) complètent la chaîne courante sans introduire de runtime.

Le [démarrage de mission PO/PM](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md) ajoute un brief confirmé, une première livraison et une table de remplacement des exemples dans l'unique clone local importé pour la mission. Ce clone est distinct du présent dépôt source, qui reste un produit fictif. Les modèles de processus, parcours et outils ne prouvent aucune donnée de mission.

## Exclusions explicites

Dans une archive documentaire de migration, ne pas reproduire : .git/, journaux, conversations, caches, sessions, cookies, tokens, profils de navigateur, traces d’exécution, dépendances installées, chemins absolus, pièces jointes originales, captures réelles, identifiants de tickets réels, noms de personnes et métadonnées de poste.

La branche .codex/ est volontairement seulement décrite. Elle contient normalement un runtime local et des authentifications qui doivent être recréés sur chaque machine.

## Compléments pour la reprise

| Zone existante | Documents ajoutés | Usage |
|---|---|---|
| PO/01_sources/retours_metier/ | MODELE-notes-sources.md, MODELE-synthese-qualifiee.md, EXEMPLE-synthese-reservation.md | Qualifier la collecte |
| PO/05_backlog/evolutions/ | MODELE-evolution-candidate.md, EXEMPLE-evolution-reservation.md | Distinguer besoin et modification nécessaire |
| PO/02_metier/01_connaissance/ | MODELE-recu-connaissance.md, EXEMPLE-recu-reservation.md | Tracer une intégration |
| MIGRATION_ENVIRONNEMENT/01_inventaires/ | MODELE-inventaire-migration.md | Conserver, adapter, recréer ou exclure |
| MIGRATION_ENVIRONNEMENT/00_pilotage/ | checklist-demarrage-produit.md | Préparer poste, produit et outils |
| MIGRATION_ENVIRONNEMENT/06_validation/ | scenarios-controle-documentaire.md | Contrôler les cas sensibles |

Ces compléments ne créent aucune nouvelle zone ni dépendance exécutable.

## Pilotage d’une mission

Sous MIGRATION_ENVIRONNEMENT/00_pilotage/, les nouveaux modèles couvrent preuve d’import, point de reprise, transfert et clôture. TRANSFERT-MISSION.md décrit la reprise avec remote autorisé ou bundle et inventaire. DEMARRAGE-CODEX.md définit les copies de travail ; les MODELE- restent vierges. Aucun outil exécutable supplémentaire n’est livré.
