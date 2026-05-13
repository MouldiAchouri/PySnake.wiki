référence sur le CDC au 6.3.1 Partage de score

# Description

Afin de pouvoir simuler une compétition, un système de partage de score doit être
implémenté. Des services en lignes existants sont à favoriser pour atteindre cet objectif.
Le jeu doit récupérer automatiquement les résultats lorsque l’on est sur le “score
board”. A la fin de la partie, le joueur peut choisir de publier ou non son résultat

# Impact du sprint

- Ajout d'un système d'authentification
- Mise en place d'un serveur distant accessible depuis n'importe quelle machine.
- Ajout de la logique de synchronisation des scores local <-> serveur
- Ajout d'un écran de choix de publication à la première connexion
- Le classement pourra désormais afficher des scores de joueurs qui ont publié leur score

# Backlog

Story 1 — Installation initiale, nouveau joueur, sans publication de score  
Story 2 — Installation existante, joueur existant, activation de la publication  
Story 3 — Installation initiale, joueur existant, récupération des scores sur un  nouvel appareil

# Analyse générale

## Comparaison des solutions

Stockages distants et locaux

JSON:
- Avantages: Simple, pas de dépendance externe
- Inconvénients: Risque de corruption si accès simultanés (n'est pas convenable pour ce projet)

SQLite:
- Avantages: Solide, facilement intégrable à python
- Inconvénients: Plus complexe à mettre en place.

PostGreSQL:
- Avantages: Solide, il est mieux convenable pour des connexions simultanés
- Inconvénients: Très lourd en local. Mais en distant, ce n'est pas un problème

Les choix retenus sont le JSON pour le stockage local et PostgreSQL. En local, les risques de corruptions sont quasiment inexistants, car il y a qu'un joueur par machine en principe. De plus, si par malheur la sauvegarde se retrouve corrompu, il sera tout de même possible de récupérer ses scores avec le serveur distant.
PostgreSQL est retenu pour le stockage distant, car il est bien plus robuste et gère beaucoup mieux l'écriture de plusieurs joueurs simultanément


## Comparaison de framework

Flask :
- Avantages: léger, flexible, facile à prendre en main
- Inconvénients: Synchrone par défaut. Il peut ralentir avec plusieurs joueurs simultanés

FastAPI:
- Avantages: Asynchrone
- Inconvénients: Nécessite une structuration soignée du MCD et MLD dès le début.

Django:
- Avantages: Complet, administration intégrée, bonne sécurité
- Inconvénients: Trop lourd et complexe pour un petit projet.

Supabase:
- Avantages: Déploiement rapide
- Inconvénients: Dépendant d'un service tiers.

J'ai décidé de prendre FastAPI pour son asynchronisme. Cela permettra aux joueurs de jouer sans interruption sans avoir à attendre que la communication se termine


## Story 1 - Installation initiale, nouveau joueur, sans publication de score

En tant que joueur,  
je veux avoir le choix de ne pas publier mes scores,  
afin de n'avoir que le classement local.

## Cas 1 - Connexion initiale
// given  
Le joueur installe le jeu

// when  
Il se connecte la première fois

// then  
Le jeu lui propose de mettre en ligne ses futurs scores

### Analyse

Le jeu doit pouvoir être capable de détecter s'il s'agit d'une première connexion et d'afficher l'écran de choix de publication qu'une seule fois,


## Cas 2 - Choix offline
// given  
Le jeu propose au joueur de mettre en ligne ses scores

// when  
Le joueur refuse

// then  
Il reste offline et ne voit que ses propres scores locaux.

### Analyse
Stocker côté serveur imposerait au joueur d'avoir du réseau. Ce qui serait contradictoire pour l'utilisateur de rester offline. Stocker localement selon moi est la plus cohérente.
En mode offline, le classement affiche uniquement les scores locaux, sans aucune tentative de communiquer avec le serveur.

## Cas 3 - Choix online
// given  
Le jeu propose au joueur de mettre en ligne ses scores

// when  
Le joueur accepte

// then  
Il reste online, voit les scores des autres joueurs et publie les siens

### Analyse
L'envoi de score à la fin d'une partie peut se faire de deux façons différentes: Soit attendre la réponse du serveur avant de continuer, ou envoyer en arrière-plan pendant que le jeu continue. La première option bloquerait le jeu. Surtout avec Render qui peut mettre plusieurs secondes à répondre après une période d'inactivité. L'envoi en arrière plan est donc retenu. Le score est donc d'abord sauvegardé localement, puis envoyé sans bloquer le joueur. 
Le classement mélange les scores locaux et distants pour que les scores joués hors-ligne restent visibles même s'ils ne sont pas encore envoyés. Si le serveur devient inaccessible, le score est conservé localement avec un statut "non synchronisé" et renvoyé automatiquement à la prochaine partie.

---

## Story 2 — Installation existante, joueur existant, activation de la publication de score

En tant que joueur,
je veux pouvoir passer en ligne lorsque je le souhaite,
afin de pouvoir envoyer mes anciens scores.

## Cas 1 — Activation de l'option de partage
//given   
Le joueur s'est connecté au jeu

//when  
Le joueur décide de passer en mode "Online"

//then  
Le jeu affichera les scores des autres joueurs ainsi que ses scores locaux

### Analyse
Pour l'emplacement de l'option de préférence, il m'était assez logique de le placer dans les paramètres dans le coin option du jeu
C'est pour moi un endroit naturel pour modifier une préférence sans interrompre l'expérience.
Dès que le joueur active l'online, le classement doit montrer les scores des autres joueurs immédiatement.

## Cas 2 — Historique local synchronisé
//given  
Le joueur est passé en mode "Online"

//when  
Le jeu publie l'historique de score local

//then  
Les autres joueurs verront les scores de ce joueur

### Analyse
Chaque score possède un statut de synchronisation. Lors de l'activation, seuls les scores marqués "non synchronisés" sont envoyés au serveur, un par un. Si la connexion se coupe en plein milieu, les scores envoyés avant ne seront pas renvoyés

---

## Story 3 — Installation initiale, joueur existant, activation de la publication de score

En tant que joueur,
je veux pouvoir me connecter sur un autre ordinateur,
afin de reprendre mes scores.

## Cas 1 — Récupération d'anciens scores

//given  
Un ancien joueur se reconnecte sur un autre ordinateur

//when  
Il accepte l'option de publication

//then  
Le jeu va récupérer ses anciens scores en local

### Analyse

Sur un nouvel appareil, aucune donnée locale n'existe. Le jeu vérifie d'abord l'identité du joueur côté serveur avant de lui permettre de récupérer ses scores. Sans cette vérification, n'importe qui pourrait créer un compte avec le pseudo d'un autre et accéder à ses données. Une fois l'identité confirmée, les scores sont récupérés en arrière-plan sans bloquer le lancement du jeu.

## Cas 2 — Serveur inaccessible
//given  
Un ancien joueur se reconnecte sur un autre ordinateur

//when  
Il accepte la sync mais le serveur est injoignable

//then  
Le jeu démarre quand même et affiche uniquement les scores locaux

### Analyse

Si le joueur est déjà connu en local, il peut se connecter sans réseau. Si le compte n'existe pas encore en local, c'est-à-dire lors d'une première connexion sur un nouvel appareil, la connexion est impossible sans serveur. Son identité ne peut donc pas être vérifiée.

## Cas 3 — Récupération après perte réseau

//given  
Le serveur était inaccessible lors de la connexion

//when  
Le réseau est rétabli et le joueur joue une partie

//then  
Les scores sont synchronisés automatiquement

### Analyse

Vérifier en permanence l'état du réseau consommerait des ressources pour rien. La synchronisation est tentée uniquement à la fin de la partie. Si l'envoi réussit, tous les scores en attente sont envoyés automatiquement, sans que le joueur ait à faire quoi que ce soit.

# Conception

## MCD

<img width="700" height="400" alt="MCD2" src="https://github.com/user-attachments/assets/3a7cda07-a9e8-4460-aa9e-8efed7af276a" />  

Le MCD modélise les deux tables principales : le Joueur et le Score. Un joueur peut avoir zéro ou plusieurs scores (0,n), mais chaque score appartient obligatoirement à un seul joueur (1,1). Le champ synchronisation indique si le score a été envoyé au serveur ou non.


## MLD

<img width="840" height="546" alt="MLD2" src="https://github.com/user-attachments/assets/8defc3cd-9529-4cc3-91b2-e60457dbcf14" />  

Le MLD reprend le MCD. La table "user" stocke les identifiants des joueurs avec leur mot de passe hashé. La table score contient les résultats de chaque partie et est liée à user via la clé étrangère iduser. Le champ sync permet de suivre l'état de synchronisation de chaque score avec le serveur distant.

## Schéma d'infrastructure

<img width="800" height="400" alt="SchémaInfra2" src="https://github.com/user-attachments/assets/5a635baf-d946-471a-925f-114c5ac0e39b" />  

Le schéma montre la séparation entre l'environnement local du joueur et le serveur distant hébergé sur Render. Le jeu communique avec FastAPI via trois types de requêtes : l'authentification (POST /login, POST /register), l'envoi de scores (POST /scores) et la récupération du classement (GET /leaderboard). En local, les données sont stockées en persistance dans un fichier user.json.

## Diagramme de séquences

<img width="500" height="500" alt="DiagrammeSéquence" src="https://github.com/user-attachments/assets/dde08c9f-db8a-40b6-9d28-d0954fbab108" />  

Le diagramme retranscrit les échanges entre les composants selon les trois scénarios. En hors-ligne, aucun appel réseau n'est effectué. Lors de l'activation de la sync, les scores non synchronisés sont envoyés un par un au serveur. Sur un nouvel appareil, le joueur est d'abord authentifié côté serveur avant que ses scores soient rapatriés en local en arrière-plan.

# Maquettes

## Ecran de connexion

<img width="800" height="600" alt="Connexion" src="https://github.com/user-attachments/assets/ceba65c7-2953-4c4c-9af8-371d70d60b83" />  

L'écran de connexion permet au joueur de saisir son nom d'utilisateur et son mot de passe. Un bouton lui permet de passer de basculer vers l'inscription si le joueur n'a pas de compte

## Ecran d'inscription
<img width="800" height="600" alt="Inscription" src="https://github.com/user-attachments/assets/8a96e4d6-0202-4aa7-81e8-5bae1fac3083" />  

L'écran d'inscription ajoute un champ de confirmation du mot de passe. Le joueur peut aussi revenir vers la connexion s'il possède un compte.

## Ecran du choix de publication

<img width="800" height="600" alt="Publication" src="https://github.com/user-attachments/assets/14d45d0b-3cf2-4cd2-8492-ed901f5e13a2" />  

Affiché une seule fois après la première connexion, cet écran demande au joueur s'il souhaite publier ses scores en ligne. Le choix est sauvegardé et ne sera plus demandé.

## Options - Online/Offline

<img width="600" height="600" alt="ParamètresChoix1" src="https://github.com/user-attachments/assets/47afe392-e312-47dd-b398-69ab6f0f070e" />  

L'option Online/Offline est accessible depuis le menu "options" pendant une session. Elle permet au joueur de modifier sa préférence de publication à n'importe quel moment.


# Implémentation

## Story 1

### Cas 1 - Connexion initiale

à la première connexion le jeu détecte que le joueur est nouveau. La fonction has_configured_sync() qui vérifie si la clé online_sync_enabled existe dans le user.json. Si elle n'existe pas, la fonction _after_auth() déclenche l'écran de choix via la fonction _run_sync_screen().

```python
def has_configured_sync(username: str) -> bool:
    data = _load()
    user = data["users"].get(username)
    return user is not None and "online_sync_enabled" in user
```

Plutôt que d'ajouter un champ dédié dans la DB distante, on vérifie simplement la présence de la clé en local. C'est léger, ne nécessite pas de connexion réseau et évite un appel inutile au serveur juste pour vérifier une préférence.

_run_sync_screen() affiche la popup et attend une touche O (oui) ou N (non) pour enregistrer son choix:

```python
if event.key == pygame.K_o:
    db.set_sync_preference(self.current_user, True)
elif event.key == pygame.K_n:
    db.set_sync_preference(self.current_user, False)
```


### Résultat 


<img width="400" height="400" alt="ChoixPublication" src="https://github.com/user-attachments/assets/1c20867b-179e-44bd-b3ba-c5060ac0f416" />

---

### Cas 2 - Choix "offline"

Le joueur appuie sur N. la préférence est sauvegardée localement à False et il ne verra uniquement les scores locaux dans le classement.

```python
def _run_sync_screen(self):
    ...
    elif event.key == pygame.K_n:
        db.set_sync_preference(self.current_user, False)
```

```python
def is_sync_enabled(username: str) -> bool:
    ...
    return bool(user.get("online_sync_enabled", False)) if user else False
```

La préférence est stockée localement plutôt que sur le serveur. Stocker côté serveur serait contradictoire. Un joueur offline devrait avoir une connexion juste pour récupérer sa préférence. is_sync_enabled() est vérifiée avant chaque opération réseau pour couper tout appel inutile.

---

### Cas 3 - Choix "online"

Le joueur appuie sur O. La préférence est sauvegardée à True. Ses scores sont publiés et il voit le classement global.

```python
def _run_sync_screen(self):
    ...
    if event.key == pygame.K_o:
        db.set_sync_preference(self.current_user, True)
```

```python
def get_leaderboard(username: str) -> list:
    ...
    with _cache_lock:
        remote = list(_remote_cache)
    merged.sort(key=lambda x: (-x["score"], x["timer"]))
    return merged[:10]
```

Le classement fusionne les scores locaux et distants plutôt que de remplacer l'un par l'autre. Cela garantit que les scores joués hors-ligne et pas encore synchronisés apparaissent quand même dans le classement. Le _cache_lock protège l'accès au cache distant qui peut être mis à jour par un thread en arrière-plan en même temps.

## Story 2

### Cas 1 - Activation de l'option de partage

Depuis le menu options, le joueur peut activer le "online" avec un TOGGLE_SYNC. La préférence est mise à jour et le leaderboard affiche désormais les scores des autres joueurs.

```python
def _toggle_sync_from_menu(self):
    ...
    new_state = not current
    db.update_user_sync_preference(self.current_user, new_state)
    self.menu.sync_enabled = new_state
```

```python
def get_leaderboard(username: str) -> list:
    ...
    if not db.is_sync_enabled(username):
        return local
    merged.sort(key=lambda x: (-x["score"], x["timer"]))
    return merged[:10]
```

L'activation et désactivation sont gérées par la même fonction. Un simple inversement de l'état actuel. Pas besoin de deux fonctions séparées.

---

### Cas 2 — Historique local synchronisé
Quand le joueur active l'online, tous ses scores non synchronisés sont envoyés au serveur en arrière-plan via sync_existing_scores().

```python
def _toggle_sync_from_menu(self):
    ...
    if new_state:
        score_manager.sync_existing_scores(self.current_user)
```


```python

def sync_scores_to_server(username: str) -> bool:
    ...
    for entry in unsynced:
        r = requests.post(f"{SERVER_URL}/scores",
            json={"username": username, "score_value": entry["score"], "timer": entry["timer"]})
        if r.json().get("status") == "success":
            mark_score_as_synced(entry["id"])
```

Pourquoi POST et pas PUT ou PATCH ?
POST est utilisé pour créer une nouvelle entrée sur le stockage distant. Ici on crée un nouveau score. PUT et PATCH servent à modifier une ressource existante. Chaque score est unique.

## Story 3

### Cas 1 - Récupération d'anciens scores

Lors d'une connexion sur un nouvel appareil, si le joueur n'existe pas en local, le jeu vérifie sur le serveur. Si c'est ok, il sauvegarde en local et télécharge ses scores en arrière-plan


```python
def _after_auth(self, from_login=False):
    ...
    if from_login and db.is_sync_enabled(self.current_user):
        threading.Thread(target=db.download_scores_from_server, args=(self.current_user,), daemon=True).start()
```


```python
def download_scores_from_server(username: str):
    ...
    r = requests.get(f"{SERVER_URL}/scores/{username}", timeout=5)
    if r.status_code == 200:
        for s in remote_scores:
            data["local_scores"].append({...})
```

Pourquoi seulement from_login=True ? 
Le téléchargement des données se déclenche uniquement à la connexion. Jamais à l'inscription. A l'inscription, le joueur n'a pas encore de scores sur le serveur. Donc déclencher un GET serait inutile dans ce scénario

---

### Cas 2 - Serveur inaccessible

Si le serveur est injoignable, le try/except laisse le jeu démarrer normalement avec les scores locaux uniquement.

```python
def download_scores_from_server(username: str):
    ...
    except Exception as e:
        print(f"[db_manager] download error: {e}")
```

```python
def login_user(username: str, password: str) -> bool:
    ...
    except Exception as e:
        print(f"[db_manager] login error: {e}")
    return False
```

Pourquoi mettre return False dans le login_user() ?
Si le serveur est inaccessible et que le joueur n'existe pas en local, la connexion va échouer proprement.

---

### Cas 3 - Récupération après perte réseau

A chaque fin de partie, si le online est activé, les scores non synchronisés sont automatiquement renvoyés au serveur.


```python
def add_new_score(username, score, elapsed_time, game_state):
    ...
    if db.is_sync_enabled(username):
        _push_score_async(username, score_id, score, elapsed_time)
```



```python
def _push_score_async(username, score_id, score, timer):
    ...
    r = requests.post(f"{SERVER_URL}/scores", json={...})
    if r.json().get("status") == "success":
        db.mark_score_as_synced(score_id)
```

Pourquoi la sauvegarde locale avant l'envoi ?
Le score est toujours sauvegardé localement en premier, car si l'envoi échoue, il reste synced: false. Puis il sera renvoyé à la prochaine partie si l'envoi s'effectue. Sans ça, le score serait perdu définitivement.



















