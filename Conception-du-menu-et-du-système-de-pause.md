Page Wiki : Conception du Menu et Système de Pause

Cette page explique comment le menu fonctionne et interagit avec la logique du serpent.
# Les états

Le jeu utilise un système d'état géré par la classe Menu. L'état du jeu va déterminer si le mouvement du serpent doit être exécuté ou suspendu.

État actif (menu.active = True) : Le jeu est en pause. La méthode _update() de la classe Game s'arrête via un return si le menu est actif.

État jeu (menu.active = False) : Le serpent se déplace normalement.

Cela évite des calculs inutiles et permet d'économiser des ressources dans les phases de pause.

# Architecture du menu (navigation dynamique)

À la place de créer plusieurs menus figés, la classe Menu utilise une propriété dynamique current_options (via @property).

Logique : Le menu change son contenu en fonction du contexte (in_options, confirm_quit).

Navigation : (% len(options)) permet d'avoir une navigation circulaire : lorsqu'on est en bas dans la liste, cela ramène automatiquement le curseur au sommet, et inversement.

# Le système de compte à rebours

Pour éviter que le joueur soit surpris par la reprise immédiate du mouvement du serpent, un système de compte à rebours a été ajouté.

Fonctionnement : Lorsque l'option "Reprendre" est sélectionnée, le menu.timer effectue un décompte de 3 secondes.

Impact technique : Le jeu reste en pause (self.active = True) tant que le timer n'est pas à zéro, mais les entrées clavier du menu sont désactivées.

Verrouillage des entrées : Pendant le décompte, self.active reste True pour bloquer le serpent et self.countdown bloque aussi les entrées du menu pour éviter que l'utilisateur change d'option au dernier moment.