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


