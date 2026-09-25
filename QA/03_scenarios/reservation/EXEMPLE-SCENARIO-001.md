# EXEMPLE-SCENARIO-001 — Réservation nominale du Projecteur polyvalent

- Statut : FICTIF
- Version documentaire courante : v1
- Exigence : EXEMPLE-US-001 v2
- Décisions : EXEMPLE-DECISION-001 v1, EXEMPLE-DECISION-002 v2
- Données : QA/01_donnees/donnees-fictives.md

## Préconditions

Le rôle de démonstration peut consulter Produit Exemple. Le Projecteur polyvalent est affiché comme Disponible.

## Étapes et résultats attendus

1. Ouvrir l’écran Équipements. Le Projecteur polyvalent est visible.
2. Ouvrir sa fiche. Le nom, l’état Disponible et l’action de réservation sont visibles.
3. Saisir le 10/01/2026 comme date de début et le 13/01/2026 comme date de fin. La période multi-journée reste affichée et conforme à la règle d’exemple.
4. Saisir « Atelier de démonstration » comme motif. Le motif contient du texte non blanc et est accepté.
5. Activer Valider la réservation. Un message de confirmation fictif reprend l’équipement et la période.

## Variante d’erreur

Effacer la date de début puis valider. La demande reste bloquée et une erreur lisible est affichée.

Saisir un motif vide ou composé d’espaces puis valider. La demande reste bloquée et une erreur lisible est affichée. Voir aussi EXEMPLE-SCENARIO-003.

Saisir le 09/01/2026 comme date de fin. La demande reste bloquée et une erreur lisible est affichée.

## Résultat du template

SIMULATION — NON EXÉCUTÉ. Voir QA/04_executions/EXEMPLE-RUN-SIMULATION.md.
