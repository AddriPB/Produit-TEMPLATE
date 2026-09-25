# Démarrer un produit cible

Ce parcours est documentaire. Dans le template, garder uniquement des exemples fictifs ; renseigner les informations réelles dans l’environnement autorisé du produit cible.

## 1. Définir la migration

- [ ] Identifier les axes : nouveau poste, nouveau produit, nouveaux outils.
- [ ] Compléter l’[inventaire](../01_inventaires/MODELE-inventaire-migration.md) et la décision conserver / adapter / recréer / exclure pour chaque élément.
- [ ] Comparer le cas réel aux [trois profils fictifs](../01_inventaires/EXEMPLE-profils-migration.md), sans prendre leurs décisions pour des contrôles effectués.
- [ ] Identifier cible, rôle pilote, exclusions et conditions d’arrêt ; ne pas copier le dépôt produit source.

## 2. Qualifier le produit

- [ ] Recréer l’index des sources : autorité, portée, date de lecture, version et limites.
- [ ] Remplir le [contexte produit](../../PO/02_metier/00_vue_produit/MODELE-contexte-produit.md) : objectifs, acteurs, objets, états, règles et dépendances.
- [ ] Définir les identifiants cibles et une table de correspondance des références à remplacer.
- [ ] Retirer ou remplacer les exemples sans importer leur règle de réservation ; relire les liens entrants avant tout retrait.
- [ ] Qualifier les inconnues déterminantes ; bloquer les conclusions qui en dépendent.

## 3. Décrire les outils et le poste

- [ ] Documenter les responsabilités OUTIL_TICKETING, OUTIL_DESIGN, OUTIL_TEST, OUTIL_CONNAISSANCE et OUTIL_STOCKAGE ; ne retenir que les outils utiles.
- [ ] Décrire champs, statuts, formats et droits réels sans supposer leur équivalence ; conserver `write_scope: none`.
- [ ] Vérifier système, encodage, fins de ligne, casse, noms avec accents ou espaces, et logiciels effectivement disponibles.
- [ ] Laisser toute installation, authentification et activation à une étape séparée du projet réel ; aucun prérequis technique pour lire le Markdown.

## 4. Valider la reprise

- [ ] Construire une chaîne minimale avec sources qualifiées, exigence, scénario et résultat marqué non exécuté tant qu’il ne l’est pas.
- [ ] Effectuer les [trois contrôles documentaires](../06_validation/scenarios-controle-documentaire.md).
- [ ] Contrôler l’archive ou la copie effectivement transférée avec la [fiche de portabilité](../06_validation/MODELE-controle-portabilite.md).
- [ ] Consigner date, contrôles exécutés, écarts, rôle validateur et contrôles restant à faire.

Fin documentaire : liens résolus, éléments cibles qualifiés, exemples retirés ou explicitement isolés, limites connues. Un BLOCK empêche la conclusion concernée. Un PASS documentaire ne valide pas un outil distant ni une recette applicative.
