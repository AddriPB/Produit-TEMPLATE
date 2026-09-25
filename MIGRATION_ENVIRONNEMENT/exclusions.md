# Exclusions de migration

Exclure l’historique Git, les journaux, les sessions, les cookies, les tokens, les clés, les fichiers .env, les profils de navigateur, les caches, les traces, les dépendances, les données de clients, les noms de personnes et les chemins absolus.

Ces exclusions concernent l’archive documentaire à transférer. Le dépôt de travail du template conserve son propre historique Git et tous ses contenus livrables suivis. Le clone Git complet est le mode principal de reprise ; ces exclusions ne demandent pas de supprimer son historique. Vérifier le contenu réellement exporté ; un fichier ignoré par Git peut encore être présent sur le disque. Aucun historique du produit source ne doit être importé.
