### Original game
https://www.ponggame.org/

### Subject Requirements
- users should be able to play a live Pong game versus another player directly on the website.
- There must be a matchmaking system: the user can join a queue until they get automatically matched with someone else.
- It can be a canvas game, or it can be a game rendered in 3D, it can also be ugly but in any case, it must be faithful to the original Pong (1972).
- You must offer some customization options (for example, power-ups or different maps). However, the user should be able to select a default version of the game without any extra features if they want to.
- The game must be responsive!
- Think about network issues, like unexpected disconnection or lag. You have to offer the best user experience possible.

### Ou faire les calculs du jeu

Surtout si les calculs sont côté clients tu peux tricher. En faisant tes calculs côté serveur et uniquement l affichage sur le client tu évite en partie la desnychro mais surtout tu as un arbitre de confiance

Perso la façon dont je l ai géré c est que les clients envoie leur inputs (key press, key release) au serveur, le serveur fais tous les calculs de position,trajectoire et envoie la state aux clients à périodes régulières (ils envoies la position de la balle et des 2 raquettes avec leur tailles). Côté client y a vraiment juste du rendu du rectangle, cercle et c est le serveur qui calcul les angles, rebonds, … 

Yes, quand ton back doit “réveiller” ton front (lui envoyer de l info sans qu il en demande) t es obligé de passer pr un socket

### Jouer a plusieurs sur le reseau

pour le chat, les personnes qui parlent sont censées etre sur un navigateur different ? ca se passe comment en fait les personnes parlent d'ou ?
genre un sur chrome , un sur safari ? Y'a d'autres trucs ?


Tu peux en avoir plusieurs sur le meme navigateur, la plupart ont un systeme de "profile" pour avoir plusieurs comptes et donc cookies differents. Et tu peux aussi faire sur plusieurs postes differents (tu peux acceder a un poste en tappant son nom dans l url, genre `http://e1r4p5`
