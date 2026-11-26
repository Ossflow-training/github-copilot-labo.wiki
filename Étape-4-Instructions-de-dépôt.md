# Étape 4 – Instructions de dépôt

Copier les fichiers fournis, depuis la racine du projet : `cp -r <labo>/fournis/etape-4/. .` : `.github/copilot-instructions.md` (règles générales du projet), `.github/instructions/python.instructions.md` (règles du code Python, appliquées à `script/**/*.py`), `.github/commit-message.md` (règles des messages de commit) et `.vscode/settings.json` (celui de l'étape 2, plus un réglage pour les messages de commit). Puis palette › « Developer: Reload Window ».

**`.github/copilot-instructions.md`**

```markdown
# Instructions Copilot – projet mysystem-copilot

- Python 3.13 : script/mysystem (psutil, ifaddr) ; environnement virtuel .venv.
- Dépendances : requirements.txt (exécution), requirements-dev.txt (lint, tests, doc).
- Lint : pylint --disable=missing-docstring script/mysystem.
- Tests : unittest dans script/mysystem/tests, lancés avec pytest script/mysystem.
- CI : .github/workflows/ci.yml, à garder au vert.
- Pas de dépendance nouvelle sans validation du tech lead.
- Commentaires et messages en français.
- Messages de commit en français, au format Conventional Commits (`type(portée): résumé`), 10 lignes au plus ;
  le corps explique pourquoi ce commit est nécessaire, pas ce qu'il modifie.
```

**`.github/instructions/python.instructions.md`**

```markdown
---
applyTo: "script/**/*.py"
description: Conventions du code Python
---
- Annotations de type sur chaque fonction.
- Fichiers ouverts avec `with`, encodage explicite ; gérer OSError sur les lectures système.
- Pas de os.system, ni de subprocess avec shell=True.
- Pas d'except nu ni d'exception avalée en silence.
- Aucun affichage ni traitement au chargement du module : tout passe par main().
```

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : Ask
> - **Joindre** : `mysystem.py` (c'est ce qui déclenche les règles Python)
> - **Saisir** : « écris une fonction get_uptime() qui lit l'uptime dans /proc/uptime »
> - **Regarder** : la fonction utilise-t-elle `with`, des annotations de type, une gestion d'OSError ? Les fichiers d'instructions figurent-ils dans les références ?

Couper les instructions : paramètres (Ctrl+virgule), rechercher `useInstructionFiles`, décocher **GitHub › Copilot › Chat › Code Generation: Use Instruction Files**.

> **▶️ Dans Copilot**
> - **Même question** dans une nouvelle conversation, même agent, même fichier joint
> - **Comparer** les deux fonctions.

> **💡 Astuce**
>
> Si le réglage est introuvable dans votre version, retirer temporairement les instructions, puis les remettre après la comparaison :

```bash
mkdir -p /tmp/instr && mv .github/copilot-instructions.md .github/instructions /tmp/instr/
# … nouvelle conversation, même question …
mv /tmp/instr/copilot-instructions.md /tmp/instr/instructions .github/
```

Recocher **Use Instruction Files** après la comparaison.

Messages de commit : les règles de l'équipe sont dans `copilot-instructions.md` (pour l'agent et le cloud agent) et dans `.github/commit-message.md`. Le bouton étincelles du Contrôle de code source ne lit pas forcément `copilot-instructions.md` : le `.vscode/settings.json` fourni lui désigne ce fichier.

**`.github/commit-message.md`**

```markdown
# Messages de commit

- Format Conventional Commits, en français : `type(portée): résumé`
  (types : feat, fix, docs, test, refactor, ci, chore).
- 10 lignes au plus : un titre de 72 caractères maximum, une ligne vide, puis un corps court.
- Le corps explique pourquoi ce commit est nécessaire (problème, besoin, décision),
  pas ce qu'il modifie : le diff le montre déjà.
```

```json
"github.copilot.chat.commitMessageGeneration.instructions": [
  { "file": ".github/commit-message.md" }
]
```

> **▶️ Dans Copilot**
> - **Où** : vue Contrôle de code source (icône de branche de la barre d'activité, ou Ctrl+Maj+G)
> - **Action** : indexer les fichiers de cette étape (**+**), puis cliquer l'icône **étincelles** du champ de message
> - **Regarder** : un titre `type(portée): résumé`, un corps qui explique pourquoi, 10 lignes au plus.

Corriger le message si besoin, commiter, pousser.

> **✔️ Vérifier**
>
> Le message de commit généré suit les règles : titre Conventional Commits de 72 caractères au plus, corps qui dit pourquoi, 10 lignes au plus. Avec les instructions, la fonction ouvre le fichier avec `with`, porte des annotations de type et gère `OSError`
>
> les fichiers d'instructions apparaissent dans les références. Palette › « Developer: Show Chat Debug View » : les instructions font partie du prompt envoyé.

## Proposition de correction


---

← [Étape 3 – Ask : comprendre le projet](Étape-3-Ask-comprendre-le-projet) · [Accueil](Home) · [Étape 5 – Optimiser un prompt, Plan puis Agent](Étape-5-Optimiser-un-prompt-Plan-puis-Agent) →
