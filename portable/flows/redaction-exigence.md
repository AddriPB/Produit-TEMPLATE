# Procédure générique — rédiger et enregistrer une exigence

- Déclenchement : demande explicite de rédaction ; la demande de préparation seule n’autorise aucune écriture distante.
- Entrées : ticket courant relu, révision et relations, claims sourcés, décision applicable et référence design consultée si pertinente.
- Rôles : `analyzer` prépare ; `verifier` contrôle provenance, testabilité et concurrence ; l’utilisateur valide ; `builder` n’écrit qu’avec autorisation explicite et outil cible adapté.
- Sortie : brouillon local ou écriture distante autorisée, reçu et relecture des champs après écriture.

1. Lire les champs et la version de la cible, identifier les zones autorisées.
2. Séparer source, faits, décision, proposition, hypothèse et question. Une source manquante ou contradictoire bloque le claim dépendant.
3. Produire les champs exigés par l’équipe cible sans supposer un schéma universel ADO/Jira. Préserver les informations hors périmètre.
4. Valider structure, source de chaque règle, critères observables et révision inchangée.
5. Avant publication, montrer le résultat concret et attendre une demande claire de l’enregistrer.
6. Après écriture autorisée, relire la cible et comparer valeurs et version. Écart = ne pas synchroniser le brouillon local et rapporter l’état observé.

Un doublon ou une révision concurrente bloque l’écriture. Une publication non autorisée reste un brouillon. Dans le template, aucune étape de connexion ou d’écriture n’est disponible.

Le [cycle fictif contrôlé](EXEMPLES-flows.md#cycle-redaction-controlee) sépare état initial, proposition, autorisation, reçu, relecture concordante et divergence bloquante.
