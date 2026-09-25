# Chaîne documentaire générique

## Objet

Ce document décrit la séquence de travail à reprendre pour un nouveau produit et un nouvel outil. Il est un mode opératoire documentaire : il ne lit aucun service, n’écrit aucun ticket et ne lance aucun test.

## Séquence

1. **Cadrer la mission** : définir le produit, le périmètre, les acteurs, les outils possibles et les limites de confidentialité.
2. **Inventorier les sources** : remplir `PO/01_sources/index_sources.md` avec le type, l’origine, la date de lecture, l’autorité, la fraîcheur et les limites.
3. **Construire le contexte produit** : compléter les registres sous `PO/02_metier/` avant de conclure sur une exigence.
4. **Qualifier** : distinguer fait établi, observation, proposition, inférence et question ouverte.
5. **Rédiger** : séparer transcription d’un ticket, analyse manuelle, décision et exigence exploitable.
6. **Relier** : pointer chaque exigence vers sa source, chaque scénario vers l’exigence, chaque résultat vers le scénario et chaque anomalie vers la preuve.
7. **Préparer la QA** : définir prérequis, données, étapes, résultat attendu, résultat observé et catégorie de triage.
8. **Contrôler** : appliquer les gates `PASS`, `WARN` ou `BLOCK`, puis consigner les limites.
9. **Promouvoir ou archiver** : une sortie reste non autoritaire jusqu’à relecture et validation explicites.

## Conditions d’arrêt

Bloquer la conclusion lorsque la source est absente, contradictoire, trop ancienne, non observable ou impossible à rattacher au périmètre. Ne pas combler un manque par une capture, un titre, un exemple ou une supposition technique.

## Livrable minimal d’une étape

- objectif et périmètre ;
- références d’entrée ;
- statut de fraîcheur et d’autorité ;
- constats séparés des propositions ;
- liens vers les sorties ;
- limites et questions ouvertes ;
- gate obtenu et contrôle effectué.

## Supports de la chaîne

- Collecte : [notes sources](../01_sources/retours_metier/MODELE-notes-sources.md), puis synthèse et évolution candidate liées.
- Qualification : [conventions communes](../../CONVENTIONS.md), sans confondre fraîcheur, validation et gate.
- Changement : [analyse d’impact](../05_backlog/MODELE-paquet-travail.md), puis [reçu](../02_metier/01_connaissance/MODELE-recu-connaissance.md) après intégration effective.
- Reprise : [checklist produit cible](../../MIGRATION_ENVIRONNEMENT/00_pilotage/checklist-demarrage-produit.md).
