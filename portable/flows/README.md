# Flows documentaires

Décrire ici des flux génériques et leurs entrées/sorties. Les flows sont des modèles de procédure, pas des automatisations actives.

`manifest.json` est un inventaire documentaire. `flows` reste vide et les éléments `on_demand_flows` sont désactivés jusqu’à la construction et la validation d’une implémentation après migration.

Chaque flow doit préciser le déclencheur, les entrées, les sorties, les droits, le périmètre d’écriture et les limites. Les fournisseurs de ticketing, design ou test sont injectés dans les adaptateurs ; aucun flow ne suppose un outil particulier.

Utiliser [`MODELE-flow.md`](MODELE-flow.md) avant toute future implémentation. Le flow doit aussi déclarer son rôle de relecture, son gate attendu, son mode hors ligne et la preuve à produire après une opération autorisée.
