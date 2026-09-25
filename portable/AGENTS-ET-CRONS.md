# Modèle d’agents et de tâches planifiées

Ce document décrit des responsabilités portables. Aucun agent runtime, compte, job, notification, accès distant ou credential n’est livré.

## Répartition par responsabilité

| Rôle | Responsabilité | Passage suivant |
|---|---|---|
| `collector` | Recueille uniquement la sélection explicitement autorisée et conserve provenance/limites | `analyzer` |
| `analyzer` | Compare les sources, prépare exigences ou candidats et sépare inférences/questions | `verifier` |
| `verifier` | Relit indépendamment source, périmètre, doublons, droits et critères observables | `builder` habilité ou rôle humain |
| `builder` | Applique une action approuvée sur une cible précisément autorisée et relit son résultat | Retour/reçu contrôlé |

Ces noms sont des rôles, pas des capacités de système. Un agent peut porter plusieurs rôles si le projet cible le permet ; la séparation de relecture doit rester explicite pour une écriture significative. Le passage s’effectue par handoff sourcé avec statut, entrées, sorties, limites et action suivante.

## Variantes d’agent

- **Hermès et Codex** : le fonctionnement de référence distribue les jobs planifiés et certaines routes naturelles à un scheduler/agent, d’autres routes naturelles à Codex, et la synchronisation déterministe à un script sans modèle. Des méthodes peuvent être partagées par des agents. La matrice montre la correspondance des capacités, pas une dépendance. Ne pas importer un prompt, skill, profil, modèle ou droit du dépôt de référence.
- **Claude Code** : extension future non implémentée. Un futur projet doit revalider la découverte de consignes, les frontières de fichiers, outils, sous-agents, confirmation avant écriture, qualité du handoff et prise en charge des jobs planifiés. La ressemblance de noms de rôles ne prouve aucune équivalence.
- **Autre agent** : compléter une fiche de capacité avec entrées, sorties, permissions et résultat de la relecture avant de l’ajouter au manifeste.

## Flows à la demande, crons et déterminisme

Une demande à la demande exige une intention explicite, un périmètre unique, les entrées courantes et les droits prévus. Une tâche planifiée exige une fréquence, un fuseau, des préconditions, une sortie et un comportement documenté sans changement ou en cas d’erreur. Un traitement déterministe comme la synchronisation Git n’appelle pas de modèle.

Le manifeste du template illustre les cinq fenêtres du fonctionnement de référence mais garde chaque capacité désactivée et sans écriture. Le scheduler effectif, la notification, la politique de retry, la rétention et la preuve d’exécution restent des décisions propres au projet cible.
