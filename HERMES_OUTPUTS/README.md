# Sorties d’agents — modèles inactifs

Cette zone montre comment isoler des rapports de phases sans installer d’agent ni lancer de chaîne. Chaque phase écrit dans son sous-dossier dédié. Le modèle est indépendant d’un fournisseur de ticketing, de design ou de test.

Un relais doit indiquer au minimum `status`, `run_id`, `phase`, `role`, `input_refs`, `output_refs`, `limits` et, si pertinent, les compteurs, dates et empreintes. Le contrat détaillé est décrit dans `CONTRAT-HANDOFF.md`. Les exemples ne sont pas des preuves de contrôle.
