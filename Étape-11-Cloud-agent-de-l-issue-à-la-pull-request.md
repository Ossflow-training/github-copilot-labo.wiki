# Étape 11 – Cloud agent : de l'issue à la pull request

### Préparer l'environnement

Le fichier `copilot-setup-steps.yml` n'est lu que sur la branche par défaut : le copier sur **main**, dans le terminal.

```bash
git switch main && git pull origin main
cp -r <labo>/fournis/etape-11/. .
git add .github && git commit -m "ci: environnement du cloud agent" && git push origin main
```

**`.github/workflows/copilot-setup-steps.yml`**

```yaml
name: "Copilot Setup Steps"

on:
  workflow_dispatch:
  push:
    paths: [.github/workflows/copilot-setup-steps.yml]
  pull_request:
    paths: [.github/workflows/copilot-setup-steps.yml]

jobs:
  copilot-setup-steps:             # ce nom est obligatoire
    runs-on: ubuntu-latest
    timeout-minutes: 30            # 59 au maximum
    permissions:
      contents: read               # le strict nécessaire : Copilot a son propre jeton
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: '3.13'
      - name: Dépendances Python
        run: pip install -r requirements-dev.txt
```

Sur github.com : onglet **Actions** › workflow **Copilot Setup Steps** › **Run workflow**. Vérifier qu'il passe.

### Rédiger et assigner l'issue

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : Ask
> - **Joindre** : `mysystem.py`
> - **Saisir** : « Aide-moi à rédiger une issue prête pour l'agent : la sortie texte affiche la mémoire sous la forme svmem(...), illisible
> - je veux le total et la mémoire disponible en Go. Sections : contexte, travail attendu, critères d'acceptation, fichiers concernés, commandes de vérification, hors périmètre. »
> - **Ensuite** : relire et corriger le texte proposé.

Sur github.com : onglet **Issues** › **New issue**, titre « Mémoire illisible dans la sortie texte », coller le texte, **Create**.

> **▶️ Dans Copilot**
> - **Où** : github.com, page de l'issue
> - **Action** : **Assignees** › **Copilot**
> - **Suivre** : onglet **Agents** du dépôt, jusqu'à l'ouverture de la pull request.

### Relire et faire corriger

> **▶️ Dans Copilot**
> - **Où** : github.com, pull request ouverte par Copilot
> - **Action** : onglet **Files changed** pour relire le diff, puis, dans le bloc de fusion en bas de la PR, **Approve and run workflows** pour lancer la CI.

> **▶️ Dans Copilot**
> - **Où** : même PR, onglet Conversation
> - **Saisir** dans un commentaire : « @copilot affiche aussi le pourcentage de mémoire utilisée, et ajoute le test correspondant »
> - **Ensuite** : attendre la réaction « yeux » puis les nouveaux commits, les relire, demander la revue (Reviewers › Copilot), puis fusionner.

> **✔️ Vérifier**
>
> La PR est liée à l'issue, la CI est verte, et `python script/mysystem/mysystem.py` affiche une ligne du type « Mémoire : 32.4 Go au total, 11.0 Go disponibles (66 % utilisés) ».

## Proposition de correction


---

← [Étape 10 – Revue de code](Étape-10-Revue-de-code) · [Accueil](Home) · [Étape 12 – Comprendre et corriger un échec de CI](Étape-12-Comprendre-et-corriger-un-échec-de-CI) →
