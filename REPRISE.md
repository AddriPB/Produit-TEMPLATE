# Démarrer et reprendre avec Codex

AGENTS.md reste l’autorité des instructions. Un dossier correspond à un produit. Ouvrir le dossier dans Codex et lui donner ce message :

> Lis AGENTS.md puis REPRISE.md. Inspecte le brief, la preuve d’import, les remotes, les modifications locales et le point de reprise. Identifie le parcours applicable sans te fier au nom du dossier. Préserve le travail existant, reprends à la dernière étape prouvée et pose au maximum trois questions utiles à la prochaine tâche. Ne crée aucun second clone d’initialisation ni remote. Attends la confirmation du brief avant la collecte métier, puis alimente les copies de modèles aux destinations du brief avec des éléments durables, sourcés et datés.

## Choisir le parcours

| Situation observée et intention | Parcours |
|---|---|
| Entretien explicite du template, aucune mission | Conserver origin ; contenu fictif uniquement. |
| Nouveau client ou nouveau produit | Un import dans un dossier neutre disponible, puis contrôles et déconnexion ci-dessous. Ne pas copier une ancienne mission. |
| Brief en attente ou mission déjà autorisée | Reprendre les étapes prouvées ; conserver les modifications expliquées et les fichiers existants. |
| Même mission sur une nouvelle machine | Appliquer le [transfert](MIGRATION_ENVIRONNEMENT/00_pilotage/TRANSFERT-MISSION.md), sans recréer le brief ni comparer la mission au template distant. |

Si intention et preuves divergent, demander seulement l’éclaircissement déterminant. Le maintien du mode template n’autorise pas à remplacer une mission existante par des exemples.

## Premier import : contrôles avant toute donnée client

Prérequis : Git et accès au template. Choisir un dossier inexistant, neutre, par exemple Mission-ID-001. Ne jamais remplacer un dossier existant.

macOS / POSIX :

```sh
git clone https://github.com/AddriPB/Produit-TEMPLATE.git Mission-ID-001
cd Mission-ID-001
```

Windows / PowerShell :

```powershell
git clone https://github.com/AddriPB/Produit-TEMPLATE.git Mission-ID-001
Set-Location Mission-ID-001
```

Commandes Git identiques dans les deux shells, à exécuter une par une en contrôlant leur réussite :

```text
git status --porcelain=v1 --untracked-files=all
git rev-parse HEAD
git remote -v
git remote get-url origin
git ls-remote --exit-code origin refs/heads/main
git for-each-ref --format="%(refname:short) %(upstream)" refs/heads
```

L’état doit être vide, origin doit être le seul remote et toutes ses destinations de lecture/écriture doivent être celles du template attendu. Comparer le SHA local au SHA distant. Un échec réseau, une différence, un fichier local inattendu ou une destination inattendue bloque l’initialisation. Ne pas effacer ou mettre à jour automatiquement pour forcer l’égalité.

Conserver les résultats non sensibles du contrôle dans l’échange courant, puis :

```text
git remote remove origin
git remote -v
git for-each-ref --format="%(refname:short) %(upstream)" refs/heads
git status --porcelain=v1 --untracked-files=all
```

Aucun remote ni upstream sur aucune branche ne doit subsister, et l’état reste propre. Ne pas ajouter de remote ni pousser. Créer ensuite PREUVE-import.md depuis le [modèle](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-preuve-import.md), dans le même dossier de pilotage, avec les résultats observés. Garder la branche importée.

## Initialisation interrompue ou mission en cours

| Dernière étape prouvée | Suite |
|---|---|
| Avant retrait d’origin | Refaire les contrôles du premier import avant retrait. |
| Origin retiré, preuve pas encore écrite | Utiliser les résultats contemporains disponibles pour écrire la preuve ; sans eux, indiquer les inconnues et bloquer le cadrage client jusqu’à vérification de provenance. L’absence de remote seule ne prouve pas le contrôle distant. |
| Preuve complète, brief absent | Créer le brief une seule fois. |
| Brief en attente | Relire les réponses déjà présentes ; demander uniquement les éléments manquants et sa confirmation. |
| Brief confirmé | Relire les destinations, le registre et POINT-REPRISE.md ; reprendre le travail autorisé. |

