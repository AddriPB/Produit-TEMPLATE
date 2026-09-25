# EXEMPLE-US-003 — Filtrer les équipements affichés disponibles

- Statut : FICTIF
- Version documentaire courante : v1
- Feature : EXEMPLE-FEATURE-002
- Besoin : EXEMPLE-BESOIN-003
- Données : `QA/01_donnees/donnees-fictives.md`

## En tant que

Rôle de démonstration.

## Je veux

Filtrer le catalogue sur l’état fourni « Disponible ».

## Afin de

Repérer les équipements portant cet état dans le jeu d’exemple.

## Critères d’acceptation

1. Quand le rôle active le filtre Disponible, seuls les équipements dont l’état fourni est Disponible restent affichés.
2. Dans le jeu actuel, le Projecteur polyvalent et l’Écran mobile restent affichés ; le Kit visioconférence est exclu.

## Limites

Le filtre compare le champ d’état fourni. Il ne garantit aucune disponibilité future ou date de réservation. Le comportement d’une sélection vide reste non spécifié par cet exemple.
