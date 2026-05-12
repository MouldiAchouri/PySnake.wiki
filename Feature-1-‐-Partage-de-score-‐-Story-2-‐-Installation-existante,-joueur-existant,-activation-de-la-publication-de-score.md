# Cas 1 - Activation de l'option de partage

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

L'activation et désactivation sont gérées par la même fonction. Un simple inversement de l'état actuel. Pas besoin de deux fonctions séparés.

# Cas 2 — Historique local synchronisé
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



