# Étape 7 – Agent personnalisé de tests

Copier le fichier fourni, depuis la racine du projet : `cp -r <labo>/fournis/etape-7/. .` : l'agent `test-specialist` écrit et répare les tests sans toucher au code de production. Puis palette › « Developer: Reload Window ».

**`.github/agents/test-specialist.agent.md`**

```markdown
---
name: test-specialist
description: Écrit et répare les tests unitaires sans modifier le code de production.
tools: ['read', 'search', 'edit', 'terminal']
---
Tu es spécialiste des tests du projet mysystem-copilot.
- Utilise unittest ; les tests sont dans script/mysystem/tests/.
- Ne modifie jamais les fichiers hors de script/mysystem/tests/.
- Un test par comportement, avec un nom qui le décrit.
- Isole le réseau, le disque et le SMTP avec unittest.mock : aucun test ne dépend de la machine.
- Lance pytest script/mysystem après chaque modification et corrige jusqu'au vert.
- Si un test révèle un comportement surprenant du code, signale-le au lieu d'adapter le test.
```

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : **test-specialist** (dans la liste des agents, sous Ask, Plan et Agent)
> - **Saisir** : « complète les tests de is_enough_memory() dans script/mysystem/tests/test_system.py : valeurs limites et types invalides »
> - **Ensuite** : approuver `pytest` quand il le propose, relire le diff, Keep.

Dans le terminal : `git status`, puis commiter et pousser les tests.

> **✔️ Vérifier**
>
> `git status` ne montre que des fichiers sous `script/mysystem/tests/`. `pytest script/mysystem` est au vert.

> **💬 À débattre**
>
> Les tests font apparaître la règle `memory == 65` : 64 et 66 sont acceptés, 65 refusé. Bug ou règle métier ? Un bon agent le **signale** au lieu d'adapter le test ou le code.

## Proposition de correction


---

← [Étape 6 – Prompts réutilisables](Étape-6-Prompts-réutilisables) · [Accueil](Home) · [Étape 8 – Script d'alerte par mail sur l'occupation du disque](Étape-8-Script-d-alerte-par-mail-sur-l-occupation-du-disque) →
