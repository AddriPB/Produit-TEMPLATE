# Procédure générique — audit de backlog et testabilité

- Déclenchement : demande explicite avec un unique périmètre de travail choisi.
- Entrées : exigences courantes relues à la source, contexte produit, décisions applicables, exemples design si pertinents.
- Phases séquentielles Hermès : `backlog-auditor` relève faits et lacunes ; `testability-checker` évalue l’observabilité et cherche les contradictions ; `clarification-proposer` propose les seules clarifications qui en découlent. Codex relit indépendamment le relais final ; un humain arbitre les questions produit.
- Sortie : handoff par phase avec entrée/sortie, statut, limites et action suivante.

Ne pas lancer de phase en parallèle ni interpréter un intitulé comme une règle. Couvrir les préconditions, acteur/droit connu, données, comportement attendu et erreurs réellement demandées. Une lacune bloque seulement la conclusion concernée ; ne pas inventer le correctif. Si la source live ou la sélection est incomplète, déclarer l’audit partiel. Les propositions restent distinctes des exigences. Pas d’écriture ticket dans ce template.

Chaque phase transmet ses références structurées, ses limites et sa prochaine action conformément au [contrat](../../HERMES_OUTPUTS/CONTRAT-HANDOFF.md). Une relecture Codex n'est pas une autorisation d'écriture ; `write_scope: none`.

Exemples simulés : [audit](../../HERMES_OUTPUTS/backlog-auditor/EXEMPLE-handoff.md), [testabilité](../../HERMES_OUTPUTS/testability-checker/EXEMPLE-handoff.md), [clarification](../../HERMES_OUTPUTS/clarification-proposer/EXEMPLE-handoff.md).
