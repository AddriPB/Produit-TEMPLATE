# Consignes génériques du template

## Périmètre

Ce dépôt doit représenter un produit fictif cohérent et exploitable comme template : connaissance produit, exigences, recette et exemples reliés, ainsi que documentation réutilisable des flows d’agents et des crons d’un fonctionnement produit réel. Une arborescence de consignes et de modèles vierges ne suffit pas à cet objectif. Il ne contient pas le code applicatif et ne se connecte à aucun service.

## Registre central du travail à faire

- Utiliser [`TRAVAIL_A_FAIRE.md`](TRAVAIL_A_FAIRE.md) comme registre unique des actions ouvertes de ce dépôt, transversal à PM, PO, QA et aux autres domaines.
- Dans le chat où une action apparaît ou avance, l’ajouter ou actualiser l’entrée existante uniquement si l’utilisateur l’a confirmée explicitement dans le chat et qu’elle reste inachevée. Ne pas créer de chat dédié, d’automatisation ni de dépendance à un outil externe.
- Laisser les idées et questions non arbitrées hors du registre. Éviter les doublons, garder la source ou le contexte quand disponible et conserver les actions en attente.
- Séparer le statut (`À faire`, `En cours`, `En attente`) de la priorité ; renseigner une priorité uniquement si elle est établie.
- Retirer une entrée uniquement après finalisation et vérification ; conserver son livrable à son emplacement documentaire habituel.
- Une consigne explicite de lecture seule suspend la mise à jour du registre. À son initialisation, reprendre uniquement les actions de la liste existante identifiée, sans recensement rétroactif général du dépôt.
- En mode template, ce registre concerne le produit fictif ; en mode mission, il concerne uniquement le produit du brief confirmé. À la première ouverture de mission, conserver les actions de maintenance du template dans leur journal historique et commencer une section mission distincte, sans les convertir en actions client. Il ne modifie aucun flow, cron, outil ou processus externe existant.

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

### Mode template et clone local de mission

- **Mode template par défaut** : ce dépôt illustre uniquement Produit Exemple. Ne pas y ajouter de connaissance issue d'une mission réelle.
- **Clone local de mission** : sur le poste client, importer une seule fois le template GitHub directement dans le dossier local de mission. Ce clone est distinct du dépôt source même si son contenu initial est identique ; ne pas créer un second clone pour la même initialisation. Il devient le workspace de mission après confirmation humaine du brief.
- Lors du premier import uniquement, avant toute donnée client ou collecte réelle, vérifier que le clone est propre et comparer sa révision à `main` sur le dépôt du template. Noter le SHA vérifié, retirer `origin`, puis vérifier qu'aucun remote ni upstream ne subsiste ; consigner le SHA dans le brief seulement après cette déconnexion. Au premier import, en cas d’écart, d’état modifié ou de vérification impossible, arrêter l’initialisation et rester en mode template. Après interruption, appliquer la reprise fondée sur les preuves de REPRISE.md. Ne configurer aucun remote de mission et ne pousser aucun contenu pendant l'initialisation.
- Le mode mission commence seulement après une demande explicite de travail sur le produit cible et la validation humaine d'un brief copié du [modèle de mission](MIGRATION_ENVIRONNEMENT/00_pilotage/MODELE-brief-mission.md). Le brief fixe le produit, le périmètre, les sources autorisées, la confidentialité, le validateur et les droits. Un clone ou un nom de dossier ne suffit pas à activer ce mode.
- Garder `write_scope: none` pour les services distants ; aucune entrée du manifeste ne s'active par le changement de mode.
- Dans le clone de mission, Codex peut créer et modifier **localement** des brouillons sourcés sur le périmètre autorisé. Les faits non confirmés restent `A_QUALIFIER` ou `PROPOSEE`. La promotion d'une règle, décision ou exigence vers un état validé exige un arbitrage humain référencé ; un gate documentaire `PASS` ne remplace pas cet arbitrage.
- Codex utilise [REPRISE.md](REPRISE.md) comme parcours opérationnel central et le [démarrage guidé](MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md) pour les livrables. Ce guide n'ajoute aucune autorité d'instruction à ce fichier. Hermès, ses jobs et tous les connecteurs restent inactifs tant qu'une mission ne les a pas configurés et autorisés séparément.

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

