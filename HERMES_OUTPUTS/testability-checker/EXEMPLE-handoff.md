# EXEMPLE — Handoff testabilité

- status : SIMULATION — NON EXÉCUTÉ
- run_id : EXEMPLE-RUN-001
- phase : testability
- previous_phase : backlog-audit
- role : verifier (QA)
- producer_agent : Hermès, parcours illustratif
- review_role : analyzer (PO, phase clarification)
- input_refs : HERMES_OUTPUTS/backlog-auditor/EXEMPLE-handoff.md ; PO/03_exigences/base_par_ecran/reservation_equipement/us/EXEMPLE-US-001.md
- output_refs : HERMES_OUTPUTS/testability-checker/EXEMPLE-handoff.md
- write_scope : none
- limits : aucun scénario exécuté ; aucun service distant consulté
- next_action : transmettre les points à clarifier à la phase clarification sans corriger l’US

Les critères sont testables dans le périmètre fictif. Une fin antérieure, une date manquante ou un motif vide/composé uniquement d’espaces bloque la demande conformément aux critères et décisions liés. Aucun scénario n’a été exécuté.
