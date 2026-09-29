# Préparer le .gitignore d'une future mission

Le template documentaire est livré comme dépôt Git complet. Son `.gitignore` ne masque aucun fichier. Le dépôt source ne doit contenir ni secrets, sessions, données professionnelles ni dépendances installées. Dans un clone de mission, les données professionnelles explicitement autorisées par le brief suivent la politique de classification et de rétention du projet ; les secrets et sessions restent hors Git.

Dans le futur produit, choisir les exclusions à partir des outils réellement installés. Les exemples suivants sont des pistes documentaires, pas des règles actives à copier sans examen :

```gitignore
**/auth/
**/sessions/
**/cookies/
**/tokens/
**/.env
**/node_modules/
**/cache/
**/logs/
**/traces/
*.local
```

Ne pas exclure globalement un dossier d'agent qui contient aussi des instructions ou configurations partageables : séparer ces documents de son état local. Vérifier également les exclusions globales Git et `.git/info/exclude`.

Avant publication, inventorier les fichiers suivis, non suivis et ignorés, puis contrôler le contenu réellement indexé. Une règle d'exclusion n'enlève pas un fichier déjà suivi de l'historique. Ne pas publier un secret pour obtenir artificiellement zéro fichier non suivi.

La copie principale du template est le clone Git complet. Une archive sans `.git/` reste un export documentaire optionnel ; elle ne remplace pas l'historique et le suivi de travail du dépôt.

## Contrôle au démarrage et avant transfert

Après inventaire du poste de mission, configurer ses exclusions avant toute indexation. Le template ne crée aucun runtime et ne présume aucun outil installé. Distinguer les instructions partageables de l’état local ; contrôler explicitement les fichiers suivis, non suivis et ignorés. Ni .gitignore ni son ajout ultérieur ne retirent un secret déjà suivi. Aucun nettoyage automatique de l’historique.

Pour transférer une mission sans remote, suivre [TRANSFERT-MISSION.md](00_pilotage/TRANSFERT-MISSION.md) : historique contrôlé, fichiers courants explicitement sélectionnés et empreintes. Les fichiers ignorés utiles doivent être qualifiés individuellement ; ne pas les oublier ni les copier globalement.
