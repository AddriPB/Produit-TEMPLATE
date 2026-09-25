# Procédure générique — cohérence des livrables du jour

- Déclenchement : planifié, au fuseau choisi dans la configuration cible. Ne pas lancer sur demande implicite.
- Entrées : liste réelle des travaux du jour lorsqu’elle est disponible, fichiers locaux concernés, index sources et rapport cumulatif existant.
- Rôles : `analyzer` vérifie, `verifier` relit les constats ; aucun correcteur automatique.
- Sortie : ajout daté à un rapport cumulatif dédié après lecture de son contenu. Si le rapport ne peut être préservé, ne rien écrire.

Identifier les travaux du jour sans les inventer. Confronter les artefacts liés aux décisions, exigences et preuves courantes ; chercher les contre-preuves. Ignorer la différence stylistique et les archives légitimes. Signaler au plus cinq constats avec fait, source, impact, qualification et proposition. Aucun constat matériel : consigner une note brève datée et les limites. ADO, Jira ou autre outil ne sont consultés en lecture seule que si le constat dépend de son état courant et qu’un accès autorisé est disponible. Erreur ou lecture partielle : nommer la limite, ne pas conclure sur le contenu inaccessible. Le template n’ajoute pas automatiquement de rapport journalier.
