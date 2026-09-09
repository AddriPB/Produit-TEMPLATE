# Toolkit migrable — documentation générique

Cette zone formalise les responsabilités du toolkit observé dans le dossier de référence sans reprendre ses scripts ni ses fournisseurs. Elle sert de contrat de préparation pour l’agent qui construira l’outillage après migration.

## Ce qui doit être placé ici

- `adapters/` : une fiche par responsabilité externe (ticketing, design, test, connaissance, stockage) ;
- `contrats/` : formats d’entrée, de sortie, statuts, erreurs attendues, fiches d’adaptateur et capacités ;
- `examples/` : configurations et handoffs entièrement fictifs ;
- une future implémentation, si elle est autorisée, dans un sous-dossier explicitement nommé et documenté.

## Ce qui est exclu

Aucun script, paquet, `node_modules`, session, navigateur, cookie, jeton, fichier `.env`, export réel, chemin de laptop ou connecteur actif n’est livré. Les JSON d’exemple sont des données de documentation et ne sont pas des fichiers de configuration directement utilisables.

## Séquence de construction après migration

1. Définir le produit et les sources autorisées.
2. Choisir un fournisseur pour chaque responsabilité et remplir la fiche d’adaptateur.
3. Écrire le contrat d’entrée et de sortie avant le code.
4. Définir le périmètre de lecture et d’écriture, avec le mode `none` par défaut.
5. Prévoir les variantes macOS, Windows et CI dans `PORTABILITE.md`.
6. Faire relire le plan avant d’installer une dépendance ou d’activer une connexion.

Les modèles sous `contrats/` doivent être remplis avant toute implémentation. Ils doivent rester indépendants du système d’exploitation, du fournisseur et du produit d’exemple.

## Limite de fonctionnement

Le template sait expliquer où mettre quoi et comment relier les artefacts. Il ne sait pas exécuter les contrôles décrits. Toute capacité active doit être construite, testée et autorisée dans le projet réel.
