# cas 1 - Récupération d'anciens scores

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
Le téléchargement des données se déclenche uniquement qu'à la connexion. Jamais à l'inscription. A l'inscription, le joueur n'a pas encore de scores sur le serveur. Donc déclencher un GET serait inutile dans ce scénario

# Cas 2 - Serveur inaccessible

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



# Cas 3 - Récupération après perte réseau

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

Pourquoi la sauvegarde local avant l'envoi ?
Le score est toujours sauvegardé localement en premier, car si l'envoi échoue, il reste synced: false. Puis il sera renvoyé à la prochaine partie si l'envoie s'effectue. Sans ça, le score serait perdu définitivement.






