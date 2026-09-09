# Méthodes

## Rôle

Décrire comment qualifier une source, rédiger une exigence, documenter une décision et relier une preuve sans imposer d’architecture.

## Contenu attendu

Les modèles sont dans `modeles/`. Une méthode doit indiquer son objectif, ses entrées, ses sorties, les incertitudes à conserver et la personne ou le rôle qui valide.

La méthode générique recommandée est décrite dans [`chaine_documentaire_generique.md`](chaine_documentaire_generique.md). Elle couvre la qualification des sources, le cadrage du contexte produit, la rédaction d’une exigence, la préparation QA et la relecture des sorties.

Chaque méthode doit également préciser :

- le statut de ses entrées (`ACTUELLE`, `HISTORIQUE`, `A_CONFIRMER` ou `SIMULATION`) ;
- le gate attendu (`PASS`, `WARN` ou `BLOCK`) ;
- les relations à créer vers les sources et les décisions ;
- les conditions d’arrêt et la question à poser lorsqu’une information manque ;
- ce qui reste hors périmètre et ne doit pas être inféré.

## Exclusions

Aucune règle métier du dossier de référence, aucun ticket réel et aucun identifiant d’organisation.

## Relations

Les modèles alimentent `PO/01_sources/`, `PO/02_metier/`, `PO/03_exigences/` et `QA/07_modeles/`. Une méthode ne remplace jamais une source produit et ne doit pas imposer le fournisseur de ticketing, de design ou de test.
