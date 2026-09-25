# Exemples d’adaptation — outil de ticketing

Ces variantes sont des guides de qualification, sans compte, URL, configuration ni connecteur. `OUTIL_TICKETING` désigne une responsabilité. Un flow garde sa logique de preuve ; l’adaptateur fournit les champs et opérations réellement observés.

| Sujet à mapper | Variante Azure DevOps | Variante Jira | À vérifier pour le projet cible |
|---|---|---|---|
| Identité d’un item | Identifiant stable du work item | Clé stable du ticket | Stabilité, portée projet, format d’export |
| Type | Work item type et processus configuré | Issue type et configuration projet | Types disponibles et sens métier réel |
| Hiérarchie | Relations work item, types de lien et règles du process | Parent/sub-task ou lien configuré selon le type | Relation exacte, cardinalité, cycles et droits |
| Champs | Champs standards ou personnalisés selon le processus | Champs système ou personnalisés selon le projet | Schéma live, obligatoire, multi-valeurs, formats et rendu |
| États | Workflow d’équipe/projet | Workflow et transitions du projet | États et transitions, ne pas supposer d’équivalence |
| Sélection | Query/API et périmètre d’équipe/itération | JQL/API et périmètre projet/sprint | Filtres sauvegardés, pagination, données exclues, fraîcheur |
| Permissions | Droits du projet et de la zone | Rôles, permissions projet et workflow | Lecture, modification de champs et création de lien séparément |
| Relecture d’écriture | Relecture work item, champs, relations, version | Relecture issue, champs, links, version/updated | Preuve de concurrence, résultat partiel, audit disponible |

Le mapping reste inconnu tant qu’il n’a pas été lu pour l’instance réelle. Ne pas supposer le même champ « parent », le même statut ou la même révision. Les flows planifiés décrits dans le template restent `enabled: false`, `write_scope: none`; les écritures ne sont que des possibilités explicites du système cible après autorisation.
