# Procédure générique — synchronisation Git déterministe

- Déclenchement : planifié seulement après configuration explicite du dépôt cible et de son calendrier.
- Nature : traitement déterministe sans analyse de contenu par un modèle.
- Entrées : état Git courant, liste allowlistée de chemins, branche et dépôt distant validés pour la mission.
- Sortie : reçu donnant chemins traités, exclusion, commit/push éventuellement autorisés et résultat réel.

Cette procédure n’autorise aucune mutation dans le template. Après migration seulement, le propriétaire du dépôt devra définir les chemins admissibles et exclus, conditions d’absence de changement, politique de conflit et autorisation de push. Vérifier l’identité et la destination avant toute synchronisation. Arrêter en cas de dépôt/branche inattendu, conflit, fichier exclu indexé ou échec d’authentification. Aucun changement admissible signifie aucun commit. Après action explicitement autorisée, vérifier révision distante et état local. Les détails d’un job client ne sont pas des valeurs par défaut portables.
