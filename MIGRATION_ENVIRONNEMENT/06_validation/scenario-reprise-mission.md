# Scénario de reprise d'une mission fictive

Ce scénario permet de contrôler le nouveau parcours sur un **clone jetable** du template, sans source professionnelle ni activation d'outil. La revue peut être répétée sur macOS et sur Windows ; chaque poste consigne séparément ses résultats réellement observés.

## Préparer

1. Cloner le dépôt dans un dossier de test, comparer `HEAD` au `main` distant et vérifier l'état Git.
2. Retirer `origin` du clone et confirmer que `git remote -v` est vide.
3. Copier le modèle de brief, noter la révision source et y déclarer uniquement Produit Exemple comme mission **fictive**. Faire confirmer par le testeur humain que la simulation peut écrire localement dans le clone de test.
4. Garder tous les services `write_scope: none` et tous les jobs désactivés.

## Rejouer la chaîne

| Étape | Source ou modèle | Sortie attendue dans le clone |
|---|---|---|
| Source | [Retour fictif](../../PO/01_sources/retours_metier/EXEMPLE-retour-reservation.md) et [visuel fictif](../../PO/01_sources/captures_fournies/exemple-interface.jpg) | Deux entrées datées dans l'index de mission, avec portée et limites distinctes. |
| Connaissance | [Registre](../../PO/02_metier/01_connaissance/MODELE-registre-connaissance.md) | Souhait utilisateur séparé d'une règle établie ; aucune disponibilité calculée. |
| UX et processus | [Carte UX/UI](../../PO/04_ux_ui/MODELE-carte-parcours-interfaces.md) et [processus](../../PO/02_metier/02_processus/MODELE-carte-processus.md) | Éléments visibles décrits ; ordre des opérations et droits inconnus signalés. |
| Question ou décision | [Première livraison](../00_pilotage/MODELE-livraison-initiale.md) | Question priorisée : que signifie « disponible » dans le produit cible ? `BLOCK` pour toute règle non sourcée. |
| Exigence | [Modèle US](../../PO/00_methodes/modeles/MODELE-user-story.md) | Au plus une exigence `PROPOSEE`, liée aux sources et à la question ; aucune validation ni résultat exécuté. |

## Contrôler et conclure

- Vérifier les références locales, dates de lecture, identifiants, statuts et limites dans chaque sortie.
- Vérifier qu'aucun `EXEMPLE-` n'est présenté comme preuve d'un **autre** produit et que la table de remplacement est renseignée si des exemples sont retirés.
- Vérifier l'absence de destination Git vers le template, de secret, de session et de nouvelle activation du manifeste.
- Consigner l'OS, la date, la révision source, les commandes ou actions réellement faites, le résultat et les points non vérifiés dans la fiche de portabilité ou le contrôle final.

Une revue documentaire sur macOS ne valide ni PowerShell, ni l'ouverture dans Codex/Obsidian sous Windows, ni un outil distant. Ne pas transformer le souhait fictif ou le visuel en règle produit validée.
