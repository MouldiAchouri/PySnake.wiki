# Cas 1 - Historique local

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