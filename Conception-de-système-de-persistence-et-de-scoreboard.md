 # Objectif de la fonctionnalité

L'objectif est d'ajouter une compétitivité au jeu en permettant la persistance des performances. Le système doit garantir que les 10 meilleurs scores sont conservés après la fermeture et synchronisés (via JSON local).

# Analyse de la conception

## Stockage

Le système s'appuie sur une gestion automatique du répertoire de données pour éviter toute erreur si l'utilisateur déplace le jeu.

```python
if not os.path.exists("data"): os.makedirs("data")
```

## Structure des données:

J'utiliserai le format JSON pour sa légèreté et sa compatibilité native avec Python. Chaque entrée est un dictionnaire JSON structuré pour permettre des tris complexes:
```python
new_entry = {"username": username, "score": score, "timer": timer, "game_state": game_state, "date": datetime.now().isoformat()}
```


## Le top 10

Le programme devra ajouter un score, il doit maintenir un classement propre selon les exigence suivants:

1. Lecture du fichier existant. Il doit gérer les erreurs si le fichier est corrompu ou absent.

```python
except (json.JSONDecodeError, IOError): return []
```

2. Tri de la liste par ordre décroissant selon le score du plus haut au plus bas

```python
scores.sort(key=lambda x: (-x["score"], x["timer"]))
```

4. Tronquage pour conserver seulement les 10 meilleurs scores

```python
top_10 = scores[:10]
```

# Intégration dans la boucle de Game

La sauvegarde ne doit se déclencher qu'une seule fois, au moment précis de la fin de partie.
- calcul du temps et envoi

```python
elapsed_time = (pygame.time.get_ticks() - self.start_time) / 1000
score_manager.add_new_score("Mouldi", self.snake.score, elapsed_time, result_state)
```

# Interface Utilisateur

L'affichage récupère les données traitées pour les ajouter dans le rendu final
- Récupération pour l'affichage

```python
scores = score_manager.load_scores()
# ...
data = [f"#{i + 1}", entry['username'][:10], str(entry['score']), f"{entry['timer']:.1f}s"]
```

# Gestion des erreurs

- fichier absent 

``` python
if not os.path.exists(DATA_PATH): json.dump([], f)
```

- Données invalides

```python
try: return json.load(f) except...
```

