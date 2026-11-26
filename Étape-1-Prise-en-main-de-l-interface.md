# Étape 1 – Prise en main de l'interface

### Chat inline dans l'éditeur

Ouvrir `script/mysystem/mysystem.py`. Les deux fonctions `is_enough_memory()` et `is_supported_os()` se suivent, lignes 7 à 24 : cliquer sur le numéro de ligne **7** dans la marge, puis **Maj+clic** sur le numéro de ligne **24**. Les lignes 7 à 24 sont sélectionnées en entier.

> **▶️ Dans Copilot**
> - **Où** : chat inline, Ctrl+I dans l'éditeur (pas la vue Chat)
> - **Saisir** : « ajoute les annotations de type à ces deux fonctions »
> - **Ensuite** : lire le diff affiché dans l'éditeur, puis le **rejeter** (bouton Discard ou Undo selon la version).

> **▶️ Dans Copilot**
> - **Même action une seconde fois** : sélection, Ctrl+I, même texte
> - **Ensuite** : **accepter** le diff cette fois (bouton Accept ou Keep).

Dans le terminal : `pylint --disable=missing-docstring script/mysystem && pytest script/mysystem`.

### Chat inline dans le terminal

> **▶️ Dans Copilot**
> - **Où** : terminal intégré, curseur dans le terminal, puis Ctrl+I
> - **Saisir** : « affiche les 5 plus gros fichiers suivis par git »
> - **Ensuite** : **insérer** la commande proposée sans l'exécuter (bouton Insert, pas Run), la lire, puis seulement appuyer sur Entrée.

### Next Edit Suggestions

Vérifier que les Next Edit Suggestions sont actives : menu Copilot de la barre d'état (en bas à droite) › section **Inline Suggestions** › case **Next edit suggestions** cochée (elle l'est souvent déjà) ; sinon la cocher.

Dans la boucle de la configuration réseau (`for adapter in ifaddr.get_adapters():`), remplacer à la main ce premier `adapter` par `interface`, puis attendre une ou deux secondes sans bouger le curseur. Copilot propose la modification suivante : en grisé si elle est sur la même ligne ou juste en dessous, avec une **flèche dans la gouttière** si elle est plus loin. Tab pour y aller, Tab pour accepter ; recommencer jusqu'à la dernière occurrence.

> **💡 Astuce**
>
> Si rien n'apparaît : taper le nouveau nom à la main (un renommage par F2 modifie tout d'un coup, il ne reste rien à suggérer), faire une pause d'une ou deux secondes, et regarder les lignes juste en dessous : la proposition y est souvent en grisé, sans flèche. Dans le même menu, **Ghost text suggestions for Python** doit être cochée
>
> le réglage **Eagerness** règle la fréquence des suggestions. Échap refuse une suggestion.

### Quick Chat

> **▶️ Dans Copilot**
> - **Où** : Quick Chat, Ctrl+Maj+Alt+L ou palette › « Chat: Quick Chat » (fenêtre flottante en haut de l'écran)
> - **Saisir** : « à quoi sert la bibliothèque ifaddr ? »
> - **Ensuite** : Échap pour fermer
> - le fichier est resté ouvert.

### Message de commit

> **▶️ Dans Copilot**
> - **Où** : vue Contrôle de code source (icône de branche de la barre d'activité, ou Ctrl+Maj+G)
> - **Action** : cliquer **+** à côté de `mysystem.py` pour l'indexer, puis l'icône **étincelles** du champ de message
> - **Ensuite** : relire le message, le corriger en français au format Conventional Commits (`refactor: …`), puis **Commit**.

Dans le terminal : `git push -u origin feature/copilot`.

> **✔️ Vérifier**
>
> pylint et pytest passent. `git log -1` montre un message qui décrit vraiment la modification.

## Proposition de correction


---

← [Étape 0 – Préparation](Étape-0-Préparation) · [Accueil](Home) · [Étape 2 – Configuration d'équipe](Étape-2-Configuration-d-équipe) →
