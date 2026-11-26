# Étape 13 – Écrire un workflow avec Copilot : alerte planifiée

Dans le terminal, partir d'une branche à jour et copier les règles des workflows fournies :

```bash
git switch main && git pull origin main
git switch -c feature/alerte-planifiee
cp -r <labo>/fournis/etape-13/. .
```

**`.github/instructions/workflows.instructions.md`**

```markdown
---
applyTo: ".github/workflows/*.yml"
---
- Déclarer des permissions minimales au niveau de chaque job.
- Épingler les actions tierces par SHA complet, avec la version en commentaire.
- Ne jamais insérer ${{ github.event.* }} ni ${{ secrets.* }} dans un run : passer par env.
- Utiliser pull_request, jamais pull_request_target, pour du code non fiable.
- Reprendre l'installation de la CI existante (.github/workflows/ci.yml) : Python 3.13, requirements.txt.
```

Palette › « Developer: Reload Window ».

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : Agent
> - **Joindre** : `alerte_disque.py`
> - **Saisir** : « Crée .github/workflows/alerte-disque.yml : chaque jour ouvré à 7 h UTC et à la demande avec un seuil en paramètre (80 par défaut), lancer alerte_disque.py. Configuration SMTP dans des secrets ALERTE_SMTP_*, adresses dans des variables ALERTE_DE et ALERTE_A
> - sans serveur SMTP configuré, lancer avec --dry-run. »
> - **Ensuite** : relire le fichier créé (permissions, versions des actions, `${{ }}` dans les `run`), Keep.

Dans le terminal : `actionlint .github/workflows/alerte-disque.yml`. Commiter, pousser, ouvrir la PR et la fusionner. Puis sur github.com : onglet **Actions** › **alerte-disque** › **Run workflow**, avec un seuil de `1`.

> **✔️ Vérifier**
>
> `actionlint` ne signale rien. L'exécution manuelle affiche l'aperçu du mail dans le log (mode `--dry-run`, aucun secret SMTP n'étant configuré).

## Proposition de correction


---

← [Étape 12 – Comprendre et corriger un échec de CI](Étape-12-Comprendre-et-corriger-un-échec-de-CI) · [Accueil](Home) · [Étape 14 – Documentation](Étape-14-Documentation) →
