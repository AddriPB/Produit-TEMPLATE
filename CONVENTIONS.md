# Conventions du template

## Statuts documentaires

Chaque document porte un statut explicite lorsque son contenu peut être confondu avec une source ou un résultat :

- FICTIF : contenu inventé pour montrer une forme ;
- MODELE : structure à remplir ;
- A_QUALIFIER : provenance ou portée inconnue ;
- ANALYSE : lecture humaine séparée de la source ;
- DECISION_PROPOSEE : proposition qui attend un arbitrage ;
- DECISION_VALIDEE : arbitrage confirmé par une source indiquée ;
- REGLE_EXEMPLE : règle appliquée uniquement au produit fictif du template ;
- SIMULATION — NON EXÉCUTÉ : résultat d’exemple qui ne décrit pas une exécution ;
- ARCHIVE : contenu historique conservé pour traçabilité.

Un statut de fichier ne rend pas son contenu autoritaire. La provenance et la date de lecture restent nécessaires.

## Nommage

- Dossiers fonctionnels : minuscules, chiffres de classement et _ pour les sous-domaines.
- Fichiers de travail : AAAA-MM-JJ_description-courte.ext.
- Exemples : préfixe EXEMPLE- dans le nom ou dans l’identifiant.
- Images : nom descriptif en minuscules, extension réelle du fichier.
- Identifiants : EXEMPLE-BESOIN-001, EXEMPLE-FEATURE-001, EXEMPLE-US-001, EXEMPLE-BUG-001, EXEMPLE-DECISION-001, EXEMPLE-SCENARIO-001.
- Outils génériques : OUTIL_TICKETING, OUTIL_DESIGN, OUTIL_TEST, OUTIL_CONNAISSANCE et OUTIL_STOCKAGE désignent des responsabilités, jamais un fournisseur imposé.

Les dates d’exemple sont fictives et ne doivent pas être interprétées comme des dates de livraison.

Les chemins documentaires sont relatifs. Les exemples de commandes doivent préciser le système cible lorsque le shell ou la syntaxe diffère entre macOS, Linux et Windows PowerShell.

## Liens et relations

Privilégier les liens relatifs vers des fichiers présents dans le template. Les URL externes d’exemple doivent utiliser un domaine réservé tel que .invalid et être annotées comme non fonctionnelles. Ne jamais inclure d’URL réelle dans un exemple.

Une analyse ne remplace pas sa source. Une décision cite son entrée, un scénario cite l’exigence, un résultat cite le scénario et une anomalie cite le résultat ou l’observation qui l’a fait émerger.

Dans l’exemple Produit Exemple, la règle portant le statut REGLE_EXEMPLE est appliquée : une réservation peut couvrir plusieurs jours et sa date de fin doit être égale ou postérieure à sa date de début. Une date de fin antérieure est invalide.

## Modèles et exemples

Les fichiers qui commencent par MODELE- sont vides ou semi-remplis. Les fichiers qui commencent par EXEMPLE- sont entièrement fictifs. Les rapports QA d’exemple doivent conserver la mention SIMULATION — NON EXÉCUTÉ.

## Archivage

Archiver une version datée sous PO/90_archives/ ou QA/90_archives/ lorsque la version courante est remplacée. Ajouter un README qui indique la raison, la date de rangement, la source et l’absence d’autorité courante. Ne pas supprimer une archive uniquement pour simplifier la navigation.
