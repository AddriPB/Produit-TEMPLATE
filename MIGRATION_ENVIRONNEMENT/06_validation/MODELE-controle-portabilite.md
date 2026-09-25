# MODELE — Contrôle de portabilité

- Cible : `[macOS, Windows, CI ou cloud]`
- Date : `[AAAA-MM-JJ]`
- Archive ou copie contrôlée : `[identifiant neutre]`
- Responsable : `[rôle]`

## Contrôles

- [ ] archive documentaire sans `.git/`, cache, session, cookie, token ou dépendance installée ; le Git propre au dépôt de travail est distinct ;
- [ ] pour le template source, aucun chemin absolu, lien réel non autorisé ou métadonnée professionnelle ; pour un clone de mission, seules les références et données classées comme autorisées dans le brief sont présentes ;
- [ ] le clone de mission n'a plus le dépôt du template comme destination Git ; la révision source est enregistrée et tout nouveau remote est autorisé ;
- [ ] encodage UTF-8 et fins de ligne compatibles ;
- [ ] noms avec espaces, accents et casse relus sur la cible ;
- [ ] liens Markdown, wikilinks et Canvas résolus ;
- [ ] tous les dossiers livrés expliquent leur rôle et leurs entrées/sorties ;
- [ ] les exemples restent marqués fictifs ou `SIMULATION — NON EXÉCUTÉ` ;
- [ ] aucune ligne de connaissance du produit cible ne cite Produit Exemple comme preuve ; les remplacements `EXEMPLE-` sont inventoriés ;
- [ ] les attributs et métadonnées du système source sont supprimés ou explicitement exclus ;
- [ ] aucune authentification ou intégration n’est requise pour lire le template ;
- [ ] les prérequis futurs sont séparés des éléments livrés.

## Résultat

- Verdict : `PASS`, `WARN` ou `BLOCK`
- Écarts : `[liste]`
- Corrections : `[liste]`
- Points non vérifiés : `[liste]`

Un contrôle `PASS` de cette fiche ne prouve pas qu’un connecteur, un runner QA ou un service cloud fonctionne.

## Preuves par contrôle

| Contrôle | Date | Méthode / périmètre | Résultat constaté | Preuve relative | Limite / action / rôle |
|---|---|---|---|---|---|
| `[contrôle]` | `[date]` | `[lecture ou outil réellement utilisé]` | `[conforme / écart / non vérifié]` | `[référence]` | `[à compléter]` |

Ne cocher que les contrôles effectivement réalisés. Consigner les tests sur le poste cible séparément de la lecture locale. Une absence de détection de secret n’est pas une garantie exhaustive.
