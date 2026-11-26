# Étape 8 – Script d'alerte par mail sur l'occupation du disque

Besoin : surveiller le disque des serveurs. Un script lit le résultat de `mysystem.py --json` et envoie un mail quand l'occupation du disque atteint **80 %**. Il tournera ensuite dans une tâche planifiée (étape 13). Le prompt de départ est fourni : `<labo>/fournis/etape-8/prompt-alerte.txt`.

**`prompt-alerte.txt`**

```
Objectif : crée script/mysystem/alerte_disque.py, qui envoie un mail quand l'occupation du disque atteint un seuil.
Contexte : le script lance mysystem.py --json (fichier joint) et lit disk.percent ; il servira dans une tâche planifiée.
Contraintes : bibliothèque standard uniquement (subprocess, json, smtplib, email, argparse) ; option --seuil (80 par défaut) ;
option --dry-run qui affiche le mail sans l'envoyer ; configuration SMTP et adresses par variables d'environnement
(ALERTE_SMTP_HOTE, ALERTE_SMTP_PORT, ALERTE_SMTP_UTILISATEUR, ALERTE_SMTP_MOT_DE_PASSE, ALERTE_DE, ALERTE_A) ;
aucun mot de passe dans le code.
Format : un mail par exécution, sujet « [sysinfo] Disque à N % sur <machine> », corps avec l'occupation, l'espace utilisé et le seuil.
Fin : tests unitaires dans script/mysystem/tests/test_alerte_disque.py, SMTP et mysystem simulés avec unittest.mock ;
pylint et pytest script/mysystem passent.
```

### Plan

> **▶️ Dans Copilot**
> - **Où** : vue Chat, session Local, nouvelle conversation
> - **Agent** : Plan (ou `/plan`)
> - **Joindre** : `#` puis `mysystem.py`
> - **Saisir** : coller le contenu de `prompt-alerte.txt`
> - **Ensuite** : si Plan pose des questions, y répondre une ligne par question
> - sinon, vérifier que le plan prend bien ces décisions, et les lui donner dans la même conversation s'il en manque :

```text
- appel de mysystem : en sous-processus avec --json, pas d'import
- seuil atteint : alerte dès 80 % inclus
- configuration absente : code de sortie 2 avec un message clair, sauf en --dry-run
- TLS : STARTTLS seulement si un identifiant SMTP est fourni
- code de sortie : 0 quand tout va bien, avec ou sans alerte
```

Relire le plan : aucun mot de passe dans le code, tests sans vrai serveur SMTP, mode `--dry-run` présent. Le corriger dans la même conversation si besoin.

### Agent

> **▶️ Dans Copilot**
> - **Où** : même conversation
> - **Action** : **Start Implementation** (ou **Agent** : Agent et **Saisir** : « implémente ce plan »)
> - **Pendant la session** : approuver `pytest` et `pylint`, refuser toute installation de paquet
> - **À la fin** : relire `alerte_disque.py` et `tests/test_alerte_disque.py`, Keep.

> **▶️ Dans Copilot**
> - **Compléter les tests** : **Agent** : **test-specialist**, nouvelle conversation
> - **Saisir** : « vérifie les tests de alerte_disque.py : seuil exactement à 80, configuration absente, --dry-run sans envoi et sans aucune variable ALERTE_*
> - SMTP et mysystem simulés »
> - **Ensuite** : relire, Keep.

### Essayer pour de vrai

Aperçu sans envoi, avec un seuil bas pour déclencher l'alerte : `python script/mysystem/alerte_disque.py --seuil 1 --dry-run`. Sans `--seuil`, un disque sous 80 % ne donne que « pas d'alerte ».

Envoi réel vers un serveur SMTP local qui affiche les mails reçus, dans deux terminaux :

```bash
# terminal 1 : serveur SMTP de test (fourni par requirements-dev.txt)
python -m aiosmtpd -n -l localhost:8025

# terminal 2 : alerte avec un seuil bas
ALERTE_SMTP_PORT=8025 ALERTE_DE=sysinfo@exemple.fr ALERTE_A=admin@exemple.fr \
  python script/mysystem/alerte_disque.py --seuil 1
```

Commiter et pousser sur `feature/copilot`. Sur github.com, fusionner la pull request ouverte à l'étape 2, qui regroupe le travail des étapes 1 à 8, quand la CI est verte.

> **✔️ Vérifier**
>
> Sous le seuil, le script indique qu'il n'y a pas d'alerte. `--seuil 1 --dry-run` affiche le mail sans aucune variable ALERTE_* définie (sinon, le faire corriger : c'est une décision du plan). Avec `--seuil 1`, le mail apparaît dans le terminal du serveur SMTP, avec le bon sujet. `pytest script/mysystem` est au vert, sans réseau.

## Proposition de correction


---

← [Étape 7 – Agent personnalisé de tests](Étape-7-Agent-personnalisé-de-tests) · [Accueil](Home) · [Étape 9 – Modèles et coûts](Étape-9-Modèles-et-coûts) →
