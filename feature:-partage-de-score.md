# Table des matières

## 1. Objectif de sprint

### 1.1 Analyse du scénario 1 : Installation initiale, nouveau joueur, sans publication de score

### 1.2 Analyse du scénario 2 : Installation existante, joueur existant, activation de la publication de score

### 1.3 Analyse du scénario 3 : Installation initiale, joueur existant, activation de la publication de score

## 2. Conception

### 2.1 Schéma d'infrastructure

### 2.2 Modélisation des données 

#### 2.2.1 MCD

#### 2.2.2 MLD

### 2.3 Diagrammes de séquence

## 3. Implémentation

### 3.1 Choix techniques

### 3.2 Réalisation

## 4. Tests et qualité

### 4.1 Journal de tests des scénarios du CDC

### 4.2 Gestion des erreurs et cas limites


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
Mon choix se porte sur 2 solutions. SQLite en local pour sa légèreté et sa portabilité, et PostgreSQL sur le serveur de Render. PostGreSQL est utilisé ici car il est très robuste et possède une sécurité accrue pour gérer les données de plusieurs utilisateur simultanément.

# MCD et MLD

MCD
<img width="752" height="302" alt="MCD_PySnake_PartageDeScore drawio" src="https://github.com/user-attachments/assets/76cf0013-399f-437a-bcd8-0f62d0554728" />


MLD
<img width="752" height="682" alt="MLD_PartageDeScore" src="https://github.com/user-attachments/assets/5b600424-85db-48e5-8172-101fbb544750" />

# Conception de la communication avec API REST

Pour que le jeu communique avec le serveur, je vais mettre en place une API REST. C'est un protocole de communication qui utilise des verbes pour effectuer des actions.

# Les points d'accès

Pour le scénario 2; POST /scores: Le client envoie des données JSON contenant le score et l'ID du joueur. Puis le serveur les enregistre.

Pour le scénario 3; GET /scores/{player_id}: Le client demande au serveur tous les scores liés à un identifiant précis pour reconstruire son JSON local.

# Format des données

Le format d'échange sera le JSON, car il est déjà utilisé en local, ce qui assurera une compatibilité et une facilité de lecture. Ce format est très léger et ne ralentira donc pas le jeu lors de la synchronisation.

Diagramme de séquence:

L'image est ajouté dans le rapport

# Implémentation partage de score:

## Répertoires ajoutés :

