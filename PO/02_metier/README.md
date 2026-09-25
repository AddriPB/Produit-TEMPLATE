# Connaissance métier et contexte produit

Cette zone commence par l’exemple Produit Exemple, puis doit être remplacée par le contexte qualifié du produit cible. Les termes de l’exemple sont pédagogiques et n’ont aucune valeur pour un produit réel.

- `00_vue_produit/` : carte du produit, acteurs, rôles, périmètre, capacités, dépendances et intégrations.
- `01_connaissance/` : glossaire, objets, règles, états, relations, registre d’autorité et limites de connaissance.
- `02_processus/` : processus, responsabilités, étapes, relais et exceptions sourcés.
- `features/` : regroupement des besoins reliés à des sources et à des exigences.

## Ordre d’alimentation

1. Remplacer les libellés fictifs par le nom neutre du produit cible.
2. Décrire les acteurs et leurs droits sans supposer qu’ils sont identiques.
3. Recenser les objets, états, transitions, dépendances et intégrations observés.
4. Qualifier chaque règle par sa source, sa date et son niveau de confiance.
5. Relier les features aux exigences et conserver les questions ouvertes séparément.

Ne pas transformer un catalogue d’écrans en modèle métier complet. Les absences de connaissance doivent rester visibles.

La [carte des processus](02_processus/MODELE-carte-processus.md) distingue le fonctionnement observé, la proposition et l'inconnue. En mission, chacune de ses lignes renvoie à une source et à une date de lecture.
