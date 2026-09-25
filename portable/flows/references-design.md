# Procédure générique — référence de design vers une exigence

- Déclenchement : demande explicite de recherche, revue ou synchronisation de références.
- Entrées : exigence déjà sélectionnée, index design existant et références accessibles en lecture.
- Rôles : `analyzer` retrouve les candidats et classe l’impact ; `verifier` contrôle l’objet et la version ; l’adaptateur ajoute un lien uniquement sur autorisation ciblée.
- Sortie : référence par objet, date de lecture, provenance, degré de correspondance et doute restant.

Ne pas déduire une règle fonctionnelle, une livraison ou l’exhaustivité d’une maquette. Réutiliser un lien déjà valide ; ne pas ajouter un doublon. Une référence ambiguë ou un objet non consulté reste à qualifier. Un outil de design peut fournir une cible live par composant ; un fichier/export daté décrit une capture bornée à sa version et peut être périmé. Dans les deux cas, qualifier précision et fraîcheur. Sans lecture de la cible : dire que l’UI actuelle n’est pas vérifiée. Template : aucune connexion ni écriture.

Voir les [variantes d’adaptateur design](../adaptateurs-exemples/design.md) et l’[exemple](EXEMPLES-flows.md#reference-de-design).