Une modification locale attendue n’est pas un motif de remise à zéro. Une modification inexpliquée est examinée sans écrasement ; bloquer seulement l’opération concernée. Ne jamais reconstituer le SHA source à partir du HEAD courant d’une mission déjà modifiée.

Après déconnexion, écrire seulement le cadrage minimal volontairement fourni dans le brief en attente. Attendre sa confirmation humaine avant toute collecte métier ou brouillon produit. Suivre le [guide des livrables](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md).

## Entretien du template

Pour travailler sur le template sur un autre poste, cloner dans un dossier disponible, vérifier état, origine et révision puis conserver origin. Les instructions client ne s’appliquent pas au dépôt source. Lire le registre des actions et les journaux utiles ; les constats d’un autre poste restent historiques.

## Reprise sans conversation et clôture

Le transfert Git ne transporte pas la conversation Codex. Le brief, la preuve et POINT-REPRISE.md doivent suffire à retrouver les documents, inconnues et prochaine action. Ne jamais copier les sessions de l’agent.

À la fin d’une mission, remplir une copie du [modèle de clôture](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-cloture-mission.md). Conserver les informations selon les règles approuvées ; aucune suppression ou réutilisation interclient n’est implicite.

## Repères du template à préserver

- Produit fictif : consultation du catalogue et demande de réservation d'équipements ; pas de stock, facturation, notifications, persistance ou calcul de disponibilité.
- Agents retenus : Hermès et Codex uniquement. Codex reste permanent ; un remplacement futur d'Hermès requiert l'adaptation et la vérification des contrats. Aucun rapport Hermès ne déclenche une correction automatique.
- Les flows et crons restent documentaires, inactifs et sans écriture. Aucun runtime, installation, activation ou export n'est livré.
- Tous les contenus livrables du template sont suivis par Git ; les recommandations de futur ignore sont documentaires dans MIGRATION_ENVIRONNEMENT/guide-futur-gitignore.md.

## Constats d'audit disponibles sans le dépôt de référence

Ces constats proviennent de l'audit local précédent ; ils ne constituent pas une nouvelle lecture du produit réel sur cet appareil.

- La référence distinguait tâche → US ou Bug et US/Bug → fonctionnalité. Le template a confondu ces niveaux en décrivant tâche → Feature : utiliser un parent admissible configurable et une tâche fictive concrète.
- Les chemins structurés des handoffs mélangent plusieurs bases ; retenir la racine du dépôt, ajouter rôle relecteur, prochaine action et traçabilité de phase. Les liens Markdown restent relatifs au fichier qui les contient.
- La dette résolue et la décision remplacée sont surtout hypothétiques ; les illustrer avec historique et reçu, sans changer les règles courantes du produit fictif.
- Le rapport QA ne fixe pas les versions des exigences/scénarios ; lier un résultat à la version lue et conserver les anciens résultats comme historiques après évolution.
- Des fragments de liens vers EXEMPLES-flows.md ne correspondent pas aux titres accentués ; vérifier ancres et chemins.
- Le contexte ne décrit que Disponible malgré la présence d'Indisponible dans le catalogue. Le coffre reste centré sur la réservation.
- Le bug de date de fin absente doit référencer le scénario 003 qui couvre ce cas. Vérifier aussi les compteurs/champs du handoff toolkit et les identifiants abrégés EX-US.
- Prévoir trois reprises renseignées : poste seul, autre produit/outils, mission hors ligne. Distinguer identité technique et clé affichée des tickets ; ne pas présumer une clé Jira immuable.
- Le template est conçu pour la portabilité ; Windows et les intégrations n'ont pas été validés. Les contrôles historiques ne dispensent pas d'une vérification du clone cible.

Si une correction exige une information absente, noter précisément l'inconnue au lieu d'inventer le comportement de référence. Les futures corrections doivent rester génériques et fictives.

## État de transfert

La copie de ce Mac et GitHub étaient identiques et propres à la révision `93e2ad6902f674a173b22e48503c1d17670907a6` avant les corrections. Le contrôle final daté et le suivi indiquent ce qui a ensuite été vérifié et livré. Pour l’entretien du template uniquement, comparer `HEAD`, `origin/main` et l’état local : ce document seul ne prouve pas la publication d'une révision ultérieure, la reprise de la conversation Codex ni la validation Windows.
