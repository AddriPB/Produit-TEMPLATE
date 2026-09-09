# EXEMPLE-US-001 — Demander la réservation du Projecteur polyvalent

- Statut : FICTIF
- Feature : EXEMPLE-FEATURE-001
- Besoin : EXEMPLE-BESOIN-001
- Référence illustrative : https://tracker.invalid/ticket/EXEMPLE-US-001

## En tant que

Rôle de démonstration autorisé à consulter les équipements.

## Je veux

Choisir une période de réservation et un motif pour demander la réservation du Projecteur polyvalent affiché comme disponible.

## Afin de

Savoir que ma demande porte sur le bon équipement et la bonne période.

## Critères d’acceptation

1. Étant donné que le Projecteur polyvalent est affiché comme disponible, quand le rôle ouvre son écran, alors le nom, l’état et le formulaire de période sont visibles.
2. Quand une date de début, une date de fin égale ou postérieure et un motif valide sont saisis, alors l’action « Valider la réservation » est disponible.
3. Quand le rôle valide la réservation, alors un message de confirmation fictif est affiché avec l’équipement et la période saisie.
4. Si une date est manquante ou si la date de fin précède la date de début, alors la demande n’est pas validée et une erreur lisible est affichée.

## Limites

Le calcul de disponibilité, la persistance et la notification sont hors périmètre de cet exemple.
