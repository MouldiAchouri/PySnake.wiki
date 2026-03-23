# Logique du serpent
Cette page explique le fonctionnement du serpent dans le jeu.

## Structure
Le serpent est représenté par une liste de segments (coordonnées [x, y] ).  
******La tête****** : le premier élément de la liste (segment[0]).  
******le corps****** : Les segments suivants.

```python
self.segments = [(startX, startY), (startX - CELL_SIZE, startY)]
```

## Mouvement
Le mouvement est géré par la boucle principal selon un intervalle de temps défini avec (move_delay) qui réduit selon le nombre de pomme mangé

******calcul de la nouvelle tête****** : 
* La position de la tête est calculé en fonction de la direction actuel et de la taille de la cellule.

```python
def get_next_head_position(self):
    head_x, head_y = self.segments
    # ... calcul selon UP, DOWN, LEFT, RIGHT ...
    return (new_x, new_y)
```

******Mise à jour du serpent****** : 
* Lorsque le serpent avance, une nouvelle tête s'ajoute
* Si le serpent ne mange pas de pomme, le dernier segment de son corps est supprimé.
* Si une pomme est mangée, le dernier segment est conservé.

```python
def move(self, new_head, growing=False):
    self.segments.insert(0, new_head)
    if not growing:
        self.segments.pop()
```

## Collision
Une collision entraine la réinitialisation du jeu lorsque:
1. Le serpent touche les murs.
2. le serpent se touche lui-même

```python
def check_collision(self, head):
    x, y = head
    # Mur :
    if x < 0 or x >= WIDTH or y < 0 or y >= HEIGHT: return True
    # Corps :
    if head in self.segments[1:]: return True
    return False
```

## Vitesse
La vitesse du jeu augmente à chaque pomme mangée avec une limite selon un seuil atteint. le (move_delay) diminue rendant la mise à jour du jeu plus rapide.

```python
if new_head == self.apple.position:
    self.snake.move(new_head, growing=True)
    self.move_delay = max(90, self.move_delay - 3)
```
