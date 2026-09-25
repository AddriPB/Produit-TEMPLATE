# MODELE — Flow documentaire

- Nom : `[nom neutre]`
- Type : `on_demand_flow`, `scheduled_job` ou `supporting_method`
- État documentaire : `DOCUMENTATION_ONLY`
- État d’implémentation : `NO_RUNTIME_PROVIDED`, `RUNTIME_SPECIFIED` ou `NOT_APPLICABLE`
- Déclencheur : `manual_request` ou `[autre déclencheur explicitement autorisé]`
- Objectif : `[résultat]`
- Entrées : `[fichiers, identifiants ou références]`
- Préconditions : `[sources, outils, droits]`
- Sorties : `[chemins relatifs et formats]`
- Rôle producteur : `[rôle]`
- Rôle relecteur : `[rôle]`
- Gate attendu : `PASS`, `WARN` ou `BLOCK`
- `write_scope` : `none` dans le template ; potentiel de la cible à documenter séparément après validation
- Services consultés : `[aucun dans le template]`
- Mode hors ligne : `[ce qui reste possible sans service]`
- Preuves : `[manifest, rapport, relecture]`
- Limites : `[non-vérifié]`

`enabled: false` signifie que la capacité n’est pas activée. `implementation_state: NO_RUNTIME_PROVIDED` signifie qu’aucune implémentation n’est livrée : ces propriétés sont distinctes. Le manifeste de ce dépôt ne peut activer une capacité. L’ajout d’un connecteur, d’une authentification, d’un droit d’écriture ou d’une planification est une décision distincte du projet cible.

Pour un job planifié, préciser également la fréquence d’exemple, le fuseau, les conditions d’absence de changement, le comportement d’erreur et la relecture prévue.
