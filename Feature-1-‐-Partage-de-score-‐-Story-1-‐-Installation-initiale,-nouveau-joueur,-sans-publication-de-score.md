# Cas 1 - Connexion initiale

à la première connexion le jeu détecte que le joueur est nouveau. La fonction has_configured_sync() qui vérifie si la clé online_sync_enabled existe dans le user.json. Si elle n'existe pas, la fonction _after_auth() déclenche l'écran de choix via la fonction _run_sync_screen().

```python
def has_configured_sync(username: str) -> bool:
    data = _load()
    user = data["users"].get(username)
    return user is not None and "online_sync_enabled" in user
```

```python
def _after_auth(self, from_login=False):
    score_manager.refresh_online_cache(self.current_user)
    if not db.has_configured_sync(self.current_user):
        self._run_sync_screen()
```

_run_sync_screen() affiche la popup et attent une touche O (oui) ou N (non) pour enregistrer son choix:

```python
if event.key == pygame.K_o:
    db.set_sync_preference(self.current_user, True)
elif event.key == pygame.K_n:
    db.set_sync_preference(self.current_user, False)
```


# résultat 


<img width="400" height="400" alt="ChoixPublication" src="https://github.com/user-attachments/assets/1c20867b-179e-44bd-b3ba-c5060ac0f416" />



# Cas 2 - Choix "offline"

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

# Cas 3 - Choix "online"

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




