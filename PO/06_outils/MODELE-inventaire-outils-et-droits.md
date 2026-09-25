# MODÈLE — Outils, droits et ticketing d'une mission

- Mission, périmètre et date : `[brief confirmé]`.
- Nature MODELE ; fraîcheur A_CONFIRMER ; validation NON_APPLICABLE ; gate NON_EVALUE avant remplissage.
- Tout outil absent ou inaccessible est `INDISPONIBLE`, jamais supposé installé ou connecté.

## Paysage des outils

| Responsabilité | Fournisseur ou support réellement observé | Usage dans le processus | Identité / compte autorisé | Lecture / copie | Écriture distante | Format d'entrée / sortie | Source et date | Limite |
|---|---|---|---|---|---|---|---|---|
| `OUTIL_TICKETING` | `[à qualifier]` | `[PROC-...]` | `[rôle, sans secret]` | `[à qualifier]` | `none` | `[à qualifier]` | `[SRC-... ; AAAA-MM-JJ]` | `[limite]` |
| `OUTIL_DESIGN` | `[à qualifier]` | `[PROC-...]` | `[rôle]` | `[à qualifier]` | `none` | `[à qualifier]` | `[SRC-... ; AAAA-MM-JJ]` | `[limite]` |
| `OUTIL_TEST` | `[à qualifier]` | `[PROC-...]` | `[rôle]` | `[à qualifier]` | `none` | `[à qualifier]` | `[SRC-... ; AAAA-MM-JJ]` | `[limite]` |
| `OUTIL_CONNAISSANCE` | `[à qualifier]` | `[PROC-...]` | `[rôle]` | `[à qualifier]` | `none` | `[à qualifier]` | `[SRC-... ; AAAA-MM-JJ]` | `[limite]` |
| `OUTIL_STOCKAGE` | `[à qualifier]` | `[PROC-...]` | `[rôle]` | `[à qualifier]` | `none` | `[à qualifier]` | `[SRC-... ; AAAA-MM-JJ]` | `[limite]` |

## Correspondance ticketing propre à l'instance

| Concept de mission | Type / champ / état / relation constaté | Identifiant technique | Clé affichée si distincte | Cardinalité et sens du lien | Droit de lecture / écriture | Source, version et date | Inconnue ou preuve attendue |
|---|---|---|---|---|---|---|---|
| `[tâche, US, Bug, feature ou autre]` | `[nom exact dans cette instance]` | `[ID stable à vérifier]` | `[clé pouvant changer]` | `[parent, enfant, autre ; à vérifier]` | `[droits]` | `[SRC-... ; version ; AAAA-MM-JJ]` | `[question]` |

Ne pas transposer automatiquement les champs, statuts, relations ou hiérarchies Azure DevOps/Jira. Vérifier l'instance et ses permissions ; distinguer identifiant technique et clé affichée. Une fiche d'[adaptateur](../../tools/migratable/contrats/MODELE-adaptateur.md) est requise avant tout outillage futur. Aucune valeur de secret dans ce document.
