# Procédure générique — rattacher une tâche à sa feature

- Déclenchement : planifié uniquement ; une demande conversationnelle ne lance pas le traitement périodique.
- Entrées : tâches sans parent d’un projet, d’une équipe, d’une zone et d’une période explicitement paramétrés dans l’adaptateur ticketing.
- Producteur : `analyzer`; `builder` habilité peut créer une relation après autorisation précise ; `verifier` relit la tâche et le lien.
- Sortie : rapport avec candidats uniques, cas ambigus, erreurs et éléments inchangés.

Relire chaque tâche candidate et ses features possibles depuis la source primaire. Ajouter un parent seulement si la correspondance est unique, démontrée par les critères métier du projet et autorisée. Une simple similarité de titre ne suffit pas. Ambiguïté, parent existant, source indisponible ou révision concurrente = aucune écriture pour cet élément et statut à examiner. Sans candidats : rapport de contrôle sans mutation. Prévenir les doublons par relecture avant et après écriture, sans modifier d’autres champs. Dans le template, tout est simulé et `write_scope: none`.

Cas fictifs : [liaison unique et ambiguïté](EXEMPLES-flows.md#liaison-unique-et-ambiguite).
