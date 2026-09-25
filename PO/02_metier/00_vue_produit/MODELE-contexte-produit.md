# MODELE — Contexte produit

> Remplacer tous les champs entre crochets. Ce fichier ne doit pas contenir de secret ni de donnée personnelle.

## Identification

- Produit : `[nom du produit]`
- Mission : `[identifiant neutre]`
- Périmètre étudié : `[fonctionnalités, version ou domaine]`
- Date de lecture : `[AAAA-MM-JJ]`
- Statut : `A_CONFIRMER`

## Acteurs et droits

| Acteur ou rôle | Peut voir | Peut créer | Peut modifier | Peut valider ou annuler | Source | Limite |
|---|---|---|---|---|---|---|
| `[rôle]` | `[à qualifier]` | `[à qualifier]` | `[à qualifier]` | `[à qualifier]` | `[référence]` | `[inconnue]` |

## Capacités et parcours

| Capacité | Parcours concernés | Entrées | Sorties observables | Source | Statut |
|---|---|---|---|---|---|
| `[capacité]` | `[écran ou parcours]` | `[donnée]` | `[résultat]` | `[référence]` | `A_CONFIRMER` |

## Dépendances et intégrations

Ne documenter que les dépendances observées ou explicitement déclarées. Indiquer le sens des échanges, les données concernées et ce qui n’a pas été vérifié.

## Inconnues

- `[question déterminante]` — impact : `[ce qui changerait]` — source à consulter : `[référence]`.

## Objectifs et périmètre

| Problème sourcé | Population | Résultat attendu | Inclus | Exclu | Source / inconnue |
|---|---|---|---|---|---|
| `[problème]` | `[rôle]` | `[résultat observable]` | `[capacité]` | `[limite]` | `[référence]` |

## Objets et données métier

| Objet / donnée | Définition | Origine | Valeurs / obligation connues | Cycle de vie et données existantes | Source / limite |
|---|---|---|---|---|---|
| `[objet]` | `[définition]` | `[source]` | `[à qualifier]` | `[création, modification, conservation connues]` | `[référence]` |

## États et transitions

| Objet | État initial | Déclencheur / rôle | Préconditions | État attendu | Transition interdite ou retour arrière | Source / validation |
|---|---|---|---|---|---|---|
| `[objet]` | `[état]` | `[action]` | `[conditions]` | `[état]` | `[à qualifier si inconnu]` | `[référence]` |

Ne pas déduire un changement d’état d’un message de confirmation. Documenter annulation et réouverture seulement si sourcées, sinon garder la question explicite.

## Règles et dépendances entre parcours

| Règle ou dépendance | Parcours amont → aval | Effet observable | Source / décision | Fraîcheur | Validation |
|---|---|---|---|---|---|
| `[règle ou prérequis]` | `[parcours]` | `[impact]` | `[référence]` | `A_CONFIRMER` | `A_QUALIFIER` |

## Qualification

Nature MODELE ; fraîcheur A_CONFIRMER ; validation NON_APPLICABLE ; gate NON_EVALUE. Pour la copie remplie, préciser la date, les sources relues, le rôle validateur, les contrôles et les inconnues déterminantes.
