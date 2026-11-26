# Étape 14 – Documentation

Dans le terminal, partir d'une branche à jour et copier les fichiers fournis :

```bash
git switch main && git pull origin main
git switch -c feature/doc
cp -r <labo>/fournis/etape-14/. .
```

- `.github/copilot-instructions.md` complété par le format de documentation : docstrings Google en français, docstring de module ;
- `.github/workflows/ci.yml` : pylint exige désormais les docstrings de `mysystem.py` et `alerte_disque.py` ;
- `.github/agents/doc-keeper.agent.md` : l'agent qui maintient la documentation.

**`.github/copilot-instructions.md`**

```markdown
# Instructions Copilot – projet mysystem-copilot

- Python 3.13 : script/mysystem (psutil) ; environnement virtuel .venv.
- Dépendances : requirements.txt (exécution), requirements-dev.txt (lint, tests, doc).
- Lint : pylint script/mysystem/mysystem.py script/mysystem/alerte_disque.py.
- Tests : unittest dans script/mysystem/tests, lancés avec pytest script/mysystem.
- CI : .github/workflows/ci.yml, à garder au vert.
- Pas de dépendance nouvelle sans validation du tech lead.
- Commentaires et messages en français.
- Messages de commit en français, au format Conventional Commits (`type(portée): résumé`), 10 lignes au plus ;
  le corps explique pourquoi ce commit est nécessaire, pas ce qu'il modifie.

## Documentation du code
- Docstrings au format Google, en français : résumé d'une ligne, Args, Returns, Raises.
- Docstring de module en tête de chaque script : rôle, usage, variables d'environnement.
- Pas de docstring dans les fichiers de tests.
```

**`.github/workflows/ci.yml`**

```yaml
name: ci

on:
  push:
    branches: ['**']               # toutes les branches, jamais sur un tag
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  python:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: '3.13'
      - name: Dépendances
        run: pip install -r requirements-dev.txt
      - name: Lint
        run: |
          pylint script/mysystem/mysystem.py script/mysystem/alerte_disque.py   # docstrings exigées
          pylint --disable=missing-docstring script/mysystem/tests
      - name: Tests
        run: pytest script/mysystem
      - name: Exécution
        run: python script/mysystem/mysystem.py
```

**`.github/agents/doc-keeper.agent.md`**

```markdown
---
name: doc-keeper
description: Met à jour la documentation après chaque changement de code.
tools: ['read', 'search', 'edit']
---
Tu maintiens docs/ et README.md du projet mysystem-copilot.
- Compare le code modifié à la documentation existante.
- Mets à jour uniquement les sections devenues fausses.
- Chaque commande, option et variable d'environnement citée doit exister dans le code ou la CI.
- Ajoute une entrée dans CHANGELOG.md. Ne touche jamais au code.
```

Palette › « Developer: Reload Window ».

> **▶️ Dans Copilot**
> - **Préparer** : ouvrir `script/mysystem/mysystem.py` et tout sélectionner (Ctrl+A)
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Saisir** : `/docstrings` puis Entrée
> - **Ensuite** : relire le diff, Keep. Même chose pour `alerte_disque.py`. Dans le terminal : `pylint script/mysystem/mysystem.py script/mysystem/alerte_disque.py` doit donner 10/10.

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : Agent
> - **Joindre** : `#` puis `codebase`
> - **Saisir** : « Réécris README.md : il ne décrit que l'installation, le lint, l'exécution et les tests. Sections : présentation, installation (venv, requirements), mysystem.py avec l'option --json, alerte_disque.py (seuil, --dry-run, variables d'environnement, test avec un serveur SMTP local), qualité (pylint, pytest), CI, documentation MkDocs. Chaque commande citée doit exister. »
> - **Ensuite** : relire, Keep.

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : **doc-keeper**
> - **Saisir** : « mets à jour docs/ après l'ajout de l'option --json et du script d'alerte »
> - **Ensuite** : relire chaque modification, Keep ou Undo.

Dans le terminal : commiter, pousser, ouvrir la PR (`gh pr create --base main --fill`). La nouvelle CI doit être verte.

> **✔️ Vérifier**
>
> pylint donne 10/10 sans désactivation sur les deux scripts. Chaque commande, option et variable d'environnement citée dans le README existe vraiment.

## Proposition de correction


---

← [Étape 13 – Écrire un workflow avec Copilot : alerte planifiée](Étape-13-Écrire-un-workflow-avec-Copilot-alerte-planifiée) · [Accueil](Home)
