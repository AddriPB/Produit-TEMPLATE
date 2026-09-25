# MODELE — Handoff documentaire

- `status` : `DRAFT`, `READY`, `BLOCKED` ou `SIMULATION — NON EXÉCUTÉ`
- `verdict` : `PASS`, `WARN`, `BLOCK` ou `NEEDS_REVIEW`
- `run_id` : `[identifiant neutre]`
- `phase` : `[phase]`
- `previous_phase` : `[phase précédente ou aucune]`
- `role` : `[collector|analyzer|verifier|builder]`
- `review_role` : `[rôle attendu]`
- `producer_agent` : `[Hermès|Codex si documenté ; aucun si déterministe]`
- `input_refs` : `[chemins structurés depuis la racine du dépôt ou identifiants]`
- `output_refs` : `[chemins structurés depuis la racine du dépôt]`
- `decision_refs` : `[décisions validées ou vide]`
- `write_scope` : `none`
- `promotion_target` : `[PO/, QA/, outputs/ ou aucune]`
- `limits` : `[services non consultés et contrôles absents]`
- `next_action` : `[relecture ou question déterminante]`
- `findings` / `counts.findings` : `[liste]` / `[longueur de la liste]`

Ce modèle est documentaire. Les exemples remplis doivent rester fictifs et porter `SIMULATION — NON EXÉCUTÉ`. Les liens Markdown restent relatifs au fichier contenant le lien, à la différence des références structurées.
