# Procédure générique — rattacher une tâche à son parent admissible

- Déclenchement : planifié uniquement ; une demande conversationnelle ne lance pas le traitement périodique.
- Entrées : tâches sans parent d’un projet, d’une équipe, d’une zone et d’une période explicitement paramétrés dans l’adaptateur ticketing ; US ou Bugs candidats selon la hiérarchie vérifiée de l’instance.
- Producteur planifié : Hermès dans le rôle `analyzer` ; un `builder` habilité peut créer une relation après autorisation précise ; Codex ou un rôle humain `verifier` relit indépendamment le rapport et, sur demande, le lien.
- Sortie : rapport avec candidats uniques, cas ambigus, erreurs et éléments inchangés.

Relire chaque tâche candidate, ses US ou Bugs possibles et les relations permises depuis la source primaire. Dans Produit Exemple, une tâche peut avoir pour parent une US ; une US ou un Bug relève d’une feature. La hiérarchie réelle reste configurable : ne pas imposer la feature comme parent universel d’une tâche. Ajouter un parent seulement si la correspondance est unique, démontrée par les critères métier du projet et autorisée. Une simple similarité de titre ne suffit pas. Ambiguïté, parent existant, source indisponible ou révision concurrente = aucune écriture pour cet élément et statut à examiner. Sans candidats : rapport de contrôle sans mutation. Prévenir les doublons par relecture avant et après écriture, sans modifier d’autres champs. Dans le template, tout est simulé et `write_scope: none` ; le rapport Hermès ne déclenche aucune correction Codex.

Cas fictifs : [parent unique](EXEMPLES-flows.md#tache-parent-unique) et [ambiguïté](EXEMPLES-flows.md#tache-parent-ambigu).
