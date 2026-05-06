# Partage de score

# Analyse scénario 1: Installation initiale, nouveau joueur, sans publication de score

Ce scénario apporte le choix à l'utilisateur de pouvoir partager ses scores en ligne ou bien de rester anonyme. Cela va permettre de retirer une frustration à l'utilisateur qui n'ont pas de réseau ou bien qui ne voudraient pas publier leur score. Leurs scores seront tout de même ajoutés localement, ce qui leur permet de suivre leur propre progression personnelle malgré l'absence de compte ou connexion. Et ceux qui voudraient jouer compétitivement, ils pourront s'inscrire et publier leur score.



# Analyse scénario 2: Installation existante, joueur existant, activation de la publication

Un utilisateur peut changer d'avis en s'inscrivant au jeu. Afin de ne perdre aucun score fait localement, le joueur pourra publier ses anciens scores, même joué localement. Cette fonctionnalité permettra d'éviter "les fausses punitions" contre les joueurs ne s'étant pas inscrit au tout début en perdant ses anciens scores.



# Analyse scénario 3: Installation initiale, Joueur existant, activation de la publication

Un joueur peut finir par changer d'appareils pour continuer à jouer. Ils doivent pouvoir récupérer localement leur score publié sur leur nouvel appareil afin de ne pas perdre ses scores. Un utilisateur peut beaucoup tenir à ses scores. Une perte de ses données peut amener à une frustration du joueur. Il est donc important que les scores des joueurs soient pérennes.


# Possibilité techniques: 

1. PaaS (Render)

Render est une plateforme qui va héberger un ordinateur pour y faire tourner le code. Avec Render, il faut coder le backend et gérer le déploiement. La version gratuite est suffisante pour mon projet de PySnake. 

Source:

Plan: https://render.com/docs/free

Render: https://render.com/

Documentation Render: https://render.com/docs

2. BaaS (Supabase)

Supabase permet de seulement mettre en ligne une base de donnée PostgreSQL, contrairement à Render. Puis via une clé d'API, la base de donnée et le code vont pouvoir communiquer entre eux.
Avec ce choix, il n'y a pas besoin de coder le backend. Car il est géré par Supabase directement. La version gratuite permet d'avoir une limite très élevée pour mon projet de Snake.

Source:

Supabase: https://supabase.com/

Plans: https://supabase.com/pricing

Documentation python : https://supabase.com/docs/reference/python/introduction


3. Auto-hébergement (avec Pocketbase)

Avec l'auto-hébergement, on a la possibilité d'ouvrir un serveur privé ou public avec la sécurité totale des données. Avec Pocketbase, on peut regrouper en un exécutable la base de donnée et le serveur. Il faut seulement lancer un exécutable sur une machine différente qui est connectée à internet. Le budget varie beaucoup selon les besoins. 


Source: 

Pocketbase: https://pocketbase.io/

Documentation Pocketbase: https://pocketbase.io/docs/


# Solutions implémentées:

J'ai choisi de partir sur Supabase pour la gestion de score en ligne.

Contrairement à Render, Supabase propose une interface très simple et une configuration très rapide. Il y a besoin que de très peu de code et la version gratuite est largement suffisante pour mon usage.

Ma stratégie est la suivante:

1. Ajouter les clés API de Supabase dans le .env

2. Créer la table leaderboard sur Supabase avec les colonnes id, username, score, timer et created_at.

3. Rediriger les scores sur les tables ajoutées sur Supabase.

4. Ajouter les conditions d'anonyme et de connexion/inscription


