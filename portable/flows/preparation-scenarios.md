# Procédure générique — préparer des scénarios de recette

- Déclenchement : demande explicite avec identifiants de tickets ou sélection nommée.
- Entrées : exigences et décisions actuelles relues, matrice existante, rôle et jeu de données fictif.
- Rôles : `analyzer` produit les scénarios ; `verifier` s’assure que chaque résultat attendu découle d’une exigence et que les cas limites utiles sont couverts.
- Sortie : scénarios locaux liés aux exigences ; chaque résultat reste vide avant exécution réelle.

N’infère pas la sélection à partir d’une ancienne liste. Les champs ou queries sauvegardées dépendent de l’adaptateur ticketing. Si la sélection actuelle est inaccessible, ne pas présenter la couverture comme exhaustive. Couvrir nominal, erreurs et frontières métier sourcées sans multiplier les tests artificiels. Une règle ambiguë ouvre une question plutôt qu’un attendu fabriqué. Ne pas lancer la recette applicative, ne pas écrire dans l’outil de ticketing.

Cas rattachés : [réservation](../../QA/03_scenarios/reservation/EXEMPLE-SCENARIO-001.md), [catalogue](../../QA/03_scenarios/catalogue/EXEMPLE-SCENARIO-004.md).
