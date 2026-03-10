Cette page explique comment le menu fonctionne et interagit avec la logique du serpent.

# Les états
* Le jeu utilise un système d'état géré par la classe Menu. L'état du jeu va déterminer si le mouvement du serpent doit être exécutée ou suspendue.
* Etat actif (menu.active = True) : Le jeu est en pause. La méthode _update() de la classe Game s'arrête via un return si le menu est actif
* Etat jeu (menu.active = False) : Le serpent se déplace normalement.

# Architecture du menu (navigation dynamique)
A la place de créer plusieurs menus figés, la classe Menu utilise une propriété dynamique current_options
* Logique : le menu change son contenu en fonction du context (in_options, confirm_quit)

# Le système de compte à rebours
Pour éviter que le joueur soit surpris par la reprise immédiate du mouvement du serpent, un système de compte à rebours à été ajouté
* Fonctionnement: Lorsque l'option "Reprendre" est séléctionnée, le menu.timer se lance après un décompte de 3 secondes
* Impact technique : Le jeu reste en pause self.active = True tant que le timer n'est pas à zéro, mais les entrée clavier du menu sont désactivées.