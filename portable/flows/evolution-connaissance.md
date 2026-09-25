# Méthode de soutien — évolution de connaissance

- Déclenchement : pendant le traitement d’un fait, d’une décision, d’une observation ou d’une proposition qualifiés ; jamais par collecte périodique.
- Entrées : point durable, source réelle disponible, portée, autorité et cible canonique identifiée.
- Rôles : l’agent qualifie ; un rôle habilité confirme la portée et la cible lorsque nécessaire.
- Sortie : mise à jour ciblée de la connaissance, puis reçu indiquant source, cible, remplacements et contrôles ; handoff seulement si l’agent ne peut pas écrire.

Une question ponctuelle ou reformulation sans delta ne crée pas de reçu. Si l’autorité, la mémorisation, le remplacement ou la cible sont ambigus, garder `A_QUALIFIER` et ne pas modifier la connaissance. Quand un point est remplacé, préserver l’historique et lier ancien et nouveau. Ne supprimer une note courante qu’après contrôle du contenu et des liens entrants. Pas de numéro fictivement attribué sans vérifier les collisions dans le vrai contexte. Le reçu d’exemple est [fictif](EXEMPLES-flows.md#evolution-de-decision) ; le modèle générique reste disponible dans `PO/02_metier/01_connaissance/MODELE-recu-connaissance.md`.
