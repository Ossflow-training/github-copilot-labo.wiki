# Étape 3 – Ask : comprendre le projet

Toutes les questions se posent dans la vue Chat, session Local, avec l'agent **Ask**, chacune dans une **nouvelle conversation** (Ctrl+L). Pour chaque réponse, regarder ce que Copilot a lu :

- **sans fichier joint** : déplier la ligne « Used N references » (ou les étapes « Searched… », « Read… ») en haut de la réponse ;
- **avec un fichier joint** : il apparaît comme une étiquette dans la question ;
- en cas de doute : palette › « Developer: Show Chat Debug View » montre le prompt complet envoyé.

> **▶️ Dans Copilot**
> - **Agent** : Ask
> - **Joindre** : rien
> - **Saisir** : « Que vérifie is_enough_memory() ? »
> - **Regarder** : les références de la réponse.

> **▶️ Dans Copilot**
> - **Agent** : Ask, nouvelle conversation
> - **Joindre** : `#` puis `mysystem.py`
> - **Saisir** : « Que vérifie is_enough_memory() ? Pourquoi 65 est-il refusé alors que 64 et 66 sont acceptés ? »
> - **Comparer** avec la réponse précédente.

> **▶️ Dans Copilot**
> - **Agent** : Ask, nouvelle conversation
> - **Joindre** : `#` puis `codebase` dans la liste (recherche dans tout le projet)
> - **Saisir** : « où est récupérée la mémoire disponible ? »

Provoquer une erreur réelle, dans le terminal : `python script/mysystem/tests/test_system.py`. Copier les lignes d'erreur affichées.

> **▶️ Dans Copilot**
> - **Agent** : Ask, nouvelle conversation
> - **Saisir** : coller l'erreur, puis à la ligne (Maj+Entrée) « D'où vient cette erreur et comment lancer correctement ces tests ? »

Observer un défaut, dans le terminal : `python script/mysystem/mysystem.py` (les adresses IPv6 s'affichent sous forme de tuple, par exemple `('::1', 0, 0)/128`).

> **▶️ Dans Copilot**
> - **Agent** : Ask, nouvelle conversation
> - **Joindre** : `mysystem.py`
> - **Saisir** : « Pourquoi certaines adresses IPv6 s'affichent-elles sous forme de tuple ? »

> **✔️ Vérifier**
>
> Chaque réponse s'appuie sur les bons fichiers (références, étiquettes ou Chat Debug View). Vérifier soi-même chaque affirmation dans le code.

## Proposition de correction


---

← [Étape 2 – Configuration d'équipe](Étape-2-Configuration-d-équipe) · [Accueil](Home) · [Étape 4 – Instructions de dépôt](Étape-4-Instructions-de-dépôt) →
