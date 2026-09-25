# Cas fictifs pour les flows de Produit Exemple

Toutes les entrées, propositions et sorties ci-dessous sont fictives. Statut commun : `SIMULATION — NON EXÉCUTÉ`. Elles illustrent la décision attendue ; aucun ticket, service ou agent réel n’a été consulté.

## Liaison unique et ambiguïté

**Entrée.** `EXEMPLE-US-002` (« consulter le catalogue ») est sans feature. Le registre fictif contient une seule feature pertinente, `EXEMPLE-FEATURE-002` (« consulter le catalogue »).

**Traitement attendu.** Comparer besoin, description, relations et types disponibles. Le match n’est considéré unique que si une règle d’instance déjà validée le permet. Ne pas se fier seulement aux titres. En cas de cette procédure purement pédagogique, utiliser la relation fictive déclarée plus bas comme résultat attendu, sans prétendre qu’un vrai outil a confirmé l’écriture.

**Sortie simulée.** Candidat unique proposé : `EXEMPLE-US-002` → `EXEMPLE-FEATURE-002`. Handoff à vérifier avant toute liaison réelle.

**Limite.** Le template ne définit pas de règle universelle d’auto-rattachement. Une deuxième feature candidate ou un droit inconnu bloque toute écriture.

### Ambiguïté

**Entrée.** Un ticket fictif « états des équipements » pourrait appartenir à la consultation du catalogue ou à la demande de réservation.

**Traitement attendu.** Constater que les deux features couvrent une partie du sujet ; rechercher le comportement réellement demandé. Ne pas choisir le parent au titre.

**Sortie simulée.** `BLOCK`, question ouverte sur l’exigence visée ; aucune relation créée.

**Limite.** Il s’agit d’un cas pédagogique, pas d’une ambiguïté relevée dans un backlog réel.

## Note à qualifier

**Entrée.** « Je ne vois pas si le projecteur est disponible avant de saisir le motif. » Rôle fictif, sans date ni observation directe jointe.

**Traitement attendu.** Conserver le propos comme besoin exprimé, pas comme preuve que l’interface omet l’état. Comparer l’exigence actuelle et demander une observation si l’écart change la décision.

**Sortie simulée.** Note `A_QUALIFIER`; aucune exigence créée.

**Limite.** Le visuel fictif ne permet pas d’affirmer ce qu’un utilisateur réel comprend.

## Référence de design

**Entrée.** Un nœud désigné « Catalogue » ou un export fictif daté représente les trois équipements.

**Traitement attendu.** Relier l’objet à l’US seulement si le nœud est accessible, que son identité et sa version sont claires et que la cible est non ambiguë. Noter date, portée et version.

**Sortie simulée.** Référence candidate UX pour EXEMPLE-US-002. Une version consultée dans un outil et une image exportée datée sont des preuves différentes ; la seconde ne prouve pas l’état courant.

**Limite.** Aucun fournisseur, URL ni design live n’est fourni.

## Source contradictoire

**Entrée.** Décision fictive `EXEMPLE-DECISION-001` : fin égale ou postérieure au début ; un ancien brouillon pré-décision questionne l’acceptation d’une période multi-jour.

**Traitement attendu.** Vérifier que le brouillon est un instantané historique, pas une décision concurrente. Consulter la décision dans son périmètre et garder sa source liée.

**Sortie simulée.** La décision est retenue pour l’exemple courant ; le brouillon reste historique. Si deux décisions validées applicables se contredisent, `BLOCK` avec arbitrage requis.

**Limite.** La récence seule ne tranche pas une contradiction.

## Dette de connaissance

**Ouverture simulée.** Une réponse manquante sur la disponibilité calculée est enregistrée comme dette ouverte si un registre fictif cible le prévoit. Elle reste une inconnue et ne crée aucune règle.

**Résolution simulée.** Une future décision fictive pourrait définir une règle, avec nouvelle version, lien vers la source, mise à jour des exigences/scénarios concernés et reçu reliant ancien et nouveau. Vérifier le registre avant de réutiliser ou résoudre un identifiant ; ne pas créer de doublon.

**Limite.** Aucun registre ni automatisme n’est fourni. Les exemples n’introduisent pas une politique de disponibilité au produit.

## Évolution d’une décision

**Entrée.** Une hypothétique décision `EXEMPLE-DECISION-003` modifie un jour la règle de période après arbitrage fictif.

**Traitement attendu.** Maintenir la décision antérieure avec portée remplacée, relier le successeur à son prédécesseur, propager le point arbitré aux US, au contexte, au jeu de données et aux scénarios. Revoir les résultats attachés à l’ancienne version.

**Sortie simulée.** Nouveau reçu `EXEMPLE-RECU-002` après relecture de toutes les références impactées. Tant que l’arbitrage fictif n’existe pas, aucun des identifiants futurs n’est créé dans le registre courant.

**Limite.** Cet exemple décrit le parcours de traçabilité sans inventer de nouvelle règle de dates.

## Absence de changement

**Entrée.** Une revue de cohérence ne trouve ni delta de source, ni exigence modifiée, ni doublon à traiter.

**Traitement attendu.** Indiquer la période et les fichiers réellement relus ; si aucune activité n’est identifiable, signaler cette limite au lieu de lancer un audit global implicite.

**Sortie simulée.** « Aucun écart significatif démontré aujourd’hui », sans modifier le registre, les tickets ou les fichiers métier.

**Limite.** Dans le template, aucune tâche planifiée ne produit ce rapport.
