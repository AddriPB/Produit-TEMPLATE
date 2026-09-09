# Template documentaire PO/QA portable

Ce dossier est un template réutilisable, autonome et sans données métier ou client. Il montre comment relier un besoin, une exigence, une décision, une analyse UX, un scénario de recette, un résultat et une anomalie. Il est conçu pour être repris sur un autre laptop, sous macOS ou Windows, puis adapté à un autre produit et à un autre ensemble d’outils.

Tous les contenus fonctionnels présents ici sont fictifs. Le fil conducteur est la réservation d’un équipement de démonstration dans un produit imaginaire nommé « Produit Exemple ». Les identifiants commencent par EXEMPLE-. Les rapports de recette portent la mention SIMULATION — NON EXÉCUTÉ. L’exemple applique une règle locale autorisant une période de plusieurs jours ; cette règle ne vaut que pour l’exemple.

## Démarrage

1. Lire CONVENTIONS.md, RELATIONS.md et AGENTS.md.
2. Parcourir ARBORESCENCE.md pour comprendre le rôle de chaque zone.
3. Utiliser les modèles sous PO/00_methodes/modeles/ et QA/07_modeles/.
4. Lire PORTABILITE.md et MIGRATION_ENVIRONNEMENT/ avant de choisir les outils du nouveau produit.
5. Alimenter d’abord le contexte produit avec les modèles de PO/02_metier/.
6. Définir les adaptateurs et contrats documentaires sous tools/migratable/ avant tout outillage.
7. Remplacer progressivement les exemples selon PERSONNALISATION.md.
8. Relancer les contrôles décrits dans CONTROLE_FINAL.md.

## Navigation par besoin

| Besoin | Point d’entrée |
|---|---|
| Comprendre le produit | PO/02_metier/ puis Coffre Produit Exemple/ |
| Qualifier une source | PO/01_sources/ |
| Écrire ou analyser une exigence | PO/03_exigences/ |
| Relire une interface | PO/04_ux_ui/ |
| Préparer un changement | PO/05_backlog/ |
| Préparer la recette | QA/00_protocoles/ à QA/03_scenarios/ |
| Lire un résultat ou une anomalie | QA/04_executions/ et QA/05_bugs/ |
| Comprendre les sorties d’agents | HERMES_OUTPUTS/ |
| Préparer une migration | MIGRATION_ENVIRONNEMENT/ |
| Comprendre le toolkit générique | tools/migratable/ et portable/flows/ |
| Préparer un poste ou un hébergement | PORTABILITE.md |
| Contrôler une migration | MIGRATION_ENVIRONNEMENT/06_validation/ |

## Statut du template

Les exemples sont pédagogiques, volontairement incomplets sur le métier et non connectés à un service. Aucun ticket, lien de design, image, résultat QA ou fichier du projet de référence n’a été copié. Les zones d’outillage décrivent où placer une future implémentation ; elles ne contiennent aucun programme, aucune dépendance installée et aucune authentification.

## Dépôt cible

Le dépôt cible sera choisi pendant la migration. Aucun fournisseur, dépôt ou URL réelle n’est imposé par ce template. Une URL de dépôt ne doit être ajoutée qu’après validation du projet réel et de ses règles d’accès.

## Garanties de confidentialité

Le dossier ne contient pas d’historique Git, de secret, de session, de cookie, de chemin absolu, de donnée personnelle ou de lien réel. Les domaines .invalid sont réservés aux exemples non fonctionnels. Les zones de runtime (.codex/, caches, sessions et traces) sont décrites mais exclues de la livraison.

Pour la correspondance complète entre la structure observée et cette cible, consulter ARBORESCENCE.md.
