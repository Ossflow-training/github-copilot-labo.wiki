# Labo GitHub Copilot

*De l'IDE aux agents, sur le projet Python mysystem-copilot*

Projet fil rouge : le script Python `mysystem` (script/mysystem/mysystem.py), qui décrit la machine, avec une CI de départ fournie. Pendant le labo, Copilot y ajoute une sortie JSON puis un script d'alerte par mail quand le disque est occupé à 80 % ou plus. Les réponses de Copilot varient d'une session à l'autre : les solutions montrent un résultat attendu, pas le seul possible.

## Prérequis

- VS Code récent avec l'extension **GitHub Copilot Chat**, connecté au compte qui porte la licence.
- Licence Copilot Business ou Enterprise, et un dépôt dans une **organisation** GitHub : revue automatique et cloud agent en dépendent.
- Sur le poste : `git`, Python 3.13 avec `venv` et `pip`, la CLI `gh` ; `actionlint` pour l'étape 13.
- Les participants **n'écrivent pas de code** : Copilot le produit. Les fichiers nécessaires (configuration, instructions, prompts, agents, workflows, extraits de code) sont fournis dans `fournis/etape-N/`, à copier à la racine du projet.
- Chacun travaille seul, sur son propre dépôt : relire et challenger chaque réponse de Copilot avant de l'accepter.

## Lire les consignes

Chaque action dans Copilot est décrite dans un encadré **▶ Dans Copilot** :

- **Où** : vue Chat (Ctrl+Alt+I, ou palette › « Chat: Open Chat » ; à droite de la fenêtre), chat inline (Ctrl+I dans l'éditeur ou le terminal), Quick Chat, palette de commandes (Ctrl+Maj+P, ou Affichage › Palette de commandes), ou github.com ;
- **Session** : la cible de session (contrôle **Session Target**) est le premier élément de la ligne située **sous** la zone de saisie du chat, par exemple « Copilot · Interactive · Manual permissions ». Tout le labo se fait en session **Local**, activée à l'étape 0 : cliquer sur ce premier élément pour la choisir ;
- **Agent** : liste des agents de la zone de saisie. **Ask** répond sans rien modifier, **Plan** prépare un plan sans rien modifier, **Agent** modifie les fichiers et lance des commandes, avec votre approbation ; les agents personnalisés du dépôt apparaissent dans la même liste ;
- **Joindre** : taper `#` dans la zone de saisie, puis choisir le fichier dans la liste : il devient une **étiquette**. Un `#file:…` tapé ou collé reste du texte et rien n'est joint ;
- **Saisir** : le texte à taper, entre guillemets. Maj+Entrée pour aller à la ligne, Entrée pour envoyer ;
- **Nouvelle conversation** : Ctrl+L dans la vue Chat, avant chaque question sans lien avec la précédente.

Les commandes `git`, `pip`, `python`, `pytest` se tapent dans le terminal intégré de VS Code (Affichage › Terminal), à la racine du projet, environnement virtuel activé (`. .venv/bin/activate`). `<labo>` désigne le dossier du labo fourni par le formateur.

## Liens utiles

- Documentation GitHub Copilot : https://docs.github.com/fr/copilot
- Copilot dans VS Code : https://code.visualstudio.com/docs/copilot/overview
- Personnaliser Copilot (instructions, prompts, agents) : https://code.visualstudio.com/docs/copilot/customization/overview
- Cloud agent : https://docs.github.com/fr/copilot/concepts/agents/cloud-agent/about-cloud-agent
- Revue de code Copilot : https://docs.github.com/fr/copilot/concepts/agents/code-review

## Étapes

| Étape | Thème |
|---|---|
| 0 | Préparation du dépôt et CI de départ (20 min) |
| 1 | Prise en main : chat inline, terminal, Next Edit, message de commit (20 min) |
| 2 | Configuration d'équipe : `.vscode/settings.json` (15 min) |
| 3 | Ask : comprendre le projet et ses défauts (25 min) |
| 4 | Instructions de dépôt (15 min) |
| 5 | Optimiser un prompt, Plan puis Agent : option `--json` (40 min) |
| 6 | Prompts réutilisables (15 min) |
| 7 | Agent personnalisé de tests (20 min) |
| 8 | Script d'alerte par mail sur l'occupation du disque (40 min) |
| 9 | Modèles et coûts (25 min) |
| 10 | Revue de code : VS Code, pull request, revue automatique (30 min) |
| 11 | Cloud agent : de l'issue à la pull request (35 min) |
| 12 | Comprendre et corriger un échec de CI (20 min) |
| 13 | Écrire un workflow avec Copilot : alerte planifiée (20 min) |
| 14 | Documentation : docstrings, README, agent doc-keeper (25 min) |

## Accès aux étapes

1. [Étape 0 – Préparation](Étape-0-Préparation)
2. [Étape 1 – Prise en main de l'interface](Étape-1-Prise-en-main-de-l-interface)
3. [Étape 2 – Configuration d'équipe](Étape-2-Configuration-d-équipe)
4. [Étape 3 – Ask : comprendre le projet](Étape-3-Ask-comprendre-le-projet)
5. [Étape 4 – Instructions de dépôt](Étape-4-Instructions-de-dépôt)
6. [Étape 5 – Optimiser un prompt, Plan puis Agent](Étape-5-Optimiser-un-prompt-Plan-puis-Agent)
7. [Étape 6 – Prompts réutilisables](Étape-6-Prompts-réutilisables)
8. [Étape 7 – Agent personnalisé de tests](Étape-7-Agent-personnalisé-de-tests)
9. [Étape 8 – Script d'alerte par mail sur l'occupation du disque](Étape-8-Script-d-alerte-par-mail-sur-l-occupation-du-disque)
10. [Étape 9 – Modèles et coûts](Étape-9-Modèles-et-coûts)
11. [Étape 10 – Revue de code](Étape-10-Revue-de-code)
12. [Étape 11 – Cloud agent : de l'issue à la pull request](Étape-11-Cloud-agent-de-l-issue-à-la-pull-request)
13. [Étape 12 – Comprendre et corriger un échec de CI](Étape-12-Comprendre-et-corriger-un-échec-de-CI)
14. [Étape 13 – Écrire un workflow avec Copilot : alerte planifiée](Étape-13-Écrire-un-workflow-avec-Copilot-alerte-planifiée)
15. [Étape 14 – Documentation](Étape-14-Documentation)
