# EXEMPLE-US-001 — Demander la réservation du Projecteur polyvalent

- Statut : FICTIF
- Version documentaire courante : v2 ; la v1 du motif est une archive fictive, sans autorité courante.
- Ancien AC5 : [EXEMPLE-US-001 v1](../../../../90_archives/motif-v1/EXEMPLE-US-001-v1.md), conservé pour la traçabilité.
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
2. Quand une date de début, une date de fin égale ou postérieure et un motif contenant au moins un caractère autre qu’un espace sont saisis, alors l’action « Valider la réservation » est disponible.
3. Quand le rôle valide la réservation, alors un message de confirmation fictif est affiché avec l’équipement et la période saisie.
4. Si une date est manquante ou si la date de fin précède la date de début, alors la demande n’est pas validée et une erreur lisible est affichée.
5. Si le motif est vide ou uniquement composé d’espaces, alors la demande n’est pas validée et une erreur lisible est affichée.

## Limites

Le calcul de disponibilité, la persistance et la notification sont hors périmètre de cet exemple. La règle du motif est précisée dans EXEMPLE-DECISION-002 v2 ; aucune longueur maximale n’est fixée. Le résultat simulé de l’ancien AC5 v1 ne prouve rien pour cette version.
