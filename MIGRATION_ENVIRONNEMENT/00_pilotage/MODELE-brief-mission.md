# MODÈLE — Brief d'ouverture d'une mission PO/PM

Copier ce modèle dans le **clone de mission** sous `MIGRATION_ENVIRONNEMENT/00_pilotage/BRIEF-mission.md`. Le compléter avec le demandeur, puis faire confirmer son périmètre par un humain habilité avant toute collecte réelle. Ce modèle n'active aucun agent, outil ou droit.

- Nature : MODELE ; fraîcheur : A_CONFIRMER ; validation : NON_APPLICABLE ; gate : NON_EVALUE.
- Mode du dépôt tant que le brief n'est pas confirmé : `TEMPLATE`.

## Identité et gouvernance

| Champ | Valeur à renseigner |
|---|---|
| Mission et produit | `[identifiant neutre et nom autorisé]` |
| Fonction | `[PO ou Product Manager ; responsabilités effectives]` |
| Périmètre initial et exclusions | `[domaine, version, population, dates ; hors périmètre]` |
| Problème ou objectif demandé | `[formulation du demandeur, non encore validée comme fait produit]` |
| Demandeur et validateur humain | `[rôle ou référence approuvée ; éviter les données personnelles inutiles]` |
| Date de confirmation du brief | `[AAAA-MM-JJ ou EN_ATTENTE]` |
| Référence de l'accord | `[compte rendu ou instruction explicite autorisée]` |
| Révision Git du template cloné | `[SHA source de PREUVE-import.md ; ne pas reprendre le HEAD courant après adaptation]` |
| Dépôt du template retiré des remotes | `[OUI/NON ; contrôle git remote -v]` |
| Dépôt distant de mission | `[AUCUN ou destination autorisée, classification et responsable]` |

## Sources et confidentialité

| Famille de source | Référence disponible | Accès autorisé | Copie locale autorisée | Classification / rétention | Autorité et limite connues |
|---|---|---|---|---|---|
| `[entretien, document, ticket, design, métrique, export, code ou autre]` | `[référence contrôlée]` | `[oui/non/inconnu]` | `[oui/non/inconnu]` | `[règle de mission]` | `[à qualifier]` |

Ne pas placer de secret, cookie, session ou export brut non autorisé dans ce fichier. Une référence peut désigner une source conservée hors dépôt ; indiquer alors qui peut y accéder et jusqu'à quand.

## Outils et droits

| Responsabilité | Fournisseur ou support | Lecture permise | Écriture distante permise | Preuve / limite |
|---|---|---|---|---|
| OUTIL_TICKETING | `[à qualifier ou indisponible]` | `[à qualifier]` | `none` par défaut | `[référence]` |
| OUTIL_DESIGN | `[à qualifier ou indisponible]` | `[à qualifier]` | `none` par défaut | `[référence]` |
| OUTIL_TEST | `[à qualifier ou indisponible]` | `[à qualifier]` | `none` par défaut | `[référence]` |
| OUTIL_CONNAISSANCE | `[à qualifier ou indisponible]` | `[à qualifier]` | `none` par défaut | `[référence]` |
| OUTIL_STOCKAGE | `[à qualifier ou indisponible]` | `[à qualifier]` | `none` par défaut | `[référence]` |

## Conditions de travail

- Livrables initiaux attendus : `[domaines prioritaires et date souhaitée]`.
- Écriture locale de brouillons par Codex : `[autorisée dans le périmètre confirmé / en attente]`.
- Critères de validation des règles, décisions et exigences : `[rôle, preuve et procédure]`.
- Questions bloquantes au démarrage : `[questions à résoudre avant toute conclusion]`.
- Statut du brief : `A_VALIDER` ; après confirmation humaine documentée : `MISSION_AUTORISEE`.

`MISSION_AUTORISEE` permet seulement la collecte et les brouillons locaux décrits ici. Elle ne donne aucun droit de connexion, de publication, de correction distante ni d'activation des flows ou crons.

## Documents courants et reprise

- Preuve d’import : [lien vers PREUVE-import.md, SHA source issu de cette preuve].
- Point de reprise : [lien vers POINT-REPRISE.md après création].
- Registre des actions : [lien relatif vers TRAVAIL_A_FAIRE.md].

| Rôle documentaire | Destination réelle créée | État / prochaine étape |
|---|---|---|
| [source, contexte, connaissance, processus, UX, outils, PM, livraison, transfert ou clôture] | [lien vers copie existante] | [état] |

Utiliser la table du guide DEMARRAGE-CODEX.md pour les destinations. Ne pas remplir les modèles vierges ni pointer vers une copie absente. Avant confirmation, seules la preuve, la reprise et les informations minimales de cadrage volontairement fournies sont autorisées ; aucune collecte métier. Un changement de machine conserve ce brief et son accord, sous réserve de vérifier les droits sur le poste cible. Un nouveau produit ouvre un nouveau dossier et un nouveau brief.
