# Flow documentaire — Préparation du référentiel

Ce document décrit une future phase de préparation. Il ne déclenche aucun outil.

## Entrées

- périmètre produit ;
- sources autorisées ;
- convention d’identifiants ;
- adaptateurs remplis sous `tools/migratable/adapters/`.

## Étapes attendues

1. vérifier la structure cible ;
2. qualifier chaque source par autorité et date ;
3. proposer des transcriptions sous forme de relais non autoritaire ; leur dépôt dans les sources du projet cible nécessite l’autorisation prévue par sa gouvernance ;
4. relier les exigences, décisions et scénarios ;
5. signaler les éléments non vérifiables.

## Sortie attendue

Un rapport documentaire avec `status`, `input_refs`, `output_refs`, `limits` et `write_scope: none` pour le template. Toute future écriture du projet cible doit faire l’objet d’un contrat validé, d’une destination allowlistée et d’une autorisation séparée ; puis une relecture prouve le résultat. Aucune implémentation n’est fournie ici.

Voir la [préparation fictive du référentiel](EXEMPLES-flows.md#preparation-referentiel).
