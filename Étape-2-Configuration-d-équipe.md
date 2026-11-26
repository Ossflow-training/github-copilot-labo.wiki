# Étape 2 – Configuration d'équipe

Copier le fichier fourni, depuis la racine du projet : `cp -r <labo>/fournis/etape-2/. .`

Le fichier `.vscode/settings.json` fourni reprend l'exemple vu en cours, adapté au projet. L'ouvrir et retrouver le réglage qui produit chacun de ces effets :

- complétions coupées dans la prose et les fichiers `.env` ;
- `pytest`, `pylint` et l'exécution de `mysystem.py` lancés par l'agent sans confirmation ;
- suppression, accès réseau, `pip install` et `git push` toujours soumis à approbation ;
- réponses du chat en français ;
- session **Local** affichée dans Session Target (`chat.editor.localAgent.enabled`, réglage expérimental), pour toute l'équipe.

**`.vscode/settings.json`**

```json
{
  // Session Local : nécessaire pour les prompts /nom (réglage expérimental, VS Code 1.143)
  "chat.editor.localAgent.enabled": true,
  // Complétions partout, sauf dans la prose et les fichiers de secrets
  "github.copilot.enable": {
    "*": true,
    "markdown": false,
    "plaintext": false,
    "dotenv": false
  },
  // Next Edit Suggestions : propage une modification dans le fichier
  "github.copilot.nextEditSuggestions.enabled": true,
  // Agent : demande confirmation après 25 appels au modèle
  "chat.agent.maxRequests": 25,
  // Terminal : lint, tests et exécution du script sans confirmation ; commandes risquées toujours soumises
  "chat.tools.terminal.autoApprove": {
    "pytest": true,
    "pylint": true,
    "python script/mysystem/mysystem.py": true,
    "/^git (status|diff|log)\\b/": true,
    "rm": false,
    "curl": false,
    "pip install": false,
    "git push": false
  },
  // Convention d'équipe : réponses en français
  "github.copilot.chat.localeOverride": "fr"
}
```

Palette de commandes › « Developer: Reload Window », puis vérifier que la ligne sous la zone de saisie du chat commence toujours par **Local**.

Ouvrir les paramètres (Ctrl+virgule, ou Fichier › Préférences › Paramètres), onglet **Espace de travail** : les réglages du fichier y apparaissent, marqués d'un trait bleu.

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : Agent
> - **Saisir** : « lance pytest script/mysystem puis supprime le dossier .pytest_cache »
> - **Attendu** : `pytest` s'exécute sans demande de confirmation
> - pour la suppression, Copilot demande une approbation : la **refuser**.

Dans le terminal : commiter et pousser, puis ouvrir une pull request vers `main`.

```bash
git add .vscode && git commit -m "chore: configuration Copilot de l'équipe"
git push origin feature/copilot
gh pr create --base main --fill
```

> **✔️ Vérifier**
>
> `pytest` est passé sans confirmation, la suppression a été demandée puis refusée : le dossier `.pytest_cache/` existe toujours.

## Proposition de correction


---

← [Étape 1 – Prise en main de l'interface](Étape-1-Prise-en-main-de-l-interface) · [Accueil](Home) · [Étape 3 – Ask : comprendre le projet](Étape-3-Ask-comprendre-le-projet) →
