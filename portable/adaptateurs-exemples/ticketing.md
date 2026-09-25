# Exemples d’adaptation — outil de ticketing

Ces variantes sont des guides de qualification, sans compte, URL, configuration ni connecteur. `OUTIL_TICKETING` désigne une responsabilité. Un flow garde sa logique de preuve ; l’adaptateur fournit les champs et opérations réellement observés.

| Sujet à mapper | Variante Azure DevOps | Variante Jira | À vérifier pour le projet cible |
|---|---|---|---|
| Identité technique | ID interne du work item à qualifier sur l’instance | ID technique de l’issue à qualifier sur l’instance | Stabilité, portée, format d’export et conservation après déplacement |
| Clé affichée | Identifiant présenté dans l’interface, à relire | Clé visible de l’issue, susceptible de changer lors d’un déplacement ou d’une reconfiguration | Ne pas traiter la clé affichée comme identité immuable ; conserver le rapprochement vers l’ID technique |
| Type | Work item type et processus configuré | Issue type et configuration projet | Types disponibles et sens métier réel |
| Hiérarchie | Relations work item, types de lien et règles du process | Parent/sub-task ou lien configuré selon le type | Distinguer tâche → parent admissible US/Bug et US/Bug → feature dans l’exemple ; vérifier types, cardinalité, cycles et droits réels |
| Champs | Champs standards ou personnalisés selon le processus | Champs système ou personnalisés selon le projet | Schéma live, obligatoire, multi-valeurs, formats et rendu |
| États | Workflow d’équipe/projet | Workflow et transitions du projet | États et transitions, ne pas supposer d’équivalence |
| Sélection | Query/API et périmètre d’équipe/itération | JQL/API et périmètre projet/sprint | Filtres sauvegardés, pagination, données exclues, fraîcheur |
| Permissions | Droits du projet et de la zone | Rôles, permissions projet et workflow | Lecture, modification de champs et création de lien séparément |
| Relecture d’écriture | Relecture work item, champs, relations, version | Relecture issue, champs, links, version/updated | Preuve de concurrence, résultat partiel, audit disponible |

Le mapping reste inconnu tant qu’il n’a pas été lu pour l’instance réelle. Ne pas supposer un champ personnalisé universel, le même champ « parent », le même statut ou la même révision. Enregistrer séparément l’ID technique, la clé affichée au moment de la lecture et la version relue ; vérifier à nouveau après toute écriture autorisée. Les flows planifiés décrits dans le template restent `enabled: false`, `write_scope: none`; les écritures ne sont que des possibilités explicites du système cible après autorisation.

Correspondance fictive à renseigner pour une instance réelle : `{id_technique, cle_affichee_lue, projet_lu, type_lu, version_lue, relation_lue}`. Si une clé visible change après déplacement, rapprocher par l'identifiant technique qualifié et relire le type, la relation et la version ; ne pas réutiliser l'ancienne clé comme cible d'écriture. Ce format illustre les faits à conserver, pas un schéma API ADO ou Jira.
