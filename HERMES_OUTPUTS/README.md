# Sorties d’agents — modèles inactifs

Cette zone montre comment isoler des rapports de phases sans installer d’agent ni lancer de chaîne. Chaque phase écrit dans son sous-dossier dédié. Le modèle est indépendant d’un fournisseur de ticketing, de design ou de test.

Un relais doit indiquer au minimum `status`, `run_id`, `phase`, `previous_phase`, `role`, `review_role`, `input_refs`, `output_refs`, `limits` et `next_action`. Les références structurées partent de la racine du dépôt ; les liens Markdown restent relatifs au fichier. Le contrat détaillé est décrit dans `CONTRAT-HANDOFF.md`. Les exemples ne sont pas des preuves de contrôle.
