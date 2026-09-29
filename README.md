# Produit fictif de référence — template PO/QA et flows agents

Ce dépôt a pour objectif de représenter un produit fictif cohérent et suffisamment renseigné pour servir de point de départ à un autre produit. Il associe une arborescence PO/QA, des exemples métier reliés et la description réutilisable des flows d’agents et des tâches planifiées observés dans un dépôt produit réel. Il ne se limite pas à des consignes ou à des modèles vierges. Il est conçu pour être repris sur un autre poste, sous macOS ou Windows, puis adapté à d’autres outils, sans transférer de données professionnelles réelles.

Tous les contenus fonctionnels présents ici sont fictifs. Le fil conducteur est la réservation d’un équipement de démonstration dans un produit imaginaire nommé « Produit Exemple ». Les identifiants commencent par EXEMPLE-. Les rapports de recette portent la mention SIMULATION — NON EXÉCUTÉ. L’exemple applique une règle locale autorisant une période de plusieurs jours ; cette règle ne vaut que pour l’exemple.

## Objectif de fidélité et d’adaptation

- **Produit fictif concret** : acteurs, objets, règles, états, parcours, exigences, décisions, scénarios et exemples de sorties doivent former un ensemble compréhensible. Les règles créées pour cet exemple sont explicitement fictives et ne deviennent jamais des règles du futur produit réel.
- **Flows et crons décrits** : conserver les finalités, étapes, distinctions entre déclenchement à la demande et planification, relais entre agents, contrôles et limites d’écriture du fonctionnement de référence. Pour chaque capacité, indiquer si elle est documentée, illustrée, à adapter, non implémentée ou non retenue avec justification. L’absence d’un moteur ne justifie pas l’absence de sa procédure documentaire.
- **Hermès et Codex** : les rôles et relais restent explicites. Hermès porte les quatre jobs à modèle et les phases spécialisées décrites ; Codex reste permanent pour la relecture indépendante et les corrections expressément autorisées. Un remplacement futur d'Hermès demanderait adaptation et vérification de ses contrats. La synchronisation Git est déterministe, sans modèle.
- **Outils adaptables** : employer OUTIL_TICKETING, OUTIL_DESIGN, OUTIL_TEST, OUTIL_CONNAISSANCE et OUTIL_STOCKAGE. Azure DevOps, Jira, Figma ou leurs alternatives sont des choix d’adaptateurs, pas des dépendances du produit fictif. Les champs, hiérarchies, statuts et droits doivent être mis en correspondance explicitement.
- **Planification sans activation** : documenter finalité, fréquence ou calendrier, fuseau, préconditions, sorties, permissions, absence de changement, échecs et relecture. Les paramètres propres à une mission sont à adapter ; aucun cron, accès distant ou droit de publication n’est activé dans le template.

Le dépôt produit réel utilisé comme référence reste strictement en lecture seule lors d’une comparaison. Les corrections autorisées visent uniquement ce template. La fidélité attendue porte sur les capacités et les méthodes, sans recopier données métier réelles, secrets, identifiants, sessions ou configuration de poste.

## Démarrage

Pour reprendre le template depuis un autre appareil sans le dépôt professionnel, lire [REPRISE.md](REPRISE.md). Le [registre central des actions ouvertes](TRAVAIL_A_FAIRE.md) est le point d’entrée pour le suivi courant, dans tous les domaines du produit. Le [suivi des corrections](EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md) conserve les décisions et contrôles datés. Dans **ce dépôt source**, tous les fichiers documentaires, exemples et plans livrables sont suivis par Git. Les pistes de `.gitignore` pour une future mission restent dans le [guide dédié](MIGRATION_ENVIRONNEMENT/guide-futur-gitignore.md).

Pour **démarrer une mission PO ou Product Manager**, importer une seule fois le template GitHub directement dans un dossier local de mission, par exemple `Mission-ID-001`, selon [REPRISE.md](REPRISE.md). Après vérification de la révision, retirer le remote du template avant d'ajouter toute information client ; ce clone local devient le workspace de mission et le dépôt GitHub reste le template. Tu peux ouvrir ce même dossier dans Codex dès l’import pour que l’agent réalise les contrôles, puis suivre le [démarrage guidé](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md). Aucun second clone ni remote de mission n'est nécessaire à l'initialisation.

Le [journal du chantier PO/PM](EN_COURS_DE_TRAITEMENT/2026-09-25_demarrage-mission-po-pm/README.md) conserve l’état daté des vérifications, les limites et le point de reprise ; les actions encore ouvertes sont suivies dans le registre central.

1. Lire CONVENTIONS.md, RELATIONS.md et AGENTS.md.
2. Parcourir ARBORESCENCE.md pour comprendre le rôle de chaque zone.
3. Utiliser les modèles sous PO/00_methodes/modeles/ et QA/07_modeles/.
4. Lire PORTABILITE.md et MIGRATION_ENVIRONNEMENT/ avant de choisir les outils du nouveau produit.
5. Alimenter d’abord le contexte produit avec les modèles de PO/02_metier/.
6. Définir les adaptateurs et contrats documentaires sous tools/migratable/ avant tout outillage.
7. Remplacer progressivement les exemples selon PERSONNALISATION.md.
8. Relancer les contrôles décrits dans CONTROLE_FINAL.md.

