## Objectif de la fonctionnalité

L'objectif est de garantir que le jeu soit jouable sur n'importe quel écran (PC fixe ou portable). Le système doit détecter la résolution native, s'adapter sans déformer l'image et rester net grâce à une surface virtuelle haute résolution.

## Analyse de la conception

Le jeu détecte la taille de l'écran de l'utilisateur et définit une taille de fenêtre initiale proportionnelle (80% de la hauteur).
- calcul de la taille: 

```python
info = pygame.display.Info()
self.monitor_h = info.current_h
self.win_size = int(self.monitor_h * 0.8)
```

### netteté

Pour éviter le flou lors du redimensionnement, le jeu dessine toujours sur une surface fixe de 1200x1200px, puis la réduit pour l'ajuster à la fenêtre.
- création de la surface:

```python
# ... valeur de WIDTH et HEIGHT dans le fichier .env
self.virtual_surface = pygame.Surface((WIDTH, HEIGHT)) # WIDTH/HEIGHT = 1200
```

- mise à l'échelle:

```python
scaled_surf = pygame.transform.scale(self.virtual_surface, (game_size, game_size))
```

## Scénario de Redimensionnement

Le jeu contrôle dynamiquement si l'utilisateur a le droit de changer la taille de la fenêtre selon l'état de la partie.
- blocage en jeu

```python
if self.menu.countdown or (not self.menu.active and self.state == STATE_PLAYING):
    self.wm.toggle_resizable(False)
```

- Permission de changer la taille de la fenêtre en pause/menu

```python
else:
    self.wm.toggle_resizable(True)
```

## Rendu des textes
Au lieu d'utiliser des tailles de police fixes, le système calcule la taille selon la hauteur de la zone de jeu pour rester proportionnel.
- calcul dynamique:

```python
size = int(HEIGHT * ratio)
return pygame.font.SysFont("Arial", size, bold=bold)
```

## Scoreboard
L'affichage des scores utilise les données extraites du fichier JSON via le gestionnaire.
- Extraction et formatage:

```python
scores = score_manager.load_scores()
# ...
data = [f"#{i + 1}", entry['username'][:10], str(entry['score']), f"{entry['timer']:.1f}s"]
```

## Gestion d'erreur d'affichage
- Flou sur Windows

```python
ctypes.windll.user32.SetProcessDPIAware()
```

- Déformation de l'image (force le jeu à rester carré)
```
game_size = min(win_w, win_h)
```

- fenêtre décentrée

```python
os.environ['SDL_VIDEO_CENTERED'] = '1'
```