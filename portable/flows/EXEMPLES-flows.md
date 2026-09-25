# Cas fictifs pour les flows de Produit Exemple

Toutes les entrées, propositions et sorties ci-dessous sont fictives. Statut commun : `SIMULATION — NON EXÉCUTÉ`. Elles illustrent la décision attendue ; aucun ticket, service ou agent réel n’a été consulté.

<a id="preparation-referentiel"></a>
## Préparation du référentiel

**Entrée.** Le [catalogue fictif](../../PO/02_metier/00_vue_produit/EXEMPLE-produit.md), les trois US courantes et les deux décisions d'exemple sont sélectionnés avec leurs provenances documentaires.

**Traitement attendu.** Vérifier la destination, l'autorité et les versions avant de proposer des liens source → décision → US → scénario. Une transcription reste une proposition jusqu'à validation de sa cible.

**Sortie simulée.** Inventaire documentaire du seul Produit Exemple ; aucune source réelle importée ni transcription publiée.

**Limite.** Une mission nouvelle doit recréer son propre inventaire et ses droits.

<a id="tache-parent-unique"></a>
## Tâche et parent unique

**Entrée.** `EXEMPLE-TACHE-001` demande de vérifier le blocage d’un motif composé uniquement d’espaces. Elle est fictive et sans parent. Parmi les US du jeu, seul le critère 5 de `EXEMPLE-US-001` couvre cette action.

**Traitement attendu.** Relire le critère, le type de relation permis et l’absence de parent ; la similarité du titre ne suffit pas. Un `builder` d’une mission réelle aurait besoin d’une autorisation précise puis d’une relecture de la relation.

**Sortie simulée.** Candidat unique : `EXEMPLE-TACHE-001` → `EXEMPLE-US-001`. Statut `SIMULATION — NON EXÉCUTÉ` ; aucun outil de ticketing ni lien réel n’a été modifié.

**Limite.** La tâche est un exemple pédagogique. La hiérarchie et les droits d’une instance cible restent à vérifier ; aucune feature n’est imposée comme parent universel.

<a id="tache-parent-ambigu"></a>
## Tâche et parent ambigu

**Entrée.** `EXEMPLE-TACHE-002` dit seulement « afficher l’état de l’équipement avant la demande ». Les US 001 et 002 couvrent chacune une partie possible de cette formulation.

**Traitement attendu.** Demander si l’action vise la fiche de réservation ou la liste du catalogue, puis vérifier la relation autorisée. Ne pas choisir selon le titre ou l’ordre des candidats.

**Sortie simulée.** `BLOCK` ; question déterminante sur l’écran et le comportement visés ; aucune relation créée.

**Limite.** L’ambiguïté est fictive. Une réponse non sourcée ne lèverait pas le blocage dans un vrai projet.

<a id="ticket-feature-unique"></a>
## US et feature uniques

**Entrée.** `EXEMPLE-US-002` concerne la consultation du catalogue ; `EXEMPLE-FEATURE-002` porte ce besoin dans le jeu fictif.

**Traitement attendu.** Comparer besoin, description, relation existante et types admissibles. En cas de parent déjà présent, ne rien réécrire ; en cas de concurrence ou de droit inconnu, bloquer.

**Sortie simulée.** Relation documentaire `EXEMPLE-US-002` → `EXEMPLE-FEATURE-002`, cohérente avec l’US actuelle ; aucun lien distant n’est créé.

**Limite.** Un Bug pourrait aussi relever d’une feature, mais son type et ses permissions seraient à qualifier dans l’instance réelle. L’exemple ne définit aucune règle universelle d’auto-rattachement.

<a id="poker-planning"></a>
## Paquet Poker Planning

**Entrée.** Sélection explicite des US fictives 001 à 003, dans leurs versions courantes.

**Traitement attendu.** Préparer les besoins, dépendances, inconnues et questions du [paquet EXEMPLE-PKG-POKER-001](../../PO/05_backlog/EXEMPLE-paquet-poker-planning.md). Les estimateurs humains décident si le périmètre suffit à une discussion.

**Sortie simulée.** Un support de discussion, sans point, priorité, capacité d’équipe ni décision attribuée au groupe.

**Limite.** Aucun ticket live et aucune séance de Poker Planning n’ont été consultés ou conduits.

<a id="cycle-redaction-controlee"></a>
## Cycle de rédaction contrôlée

**État initial fictif.** [EXEMPLE-US-001 v1, AC5](../../PO/90_archives/motif-v1/EXEMPLE-US-001-v1.md) demandait un motif non vide ; [EXEMPLE-DETTE-001](../../PO/02_metier/01_connaissance/EXEMPLE-dette-motif.md) conservait la question des espaces. Aucun ticket distant n’est présent.

**Proposition distincte.** À partir de la [décision fictive courante v2](../../PO/03_exigences/decisions/EXEMPLE-DECISION-002.md), remplacer seulement AC5 par « au moins un caractère autre qu’un espace ». Le brouillon n’autorise aucune écriture.

**Autorisation fictive distincte.** `EXEMPLE-AUTORISATION-001`, dans ce récit seulement : le rôle décideur de Produit Exemple valide la publication de cet AC5 précis sur la version illustrative. Aucun utilisateur réel ni outil distant n’a donné cette autorisation.

**Reçu et relecture simulés.** Le [reçu EXEMPLE-RECU-002](../../PO/02_metier/01_connaissance/EXEMPLE-recu-motif.md) relie l’ancien et le courant. Une relecture documentaire concordante retrouve [EXEMPLE-US-001 v2](../../PO/03_exigences/base_par_ecran/reservation_equipement/us/EXEMPLE-US-001.md), le scénario 003 v2 et le blocage du motif blanc. Statut : `SIMULATION — NON EXÉCUTÉ`.