Avant de configurer un agent ou une tâche planifiée, consulter la [matrice de couverture](portable/flows/MATRICE-COUVERTURE.md), le [modèle agents/crons](portable/AGENTS-ET-CRONS.md) et le manifeste descriptif. Aucune entrée du manifeste n’est active.

## Navigation par besoin

| Besoin | Point d’entrée |
|---|---|
| Suivre les actions ouvertes | TRAVAIL_A_FAIRE.md |
| Comprendre le produit fictif livré | PO/02_metier/ puis Coffre Produit Exemple/ |
| Démarrer une mission PO/PM | REPRISE.md puis MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md |
| Piloter objectifs et hypothèses en Product Manager | PM/ |
| Qualifier une source | PO/01_sources/ |
| Écrire ou analyser une exigence | PO/03_exigences/ |
| Relire une interface | PO/04_ux_ui/ |
| Préparer un changement | PO/05_backlog/ |
| Préparer la recette | QA/00_protocoles/ à QA/03_scenarios/ |
| Lire un résultat ou une anomalie | QA/04_executions/ et QA/05_bugs/ |
| Comprendre les sorties d’agents | HERMES_OUTPUTS/ |
| Comprendre la matrice des flows, les crons ou le modèle d’agents | portable/flows/MATRICE-COUVERTURE.md et portable/AGENTS-ET-CRONS.md |
| Comparer des adaptateurs ticketing/design | portable/adaptateurs-exemples/ |
| Explorer le produit fictif | PO/02_metier/ et PO/03_exigences/base_par_ecran/ |
| Préparer une migration | MIGRATION_ENVIRONNEMENT/ |
| Comprendre le toolkit générique | tools/migratable/ et portable/flows/ |
| Préparer un poste ou un hébergement | PORTABILITE.md |
| Contrôler une migration | MIGRATION_ENVIRONNEMENT/06_validation/ |

## Statut du template

Le socle contient le produit fictif de réservation d’équipements et de consultation de catalogue, sa chaîne PO/QA, une matrice de couverture, des procédures documentaires, des exemples de handoffs et des variantes d’adaptateurs. Les flows et crons du manifeste sont inactifs ; aucun runtime n’est fourni.

Les modèles de mission couvrent maintenant sources, contexte et objectifs, processus, parcours UX, interfaces UI, outils et ticketing. Ils sont vierges ; aucune connaissance d'un produit cible ni validation Windows n'est livrée avec eux.

Aucun service n’est connecté. Les zones d’outillage ne contiennent aucun moteur, aucune dépendance installée ni authentification. Cette absence d’implémentation est compatible avec l’objectif ; elle ne dispense pas de documenter les flows réutilisables. Les contenus professionnels du dépôt réel ne sont pas à copier.

## Dépôt cible

Le dépôt cible sera choisi pendant la migration. Aucun fournisseur, dépôt ou URL réelle n’est imposé par ce template. Une URL de dépôt ne doit être ajoutée qu’après validation du projet réel et de ses règles d’accès.

## Garanties de confidentialité

Le dépôt de travail possède son propre historique Git. Si une archive documentaire de migration est produite plus tard, vérifier sur cette archive qu'elle exclut `.git/` et l’historique du produit source. Les contenus livrés doivent rester exempts de secrets, sessions, cookies, chemins absolus, données personnelles et liens réels, selon les contrôles datés de [CONTROLE_FINAL.md](CONTROLE_FINAL.md). Les domaines .invalid sont réservés aux exemples non fonctionnels. Les zones de runtime (.codex/, caches, sessions et traces) sont décrites mais exclues de la livraison.

Pour la correspondance complète entre la structure observée et cette cible, consulter ARBORESCENCE.md.

## Reprendre le template pour un autre produit

Suivre la [checklist de démarrage](MIGRATION_ENVIRONNEMENT/00_pilotage/checklist-demarrage-produit.md). Elle distingue changement de poste, de produit et d’outils. Les résultats de vérification sont datés dans le [contrôle final](CONTROLE_FINAL.md).

## Parcours de mission et reprise

Le parcours central est [REPRISE.md](REPRISE.md). L’agent distingue entretien du template, nouveau produit, reprise et changement de machine. Une mission utilise les destinations du brief ; les exemples et journaux du template restent pédagogiques ou historiques.

- [Copies de modèles et démarrage progressif](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md).
- [Preuve d’import](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-preuve-import.md) et [point de reprise](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-point-reprise.md).
- [Transfert de la même mission](MIGRATION_ENVIRONNEMENT/00_pilotage/TRANSFERT-MISSION.md) et [reçu](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-transfert-mission.md).
- [Clôture](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-cloture-mission.md).
