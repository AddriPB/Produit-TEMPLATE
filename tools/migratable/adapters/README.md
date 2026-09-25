# Fiches d’adaptateurs

Créer une fiche par outil réellement retenu, sans recopier sa configuration brute.

Pour comparer les formes possibles avant un choix, voir les [exemples de ticketing](../../../portable/adaptateurs-exemples/ticketing.md) et de [design](../../../portable/adaptateurs-exemples/design.md). Ils décrivent des éléments à vérifier, pas un schéma fournisseur garanti.

Chaque fiche doit contenir :

- responsabilité couverte ;
- fournisseur et version, si connus ;
- formats lus et produits ;
- identifiants non secrets à conserver ;
- droits de lecture et d’écriture ;
- référence du secret sans sa valeur ;
- prérequis macOS, Windows, CI et cloud ;
- erreurs, limites et plan de repli hors ligne ;
- méthode de relecture après une opération autorisée.

Les noms de fournisseurs présents dans les missions ne doivent pas être transformés en règles universelles. Une fiche d’adaptateur n’autorise aucune connexion par elle-même.
