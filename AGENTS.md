# Consignes génériques du template

## Périmètre

Ce dépôt doit représenter un produit fictif cohérent et exploitable comme template : connaissance produit, exigences, recette et exemples reliés, ainsi que documentation réutilisable des flows d’agents et des crons d’un fonctionnement produit réel. Une arborescence de consignes et de modèles vierges ne suffit pas à cet objectif. Il ne contient pas le code applicatif et ne se connecte à aucun service.

### Fidélité au fonctionnement de référence

- Lors d’un audit comparatif, le dépôt produit réel reste strictement en lecture seule. Toute écriture autorisée se limite au template ; une autorisation sur le template ne s’étend jamais au dépôt de référence.
- Distinguer systématiquement l’objectif du template de sa couverture effectivement livrée. Signaler les flows, crons et exemples manquants sans les présenter comme disponibles.
- Représenter les capacités observées par des procédures génériques : finalité, déclencheur, périmètre, entrées, étapes, rôles producteurs et relecteurs, relais, sorties, contrôles, droits et limites. Conserver la distinction entre flow à la demande, tâche planifiée et traitement déterministe.
- Maintenir la [matrice de couverture](portable/flows/MATRICE-COUVERTURE.md), le [modèle agents/crons](portable/AGENTS-ET-CRONS.md) et le manifeste ensemble. Chaque capacité documentée doit montrer sa procédure, son exemple ou l’absence motivée d’exemple, son adaptation et sa limite.
- Pour un cron, documenter aussi le calendrier ou la fréquence, le fuseau, les préconditions, le comportement sans changement, les erreurs et la vérification après traitement. Les paramètres propres à la mission sont adaptables. Une déclaration documentaire ne prouve ni installation ni exécution et n’autorise aucune activation.
- Décrire les rôles indépendamment de l’agent. Les seuls agents retenus sont Hermès et Codex. Codex demeure permanent ; tout remplacement futur d'Hermès exige adaptation et vérification de ses contrats, droits, relais et preuves. Ne pas introduire de troisième agent dans les documents courants.
- Décrire les outils par responsabilité et expliciter leurs correspondances lors de l’adaptation, notamment entre fournisseurs de ticketing tels qu’Azure DevOps et Jira. Ne jamais supposer l’équivalence de leurs champs, hiérarchies, statuts ou permissions.
- Illustrer les capacités avec les données du produit fictif. Toute nouvelle règle pédagogique est qualifiée comme fictive, cohérente avec les autres exemples et distincte d’une règle observée dans le produit réel. Ne pas importer les données, décisions ou contraintes métier de ce dernier.
- L’absence de scripts ou de moteur dans le template est volontaire ; elle ne justifie pas l’omission de la documentation des flows et crons. Une capacité non reproduite doit être signalée comme écart ou exclusion motivée. La rédaction de cette documentation n’autorise pas sa mise en œuvre.


## Portabilité poste et produit

- Les règles de ce fichier sont l’autorité unique des agents. Les README de sous-dossiers expliquent le contenu local sans créer une seconde hiérarchie d’instructions.
- Le template doit pouvoir être repris sur macOS ou Windows. Utiliser des chemins relatifs dans les documents, le séparateur `/` dans les liens Markdown et des variables de configuration pour les chemins propres au poste.
- Ne jamais supposer un shell, un dossier utilisateur, une lettre de lecteur, un gestionnaire de paquets ou un binaire installé. Lorsqu’une future implémentation aura besoin d’une commande, documenter séparément la variante POSIX et la variante PowerShell.
- Décrire les outils par responsabilité (`OUTIL_TICKETING`, `OUTIL_DESIGN`, `OUTIL_TEST`, `OUTIL_CONNAISSANCE`, `OUTIL_STOCKAGE`) avant de choisir un fournisseur pour une mission réelle.
- Un changement de produit remplace les exemples, le vocabulaire et les adaptateurs ; il ne doit pas modifier silencieusement les conventions de provenance, de statut et de traçabilité.
- Ce template ne fournit aucun moteur exécutable. Un agent qui construira l’outillage après migration doit d’abord déposer son contrat, ses entrées, ses sorties et ses prérequis dans `tools/migratable/` et `portable/flows/`, puis demander une validation avant d’activer une intégration.

