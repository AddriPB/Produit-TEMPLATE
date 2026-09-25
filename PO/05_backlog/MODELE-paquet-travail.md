# MODELE — Paquet de travail

- Identifiant : `[PKG-001]`
- Objectif : `[résultat attendu]`
- Statut : `A_QUALIFIER` / `PROPOSE` / `BLOCKED` / `READY`
- Sources relues : `[liens relatifs ou identifiants]`
- Exigences concernées : `[références]`
- Dépendances : `[pré-requis]`
- Destination prévue : `PO/`, `QA/`, `outputs/` ou archive
- Conditions d’entrée : `[éléments nécessaires]`
- Conditions de sortie : `[contrôles et validation]`
- Limites et questions : `[éléments non vérifiés]`
- Rôle validateur : `[rôle, pas de nom personnel]`

## Qualification documentaire

- Nature cible : ANALYSE ; fraîcheur : A_CONFIRMER ; validation : PROPOSEE ; gate : NON_EVALUE.
- Le statut de travail ci-dessus ne vaut ni gate, ni validation, ni autorisation d’écriture.
- Date de lecture / version des sources : `[à renseigner]`

## Faits, proposition et arbitrages

| Point | Fait sourcé | Proposition distincte | Arbitrage ouvert / rôle | Conséquence si non résolu |
|---|---|---|---|---|
| `[point]` | `[référence]` | `[option]` | `[question]` | `[blocage ou limite]` |

## Analyse d’impact

| Élément | Existant sourcé | Changement envisagé | Dépendances / régression | Cible et contrôle attendu |
|---|---|---|---|---|
| Parcours | `[référence]` | `[écart]` | `[parcours amont / aval]` | `[lien]` |
| Rôles et droits | `[référence]` | `[écart]` | `[populations]` | `[lien]` |
| Données et états | `[référence]` | `[écart]` | `[données existantes, transitions]` | `[lien]` |
| Exigences et décisions | `[référence / version]` | `[écart]` | `[contradiction éventuelle]` | `[lien]` |
| Scénarios et résultats | `[référence / version]` | `[couverture à revoir]` | `[résultat historique non réutilisable sans examen]` | `[lien]` |

Indiquer « non concerné » avec justification ou « inconnu » ; ne pas remplir par une règle supposée. Une exigence modifiée appelle une revue des scénarios liés. Conserver les résultats précédents avec leur version : ils ne prouvent pas la conformité à la nouvelle exigence.

## Sortie contrôlée

Consigner le gate, sa date, les écarts, les cibles effectivement actualisées et les points restant à arbitrer. BLOCK empêche la conclusion dépendante ; une action documentaire indépendante peut être poursuivie sans lever ce blocage.
