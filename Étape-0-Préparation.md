# Étape 0 – Préparation

Créer le dépôt d'exercice à partir du dépôt du projet `mysystem-copilot`, qui contient déjà la **CI de départ**, préparer l'environnement Python, puis vérifier que Copilot fonctionne dans VS Code. Dans un terminal :

```bash
# dépôt vide créé dans l'organisation, sans README
git clone <url-du-depot>/mysystem-copilot.git && cd mysystem-copilot
git remote set-url origin git@github.com:<organisation>/mysystem-copilot-<prenom>.git
git push -u origin main
gh repo edit --enable-issues   # onglet Issues, utile à l'étape 11

# environnement Python
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt

# branche de travail pour les premières étapes
git switch -c feature/copilot
code .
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
        run: pylint --disable=missing-docstring script/mysystem
      - name: Tests
        run: pytest script/mysystem
      - name: Exécution
        run: python script/mysystem/mysystem.py
```

> **💡 Astuce**
>
> `git remote set-url` redirige `origin`, qui pointait vers le dépôt source après le clone, vers votre dépôt de l'organisation. Si l'onglet **Issues** n'apparaît pas sur github.com : Settings › General › Features › cocher **Issues**.

La CI du dépôt vérifie le script Python (pylint, pytest, exécution) à chaque push et sur chaque pull request vers `main`.

Dans VS Code : palette › « Python: Select Interpreter » › choisir `.venv`. Puis activer la session **Local**, nécessaire aux prompts, instructions et agents du dépôt :

- paramètres (Ctrl+virgule, ou Fichier › Préférences › Paramètres), onglet **Utilisateur**, rechercher `localAgent`, cocher `chat.editor.localAgent.enabled` (réglage expérimental) ;
- palette de commandes › « Developer: Reload Window » ;
- ouvrir la vue Chat (Ctrl+Alt+I, ou palette › « Chat: Open Chat »), nouvelle conversation (Ctrl+L) : sous la zone de saisie, la ligne commence par la cible de session (**Copilot** par défaut) ; cliquer dessus et choisir **Local**. Les deux éléments suivants de la ligne sont le déroulement (**Interactive** : l'agent vous consulte) et le niveau d'approbation (**Manual permissions** : chaque outil ou commande demande votre accord) ;
- indexer le projet pour la recherche de Copilot (`#codebase`, étape 3) : menu Copilot de la barre d'état › **Codebase Semantic Index** › **Index?**, puis attendre que l'état passe à indexé.

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local
> - **Agent** : Ask
> - **Saisir** : « Résume en trois lignes ce que contient ce dépôt. »
> - **Attendu** : une réponse qui parle de `script/mysystem/mysystem.py` et de ses tests.

> **✔️ Vérifier**
>
> Onglet **Actions** du dépôt sur github.com : le workflow **ci** est au vert. Dans VS Code : l'icône Copilot de la barre d'état n'affiche aucune erreur, la ligne sous la zone de saisie du chat commence par **Local**, le menu Copilot de la barre d'état n'affiche plus « Not indexed », et la liste des agents propose Ask, Plan et Agent (sinon : mettre à jour VS Code et l'extension GitHub Copilot Chat, puis « Developer: Reload Window »).

> **⚠️ Attention**
>
> Si Copilot ne répond pas : menu Copilot de la barre d'état (compte, licence), puis palette de commandes › « GitHub Copilot: Collect Diagnostics » (connexion, proxy, certificats).

## Proposition de correction


---

[Accueil](Home) · [Étape 1 – Prise en main de l'interface](Étape-1-Prise-en-main-de-l-interface) →
