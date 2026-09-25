# EXEMPLE — Produit Exemple

- Statut : FICTIF
- Public : rôle de démonstration
- Objet principal : équipement
- Exemple : Projecteur polyvalent
- Fonctionnalités fictives : EXEMPLE-FEATURE-001 (réservation), EXEMPLE-FEATURE-002 (consultation du catalogue)

Le produit affiche un état disponible, une période choisie et un motif. La confirmation de la demande est le résultat illustré par EXEMPLE-US-001.

## Périmètre qualifié

- Nature : ANALYSE ; marqueur : FICTIF ; fraîcheur : ACTUELLE dans l’exemple ; validation : NON_APPLICABLE ; gate : NON_EVALUE.
- Objectif illustré : consulter l’état fourni du catalogue ([EXEMPLE-US-002](../../03_exigences/base_par_ecran/catalogue/us/EXEMPLE-US-002.md), [EXEMPLE-US-003](../../03_exigences/base_par_ecran/catalogue/us/EXEMPLE-US-003.md)) puis demander le bon équipement pour une période et un motif ([EXEMPLE-US-001](../../03_exigences/base_par_ecran/reservation_equipement/us/EXEMPLE-US-001.md)).
- Objets : équipement, période et motif. Seul l’état affiché Disponible est décrit ; aucune transition après confirmation n’est spécifiée.
- Règle : date de fin égale ou postérieure au début ; une date antérieure est invalide, selon [EXEMPLE-DECISION-001](../../03_exigences/decisions/EXEMPLE-DECISION-001.md).
- Limites : calcul de disponibilité, persistance et notification hors périmètre. Annulation, réouverture et autres droits ne sont pas définis.
- Dépendance connue : consultation de l’équipement avant la demande ; aucun autre parcours dépendant n’est établi.
- Traçabilité de cette clarification : [reçu documentaire](../01_connaissance/EXEMPLE-recu-reservation.md).