### Mode template et clone de mission

- **Mode template par défaut** : ce dépôt illustre uniquement Produit Exemple. Ne pas y ajouter de connaissance issue d'une mission réelle.
- **Mode mission dans un clone distinct** : il commence seulement après une demande explicite de travail sur le produit cible et la validation humaine d'un brief copié du [modèle de mission](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-brief-mission.md). Le brief fixe le produit, le périmètre, les sources autorisées, la confidentialité, le validateur et les droits. Un clone ou un nom de dossier ne suffit pas à activer ce mode.
- Avant toute collecte réelle, vérifier que le clone ne peut plus pousser vers le dépôt personnel du template et consigner sa révision source. Garder `write_scope: none` pour les services distants ; aucune entrée du manifeste ne s'active par le changement de mode.
- Dans le clone de mission, Codex peut créer et modifier **localement** des brouillons sourcés sur le périmètre autorisé. Les faits non confirmés restent `A_QUALIFIER` ou `PROPOSEE`. La promotion d'une règle, décision ou exigence vers un état validé exige un arbitrage humain référencé ; un gate documentaire `PASS` ne remplace pas cet arbitrage.
- Codex utilise le [parcours de démarrage](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md) comme procédure. Ce guide n'ajoute aucune autorité d'instruction à ce fichier. Hermès, ses jobs et tous les connecteurs restent inactifs tant qu'une mission ne les a pas configurés et autorisés séparément.

## Autorité

Toujours distinguer source, copie locale, analyse, décision, observation, simulation et archive. Ne pas déduire une règle métier d’une image, d’un titre de ticket ou d’un exemple.

### Ordre de lecture et routage

Avant une analyse, lire uniquement le minimum utile, dans cet ordre :

1. `README.md` pour le périmètre et la navigation ;
2. en mode mission, le brief validé et, si elle existe, la livraison initiale en cours ;
3. `CONVENTIONS.md` et `RELATIONS.md` pour les statuts et les relations ;
4. en mode mission, `PO/01_sources/index_sources-mission.md` ; sinon `PO/01_sources/index_sources.md` pour le seul Produit Exemple ;
5. `PO/02_metier/` pour le contexte produit qualifié ;
6. le README de la zone concernée ;
7. les sources, décisions, analyses et scénarios directement liés.

Ne pas charger tout le dossier par défaut. Une archive, un paquet temporaire ou une sortie d’agent ne devient pas un point d’entrée simplement parce qu’il existe.

### Autorité et fraîcheur

Qualifier chaque information selon son statut documentaire :

- `ACTUELLE` : retenue pour le périmètre courant et soutenue par une source applicable ;
- `HISTORIQUE` : correcte à une date donnée, mais non courante par défaut ;
- `REMPLACEE` : conservée pour la traçabilité et supplantée sur un point identifié ;
- `OBSOLETE` : devenue invalide sur un point précis ;
- `PROPOSEE` ou `A_CONFIRMER` : non arbitrée ;
- `SIMULATION` : illustrée sans exécution réelle.

La récence seule ne détermine pas l’autorité. Comparer l’origine, la portée, la date de lecture, le statut et les décisions applicables. En cas de contradiction, conserver les versions, expliquer l’écart et bloquer la conclusion si l’arbitrage peut changer le comportement.

Une source primaire reste autoritaire dans son propre périmètre. Un export, un snapshot, une transcription ou une analyse locale est dérivé tant qu’une source du projet réel n’a pas confirmé le contraire. Une capture ou une référence design décrit une interface ; elle ne prouve ni une règle métier, ni une livraison, ni une exhaustivité.

### Chaîne documentaire et gates

