# Flows documentaires

Décrire ici des flux génériques et leurs entrées/sorties. Les flows sont des modèles de procédure, pas des automatisations actives.

`manifest.json` est un inventaire documentaire ; il référence cinq jobs planifiés, neuf routes à la demande (dont deux fondations génériques) et une méthode de soutien à l’évolution de connaissance. Tous les entrées sont désactivées, `write_scope` est `none` et aucun runtime n’est fourni. L’état d’implémentation est renseigné séparément de l’activation.

Chaque flow doit préciser le déclencheur, les entrées, les sorties, les droits, le périmètre d’écriture et les limites. Les fournisseurs de ticketing, design ou test sont injectés dans les adaptateurs ; aucun flow ne suppose un outil particulier.

Utiliser [`MODELE-flow.md`](MODELE-flow.md) avant toute future implémentation. Le flow doit aussi déclarer son rôle de relecture, son gate attendu, son mode hors ligne et la preuve à produire après une opération autorisée.

La matrice des procédures, exemples et limites est dans [`MATRICE-COUVERTURE.md`](MATRICE-COUVERTURE.md). Les créneaux du manifeste sont illustratifs et reprennent le calendrier de référence uniquement comme données d’exemple ; ils ne sont ni prescrits pour le produit cible, ni installés. Les [cas fictifs](EXEMPLES-flows.md) alimentent le produit Exemple. Les rôles `collector`, `analyzer`, `verifier` et `builder` sont des responsabilités ; leur attribution documentée à Hermès ou Codex est précisée dans la matrice. La synchronisation Git reste sans modèle.
