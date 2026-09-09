# Contrat générique de handoff

Ce contrat décrit la forme d’un passage entre deux phases. Il est documentaire et ne déclenche aucun agent.

## Champs requis

| Champ | Rôle |
|---|---|
| `status` | `DRAFT`, `READY`, `BLOCKED` ou `SIMULATION — NON EXÉCUTÉ`. |
| `run_id` | Identifiant de la demande ; fictif dans ce template. |
| `phase` | Étape product, PO, QA ou contrôle traversée. |
| `role` | Rôle qui produit le relais. |
| `input_refs` / `output_refs` | Références relatives ou identifiants non secrets. |
| `limits` | Services non consultés, données absentes et vérifications non réalisées. |

## Rôles et gates

Un handoff doit identifier le rôle qui produit la sortie et le rôle attendu pour la relire. Les rôles sont descriptifs et ne déclenchent aucun agent : `collector`, `analyzer`, `verifier` et `builder` peuvent être utilisés comme valeurs neutres.

Ajouter lorsque pertinent :

- `verdict` : `PASS`, `WARN`, `BLOCK` ou `NEEDS_REVIEW` ;
- `review_role` : rôle qui doit effectuer la relecture ;
- `decision_refs` : décisions déjà validées, jamais des suppositions ;
- `next_action` : action locale attendue ou question déterminante ;
- `write_scope` : `none` par défaut ;
- `promotion_target` : destination proposée, sans promotion implicite.

Un relais `PASS` indique seulement que le contrat de la phase est satisfait. Il ne transforme pas une analyse en décision et ne prouve pas une lecture distante.

## Champs facultatifs

`started_at`, `finished_at`, `counts`, `fingerprints` et `error_kind` peuvent préciser le relais. Ils ne doivent jamais contenir un secret, un cookie, une session ou un chemin absolu.

## Règle de sincérité

Un statut de fin dans un exemple ne signifie pas qu’une phase a réellement été exécutée. Les fichiers du template conservent `SIMULATION — NON EXÉCUTÉ` et `limits` pour empêcher cette interprétation.

## Promotion

Une sortie reste dans `HERMES_OUTPUTS/<role>/` jusqu’à relecture indépendante. Pour la promouvoir vers `PO/`, `QA/` ou `outputs/`, consigner la cible, les sources relues, le gate, la date et le rôle validateur. Une sortie ne peut pas modifier un outil de ticketing, un coffre ou un autre service depuis ce template.
