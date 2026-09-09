# MODELE — Flow documentaire

- Nom : `[nom neutre]`
- Déclencheur : `manual_request` ou `[autre déclencheur explicitement autorisé]`
- Objectif : `[résultat]`
- Entrées : `[fichiers, identifiants ou références]`
- Préconditions : `[sources, outils, droits]`
- Sorties : `[chemins relatifs et formats]`
- Rôle producteur : `[rôle]`
- Rôle relecteur : `[rôle]`
- Gate attendu : `PASS`, `WARN` ou `BLOCK`
- `write_scope` : `none` par défaut
- Services consultés : `[aucun dans le template]`
- Mode hors ligne : `[ce qui reste possible sans service]`
- Preuves : `[manifest, rapport, relecture]`
- Limites : `[non-vérifié]`

Une entrée `enabled: false` dans le manifeste signifie qu’aucune implémentation n’est livrée. L’ajout d’un connecteur ou d’une authentification est une décision séparée.
