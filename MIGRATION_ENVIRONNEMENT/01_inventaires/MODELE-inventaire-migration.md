# MODELE — Inventaire de migration

- Identifiant, date, rôle pilote : `[à renseigner]`
- Cible : `[poste / produit / outils ; plusieurs axes possibles]`
- Nature MODELE ; fraîcheur A_CONFIRMER ; validation NON_APPLICABLE ; gate NON_EVALUE.

| Élément / rôle | Référence relative | Poste | Produit | Outils | Décision | Motif / dépendance | Destination | Contrôle / rôle / état |
|---|---|---|---|---|---|---|---|---|
| Conventions documentaires | `[lien]` | `[impact]` | `[impact]` | `[impact]` | CONSERVER | `[compatibilité à relire]` | `[cible]` | `[preuve attendue]` |
| Contexte et règles métier | `[lien]` | `[impact]` | `[impact]` | `[impact]` | RECREER | Nouvelles sources à qualifier | `[cible]` | `[rôle]` |
| Contrat OUTIL_TICKETING | `[lien]` | `[impact]` | `[impact]` | `[impact]` | ADAPTER | Champs et droits non équivalents par défaut | `[cible]` | `[rôle]` |
| Sessions et historique source | Non collectés | Exclusion | Exclusion | Exclusion | EXCLURE | Hors archive documentaire | Aucune | Vérifier l’archive |

Ces lignes illustrent des décisions à confirmer, pas un inventaire du poste. CONSERVER = réutiliser après contrôle ; ADAPTER = modifier avec correspondance documentée ; RECREER = repartir des sources cibles ; EXCLURE = ne pas transférer. Aucun secret, nom de personne ou chemin machine n’est inventorié ici.

Pour chaque outil retenu, référencer sa [fiche d’adaptateur](../../tools/migratable/contrats/MODELE-adaptateur.md) : responsabilité, formats, champs, statuts, droits et limites à vérifier ; `write_scope: none`. Choisir un fournisseur ne prouve ni son installation ni son accès.
