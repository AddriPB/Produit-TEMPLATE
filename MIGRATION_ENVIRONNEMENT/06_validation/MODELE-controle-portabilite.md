# MODELE — Contrôle de portabilité

- Cible : `[macOS, Windows, CI ou cloud]`
- Date : `[AAAA-MM-JJ]`
- Archive ou copie contrôlée : `[identifiant neutre]`
- Responsable : `[rôle]`

## Contrôles

- [ ] aucun historique Git, cache, session, cookie, token ou dépendance installée ;
- [ ] aucun chemin absolu, lien réel ou métadonnée professionnelle ;
- [ ] encodage UTF-8 et fins de ligne compatibles ;
- [ ] noms avec espaces, accents et casse relus sur la cible ;
- [ ] liens Markdown, wikilinks et Canvas résolus ;
- [ ] tous les dossiers livrés expliquent leur rôle et leurs entrées/sorties ;
- [ ] les exemples restent marqués fictifs ou `SIMULATION — NON EXÉCUTÉ` ;
- [ ] les attributs et métadonnées du système source sont supprimés ou explicitement exclus ;
- [ ] aucune authentification ou intégration n’est requise pour lire le template ;
- [ ] les prérequis futurs sont séparés des éléments livrés.

## Résultat

- Verdict : `PASS`, `WARN` ou `BLOCK`
- Écarts : `[liste]`
- Corrections : `[liste]`
- Points non vérifiés : `[liste]`

Un contrôle `PASS` de cette fiche ne prouve pas qu’un connecteur, un runner QA ou un service cloud fonctionne.
