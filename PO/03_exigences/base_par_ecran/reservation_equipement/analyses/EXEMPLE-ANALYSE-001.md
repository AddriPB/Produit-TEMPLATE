# EXEMPLE-ANALYSE-001 — Lecture de l’US

- Statut : ANALYSE FICTIVE
- Source : EXEMPLE-US-001
- Date de lecture : 2026-01-15

## Faits

Le ticket décrit un équipement, une date de début, une date de fin, un motif, une confirmation et une erreur de période. Il nomme l’action « Valider la réservation ».

## Inférences

Le formulaire doit conserver l’équipement sélectionné pendant la saisie. Cette phrase est une hypothèse de conception et non une règle confirmée.

## Règle appliquée dans l’exemple

La réservation multi-journée est autorisée dans Produit Exemple lorsque la date de fin est égale ou postérieure à la date de début. La règle est portée par EXEMPLE-DECISION-001. Le message de confirmation n’a pas de numéro de demande dans cet exemple.
