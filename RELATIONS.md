# Relations documentaires

Le template suit une chaîne de traçabilité simple :

    besoin → feature → exigence → décision → scénario → résultat → anomalie
                         ↘ analyse UX/UI ↗

Avant cette chaîne, `PO/01_sources/index_sources.md` qualifie l’autorité, la date de lecture, la fraîcheur et les limites de chaque entrée fictive. Dans un clone de mission, `PO/01_sources/index_sources-mission.md` remplit ce rôle pour le produit cible. Après la chaîne, un handoff ou un livrable reste non autoritaire jusqu’à relecture et validation.

La carte produit, les processus, les parcours UX/UI et le pilotage PM ajoutent du contexte à cette chaîne. Chaque point de mission doit renvoyer à son index des sources avec date de lecture ; ni une hypothèse PM ni un écran UI ne crée à lui seul une règle, un ticket livré ou un résultat de recette. Les documents fictifs `EXEMPLE-` restent hors de l'autorité du produit cible.

## Règles

1. PO/01_sources/ conserve ou décrit la provenance.
2. PO/02_metier/ qualifie les termes et le contexte sans inventer une règle absente de la source.
3. PO/03_exigences/ sépare la transcription d’un ticket, l’analyse manuelle et la décision.
4. PO/04_ux_ui/ décrit uniquement l’interface et les interactions observées.
5. QA/03_scenarios/ transforme les exigences observables en scénarios testables.
6. QA/04_executions/ porte les résultats réels ou, dans ce template, des simulations explicitement marquées.
7. QA/05_bugs/ référence le scénario et le résultat sans transformer automatiquement une simulation en anomalie réelle.
8. Coffre Produit Exemple/ résume et relie la connaissance ; il ne remplace aucune source détaillée.
9. HERMES_OUTPUTS/ conserve les relais de travail ; une promotion vers PO/ ou QA/ doit indiquer son gate et son rôle validateur.

## Fil fictif livré

EXEMPLE-BESOIN-001 concerne la réservation d’un équipement de démonstration. Il alimente EXEMPLE-FEATURE-001, puis EXEMPLE-US-001. EXEMPLE-DECISION-001 fixe, pour le seul produit fictif, une réservation pouvant couvrir plusieurs jours : la date de fin est égale ou postérieure à la date de début. EXEMPLE-SCENARIO-001 couvre le cas nominal du 10 au 13 janvier et l’erreur d’une date de fin antérieure. EXEMPLE-BUG-001 illustre une anomalie hypothétique et reste sans verdict réel.

Les liens internes de ce fil sont vérifiés dans CONTROLE_FINAL.md.

## Qualification et propagation

Les [conventions](CONVENTIONS.md) séparent nature, fraîcheur, validation et gate. Un [retour](PO/01_sources/retours_metier/MODELE-notes-sources.md) alimente une synthèse avant toute évolution candidate. Une décision sourcée peut précéder ou modifier une exigence : les flèches décrivent la traçabilité, pas un ordre rigide d’arbitrage. Le [paquet d’impact](PO/05_backlog/MODELE-paquet-travail.md) relie les cibles à revoir ; le [reçu](PO/02_metier/01_connaissance/MODELE-recu-connaissance.md) trace seulement l’intégration effective. Les anciens résultats restent attachés à leur version d’exigence.
