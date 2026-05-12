référence sur le CDC au 6.3.1 Partage de score

# Description

Afin de pouvoir simuler une compétition, un système de partage de score doit être
implémenté. Des services en lignes existants sont à favoriser pour atteindre cet objectif.
Le jeu doit récupérer automatiquement les résultats lorsque l’on est sur le “score
board”. A la fin de la partie, le joueur peut choisir de publier ou non son résultat

# Impact du sprint

- Ajout d'un système d'authentification
- Mise en place d'un serveur distant accessible depuis n'importe quelle machine.
- Ajout de la logique de synchronisation des scores local <-> serveur
- Ajout d'un écran de choix de publication à la première connexion
- Le classement pourra désormais afficher des scores de joueurs qui ont publié leur score

# Backlog

Story 1 — Installation initiale, nouveau joueur, sans publication de score
Story 2 — Installation existante, joueur existant, activation de la publication
Story 3 — Installation initiale, joueur existant, récupération des scores sur un nouvel appareil

## Story 1 - Installation initiale, nouveau joueur, sans publication de score

En tant que joueur,
je veux avoir le choix de ne pas publier mes scores,
afin de n'avoir que le classement local.

### Cas 1 - Connexion initiale
// given
Le joueur installe le jeu

// when
Il se connecte la première fois

// then
Le jeu lui propose de mettre en ligne ses futurs scores

Problème central

Pour implémenter cette story, deux questions principales se posent:

Comment stocker les scores pour un classement global ?
Comment faire faire communiquer le jeu avec le serveur distant ?

#### comparaison des solutions

Stockages distants et locaux

