# Exemples d’adaptation — références de design

`OUTIL_DESIGN` peut exposer une référence consultable ou des artefacts datés. Ces formats ne fournissent pas le même niveau d’actualité ni de précision.

| Aspect | Référence par objet dans l’outil | Fichier ou export daté |
|---|---|---|
| Référence | Objet, composant, frame ou nœud désigné | Chemin, nom de fichier et version/date d’export |
| Précision | Potentiellement liée au nœud, si l’objet a réellement été ouvert | Bornée à la page/image et à l’export reçus |
| Fraîcheur | À revalider à la date de consultation et dans la version lue | Historique par défaut sauf preuve d’actualité |
| Limites | Droits, liens périmés, contenu inaccessible, relation US absente | Contexte interactif/navigation manquants, modifications après export invisibles |
| Preuve à garder | Identifiant neutre de l’objet, date de lecture, portée | Nom relatif, version/date, provenance et limites |

Dans les deux variantes, la preuve d’un élément visible ne prouve ni règle métier, ni livraison, ni exhaustivité. Une référence absente ou ambiguë demeure à qualifier ; ne pas fabriquer de lien. Le template ne se connecte à aucun outil de design.

## Deux lectures fictives distinctes

- **Objet consulté** : le rôle autorisé ouvre fictivement le nœud `EXEMPLE-DESIGN-001/Catalogue` le 2026-09-25, relève son identifiant, la version ou révision affichée et la portée de la frame. Cela peut étayer « ces trois cartes sont visibles dans ce nœud à cette lecture » ; cela ne démontre pas l'état d'autres écrans, la règle de réservation ou une livraison. Si le nœud n'est plus accessible, garder la dernière lecture datée comme historique.
- **Export daté** : un fichier fictif `EXEMPLE-export-catalogue-v1` remis le 2026-09-24 permet de constater les pixels et libellés de cette image seulement. Garder nom relatif, provenance, date d'export et page représentée. Un export antérieur ne prouve ni l'état actuel de l'objet, ni les interactions, ni les éléments hors cadre ; une divergence avec l'objet consulté doit être signalée.

Ces exemples ne correspondent à aucun fichier professionnel ni consultation effective. La référence vers une exigence exige une cible non ambiguë, un droit de lecture vérifié et un relecteur indépendant ; `write_scope: none` ici.
