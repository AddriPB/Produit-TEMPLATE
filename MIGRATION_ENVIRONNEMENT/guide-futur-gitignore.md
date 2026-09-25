# Préparer le .gitignore d'une future mission

Le template documentaire est livré comme dépôt Git complet. Son `.gitignore` ne masque aucun fichier. Le suivi complet ne permet pas d'y déposer des secrets, sessions, données professionnelles ou dépendances installées.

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
