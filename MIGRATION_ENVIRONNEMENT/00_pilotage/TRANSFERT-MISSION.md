# Transférer la même mission sur une autre machine

Cette procédure complète [REPRISE.md](../../REPRISE.md). Elle conserve une mission existante ; un nouveau client ou produit repart du template. Le support de transfert et le poste cible doivent être autorisés pour les données de mission. Aucun compte, session ou secret n’est transporté.

## Préparer et inventorier

Suspendre les écritures le temps du paquet, actualiser POINT-REPRISE.md et copier le [modèle de transfert](MODELE-transfert-mission.md). Inventorier fichiers suivis, modifiés, non suivis, ignorés, suppressions, branche, HEAD et références Git. Examiner aussi les exclusions globales et .git/info/exclude. Examiner les liens symboliques : ne pas copier leur cible extérieure ; bloquer leur transfert tant que la restitution n’est pas définie.

Commandes Git identiques sous POSIX et PowerShell :

```text
git status --porcelain=v1 --untracked-files=all
git ls-files
git ls-files --others --exclude-standard
git ls-files --others --ignored --exclude-standard
git rev-parse HEAD
git branch --show-current
git show-ref
git remote -v
```

Vérifier l’historique transporté aussi bien que les fichiers courants : un bundle contient les versions anciennes. Si l’historique contient une donnée interdite sur la cible, bloquer ce mode de transfert ; ne pas le réécrire automatiquement. Conserver la source intacte.

## Choisir le support Git

**Remote de mission déjà autorisé :** vérifier la destination et la présence réelle des commits et références utiles. Ne pas supposer qu’un commit local a été publié. Cloner ce remote dans un dossier inexistant ; transférer séparément tout travail local restant. Aucun push implicite. Si des commits nécessaires ne sont pas disponibles, utiliser le bundle autorisé ci-dessous.

**Sans remote :** depuis la mission, créer un bundle à côté du dossier (répertoire de transfert autorisé, disponible et sans fichier homonyme). Ces commandes sont identiques sous POSIX et PowerShell :

```text
git bundle create ../mission.bundle --all HEAD
git bundle verify ../mission.bundle
```

Consigner HEAD, branche et références : le bundle conserve l’historique atteignable et les références incluses, pas les reflogs ni les commits perdus. Il ne contient ni fichiers non suivis ni modifications en cours.

## Conserver le travail non enregistré

Dans un répertoire de transfert autorisé extérieur à la mission, préparer une copie explicite des fichiers courants autorisés, suivis ou non suivis, en conservant leur chemin relatif. Inclure les fichiers ignorés seulement après qualification individuelle. Exclure .git, sessions, secrets et caches. Ne pas utiliser une copie globale aveugle.

L’inventaire transporte pour chaque fichier : chemin relatif, présence, taille en octets et SHA-256 ; il porte séparément les suppressions de fichiers suivis. Les permissions exécutables pertinentes sont consignées. Distinguer les changements indexés/non indexés dans le constat source ; la restauration conserve leur contenu mais les restitue comme modifications non indexées. Signaler cette limite avant transfert.

Calculer SHA-256 avec `shasum -a 256 "chemin"` sous macOS/POSIX ou `Get-FileHash -Algorithm SHA256 -LiteralPath "chemin"` sous PowerShell, sur chaque fichier inclus et sur le bundle. Vérifier les mêmes empreintes après transport. L’inventaire final accompagne le paquet hors du dépôt ; il n’inclut pas sa propre empreinte. Ne plus modifier la copie après calcul.

## Restaurer et comparer

Sur la cible, vérifier les empreintes avant ouverture des données, puis cloner le bundle dans un dossier inexistant :

```text
git clone mission.bundle Mission-ID-001
git -C Mission-ID-001 remote remove origin
```

Ce origin local ne sert qu’au clonage du bundle. Restaurer la branche enregistrée au SHA exact et les références nécessaires depuis le bundle après comparaison de leur inventaire ; ne pas se fier à la branche choisie par défaut lors du clone. Vérifier l’absence de remote et d’upstream après retrait. Avec le remote de mission autorisé, vérifier et conserver uniquement cette destination.

Appliquer ensuite les copies de fichiers et les suppressions inventoriées uniquement dans le nouveau dossier. Refuser chemins absolus, traversées `..`, collisions de casse et liens symboliques non qualifiés. Les fichiers de travail doivent retrouver les empreintes source exactes, indépendamment des réglages Git de fins de ligne.

Comparer HEAD, références nécessaires, liste des fichiers, empreintes, suppressions et différences locales attendues. Une omission, collision ou empreinte différente bloque la reprise dépendante. Recréer localement identité Git, accès et paramètres ; vérifier UTF-8, liens, accents et ouverture sur le poste cible. Ne pas réactiver automatiquement les outils.

Compléter le résultat de transfert sur la cible après comparaison. Ouvrir Codex et reprendre depuis le brief et POINT-REPRISE.md, sans la conversation d’origine. Garder le poste source jusqu’à validation humaine de la reprise ; aucune suppression de la source n’est incluse dans ce parcours.
