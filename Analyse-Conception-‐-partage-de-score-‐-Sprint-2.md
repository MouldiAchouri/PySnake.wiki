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