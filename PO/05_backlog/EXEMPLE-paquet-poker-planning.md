# EXEMPLE-PKG-POKER-001 — Préparation fictive du Poker Planning

- Nature : ANALYSE ; marqueur : FICTIF, SIMULATION — NON EXÉCUTÉ.
- Statut : READY pour une discussion fictive, sans décision ni estimation.
- Sélection explicite : EXEMPLE-US-001 v2, EXEMPLE-US-002 v1 et EXEMPLE-US-003 v1.
- Source : exigences locales et [jeu de données fictives](../../QA/01_donnees/donnees-fictives.md), sans outil distant.
- Destination : discussion humaine ; aucune valeur d’effort écrite dans un backlog.

| US sélectionnée | Besoin sourcé | Dépendances visibles | Inconnue conservée | Question pour les estimateurs |
|---|---|---|---|---|
| [EXEMPLE-US-001 v2](../03_exigences/base_par_ecran/reservation_equipement/us/EXEMPLE-US-001.md) | Demander la réservation du Projecteur polyvalent avec période et motif | Équipement affiché Disponible ; décisions de période et de motif | Aucun calcul de disponibilité ni persistance spécifié | Le périmètre à estimer se limite-t-il au formulaire et à la confirmation illustrative ? |
| [EXEMPLE-US-002 v1](../03_exigences/base_par_ecran/catalogue/us/EXEMPLE-US-002.md) | Voir les trois équipements et leurs états fournis | Jeu fictif du catalogue | Source réelle du catalogue inconnue pour une future mission | Quels états et quelle source seront disponibles dans le produit cible ? |
| [EXEMPLE-US-003 v1](../03_exigences/base_par_ecran/catalogue/us/EXEMPLE-US-003.md) | Filtrer sur la valeur fournie Disponible | Liste et champ d’état de l’US 002 | Sélection vide non spécifiée | Faut-il qualifier ce cas avant une estimation dans la cible ? |

Les questions sont des points de discussion, pas des règles ni des engagements. Aucun point, priorité, capacité d’équipe ou accord d’estimation n’est inventé. Si une US ou sa version est introuvable, le paquet devient BLOCKED sur cette ligne ; les autres ne deviennent pas automatiquement estimables.
