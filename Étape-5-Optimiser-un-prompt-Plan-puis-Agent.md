# Étape 5 – Optimiser un prompt, Plan puis Agent

### Optimiser le prompt

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : Plan (dans la liste des agents
> - à défaut, taper `/plan` devant la demande)
> - **Joindre** : rien
> - **Saisir** : « Ajoute une sortie JSON. »
> - **Ensuite** : lire le plan obtenu et les questions éventuelles, **ne pas** l'implémenter. Avec une demande aussi vague, Plan pose en général des questions (format, unités, sortie texte) ou prend des décisions seul : les noter.

Réécrire cette demande avec les 5 éléments : objectif, contexte, contraintes, format attendu, critère de fin. Puis la comparer avec la version fournie, `<labo>/fournis/etape-5/prompt-json.txt`, qui sert pour la suite. Elle ajoute l'occupation du disque, dont le script d'alerte de l'étape 8 aura besoin.

**`prompt-json.txt`**

```
Objectif : ajoute une option --json au fichier joint (script/mysystem/mysystem.py).
Contexte : réutilise les appels platform, ifaddr et psutil existants ; ajoute l'occupation du disque racine (psutil.disk_usage).
Contraintes : bibliothèque standard uniquement (argparse, json), sortie texte inchangée sans option.
Format : JSON indenté, clés architecture, machine, node, system, interfaces, memory, disk (total, used, percent).
Fin : pylint et pytest script/mysystem passent.
```

> **⚠️ Attention**
>
> Si ni Plan ni `/plan` ne sont disponibles : mettre à jour VS Code et Copilot Chat. En dernier recours, copier l'agent de secours fourni (`cp -r <labo>/fournis/etape-5/.github .`, puis « Developer: Reload Window ») et choisir **plan** dans la liste des agents : il pose ses questions puis rédige un plan, sans pouvoir modifier de fichier.

**`.github/agents/plan.agent.md`**

```markdown
---
name: plan
description: Prépare un plan d'implémentation sans modifier aucun fichier (secours si /plan est absent).
tools: ['read', 'search']
---
Tu prépares un plan, tu ne modifies rien.
- Pose d'abord les questions sur les décisions ambiguës, une par ligne.
- Puis rédige le plan : objectif, contexte repéré, étapes, hors périmètre,
  points de vigilance, critères de validation.
```

### Plan

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : Plan (ou `/plan`)
> - **Joindre** : `#` puis `mysystem.py`
> - **Saisir** : coller le contenu de `prompt-json.txt`
> - **Ensuite** : si Plan pose des questions, y répondre en cliquant les options proposées ou dans le chat, une ligne par question, avec les réponses ci-dessous. S'il n'en pose aucune, c'est que le prompt a déjà tout tranché : vérifier dans le plan que ces décisions y figurent bien :

```text
- sortie texte par défaut : oui, inchangée
- mémoire et disque : en octets, pourcentage tel que fourni par psutil
- disque : partition racine / uniquement
- interface lo : incluse
- dépendances : bibliothèque standard uniquement
```

> **💡 Astuce**
>
> Plan peut afficher une fenêtre **Allow Memory Changes?** pour créer `/memories/session/plan.md` : il range son plan dans la mémoire de session de Copilot, pas dans le dépôt. Répondre **Allow in this Session**
>
> `git status` ne montre aucun `plan.md`.

> **💡 Astuce**
>
> Pour obliger Plan à poser ses questions, ajouter à la fin du prompt : « Avant de rédiger le plan, pose-moi les questions sur les décisions ambiguës. »

Relire le plan comme une revue de conception : fichiers oubliés, étapes inutiles, tests manquants. Pour le corriger, répondre dans la **même conversation**, par exemple « ajoute un test qui relit la sortie --json avec json.loads ».

### Agent

> **▶️ Dans Copilot**
> - **Où** : même conversation
> - **Action** : bouton **Start Implementation** sous le plan
> - à défaut, **Agent** : Agent et **Saisir** : « implémente ce plan »
> - **Pendant la session** : chaque commande proposée attend votre approbation. En **refuser au moins une**, puis écrire dans le chat pourquoi.

> **▶️ Dans Copilot**
> - **À la fin** : relire chaque fichier de la liste des fichiers modifiés, au-dessus de la zone de saisie, puis Keep ou Undo
> - si les vérifications n'ont pas été lancées, **Saisir** : « lance pylint --disable=missing-docstring script/mysystem et pytest script/mysystem, et corrige jusqu'au vert ».

Dans le terminal : `git add -A && git commit -m "feat: option --json de mysystem" && git push origin feature/copilot`. La CI doit rester verte.

> **✔️ Vérifier**
>
> `python script/mysystem/mysystem.py --json | python -m json.tool` s'exécute sans erreur et contient `disk.percent`. Sans option, la sortie est identique à l'originale. `pytest -s script/mysystem` n'affiche plus la description de la machine.

## Proposition de correction


---

← [Étape 4 – Instructions de dépôt](Étape-4-Instructions-de-dépôt) · [Accueil](Home) · [Étape 6 – Prompts réutilisables](Étape-6-Prompts-réutilisables) →
