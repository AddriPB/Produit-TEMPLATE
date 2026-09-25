# Scénarios de contrôle documentaire

Revue documentaire du 2026-09-24, sans exécution applicative ni modification des preuves historiques. Les cas ci-dessous sont des exercices fictifs de cohérence des méthodes.

| Situation | Entrées et action de revue | Attendu | Constat de la revue |
|---|---|---|---|
| Source manquante | Examiner le [retour et son évolution candidate](../../PO/05_backlog/evolutions/EXEMPLE-evolution-reservation.md) : l’écart d’usage n’a pas de preuve | BLOCK sur la nouvelle évolution ; question déterminante ; aucune règle ajoutée | Conforme : la fiche conserve le besoin et bloque la conclusion d’évolution |
| Décision remplacée | Hypothèse de contrôle : une nouvelle décision validée remplacerait un point de la règle existante. Relire le [modèle de décision](../../PO/00_methodes/modeles/MODELE-decision.md) et le [reçu](../../PO/02_metier/01_connaissance/MODELE-recu-connaissance.md) | Conserver l’ancien point, lier prédécesseur et successeur, qualifier la portée REMPLACEE, mettre à jour les cibles après arbitrage ; aucune substitution sur simple proposition | Conforme au parcours documenté ; aucun remplacement réel effectué. La note pré-décision existante n’est pas présentée comme une décision remplacée |
| Exigence modifiée | Hypothèse de contrôle : un critère de période serait modifié. Relire le [paquet d’impact](../../PO/05_backlog/MODELE-paquet-travail.md), le [scénario](../../QA/03_scenarios/reservation/EXEMPLE-SCENARIO-001.md) et le [résultat](../../QA/04_executions/EXEMPLE-RUN-SIMULATION.md) | Revoir couverture et attendus ; préserver l’ancien résultat et sa version ; ne pas conclure à une nouvelle conformité | Conforme au parcours documenté ; l’exigence est inchangée et le résultat reste SIMULATION — NON EXÉCUTÉ |

Limite : ces revues démontrent la présence et la cohérence des dispositions documentaires. Elles ne prouvent ni leur exécution dans un outil ni une validation du produit cible. Rejouer ces situations sur la copie adaptée et consigner les résultats réels.
