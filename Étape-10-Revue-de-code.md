# Étape 10 – Revue de code

### Revue locale dans VS Code

Dans le terminal, partir d'une branche à jour :

```bash
git switch main && git pull origin main
git switch -c feature/uptime
```

Ouvrir `<labo>/fournis/etape-10/get_uptime.py` (à ne pas copier dans le projet). Dans `script/mysystem/mysystem.py` : ajouter la ligne `import subprocess` avec les autres imports, coller la fonction `get_uptime()` juste avant la fonction d'affichage texte (celle que `main()` appelle sans `--json` : `print_text()` dans la solution, son nom peut varier chez vous), puis ajouter la ligne `print(f"Uptime : {get_uptime():.0f} s")` à la fin de cette fonction. La fonction lance volontairement une commande shell (`shell=True`) pour lire un simple fichier, sans annotation de type : pylint ne le signale pas, la revue doit le faire. Ne pas ajouter de commentaire qui signale le défaut, Copilot le lirait pendant la revue. Ne pas commiter.

**`get_uptime.py`**

```python
import subprocess


def get_uptime():
    sortie = subprocess.run("cat /proc/uptime", shell=True,
                            capture_output=True, text=True, check=True)
    return float(sortie.stdout.split()[0])
```

> **▶️ Dans Copilot**
> - **Où** : vue Contrôle de code source (icône de branche de la barre d'activité, ou Ctrl+Maj+G)
> - **Action** : clic droit sur la section **Changes** › **Review**
> - **Ensuite** : lire les remarques, affichées dans le fichier et dans l'onglet Problems
> - une remarque sans correction proposée n'a qu'un bouton **Discard** pour la fermer
> - si une correction de code est proposée, un bouton permet aussi de l'appliquer. Noter si le `shell=True` est signalé.

> **▶️ Dans Copilot**
> - **Faire corriger** : placer le curseur dans `get_uptime()`
> - **Où** : chat inline, Ctrl+I dans l'éditeur
> - **Saisir** : « corrige la remarque de revue : lis /proc/uptime directement avec open et with, sans sous-processus, et gère OSError »
> - **Ensuite** : relire le diff, l'accepter (Accept ou Keep). Selon la version, l'ampoule (Ctrl+.) sur la ligne propose aussi une correction par Copilot.

### Revue sur la pull request

Remettre la fonction fournie telle quelle (annuler les corrections appliquées), puis dans le terminal :

```bash
git add script/mysystem/mysystem.py && git commit -m "feat: affichage de l'uptime"
git push -u origin feature/uptime
gh pr create --base main --title "Affichage de l'uptime" --body ""
```

> **▶️ Dans Copilot**
> - **Où** : github.com, page de la pull request
> - **Description** : onglet **Conversation**, première carte (« No description provided. ») › **⋯** › **Edit** › icône Copilot de la barre d'outils du champ › **Summary**, puis **Update comment**
> - **Revue** : panneau **Reviewers** à droite › **Copilot**
> - **Ensuite** : attendre la revue (moins d'une minute en général).

> **💡 Astuce**
>
> Pas d'icône Copilot dans la barre d'outils : la politique « Copilot in GitHub.com » n'est pas activée pour votre compte ou l'organisation.

Lire la revue : type de revue, commentaire de synthèse, gravité de chaque commentaire. Sur une suggestion de code, cliquer **Commit suggestion**.

### Revue automatique et consignes

Sur github.com : Settings › Rulesets › New ruleset › New branch ruleset ; nom `revue-copilot`, Enforcement Status **Active**, Target branches › Add target › **Include default branch**, cocher **Automatically request Copilot code review** ; laisser décochées **Review new pushes** et **Review draft pull requests** ; Create.

Copier la consigne de revue fournie sur la branche de la PR, dans le terminal :

```bash
cp <labo>/fournis/etape-10/.github/instructions/revue-python.instructions.md .github/instructions/
git add .github && git commit -m "docs: consignes de revue du code Python" && git push
```

**`.github/instructions/revue-python.instructions.md`**

```markdown
---
applyTo: "script/**/*.py"
---
Lors d'une revue de code de ce dossier :
- Signaler tout fichier ouvert sans `with`, et toute lecture système sans gestion d'OSError.
- Signaler tout os.system, subprocess avec shell=True, except nu ou exception avalée.
- Signaler tout mot de passe, jeton ou adresse de serveur écrit en dur.
- Vérifier les conversions d'unités (octets, Go, pourcentages).
- Ne pas commenter la mise en forme : seul le fond compte.
- Pour chaque remarque, proposer la correction sous forme de suggestion de code applicable.
```

> **▶️ Dans Copilot**
> - **Où** : github.com, page de la PR
> - **Action** : panneau Reviewers › icône **Re-request review** à côté de Copilot
> - **Comparer** les remarques avec celles de la première revue : avec la consigne, chaque remarque doit proposer une suggestion de code applicable (**Commit suggestion**).

> **✔️ Vérifier**
>
> La revue de Copilot apparaît comme **Commented** : elle ne valide ni ne bloque la PR. Avec la consigne, le `shell=True` est signalé explicitement, avec une suggestion applicable. La CI reste verte : pylint ne voit pas ce défaut.

## Proposition de correction


---

← [Étape 9 – Modèles et coûts](Étape-9-Modèles-et-coûts) · [Accueil](Home) · [Étape 11 – Cloud agent : de l'issue à la pull request](Étape-11-Cloud-agent-de-l-issue-à-la-pull-request) →