**Variante divergente.** Si la cible relue affiche encore « motif non vide », le résultat est `BLOCK` et le reçu d’écriture ne serait pas déclaré concordant. Signaler la divergence et la version lue ; ne pas effectuer une seconde écriture implicite.

<a id="note-a-qualifier"></a>
## Note à qualifier

**Entrée.** « Je ne vois pas si le projecteur est disponible avant de saisir le motif. » Rôle fictif, sans date ni observation directe jointe.

**Traitement attendu.** Conserver le propos comme besoin exprimé, pas comme preuve que l’interface omet l’état. Comparer l’exigence actuelle et demander une observation si l’écart change la décision.

**Sortie simulée.** Note `A_QUALIFIER`; aucune exigence créée.

**Limite.** Le visuel fictif ne permet pas d’affirmer ce qu’un utilisateur réel comprend.

<a id="reference-de-design"></a>
## Référence de design

**Entrée.** Un nœud désigné « Catalogue » ou un export fictif daté représente les trois équipements.

**Traitement attendu.** Relier l’objet à l’US seulement si le nœud est accessible, que son identité et sa version sont claires et que la cible est non ambiguë. Noter date, portée et version.

**Sortie simulée.** Référence candidate UX pour EXEMPLE-US-002. Une version consultée dans un outil et une image exportée datée sont des preuves différentes ; la seconde ne prouve pas l’état courant.

**Limite.** Aucun fournisseur, URL ni design live n’est fourni.

<a id="source-contradictoire"></a>
## Source contradictoire

**Entrée.** Décision fictive `EXEMPLE-DECISION-001` : fin égale ou postérieure au début ; un ancien brouillon pré-décision questionne l’acceptation d’une période multi-jour.

**Traitement attendu.** Vérifier que le brouillon est un instantané historique, pas une décision concurrente. Consulter la décision dans son périmètre et garder sa source liée.

**Sortie simulée.** La décision est retenue pour l’exemple courant ; le brouillon reste historique. Si deux décisions validées applicables se contredisent, `BLOCK` avec arbitrage requis.

**Limite.** La récence seule ne tranche pas une contradiction.

<a id="dette-de-connaissance"></a>
## Dette de connaissance

**Ouverture simulée.** [EXEMPLE-DETTE-001](../../PO/02_metier/01_connaissance/EXEMPLE-dette-motif.md) garde la question du motif composé seulement d’espaces sous l’ancien AC5 v1. Son identifiant est unique dans le jeu fictif.

**Résolution simulée.** EXEMPLE-DECISION-002 v2 clarifie le motif non blanc ; EXEMPLE-US-001 v2 et EXEMPLE-SCENARIO-003 v2 reprennent ce point. EXEMPLE-RECU-002 trace la concordance documentaire et la clôture fictive de la dette. Vérifier les collisions d’identifiants avant toute adaptation réelle.

**Limite.** Aucun agent, registre distant ou automatisme n’a exécuté cette clôture. L’exemple n’introduit aucune politique de disponibilité.

<a id="evolution-de-decision"></a>
## Évolution d’une décision

**Entrée.** L’[ancienne EXEMPLE-DECISION-002 v1](../../PO/90_archives/motif-v1/EXEMPLE-DECISION-002-v1.md) acceptait fictivement tout motif non vide. La [v2 courante](../../PO/03_exigences/decisions/EXEMPLE-DECISION-002.md) exige un caractère autre qu’un espace.

**Traitement attendu.** Maintenir la v1 avec portée REMPLACEE, relier la v2 à sa prédécesseure et propager le seul point du motif aux US, scénario et couverture concernés. Relire le résultat archivé v1 sans le promouvoir.

**Sortie simulée.** [EXEMPLE-RECU-002](../../PO/02_metier/01_connaissance/EXEMPLE-recu-motif.md) décrit la relecture documentaire ; le résultat v1 reste historique et le résultat courant porte `SIMULATION — NON EXÉCUTÉ`.

**Limite.** Ce remplacement est une construction pédagogique et ne modifie ni la règle de dates courante, ni un produit réel.

<a id="absence-de-changement"></a>
## Absence de changement

**Entrée.** Une revue de cohérence ne trouve ni delta de source, ni exigence modifiée, ni doublon à traiter.

**Traitement attendu.** Indiquer la période et les fichiers réellement relus ; si aucune activité n’est identifiable, signaler cette limite au lieu de lancer un audit global implicite.

**Sortie simulée.** Pour le périmètre fictif de la revue du 2026-09-25, « aucun écart significatif démontré dans les fichiers sélectionnés », sans modifier le registre, les tickets ou les fichiers métier.

**Limite.** Dans le template, aucune tâche planifiée ne produit ce rapport.

<a id="git-sans-changement"></a>
## Synchronisation Git sans changement

**Entrée.** Dépôt, branche et liste de chemins fictivement autorisés ; aucun fichier admissible modifié.

**Traitement attendu.** Le traitement déterministe vérifie la destination, l'état et la liste. Il s'arrête sans commit ni push en l'absence de delta admissible.

**Sortie simulée.** Reçu « aucun changement admissible » ; aucun modèle n'analyse le contenu et aucune opération Git n'est lancée par cet exemple.

**Limite.** Ce cas n'autorise aucun dépôt réel et ne vaut pas preuve d'un job planifié actif.