* /Backend : Contient le serveur API et la base de donnée pour le classement global.
* /utils : Scripts utilitaire (gestionnaire de base de donnée et d'authentification)

## bibliothèques installées pour cette feature : 
fastapi: C'est le framework de mon serveur. Il permet de définir les "endpoints" comme /scores ou /leaderboard. C'est lui qui reçoit les données du serpent et décide quoi en faire.
uvicorn: C'est le moteur. Il exécute pour qu'il soit accessible sur internet. Via adresse IP ou URL Render.
requests: C'est le messager. Il sert à faire communiquer l'API avec le jeu.


## Bibliothèque pour le serveur API (requirements-api.txt)

Ces bibliothèques servent uniquement à Render. Il a besoin d'installer ses librairies.

sqlalchemy: C'est l'interprète. Il sert à simplifier l'utilisation du SQL. Il rend plus simple à le maintenir. Sécurité accrue contre les injections SQL et est très flexible. Il permet de passer par exemple de PostgreSQL à MySQL sans avoir à trop changer le code
psycopg2-binary: C'est le connecteur pour PostgreSQL. Il permet à mon jeu de discuter avec l'API qui l'API peut discuter avec PostGreSQL.


# Description:

## Passage au stockage SQLite

Il était initialement prévu en JSON. Le stockage à migrer car JSON est moins fiable pour la synchronisation des données. Il y a aussi des risque de perte de données et de corruption.


## Gestion de la communication client-serveur

La communication est géré par la bibliothèque requests. Il a fallu géré le temps de réponse du serveur pour ne pas bloquer l'interface utilisateur.

Extrait de la fonction utilisée pour pouvoir publier le score sur le serveur.

```python
def _publish_to_server(self):
    payload = {"username": self.username, "score_value": self.score, "timer": self.timer}
    try:
        response = requests.post("http://127.0.0.1:8000/scores", json=payload, timeout=5)
        if response.status_code == 200:
            mark_score_as_synced(self.last_score_id) # Marque le score local comme synchronisé
            self.score_saved_globally = True
    except Exception as e:
        print(f"Erreur de connexion : {e}")
```

## Tests unitaires:

1. Sécurisation des données avec hashlib

* Objectif : Vérifier que le mot de passe est hashé dans la base de donnée



2. Marquage de saisie

* Objectif: Vérifier que le champ du mot de passe cache les caractères



## Tests d'intégration:

### Scénario 1: Installation initiale, nouveau joueur, sans publication

* Action: Créer un compte avec "Online:OFF", puis jouer une partie.

* Attendu: Le score est sauvegardé en local. Aucun appel API.

* Observation: La console de debug affiche "Partage de score : OFF".

* Résultat: Réussi

### Scénario 2: Installation existante, activation de la publication

* Action: Cliquer sur le bouton "Mode online" pour passer de OFF à ON

* Attendu: Les scores locaux non synchronisés partent sur Render.

* Observation: avec _sync_pending_scores, il identifie les scores avec status_sync = 0 (score qui attendent la connexion). Puis les envoie via POST /scores. La console affiche "score enregistré dans PostgreSQL après changement avec le bouton. Le champ "status_sync" à 1 en local"

* Résultat: Réussi

### Scénario 3: Installation initiale, joueur existant, récupération

* Action: Supprimer database.db, se connecter avec un compte existant via l'inscription. puis mettre "Mode online".

* Attendu: L'historique de la base de donnée distant est rapatrié en local automatiquement

* Observation: Au login, _fetch_remote_history appelle GET /scores/{username} . Les scores apparaissent dans le TOP 10 LOCAL sans avoir joué.

* Résultat: Echec

# Erreurs restantes

1) Latence: Le premier appel est lent. Car Render doit réveiller l'API.

2) Sécurité: Une énorme faille de sécurité a été créée par erreur. Elle sera corrigée par la suite. Actuellement, un nouvel utilisateur peut se connecter avec le pseudo d'une autre personne en s'inscrivant. Puis, il peut récupérer les scores de l'utilisateur en question.

# Solution:

1) Impossibilité d'éviter la latence en étant gratuit en utilisant Render.

2) Mise en place d'une contrainte d'unicité sur le pseudonyme en base de donnée et migrer la vérification des identifiants côté Backend pour empêcher l'usurpation par une simple inscription

# Prompts utilisés:

1. Prompt à Gémini: "Je développe un jeu Snake en Python et je souhaite ajouter la fonctionnalité suivante: Un classement de score global. C'est à dire un score qui serait accessible avec différentes machines. J'hésite à utilier Flask ou bien FastAPI pour le backend de mon jeu. Pourrais-tu me donner les avantages et inconvénients de chacun ?"

2. Prompt à Claude: "J'ai une erreur dans ma fonction _publish_to_Server. Quand le serveur est éteint, Mon jeu plantait au lieu d'afficher un message d'erreur. Regarde moi cette partie de code. Peux tu me trouver l'erreur ? "

3. Prompt à gémini: "J'ai un soucis dans les champs d'inscriptions/connexions. Il m'est impossible de noter dans les champs d'username et de password. Pourrai tu trouver la cause dans cette fonction ?"

Sources:

https://www.json.org/json-fr.html

https://www.redhat.com/fr/topics/api/what-is-a-rest-api

https://realpython.com/python-requests/

https://mermaid.js.org/

https://render.com/



