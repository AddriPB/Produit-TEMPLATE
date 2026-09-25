# Démarrage guidé d'une mission avec Codex

Cette procédure complète la [checklist](checklist-demarrage-produit.md). `AGENTS.md` reste la seule autorité des consignes ; le présent guide décrit l'ordre des livrables. Product Manager signifie ici responsable de pilotage produit, pas chef de projet par défaut.

## 0. Vérifier le clone

Suivre [REPRISE.md](../../REPRISE.md) : révision source connue, dépôt propre, `origin` du template retiré. Un clone dont la destination Git reste le template est `BLOCK` pour la collecte réelle. Ne pas recopier un dépôt produit existant ni y écrire.

## 1. Faire confirmer le brief

Créer une copie du [modèle](MODELE-brief-mission.md) dans ce dossier sous `BRIEF-mission.md`. Demander seulement les éléments manquants qui conditionnent le travail : rôle PO/PM, objectif, périmètre, validateur, familles de sources, droits et classification. Attendre la confirmation humaine du brief ; une réponse de Codex ne vaut pas confirmation. Sans elle, rester en mode template fictif.

## 2. Qualifier les entrées

À partir des seules sources autorisées, créer `PO/01_sources/index_sources-mission.md` depuis le [modèle d'index](../../PO/01_sources/MODELE-index-sources.md). L'index fictif `index_sources.md` reste distinct. Pour chaque source : identifiant, origine, version, date réelle de lecture, portée, autorité, fraîcheur, droits de copie et limite. Ne pas copier un document brut si seule sa consultation est autorisée. Une source inaccessible, contradictoire ou trop ancienne reste une question ; la conclusion qui en dépend est `BLOCK`.

## 3. Rédiger la première carte du produit

Remplir progressivement le [contexte produit](../../PO/02_metier/00_vue_produit/MODELE-contexte-produit.md), le [registre de connaissance](../../PO/02_metier/01_connaissance/MODELE-registre-connaissance.md), la [carte des processus](../../PO/02_metier/02_processus/MODELE-carte-processus.md), la [carte UX/UI](../../PO/04_ux_ui/MODELE-carte-parcours-interfaces.md) et l'[inventaire des outils](../../PO/06_outils/MODELE-inventaire-outils-et-droits.md). Pour un PM, ajouter le [pilotage produit](../../PM/MODELE-pilotage-produit.md). Une ligne sans source et date est une question ou une hypothèse, jamais un fait validé.

Chaque brouillon indique `Nature`, `Fraîcheur`, `Validation` et `Gate`. Codex peut écrire localement les brouillons du périmètre confirmé ; il ne valide aucune règle ou décision à la place du responsable. Les captures et maquettes étayent l'interface observée, pas le comportement métier. Un ticket n'établit pas à lui seul une livraison.

## 4. Remettre une première livraison courte

Renseigner `MIGRATION_ENVIRONNEMENT/00_pilotage/LIVRAISON-initiale.md` depuis le [modèle de livraison](MODELE-livraison-initiale.md), avec les liens vers les documents, les points établis, les hypothèses, les contradictions et les questions classées par impact. Présenter au validateur humain les arbitrages nécessaires. Après sa réponse, mettre à jour uniquement les points autorisés, avec la référence de l'arbitrage et un reçu de relecture ; conserver l'ancien état si une version est remplacée.

## 5. Préparer le travail PO/PM suivant

- **PO** : proposer la chaîne besoin → feature → exigence → scénario à partir des seules sources qualifiées, puis préparer le backlog et la recette sans déclarer de résultat exécuté.
- **PM** : proposer problèmes, objectifs, indicateurs et hypothèses avec leurs sources et inconnues ; ne pas inventer de cible chiffrée, de feuille de route engagée ni de décision stratégique.
- **Tous deux** : utiliser la [table de remplacement](MODELE-table-remplacement-exemples.md) pour isoler les exemples fictifs avant de les retirer ou d'archiver leurs références dans le clone de mission.

Les adaptateurs, connecteurs, jobs Hermès et crons restent documentaires et inactifs. Tout accès supplémentaire ou écriture distante relève d'une étape séparée et autorisée du projet cible.

## Message de départ à donner à Codex dans le clone

> Lis `AGENTS.md`, `README.md`, `REPRISE.md` et `MIGRATION_ENVIRONNEMENT/00_pilotage/DEMARRAGE-CODEX.md`. Inspecte l'état Git et les remotes. Reste en mode template tant que le brief de mission n'est pas confirmé. Demande les seules informations manquantes pour ce brief, puis inventorie les sources autorisées. Prépare localement des brouillons sourcés pour produit, métier, processus, UX/UI, outils et ticketing, et PM si ce rôle est retenu. Distingue faits, propositions et questions ; ne promeus aucune règle, décision ou exigence sans validation humaine. Aucun accès ou écrit distant n'est implicite.
