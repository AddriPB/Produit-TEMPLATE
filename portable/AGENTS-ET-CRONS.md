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

## Agents retenus

- **Hermès** produit les rapports des quatre jobs planifiés à modèle et les phases spécialisées `backlog-auditor → testability-checker → clarification-proposer` dans cet ordre. Ses sorties restent non autoritaires. Les routes générales à la demande peuvent être partagées avec Codex selon la demande, sans exclusivité supposée.
- **Codex** reste permanent. Il assure la relecture indépendante des sorties Hermès lorsqu'elle est demandée, prépare les corrections et ne les applique qu'après autorisation explicite. Un rapport Hermès ne déclenche jamais une correction automatique.
- **Synchronisation Git** est un traitement déterministe sans modèle. Le responsable du dépôt vérifie le reçu ; aucun agent ne reçoit de droit de push par le seul fait du manifeste.

Un remplacement futur d'Hermès exige l'adaptation et la vérification de tous ses contrats de phase, droits, relais et preuves. Il ne crée pas de troisième agent courant et ne remplace pas Codex. La [matrice](flows/MATRICE-COUVERTURE.md) précise producteur, relecteur, droits et relais de chaque capacité.

## Flows à la demande, crons et déterminisme

Une demande à la demande exige une intention explicite, un périmètre unique, les entrées courantes et les droits prévus. Une tâche planifiée exige une fréquence, un fuseau, des préconditions, une sortie et un comportement documenté sans changement ou en cas d’erreur. Un traitement déterministe comme la synchronisation Git n’appelle pas de modèle.

Le manifeste du template illustre les cinq fenêtres du fonctionnement de référence mais garde chaque capacité désactivée et sans écriture. Le scheduler effectif, la notification, la politique de retry, la rétention et la preuve d’exécution restent des décisions propres au projet cible.
