# Étape 6 – Prompts réutilisables

Copier les fichiers fournis, depuis la racine du projet : `cp -r <labo>/fournis/etape-6/. .` : `docstrings.prompt.md` (docstrings Google en français pour la sélection) et `tests-unitaires.prompt.md` (tests unitaires d'une fonction). Puis palette › « Developer: Reload Window ».

**`.github/prompts/docstrings.prompt.md`**

```markdown
---
name: docstrings
description: Ajoute les docstrings des fonctions sélectionnées
agent: agent
---
Ajoute une docstring Google à chaque fonction de la sélection, et à elles seules :
${selection}

- en français : résumé d'une ligne, puis Args, Returns et, si besoin, Raises
- ne modifie rien d'autre : ni le code, ni les autres fonctions du fichier
- sans docstring sur les fonctions de test
- si la sélection est vide, demande quelles fonctions documenter au lieu de traiter tout le fichier
```

**`.github/prompts/tests-unitaires.prompt.md`**

```markdown
---
name: tests-unitaires
description: Écrit les tests unitaires d'une fonction
argument-hint: nom de la fonction à tester, par exemple is_supported_os
agent: agent
---
Écris les tests unitaires de la fonction indiquée après la commande, définie dans ${file} :
- avec unittest, dans script/mysystem/tests/test_system.py
- un test par comportement : cas nominal, valeurs limites, type invalide
- sans modifier le code de production
- lance pytest script/mysystem et corrige jusqu'au vert
```

> **▶️ Dans Copilot**
> - **Préparer** : ouvrir `script/mysystem/mysystem.py` et sélectionner toute la fonction `is_enough_memory()`
> - **Où** : vue Chat, nouvelle conversation, et vérifier que la ligne sous la zone de saisie commence bien par **Local** (une nouvelle conversation peut revenir à Copilot)
> - **Agent** : sans importance, le prompt impose le mode Agent (`agent: agent` dans son en-tête)
> - **Saisir** : `/docstrings` puis Entrée
> - **Ensuite** : relire le diff, Keep ou Undo.

Si le format ne convient pas, modifier le texte de `.github/prompts/docstrings.prompt.md` (c'est du français, pas du code), annuler la modification (Undo) et relancer `/docstrings`.

> **▶️ Dans Copilot**
> - **Préparer** : garder `mysystem.py` ouvert (le prompt travaille sur le fichier ouvert)
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Saisir** : `/tests-unitaires is_supported_os` puis Entrée
> - **Ensuite** : approuver la commande `pytest` proposée par l'agent, relire le diff de `tests/test_system.py`, Keep.

> **⚠️ Attention**
>
> Les prompts ne sont proposés après `/` que dans une session **Local**. Si la commande n'apparaît pas, ne pas envoyer `/docstrings` quand même : le texte partirait comme une demande ordinaire et l'agent pourrait documenter tout le fichier. Vérifier **Local**, recharger la fenêtre, ou ouvrir `.github/prompts/docstrings.prompt.md` et cliquer le bouton ▷ de la barre de titre de l'éditeur (sélection toujours active dans `mysystem.py`)
>
> palette › « Chat: Run Prompt » fonctionne aussi.

> **✔️ Vérifier**
>
> `/docstrings` et `/tests-unitaires` apparaissent dans la liste des commandes après `/`, avec la description de leur en-tête. La docstring produite suit le format Google : résumé, Args, Returns. `pytest script/mysystem` est au vert.

## Proposition de correction


---

← [Étape 5 – Optimiser un prompt, Plan puis Agent](Étape-5-Optimiser-un-prompt-Plan-puis-Agent) · [Accueil](Home) · [Étape 7 – Agent personnalisé de tests](Étape-7-Agent-personnalisé-de-tests) →
