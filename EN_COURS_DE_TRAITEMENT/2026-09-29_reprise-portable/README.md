# Reprise portable — 2026-09-29

## Travail livré localement

Parcours central REPRISE.md : entretien du template, nouvelle mission, reprise interrompue, changement de machine. Instructions agent et registre étendus au mode mission. Ajout des modèles de preuve d’import, point de reprise, reçu de transfert et clôture ; table des copies de modèles, questions progressives et prévention des doublons. Transfert avec remote autorisé ou bundle et inventaire des fichiers courants. Normalisation textuelle documentée dans .gitattributes, sans modification d’images.

Les modifications locales préexistantes ont été intégrées ; aucun reset, commit ou push n’a été réalisé. Le remote du template source est conservé. Les preuves et modèles ajoutés ne constituent pas une initialisation client de ce dépôt.

## Vérifications

Tests Git fictifs sur macOS : import propre et égalité des SHA, détection état modifié / divergence / remote supplémentaire / source locale inaccessible, déconnexion sans upstream, présence du brief non suivi, bundle et restauration de fichiers modifiés et non suivis, égalité des empreintes et état Git. Résultats PASS dans ce périmètre.

Liens Markdown : aucun fichier cible manquant lors du contrôle global. Destinations Canvas vérifiées. Manifeste : enabled false et write_scope none conservés. Contrôle des différences Git effectué après rédaction.

Les scénarios figurent dans MIGRATION_ENVIRONNEMENT/06_validation/scenario-reprise-mission.md. Les interruptions et le changement de produit ont été relus comme procédures ; aucun test autonome de dialogue agent n’est revendiqué. Les ancres Markdown et le rendu visuel des applications ne sont pas validés par le contrôle de chemins.

## Limites et reprise

Windows / PowerShell réel, ouverture de Codex ou Obsidian sur la cible et accès GitHub non exécutés. Les nouveaux fichiers et modifications restent locaux ; un clone GitHub ne les recevra qu’après publication explicite. Aucun programme de démarrage livré, aucune activation d’intégration.

Prochaine étape : relire la livraison locale puis, sur demande de publication, contrôler le contenu à versionner avant commit/push. Le contrôle Windows reste dans TRAVAIL_A_FAIRE.md.