JSON:
- Avantages: Simple, pas de dépendance externe
- Inconvénients: Risque de corruption si accès simultanés (n'est pas convenable pour ce projet)

SQLite:
- Avantages: Resistance, facilement intégrable à python
- Inconvénients: Plus complexe à mettre en place.

PostGreSQL:
- Avantages: + robuste que SQLite, il est mieux convenable pour des connexions simultanés
- Inconvénients: Très lourd en local. Mais en distant, ce n'est pas un problème

##### Choix
Les choix retenus sont le JSON pour le stockage local et PostgreSQL. En local, les risques de corruptions sont quasiment inexistants, car il y a qu'un joueur par machine en principe. De plus, si par malheur la sauvegarde se retrouve corrompu, il sera tout de même possible de récupérer ses scores avec le serveur distant.
PostgreSQL est retenu pour le stockage distant, car il est bien plus robuste et gère beaucoup mieux l'écriture de plusieurs joueurs à la fois


##### comparaison de framework

Flask :
- Avantages: léger, flexible, facile à prendre en main
- Inconvénients: Synchrone par défaut. Il peut ralentir avec plusieurs joueurs simultanés

FastAPI:
- Avantages: Asynchrone
- Inconvénients: Nécessite une structuration soignée des modèles de données dès le départ.

Django:
- Avantages: Complet, administration intégrée, bonne sécurité
- Inconvénients: Trop lourd et complexe pour un petit projet.

Supabase:
- Avantages: Déploiement rapide
- Inconvénients: Dépendant d'un service tiers.

### Choix:

J'ai décidé de prendre FastAPI pour son asynchronisme. Cela permettra aux joueurs de jouer sans interruption sans avoir à attendre que la communication se termine

### Cas 2 - Choix offline
// given
Le jeu propose au joueur de mettre en ligne ses scores

// when
Le joueur refuse

// then
Il reste offline et ne voit que ses propres scores locaux.

### Questionnement

Comment garantir que le choix du joueur est respecté tout au long du jeu ?
- Comment s'assurer qu'aucun score ne s'envoie au serveur distant si le joueur a refusé la publication ?
- Comment garder en mémoire le choix de publication de l'utilisateur ?
- Comment afficher uniquement les scores locaux sans avoir les scores des autres joueurs en distant ?

#### Réflexion

Le choix du joueur doit suivre à la fermeture du jeu. Deux approches sont possibles:
- Stocker la préférence côté serveur.
- Stocker localement.

Stocker côté serveur imposerait au joueur d'avoir du réseau. Ce qui serait contradictoire pour l'utilisateur de rester offline. Stocker localement selon moi est la plus cohérente.

##### Affichage du classement

En mode offline, le classement doit uniquement contenir les scores des joueurs locaux. Il ne doit pas avoir de tentative de récupération du classement global

### Conclusion

La préférence du joueur doit être stockée localement et vérifiée avant chaque communication avec le réseau.


### Cas 3 - Choix online
// given
Le jeu propose au joueur de mettre en ligne ses scores

// when
Le joueur accepte

// then
Il reste online, voit les scores des autres joueurs et publie les siens

### Questionnement
- Comment fusionner les scores locaux et distants dans un seul classement ?
- Comment gérer le cas ou le serveur serait inaccessible au moment de la publication

### Réflexion

A la fin d'une partie, le score doit être envoyé au classement global. Deux approches étaient faisables:
- Envoyer les scores de manière synchrone -> le jeu attend la réponse du serveur avant de continuer.
- Envoyer les scores de manière asynchrone -> Le jeu continue pendant que l'envoi se fait en arrière plan.

### Classement local et distant

Le joueur online doit voir un classement qui fusionne avec ses scores locaux et distants.

### Indisponiblité serveur

Le serveur pourrait être inaccessible au moment de la publication de score. Dans ce genre de situation, le score ne doit pas être perdu. Il doit être stocké localement avec un status "non synchronisé" et sera envoyer dès lors que la connexion se rétablisse.


### Conclusion
L'envoi de score se fait en arrière plan pour éviter de bloquer le jeu. Les scores sont tout d'abord ajouté en local avec un statut de synchronisation. puis envoyé. Le classement va regrouper les classement locaux et distant.

---

# Story 2 — Installation existante, joueur existant, activation de la publication de score

En tant que joueur,
je veux pouvoir passer en ligne lorsque je le souhaite,
afin de pouvoir envoyer mes anciens scores.

## Cas 1 — Activation de l'option de partage
//given 
Le joueur s'est connecté au jeu

//when 
Le joueur décide de passer en mode "Online"

//then 
Le jeu affichera les scores des autres joueurs ainsi que ses scores locaux

### Questionnement

Où placer l'option d'offline/online lorsque le joueur est déjà connecté ?
Comment mettre à jour le classement immédiatement après activation ?

### Réflexion
Pour l'emplacement de l'option de préférence, il m'était assez logique de le placer dans les paramètres dans le coin option du jeu
C'est pour moi un endroit naturel pour modifier une préférence sans interrompre l'expérience.

Mise à jour du classement
Dès que le joueur active l'online, le classement doit montrer les scores des autres joueurs immédiatement.

Conclusion
L'option d'online/offline se trouve dans les options. Son activation au mode online déclenche immédiatement une actualisation automatique du classement global. 

Cas 2 — Historique local synchronisé
//given 
Le joueur est passé en mode "Online"

//when 
Le jeu publie l'historique de score local

//then 
Les autres joueurs verront les scores de ce joueur

### Questionnement

Comment identifier les scores locaux qui n'ont pas encore été envoyés au serveur ?
Comment éviter d'envoyer plusieurs fois le même score ?

### Réflexion

### Identification des scores non synchronisés

Chaque score local possède un statut de synchronisation. Lors de l'activation du mode "online", le jeu regarde tous les scores locaux et n'envoie que ceux dont le statut est "non synchronisé". Une fois envoyé avec succès, le statut est mis à jour pour éviter de renvoyer les vmêmes scores et avoir des doublons.

### Envoi en arrière-plan
Pour ne pas bloquer le joueur, cet envoi se fait en arrière-plan. Le joueur peut continuer à jouer ou naviguer sans bloquage du jeu.

### Conclusion

Lors de l'activation de l'online, tous les scores locaux non synchronisés sont envoyés au serveur en arrière-plan . Chaque score envoyé avec succès est marqué comme synchronisé dans la base de donnée pour éviter les doublons.

---

Story 3 — Installation initiale, joueur existant, activation de la publication de score

En tant que joueur,
je veux pouvoir me connecter sur un autre ordinateur,
afin de reprendre mes scores.

### Cas 1 — Récupération d'anciens scores

//given 
Un ancien joueur se reconnecte sur un autre ordinateur

//when 
Il accepte l'option de publication

//then 
Le jeu va récupérer ses anciens scores en local

### Questionnement

Comment le jeu sait-il que le joueur possède déjà des scores sur le serveur ?
Comment recevoir ces scores sur la nouvelle machine sans perdre de données ?
Comment sécuriser la récupération pour éviter qu'un joueur récupère les scores d'un autre ?

### Réflexion

### Identification du joueur sur un nouvel appareil
Sur une machine différente, le jeu ne possède aucune donnée locale sur le joueur. Lors de la connexion, si le compte n'existe pas en local, le jeu doit communiquer avec le serveur pour vérifier l'identité du joueur. C'est uniquement si cette vérification réussit que le joueur est autorisé à récupérer ses données.

### Sécurisation de la récupération

Sans sécurité, n'importe qui pourrait créer un compte avec le pseudo d'un autre joueur et récupérer ses scores. Il faut donc que la vérification des utilisateurs se fasse côté serveur. Le serveur est la seule source de vérité pour l'authentification.

### Réception des scores

Une fois l'identité vérifiée et l'online acceptée, le jeu doit récupérer tous les scores en lien à ce joueur sur le serveur et les sauvegarder localement. Cette récupération doit se faire en arrière-plan pour ne pas bloquer l'accès au jeu.

### Conclusion

La connexion sur un nouvel appareil passe par une vérification côté serveur. Une fois validée, les scores sont rapatriés en arrière-plan et sauvegardés localement.

### Cas 2 — Serveur inaccessible
//given 
Un ancien joueur se reconnecte sur un autre ordinateur

//when 
Il accepte la sync mais le serveur est injoignable

//then 
Le jeu démarre quand même et affiche uniquement les scores locaux

### Questionnement

Que se passe-t-il si le serveur ne répond pas lors de la tentative de récupération ?

### Réflexion

### Connexion inexistant
En cas ou le joueur n'a pas de connexion, le joueur ne pourra pas se connecter au jeu. Il lui sera obligatoire de se connecter au moins une fois pour sa première connexion sur une nouvelle machine.

### Cas 3 — Récupération après perte réseau

//given 
Le serveur était inaccessible lors de la connexion

//when 
Le réseau est rétabli et le joueur joue une partie

//then 
Les scores sont synchronisés automatiquement

### Questionnement

Comment le jeu détecte-t-il que le réseau est de nouveau disponible ?
Comment s'assurer que les scores joués hors ligne sont bien envoyés une fois reconnecté ?

### Réflexion

### Détection du réseau rétabli

Vérifier en permanence l'état du réseau consomme des ressources pour rien. Le moment le plus naturel pour tenter une synchronisation, c'est à la fin d'une partie — le jeu tente d'envoyer le score qui vient d'être joué. Si l'envoi réussit, les scores en attente sont également envoyés en même temps.

### Scores en attente

Tous les scores joués hors ligne sont conservés localement avec un statut "non synchronisé". Dès qu'un envoi réussit, tous les scores en attente sont envoyés automatiquement sans que le joueur ait à faire quoi que ce soit.

### Conclusion
La synchronisation est tentée à chaque fin de partie. Les scores non synchronisés sont conservés localement et envoyés automatiquement dès que le réseau est rétabli.


# Conception

## MCD

<img width="700" height="400" alt="MCD2" src="https://github.com/user-attachments/assets/3a7cda07-a9e8-4460-aa9e-8efed7af276a" />

Le MCD modélise les deux tables principales : le Joueur et le Score. Un joueur peut avoir zéro ou plusieurs scores (0,n), mais chaque score appartient obligatoirement à un seul joueur (1,1). Le champ synchronisation indique si le score a été envoyé au serveur ou non.


## MLD

<img width="840" height="546" alt="MLD2" src="https://github.com/user-attachments/assets/8defc3cd-9529-4cc3-91b2-e60457dbcf14" />

Le MLD reprend le MCD. La table "user" stocke les identifiants des joueurs avec leur mot de passe hashé. La table score contient les résultats de chaque partie et est liée à user via la clé étrangère iduser. Le champ sync permet de suivre l'état de synchronisation de chaque score avec le serveur distant.

## Schéma d'infrastructure

<img width="800" height="400" alt="SchémaInfra2" src="https://github.com/user-attachments/assets/5a635baf-d946-471a-925f-114c5ac0e39b" />

Le schéma montre la séparation entre l'environnement local du joueur et le serveur distant hébergé sur Render. Le jeu communique avec FastAPI via trois types de requêtes : l'authentification (POST /login, POST /register), l'envoi de scores (POST /scores) et la récupération du classement (GET /leaderboard). En local, les données sont stockées en persistance dans un fichier user.json.

## Diagramme de séquences

<img width="500" height="500" alt="DiagrammeSéquence" src="https://github.com/user-attachments/assets/dde08c9f-db8a-40b6-9d28-d0954fbab108" />

Le diagramme retranscrit les échanges entre les composants selon les trois scénarios. En hors-ligne, aucun appel réseau n'est effectué. Lors de l'activation de la sync, les scores non synchronisés sont envoyés un par un au serveur. Sur un nouvel appareil, le joueur est d'abord authentifié côté serveur avant que ses scores soient rapatriés en local en arrière-plan.