La chaîne attendue est : source → qualification → analyse → décision ou question → exigence → scénario → résultat → anomalie. Chaque étape doit pointer vers ses entrées et conserver ses limites.

Utiliser les gates suivants pour les productions documentaires :

- `PASS` : provenance, portée, liens et testabilité relus ;
- `WARN` : écart connu non bloquant, documenté dans les limites ;
- `BLOCK` : source manquante ou contradictoire, résultat non observable, lien non résolu, statut inconnu ou preuve insuffisante.

Un `WARN` ne devient pas silencieusement un `PASS`. Un `BLOCK` doit produire une question déterminante ou une action de qualification. Une sortie d’agent, un rapport ou un fichier dans `outputs/` ne peut jamais lever un gate par sa seule présence.

### Handoffs et zones non autoritaires

Les handoffs et productions d’agents restent dans `HERMES_OUTPUTS/<role>/` et suivent le [contrat](HERMES_OUTPUTS/CONTRAT-HANDOFF.md) : statut, run, phase et phase précédente, producteur, relecteur, références structurées depuis la racine, limites et prochaine action. Ils sont non autoritaires jusqu’à relecture indépendante. Un rapport Hermès ne déclenche jamais une correction automatique par Codex.

Une promotion vers `PO/` ou `QA/` doit indiquer la cible, les sources relues, le gate obtenu et la personne ou le rôle qui valide. Les exemples du template ne constituent jamais une preuve de promotion.

## Confidentialité

Dans le template source, ne jamais enregistrer de secret, token, cookie, session, donnée personnelle, nom de client, chemin absolu ou export professionnel. Utiliser des identifiants fictifs et des domaines .invalid dans les exemples.

Dans un clone de mission, ne conserver que les informations professionnelles explicitement autorisées par le brief et la politique du projet cible. Citer une source par sa référence contrôlée quand sa copie brute n'est pas autorisée. Ne jamais versionner de secret, session, cookie, donnée personnelle non nécessaire ou chemin de poste ; ne jamais publier sur le dépôt du template. Une URL de service ou un identifiant professionnel ne devient acceptable que dans le dépôt de mission autorisé, selon sa classification et ses droits.

## Écritures

Créer un document dans la zone fonctionnelle appropriée. Ne pas écrire dans les archives sans raison documentée. Les intégrations distantes sont hors périmètre de ce template et ne doivent pas être activées depuis un exemple.

Avant toute modification locale, inspecter la cible, ses références et les collisions de nom. Préserver les sources brutes, les analyses manuelles, les décisions et les preuves. Après l’écriture, relire les liens, les identifiants, les statuts, les empreintes éventuellement prévues et la destination réelle. Une écriture locale ne vaut pas une écriture distante.

Toute future intégration doit commencer avec `write_scope: none`, un contrat d’entrée/sortie et une fiche d’adaptateur. L’activation d’un compte, d’un plugin, d’un connecteur ou d’un secret est une étape distincte, à réaliser uniquement dans l’environnement du projet réel.

## QA

Un statut technique n’est pas un verdict fonctionnel. Un scénario doit indiquer ses prérequis, ses données, ses étapes et ses résultats attendus. Une simulation doit être marquée SIMULATION — NON EXÉCUTÉ.

L’exemple transversal applique une règle fictive de réservation multi-journée : la date de fin peut être le même jour ou une date ultérieure, mais jamais une date antérieure. Cette règle ne vaut que pour le produit fictif et ne doit pas devenir une règle universelle.

## Sortie

Avant de livrer un changement, relire les liens relatifs, les identifiants, les statuts, les images et les noms de fichiers. Rechercher les secrets, les URL réelles, les chemins absolus et les références au projet de référence.

Pour un changement de laptop, vérifier séparément le système, le shell, l’encodage, les fins de ligne, les chemins avec espaces ou accents et les outils réellement installés. Pour un changement de produit, recommencer l’inventaire des sources et du contexte métier ; ne pas conserver une règle, un vocabulaire, un rôle ou une relation de l’exemple par défaut.
