# Procédure générique — intégrité documentaire et dette

- Déclenchement : tâche planifiée (calendrier du manifeste à réexaminer) ou demande utilisateur explicite.
- Entrées : delta documentaire autorisé, registre de connaissance/dette, décisions courantes et sources référencées.
- Producteur : Hermès, rôle `analyzer`, pour le job illustratif ; route à la demande partageable Hermès/Codex. Relecteur : Codex indépendant pour le job, ou autre rôle/humain habilité sur demande. Toute intégration future exige un `builder` habilité après validation distincte.
- Sortie exemple : rapport daté et proposition dans le handoff fictif. Le template n’écrit pas dans le registre ni dans les sources.
- Outils : fichiers locaux en lecture seule par défaut ; accès ticketing/design seulement si la mission l’autorise et si nécessaire.

## Étapes

1. Déterminer si un delta existe et rester silencieux ou produire « aucun écart » lorsqu’aucune action n’est justifiée.
2. Relire indépendamment les sources primaires et chercher les éléments qui réfutent le finding.
3. Distinguer contradiction démontrée, information historique légitime, proposition et dette inconnue. Garder l’identifiant d’une dette existante pour sa mise à jour.
4. Produire au plus les constats actionnables, les preuves, la portée, les limites et la prochaine action.
5. Si la source manque, bloquer la conclusion qui en dépend et formuler une seule question déterminante.
6. Après validation humaine seulement, un adaptateur cible peut mettre à jour une liste autorisée et relire cette écriture ; sinon sortie documentaire sans mutation.

Une erreur de lecture arrête le constat dépendant. Aucun changement signifie aucun doublon ni nouveau rapport répétitif. Voir l’[exemple de dette fictive](EXEMPLES-flows.md#dette-de-connaissance).

Un rapport Hermès reste une proposition ; Codex ne corrige rien automatiquement à sa réception. `write_scope: none` dans ce template.
