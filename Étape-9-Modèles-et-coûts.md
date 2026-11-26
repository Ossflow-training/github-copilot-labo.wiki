# Étape 9 – Modèles et coûts

### Choisir un modèle

Seul, sans Copilot : pour chacune des 5 tâches, choisir un modèle disponible en région EU et justifier : rapidité, raisonnement, coût. Mise en commun.

| Tâche | Modèle choisi et justification |
|---|---|
| Expliquer l'ImportError de l'étape 3 |  |
| Écrire un test unitaire de `is_supported_os()` |  |
| Migrer `mysystem.py` de `ifaddr` vers `psutil.net_if_addrs()` |  |
| Revue de sécurité de `alerte_disque.py` |  |
| Résumer une pull request |  |

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local
> - **Agent** : Ask
> - **Modèle** : liste des modèles de la zone de saisie, à côté de la liste des agents
> - **Saisir** : la même demande dans deux nouvelles conversations, avec deux modèles différents, par exemple l'erreur de l'étape 3 suivie de « D'où vient cette erreur ? »
> - **Comparer** : réponse, temps, et consommation affichée dans le menu Copilot de la barre d'état (en bas à droite).

### Analyser un relevé de consommation

Seul, sans Copilot : relevé fictif de l'équipe sur 30 jours (1 AI Credit = 0,01 $). Identifier les 3 premiers postes de coût, puis proposer un budget mensuel pour l'équipe, avec ses alertes et deux bonnes pratiques d'économie.

| Poste | AI Credits sur 30 jours |
|---|---|
| Complétions et Next Edit Suggestions (8 personnes) | 0 |
| Chat Ask et Plan, modèles légers | 4 200 |
| Mode Agent, modèle de raisonnement par défaut | 21 500 |
| Cloud agent : 46 sessions | 18 300 |
| Revue automatique sur toutes les PR, brouillons compris, effort Balanced | 15 600 |
| Copilot CLI dans Actions, déclenché sur chaque push | 9 800 |

> **✔️ Vérifier**
>
> Le budget proposé couvre la consommation actuelle réduite par les économies choisies, et prévoit des alertes avant le plafond.

## Proposition de correction


---

← [Étape 8 – Script d'alerte par mail sur l'occupation du disque](Étape-8-Script-d-alerte-par-mail-sur-l-occupation-du-disque) · [Accueil](Home) · [Étape 10 – Revue de code](Étape-10-Revue-de-code) →
