# Base par domaine ou écran

Chaque domaine ou écran possède une transcription de ticket et une analyse manuelle séparée. Lire d’abord [`00_index/README.md`](00_index/README.md), puis ouvrir le seul domaine concerné.

Le modèle d’un domaine est :

```text
<domaine-ou-ecran>/
├── README.md
├── us/
└── analyses/
```

`us/` contient des transcriptions régénérables ou des modèles de tickets. `analyses/` contient la lecture manuelle, les contradictions, les impacts et les questions. Les décisions restent dans `../decisions/`.
