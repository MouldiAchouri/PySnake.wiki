# Partage de score

# Analyse des scénarios:

1. Nouveau joueur, pas de publication

Comment stocker sans serveur ?

Utilisation du fichier data/scores 

2. Joueur existant, activation tardive

Comment envoyer l'historique local vers le serveur ?

Une fonction de synchronisation qui parcourt le JSON local et enverra tous les scores ayant un status_sync: false

3. Joueur existant sur une nouvelle machine

Comment récupérer ses anciens scores ?

Au premier lancement avec un pseudo connu, le client effectuera un GET/scores/ID_Joueur pour reconstruire son fichier local

# Comparaison de frameworks pour le backend

## Flask

https://flask.palletsprojects.com/en/stable/

avantages: Tu n'installes que le nécessaire. Pas de structure imposée

inconvénients: Synchrone par défaut. Flask peut faire ralentir le serveur s'il y a plusieurs joueurs en même temps

## FastAPI

https://fastapi.tiangolo.com/

avantages: asynchrone, il est plus performant pour gérer un scoreboard, validation via pydantic. Il valide automatiquement le type de données reçues.

inconvénients: bonne structuration des modèles de données dès le départ.

## Django

https://www.djangoproject.com/

avantages: Sécurité intégré, système d'administration prêt à l'emploi pour modérer les scores.

inconvénients: architecture complexe, trop lourd pour le projet de Snake

## Supabase

avantages: vitesse de déploiement

inconvénients: ne me permet pas de démontrer mes compétences. Je dépends de la politique de Supabase

# Verdict

Mon choix va se porter sur FastAPI. Ce framework permet de garantir la fluidité du jeu grâce à l'asynchronisme tout en sécurisant les score via une validation stricte. C'est un compromis entre légèreté et robustesse.


# Comparaison des systèmes de stockage

Pour stocker les scores sur le serveur centralisé, j'ai analysé 3 solutions:

## Fichier JSON

Avantage: Très simple, même logique que le fichier JSON local.

Inconvénients: Risque accru de corruption. Si deux joueurs envoient un score en même temps, le fichier pourrait se bloquer ou s'effacer. Ce n'est pas adapté pour du stockage sur serveur.

## MongoDB

Avantage: Très flexible

Inconvénients: Complexité inutile. Il faudrait demander à chaque utilisateur d'installer MongoDB

## SQLite

Avantages: Gère sans problème les connexion simultanées. Très rapide.

Inconvénients: Moins performant que PostgreSQL pour la quantité d'utilisateurs. Mais pour ce projet, il est très adapté

# Verdict

Mon choix se porte sur SQLite. Pour un projet de cette envergure, il est très efficace pour gérer, trier les scores facilement. Il facilitera aussi le déploiement et la portabilité du projet

# MCD et MLD

MCD
<img width="752" height="302" alt="MCD_PySnake_PartageDeScore drawio" src="https://github.com/user-attachments/assets/76cf0013-399f-437a-bcd8-0f62d0554728" />


MLD

<img width="950" height="682" alt="MLD_PartageDeScore" src="https://github.com/user-attachments/assets/5b600424-85db-48e5-8172-101fbb544750" />

# Conception de la communication avec API REST

Pour que le jeu communique avec le serveur, je vais mettre en place une API REST. C'est un protocole de communication qui utilise des verbes pour effectuer des actions.

# Les points d'accès

Pour le scénario 2; POST /scores: Le client envoie des données JSON contenant le score et l'ID du joueur. Puis le serveur les enregistre.

Pour le scénario 3; GET /scores/{player_id}: Le client demande au serveur tous les scores liés à un identifiant précis pour reconstruire son JSON local.

# Format des données

Le format d'échange sera le JSON, car il est déjà utilisé en local, ce qui assurera une compatibilité et une facilité de lecture. Ce format est très léger et ne ralentira donc pas le jeu lors de la synchronisation.

Diagramme de séquence:

<img width="6192" height="6220" alt="DiagrammeSéquençage" src="https://github.com/user-attachments/assets/b38e174c-0db8-4b0c-a628-04fe81fa4730" />


Sources:

https://www.json.org/json-fr.html

https://www.redhat.com/fr/topics/api/what-is-a-rest-api

https://realpython.com/python-requests/

https://mermaid.js.org/



