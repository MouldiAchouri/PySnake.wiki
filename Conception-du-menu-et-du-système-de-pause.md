Page Wiki : Conception du Menu et Système de Pause

Cette page explique comment le menu fonctionne et interagit avec la logique du serpent.
# Les états

Le jeu utilise un système d'état géré par la classe Menu. L'état du jeu va déterminer si le mouvement du serpent doit être exécuté ou suspendu.

État actif (menu.active = True) : Le jeu est en pause. La méthode _update() de la classe Game s'arrête via un return si le menu est actif.

```python
if self.menu.active or self.state in [STATE_LOSE, STATE_WIN]:
    return
```

État jeu (menu.active = False) : Le serpent se déplace normalement.

Cela évite des calculs inutiles et permet d'économiser des ressources dans les phases de pause.

# Architecture du menu (navigation dynamique)

À la place de créer plusieurs menus figés, la classe Menu utilise une propriété dynamique current_options (via @property).

Logique : Le menu change son contenu en fonction du contexte (in_options, confirm_quit).

```python
@property
def current_options(self):
    if self.confirm_quit:
        return [TXT_CANCEL, TXT_CONFIRM_QUIT]
    if self.in_options:
        is_full = pygame.display.get_surface().get_flags() & pygame.FULLSCREEN
        return [TXT_WINDOWED if is_full else TXT_FULLSCREEN, TXT_BACK]
    return [TXT_RESUME, TXT_RESTART, TXT_OPTIONS, TXT_QUIT]
```

Navigation : (% len(options)) permet d'avoir une navigation circulaire : lorsqu'on est en bas dans la liste, cela ramène automatiquement le curseur au sommet, et inversement.

```python
self.selected_index = (self.selected_index + direction) % len(self.current_options)
```

# Le système de compte à rebours

Pour éviter que le joueur soit surpris par la reprise immédiate du mouvement du serpent, un système de compte à rebours a été ajouté.

Fonctionnement : Lorsque l'option "Reprendre" est sélectionnée, le menu.timer effectue un décompte de 3 secondes.

```python
def start_countdown(self):
    self.countdown = True
    self.timer = 3
    self.start_ticks = pygame.time.get_ticks()
```

Impact technique : Le jeu reste en pause (self.active = True) tant que le timer n'est pas à zéro, mais les entrées clavier du menu sont désactivées.

```python
now = pygame.time.get_ticks()
elapsed = (now - self.start_ticks) // 1000
self.timer = 3 - elapsed

if self.timer <= 0:
    self.active = False
    self.countdown = False
```

Verrouillage des entrées : Pendant le décompte, self.active reste True pour bloquer le serpent et self.countdown bloque aussi les entrées du menu pour éviter que l'utilisateur change d'option au dernier moment.

```python
if self.active and not self.countdown:
    if event.type == pygame.KEYDOWN:
        # (Logique de navigation ici)
```