Créer un document dans la zone fonctionnelle appropriée et réutiliser les dossiers et modèles déjà présents. Si aucun emplacement ne convient, créer un sous-dossier descriptif sous la zone PO, PM ou QA la plus proche et y ajouter un README bref qui explique son contenu et ses liens. Ne pas créer une nouvelle arborescence à la racine ni écrire dans les archives sans raison documentée. Cette création locale est limitée au périmètre du brief confirmé. Les intégrations distantes sont hors périmètre de ce template et ne doivent pas être activées depuis un exemple.

Avant toute modification locale, inspecter la cible, ses références et les collisions de nom. Préserver les sources brutes, les analyses manuelles, les décisions et les preuves. Après l’écriture, relire les liens, les identifiants, les statuts, les empreintes éventuellement prévues et la destination réelle. Une écriture locale ne vaut pas une écriture distante.

Toute future intégration doit commencer avec `write_scope: none`, un contrat d’entrée/sortie et une fiche d’adaptateur. L’activation d’un compte, d’un plugin, d’un connecteur ou d’un secret est une étape distincte, à réaliser uniquement dans l’environnement du projet réel.

## QA

Un statut technique n’est pas un verdict fonctionnel. Un scénario doit indiquer ses prérequis, ses données, ses étapes et ses résultats attendus. Une simulation doit être marquée SIMULATION — NON EXÉCUTÉ.

L’exemple transversal applique une règle fictive de réservation multi-journée : la date de fin peut être le même jour ou une date ultérieure, mais jamais une date antérieure. Cette règle ne vaut que pour le produit fictif et ne doit pas devenir une règle universelle.

## Sortie

Avant de livrer un changement, relire les liens relatifs, les identifiants, les statuts, les images et les noms de fichiers. Rechercher les secrets, les URL réelles, les chemins absolus et les références au projet de référence.

Pour un changement de laptop, vérifier séparément le système, le shell, l’encodage, les fins de ligne, les chemins avec espaces ou accents et les outils réellement installés. Pour un changement de produit, recommencer l’inventaire des sources et du contexte métier ; ne pas conserver une règle, un vocabulaire, un rôle ou une relation de l’exemple par défaut.

## Initialisation, reprise et changement de produit

Avant de questionner, inspecter le brief, la preuve d’import, les remotes, toutes les branches et leurs upstreams, les modifications locales et le point de reprise. Appliquer les quatre parcours de REPRISE.md ; ne jamais déduire le mode du nom du dossier.

Après déconnexion vérifiée, le cadrage minimal fourni volontairement par le demandeur peut être écrit dans le brief en attente. Cette exception ne permet ni collecte métier ni brouillon produit avant confirmation. Une preuve d’import n’est pas une autorisation métier.

Une reprise conserve les fichiers existants et les modifications expliquées. Ne pas imposer un état propre à une mission commencée, réinitialiser le brief, ni comparer son HEAD à main du template. Une preuve absente ou incohérente bloque la suite dépendante ; ne pas inventer un contrôle historique. Ne jamais nettoyer ou écraser pour faire passer un contrôle.

Un client ou produit nouveau utilise un nouveau dossier issu du template. Même mission sur un autre poste : conserver son identité, sa connaissance et son historique selon la procédure de transfert. Toute connaissance commune reprise doit être autorisée, sourcée et requalifiée.

Conserver les MODELE- vierges ; écrire dans une copie dont le chemin figure dans le brief. Rechercher cible, information et identifiant existants avant création. Poser au maximum trois questions utiles à la prochaine tâche ; avancer sur les parties non bloquées. Une réponse durable conserve provenance, date, portée et statut ; aucune transcription complète ni duplication sans delta. Les questions restent au cadrage, les actions confirmées au registre.

Avant interruption ou livraison, actualiser POINT-REPRISE.md dans la zone de pilotage : terminé, documents, questions et prochaine action. En mission, lire les destinations du brief ; les exemples, le coffre fictif et les journaux du template ne sont jamais des sources métier. Hermès reste optionnel et inactif au démarrage ; Codex peut assurer seul le parcours guidé sans activer de flow.
