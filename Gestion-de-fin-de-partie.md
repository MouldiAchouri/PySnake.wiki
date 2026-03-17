Cette page va expliquer comment le jeu détecte une fin de partie et comment il gère la transition ou la réinitialisation

# Défaite
Le jeu identifie une défaite selon deux conditions de collision gérées dans la classe Snake:
* Collision avec les murs: La tête du serpent dépasse les limites définies par WIDTH ou HEIGHT.
* Collision avec le corps du serpent: La tête du serpent entre en contact avec l'un des segments de son corps.
* impact: Lorsqu'une collision est détéctée, l'état du jeu passe à STATE_LOSE. La boucle de mouvement est stoppée net, figeant ainsi la position finale et le score pour permettre au joueur de consulter sa performance

# Victoire
La victoire est un état ou le serpent occupe la totalité de l'espace disponible sur la grille.
* Calcul pour la gestion de la victoire: La victoire est déclarée quand la longueur du serpent est égal au nombre de cellule de la grille (WIDTH//CELL_SIZE) x (HEIGHT//CELL_SIZE)
La logique: A chaque fois que le serpent mange une pomme, une vérification est faite. si la condition est remplie, le jeu bascule dans un état de victoire