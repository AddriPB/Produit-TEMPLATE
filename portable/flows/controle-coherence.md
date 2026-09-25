# Flow documentaire — Contrôle de cohérence à la demande

Ce document décrit une future phase de relecture hors ligne. Il ne lance aucun script et ne contacte aucun service.

## Déclenchement et rôles

Une demande explicite sélectionne le périmètre à relire. Le rôle `analyzer` examine les références ; le rôle `verifier` confirme les liens et signale les contre-exemples. Ce flow ne remplace pas le contrôle planifié des livrables du jour décrit dans `cron-coherence-livrables.md`.

## Contrôles

- liens Markdown, wikilinks et références Canvas ;
- identifiants et statuts ;
- présence des README attendus ;
- concordance entre source, analyse, décision, scénario et résultat ;
- présence des marqueurs `EXEMPLE-`, `FICTIF` et `SIMULATION — NON EXÉCUTÉ` ;
- absence de chemins absolus, URLs réelles, secrets et métadonnées de poste.

## Sortie attendue

Un rapport séparant constats, corrections proposées et limites, dans la réponse ou un relais seulement s’il a été explicitement demandé. La présence d’un écart ne déclenche aucune modification automatique. Aucun delta veut dire aucune correction proposée. Lecture incomplète ou lien non résolu entraîne un WARN/BLOCK explicite ; ne pas prétendre avoir contrôlé une cible inaccessible.
