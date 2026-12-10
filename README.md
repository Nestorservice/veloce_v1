# Veloce v1

Prototype Python pour explorer la migration d’un projet PHP vers un backend Go et une interface Flutter. L’orchestrateur recherche les fichiers PHP dans un espace de travail configuré, les répartit par lots et demande à un modèle de proposer une traduction. Le pipeline comporte des contrôles de compilation Go et d’analyse Flutter. Les résultats générés restent à relire pour vérifier leur comportement par rapport à la source.

## Dans le dépôt

- `main.py` : point d’entrée de l’orchestration.
- `veloce/` : configuration, traitement des lots, génération et vérifications.
- `tests/` : suite de tests.
- `requirements.txt` : dépendances Python.

**Attention :** le pipeline complet écrit des fichiers et peut pousser des changements vers `origin/main`. Ne le lancez pas sur un dépôt de production. Relisez d’abord les réglages et l’automatisation Git ; n’utilisez qu’une copie isolée et du code que vous êtes autorisé à transmettre au service IA. Ne commitez jamais les identifiants de service.
