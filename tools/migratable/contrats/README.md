# Contrats du toolkit

Décrire les contrats avant toute implémentation.

Utiliser [`MODELE-adaptateur.md`](MODELE-adaptateur.md) pour une responsabilité externe et [`MODELE-capacite.md`](MODELE-capacite.md) pour une capacité locale. Les fichiers doivent rester valables si le fournisseur, le laptop ou le système change.

## Entrée minimale

- `mission_id` : identifiant neutre de la mission ;
- `source_ref` : chemin ou identifiant de source, sans contenu secret ;
- `source_kind` : ticketing, design, document, test, connaissance ou autre ;
- `requested_action` : lecture, qualification, transformation ou préparation ;
- `write_scope` : `none` par défaut ;
- `requested_at` : date et fuseau documentés.

## Sortie minimale

- `status` : `DRAFT`, `READY`, `BLOCKED` ou `SIMULATION — NON EXÉCUTÉ` ;
- `run_id` : identifiant unique de la demande, fictif dans les exemples ;
- `input_refs` et `output_refs` : liens relatifs ou identifiants non secrets ;
- `findings` : constats séparés des propositions ;
- `limits` : éléments non vérifiés ;
- `produced_at` : date et fuseau documentés.

Une sortie ne devient pas une décision, une preuve ou une écriture distante par sa seule présence dans ce dossier.
