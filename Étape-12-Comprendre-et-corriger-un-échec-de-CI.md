# Étape 12 – Comprendre et corriger un échec de CI

Provoquer un échec, dans le terminal : la commande `sed` remplace dans `is_enough_memory()` la condition `memory > 32` par `memory >= 32`.

```bash
git switch main && git pull origin main
git switch -c feature/seuil
sed -i 's/memory > 32/memory >= 32/' script/mysystem/mysystem.py
git commit -am "fix: seuil de mémoire inclusif" && git push -u origin feature/seuil
gh pr create --base main --fill
```

> **▶️ Dans Copilot**
> - **Où** : github.com, page de la PR, bloc des checks en bas
> - **Action** : « … » à côté du check en échec › **Explain error**
> - **Saisir** dans le chat qui s'ouvre : « Pourquoi ce workflow a-t-il échoué ? », puis « Que puis-je faire pour corriger ce problème ? »

> **▶️ Dans Copilot**
> - **Où** : github.com, page du job en échec (lien **Details** du check)
> - **Action** : **Fix with Copilot**
> - **Ensuite** : attendre le commit poussé sur la branche, puis le relire dans l'onglet **Files changed** de la PR.

> **✔️ Vérifier**
>
> La cause annoncée apparaît vraiment dans le log : `test_memory` échoue sur la valeur 32 (et `test_limite_32_refusee`, si les tests de l'étape 7 ont été fusionnés).

> **💬 À débattre**
>
> Copilot a-t-il corrigé le code, ou modifié le test pour accepter 32 ? Qui décide de la règle : le test, le code, ou le métier ?

## Proposition de correction


---

← [Étape 11 – Cloud agent : de l'issue à la pull request](Étape-11-Cloud-agent-de-l-issue-à-la-pull-request) · [Accueil](Home) · [Étape 13 – Écrire un workflow avec Copilot : alerte planifiée](Étape-13-Écrire-un-workflow-avec-Copilot-alerte-planifiée) →
