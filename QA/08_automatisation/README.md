# Automatisation locale

Cette zone documente une future automatisation navigateur sans fournir de code, de dépendance, de session ou de configuration active. Toute exécution réelle doit être autorisée et isolée.

- `config/` : variables attendues, matrices et exemples sans valeur secrète.
- `tests/` : scénarios automatisés futurs, classés par domaine sans imposer de technologie.
- `runs/` : résultats, manifestes, rapports et artefacts d’une exécution autorisée.

## Contrat de préparation

Avant de construire un runner, documenter :

1. le système et le shell supportés ;
2. la version du runner et des navigateurs ;
3. l’URL d’environnement autorisée et son mode de configuration ;
4. les données de test, leur nettoyage et leur propriétaire ;
5. les rôles, droits et prérequis ;
6. le format du manifeste de run ;
7. la correspondance exigences → scénarios → contrôles ;
8. la distinction `TEST_DEFECT`, `APPLICATION_DEFECT`, `HARNESS_DEFECT`, `INFRA_OR_DATA` et `INCONCLUSIVE` ;
9. les conditions de conservation et de purge des captures, traces et réponses.

Un résultat technique ne devient pas un verdict fonctionnel. Un cas `skip` ou non évalué reste une lacune de couverture. Le modèle de manifeste est [`MODELE-manifest-run.json`](MODELE-manifest-run.json).
