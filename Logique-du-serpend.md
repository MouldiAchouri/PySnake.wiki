# Logique du serpent
Cette page explique le fonctionnement du serpent dans le jeu.

## Structure
Le serpent est représenté par une liste de segments (coordonnées [x, y] ).  
******La tête****** : le premier élément de la liste (segment[0]).  
******le corps****** : Les éléments suivants.

## Mouvement
Le mouvement est géré par la boucle principal selon un intervalle de temps défini avec (move_delay) qui réduit selon le nombre de pomme mangé

******calcul de la nouvelle tête****** : 
* La position de la tête est calculé en fonction de la direction actuel et de la taille de la cellule.

******Mise à jour du serpent****** : 
* Lorsque le serpent avance, une nouvelle tête s'ajoute
* Si le serpent ne mange pas de pomme, le dernier segment de son corps est supprimé.
* Si une pomme est mangée, le dernier segment est conservé.

## Collision
Une collision entraine la réinitialisation du jeu lorsque:
1. Le serpent touche les murs.
2. le serpent se touche lui-même

## Vitesse
La vitesse du jeu augmente à chaque pomme mangée avec une limite selon un seuil atteint. le (move_delay) diminue rendant la mise à jour du jeu plus rapide.
