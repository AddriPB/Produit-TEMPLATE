# EXEMPLE-SCENARIO-003 — Champs requis de la réservation

- Statut : FICTIF
- Exigence : EXEMPLE-US-001
- Décision : EXEMPLE-DECISION-001, EXEMPLE-DECISION-002
- Données : `QA/01_donnees/donnees-fictives.md`

## Cas et résultats attendus

| Cas | Saisie | Attendu |
|---|---|---|
| Date de début absente | Date de fin et motif renseignés | Demande bloquée ; erreur lisible sur la date requise |
| Date de fin absente | Date de début et motif renseignés | Demande bloquée ; erreur lisible sur la date requise |
| Motif vide | Période valide et texte vide | Demande bloquée ; erreur lisible sur le motif |
| Motif composé d’espaces | Période valide et motif `   ` | Demande bloquée ; erreur lisible sur le motif |
| Date de fin antérieure | Début au 10/01/2026, fin au 09/01/2026 | Demande bloquée conformément à EXEMPLE-DECISION-001 |

SIMULATION — NON EXÉCUTÉ. Aucun service n’a été utilisé.
