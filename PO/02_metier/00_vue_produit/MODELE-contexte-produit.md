# MODELE — Contexte produit

> Remplacer tous les champs entre crochets. Ce fichier ne doit pas contenir de secret ni de donnée personnelle.

## Identification

- Produit : `[nom du produit]`
- Mission : `[identifiant neutre]`
- Périmètre étudié : `[fonctionnalités, version ou domaine]`
- Date de lecture : `[AAAA-MM-JJ]`
- Statut : `A_CONFIRMER`
- Brief confirmé et index des sources : `[liens dans le clone de mission]`

## Vision, utilisateurs et objectifs

| Point | Formulation constatée ou question | Source et date de lecture | Validation / limite |
|---|---|---|---|
| Vision ou finalité | `[déclaration sourcée, sans la transformer en fait d'usage]` | `[source ; AAAA-MM-JJ]` | `A_QUALIFIER` |
| Utilisateur ou segment | `[rôle, besoin et contexte observés]` | `[source ; AAAA-MM-JJ]` | `A_QUALIFIER` |
| Objectif produit | `[résultat recherché, horizon si sourcé]` | `[source ; AAAA-MM-JJ]` | `A_QUALIFIER` |
| Indicateur associé | `[définition et source de mesure, ou INCONNU]` | `[source ; AAAA-MM-JJ]` | `A_QUALIFIER` |

Pour un rôle PM, approfondir objectifs, hypothèses et indicateurs dans le [modèle de pilotage produit](../../../PM/MODELE-pilotage-produit.md). Aucune cible chiffrée n'est inventée.

## Acteurs et droits

| Acteur ou rôle | Peut voir | Peut créer | Peut modifier | Peut valider ou annuler | Source / date de lecture | Limite |
|---|---|---|---|---|---|---|
| `[rôle]` | `[à qualifier]` | `[à qualifier]` | `[à qualifier]` | `[à qualifier]` | `[SRC-... ; AAAA-MM-JJ]` | `[inconnue]` |

## Capacités et parcours

| Capacité | Parcours concernés | Entrées | Sorties observables | Source / date de lecture | Statut |
|---|---|---|---|---|---|
| `[capacité]` | `[écran ou parcours]` | `[donnée]` | `[résultat]` | `[SRC-... ; AAAA-MM-JJ]` | `A_CONFIRMER` |

## Dépendances et intégrations

Ne documenter que les dépendances observées ou explicitement déclarées. Indiquer le sens des échanges, les données concernées et ce qui n’a pas été vérifié.

| Dépendance | Sens et données échangées | Produit ou rôle responsable | Source / date de lecture | Limite |
|---|---|---|---|---|
| `[système ou équipe]` | `[à qualifier]` | `[rôle]` | `[SRC-... ; AAAA-MM-JJ]` | `[non vérifié]` |

## Inconnues

- `[question déterminante]` — impact : `[ce qui changerait]` — source à consulter : `[référence]`.

## Objectifs et périmètre

| Problème sourcé | Population | Résultat attendu | Inclus | Exclu | Source / date / inconnue |
|---|---|---|---|---|---|
| `[problème]` | `[rôle]` | `[résultat observable]` | `[capacité]` | `[limite]` | `[SRC-... ; AAAA-MM-JJ ; question]` |

## Objets et données métier

| Objet / donnée | Définition | Origine | Valeurs / obligation connues | Cycle de vie et données existantes | Source / date / limite |
|---|---|---|---|---|---|
| `[objet]` | `[définition]` | `[origine]` | `[à qualifier]` | `[création, modification, conservation connues]` | `[SRC-... ; AAAA-MM-JJ ; limite]` |

## États et transitions

| Objet | État initial | Déclencheur / rôle | Préconditions | État attendu | Transition interdite ou retour arrière | Source / date / validation |
|---|---|---|---|---|---|---|
| `[objet]` | `[état]` | `[action]` | `[conditions]` | `[état]` | `[à qualifier si inconnu]` | `[SRC-... ; AAAA-MM-JJ ; A_QUALIFIER]` |

Ne pas déduire un changement d’état d’un message de confirmation. Documenter annulation et réouverture seulement si sourcées, sinon garder la question explicite.

## Règles et dépendances entre parcours

| Règle ou dépendance | Parcours amont → aval | Effet observable | Source / décision / date de lecture | Fraîcheur | Validation |
|---|---|---|---|---|---|
| `[règle ou prérequis]` | `[parcours]` | `[impact]` | `[SRC-... ou décision ; AAAA-MM-JJ]` | `A_CONFIRMER` | `A_QUALIFIER` |

## Qualification

Nature MODELE ; fraîcheur A_CONFIRMER ; validation NON_APPLICABLE ; gate NON_EVALUE. Pour la copie remplie, préciser la date, les sources relues, le rôle validateur, les contrôles et les inconnues déterminantes.

La carte des [processus](../02_processus/MODELE-carte-processus.md) et celle des [parcours UX/UI](../../04_ux_ui/MODELE-carte-parcours-interfaces.md) complètent ce contexte. Chaque fait retenu doit être relié à une source et à sa date de lecture ; un champ non sourcé reste une question.
