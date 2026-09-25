# Procédure générique — rattacher une US ou un Bug à une feature

- Déclenchement : planifié uniquement, avec sélection explicite du périmètre (projet, type, zone et périodes).
- Entrées : US ou Bugs sans feature par l’adaptateur ticketing, features candidates, hiérarchie et relations existantes.
- Rôles : Hermès `analyzer` propose dans le job planifié ; `builder` ne modifie qu’après autorisation et match fiable ; Codex ou un rôle humain `verifier` contrôle indépendamment le rapport et toute relation écrite sur demande.
- Sortie : candidats retenus, éléments ambigus, ignorés, erreurs et éventuelles relectures.

Résoudre le périmètre courant depuis l’outil cible ; ne pas deviner les champs ou les statuts. Lire les relations actuelles et dédupliquer. N’ajouter qu’un parent dont le rattachement est univoque et appuyé par le besoin fonctionnel. Une candidate plausible ou deux parents possibles restent une proposition sans écriture. L’échec d’accès ou une pagination incomplète bloque le bilan complet. Quand aucun changement n’est requis, ne rien modifier et l’indiquer. Limiter la mutation à la relation autorisée ; relire après écriture. Le template reste simulé et sans connecteur.

Les hiérarchies ADO et Jira varient selon la configuration : voir [correspondances ticketing](../adaptateurs-exemples/ticketing.md) et [cas fictif](EXEMPLES-flows.md#ticket-feature-unique). Aucun rapport planifié ne déclenche une correction Codex automatique.
