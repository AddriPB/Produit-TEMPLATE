# MODELE — Handoff documentaire

- `status` : `DRAFT`, `READY`, `BLOCKED` ou `SIMULATION — NON EXÉCUTÉ`
- `verdict` : `PASS`, `WARN`, `BLOCK` ou `NEEDS_REVIEW`
- `run_id` : `[identifiant neutre]`
- `phase` : `[phase]`
- `role` : `[collector|analyzer|verifier|builder]`
- `review_role` : `[rôle attendu]`
- `input_refs` : `[chemins relatifs ou identifiants]`
- `output_refs` : `[chemins relatifs]`
- `decision_refs` : `[décisions validées ou vide]`
- `write_scope` : `none`
- `promotion_target` : `[PO/, QA/, outputs/ ou aucune]`
- `limits` : `[services non consultés et contrôles absents]`
- `next_action` : `[relecture ou question déterminante]`

Ce modèle est documentaire. Les exemples remplis doivent rester fictifs et porter `SIMULATION — NON EXÉCUTÉ`.
