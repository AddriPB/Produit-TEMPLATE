# EXEMPLE — Handoff clarification

- status : SIMULATION — NON EXÉCUTÉ
- run_id : EXEMPLE-RUN-001
- phase : clarification
- previous_phase : testability
- role : analyzer (PO)
- producer_agent : Hermès, parcours illustratif
- review_role : verifier (Codex, relecture indépendante)
- input_refs : HERMES_OUTPUTS/testability-checker/EXEMPLE-handoff.md
- output_refs : HERMES_OUTPUTS/clarification-proposer/EXEMPLE-handoff.md
- decision_refs : PO/03_exigences/decisions/EXEMPLE-DECISION-001.md ; PO/03_exigences/decisions/EXEMPLE-DECISION-002.md
- write_scope : none
- limits : aucun service distant consulté ; aucune écriture effectuée
- next_action : demander la relecture indépendante Codex ; toute décision métier restante relève d’un arbitrage humain

Règle appliquée à l’exemple : la date de fin peut être égale ou postérieure à la date de début. Une date antérieure est invalide.

La règle fictive du motif est documentée séparément dans EXEMPLE-DECISION-002 : au moins un caractère autre qu’un espace, sans longueur maximale. Ces règles appartiennent au produit d’exemple et ne proviennent d’aucun service.
