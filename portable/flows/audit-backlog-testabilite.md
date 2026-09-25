# Procédure générique — audit de backlog et testabilité

- Déclenchement : demande explicite avec un unique périmètre de travail choisi.
- Entrées : exigences courantes relues à la source, contexte produit, décisions applicables, exemples design si pertinents.
- Phases séquentielles : `analyzer` relève faits et lacunes ; `verifier` évalue l’observabilité et cherche les contradictions ; `analyzer` propose les seules clarifications qui en découlent. Un humain arbitre les questions produit.
- Sortie : handoff par phase avec entrée/sortie, statut, limites et action suivante.

Ne pas lancer de phase en parallèle ni interpréter un intitulé comme une règle. Couvrir les préconditions, acteur/droit connu, données, comportement attendu et erreurs réellement demandées. Une lacune bloque seulement la conclusion concernée ; ne pas inventer le correctif. Si la source live ou la sélection est incomplète, déclarer l’audit partiel. Les propositions restent distinctes des exigences. Pas d’écriture ticket dans ce template.

Exemples simulés : [audit](../../HERMES_OUTPUTS/backlog-auditor/EXEMPLE-handoff.md), [testabilité](../../HERMES_OUTPUTS/testability-checker/EXEMPLE-handoff.md), [clarification](../../HERMES_OUTPUTS/clarification-proposer/EXEMPLE-handoff.md).
