# Prompt temporaire — reprise sur l'autre appareil

Ce fichier sert uniquement à transférer les consignes de reprise. Il est suivi par Git pour être disponible sur l'autre appareil. **Après l'exécution et la vérification des corrections, supprimer ce fichier sur l'autre appareil, puis inclure sa suppression dans le commit et le push de livraison.** S'il reste du travail, le conserver jusqu'à la reprise suivante ; ne pas le supprimer avant d'avoir transféré l'avancement dans le plan de suivi.

## Contrôle du clone

La différence de taille entre les deux postes n'est pas un écart de contenu. Avant l'ajout de ce fichier, le poste source comptait 202 fichiers suivis et 471 178 octets de contenu ; son dossier `.git` occupait environ 2,0 Mo avec 420 objets Git non compactés. Un clone frais peut avoir `.git` autour de 536 Ko et le dossier entier autour de 1,6 Mo grâce au stockage compact de Git et aux différences d'allocation du système de fichiers. **Ne pas chercher à faire correspondre les valeurs `du` entre laptops.** Après l'ajout de ce prompt, le nombre et le poids logique augmentent ; vérifier l'égalité des révisions Git, le statut, les fichiers suivis et leur contenu, pas une ancienne taille.

Si ce fichier n'est pas encore présent sur l'autre appareil, récupérer d'abord la dernière version de `origin/main` ou lire le fichier sur GitHub. Préserver tout changement local déjà présent.

## Message 1 — Codex en mode normal, modèle GPT-6 Sol

> Dans le projet local `PRODUIT - TEMPLATE`, vérifie que `origin` désigne `https://github.com/AddriPB/Produit-TEMPLATE.git`. Inspecte l'état Git actuel sans modifier les fichiers. Récupère ensuite `origin/main`. J'autorise explicitement à remplacer **uniquement** `EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md`, dans l'index et dans le dossier de travail, par sa version de `origin/main`. Préserve tous les autres fichiers et changements locaux. Ne fais aucun reset global, clean, rebase ou pull susceptible d'écraser d'autres modifications. Relis le fichier importé, vérifie son identité avec le blob distant et indique la révision distante ainsi que l'état Git restant. Ne commence pas les corrections fonctionnelles dans ce message. Une fois cette étape finie, demande-moi de passer en `/plan` et d'envoyer le Message 2 ci-dessous.

La commande Git visée pour le seul fichier, après vérification du dépôt et récupération du distant, est :

```sh
git restore --source=origin/main --staged --worktree -- EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md
```

## Message 2 — Codex en `/plan`, modèle GPT-6 Sol

> Lis `AGENTS.md`, `README.md`, `REPRISE.md` et `EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md`. Inspecte l'état du dépôt de ce laptop et les modifications locales préservées. Analyse les corrections encore ouvertes des lots 1 à 3 et le cadrage Hermès + Codex ; vérifie les faits disponibles dans le template. Le dépôt Logistique n'est pas présent : utilise les constats conservés comme historique d'audit, sans prétendre relire le produit réel ni en inventer les règles. Prépare un plan décisionnel, priorisé et vérifiable. Respecte le produit fictif, les exemples, les contrats documentaires, les droits inactifs et les limites Windows non testées. En `/plan`, ne modifie aucun fichier. Après présentation du plan, attends mon passage en mode normal pour l'exécution.

## Après validation du plan — Codex en mode normal, GPT-6 Sol

> Exécute le plan validé jusqu'aux contrôles et à la livraison. Actualise le suivi dans `EN_COURS_DE_TRAITEMENT/2026-09-25_corrections-template/README.md` au fil du travail pour résister à une interruption de quota. Une fois le travail terminé et vérifié, supprime `PROMPT-REPRISE-AUTRE-DEVICE-TEMPORAIRE.md` sur cet appareil ; assure-toi que les consignes et l'avancement encore utiles sont conservés dans les documents permanents. Inclue cette suppression dans le commit de livraison, pousse vers le dépôt personnel autorisé et vérifie l'alignement local/distant. Si le travail reste incomplet, conserve ce fichier et consigne précisément l'état de reprise au lieu d'affirmer qu'il est terminé.

Le clone Git ne transporte pas l'historique de conversation Codex. Ces messages permettent de reprendre le travail avec un nouvel agent sans recopier le dépôt professionnel ni ses sessions.
