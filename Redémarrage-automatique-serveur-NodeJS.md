Redémarrer le serveur à la main à chaque modification c'est pénible. Dans le tuto (voir wiki), on peut trouver un paragraphe sur un outil permettant un restart automatique du serveur NodeJS à chaque modification effective du code.

J'ai un peu galéré pour le faire fonctionner, donc voici la procédure:

- Si NodeJS installé par l'installeur Windows, le **désinstaller**.
- **Installer NodeJS** par le terminal Ubuntu (_sudo apt-get install nodejs_).
- Vérifier que **npm** est bien **installé** (_sudo apt-get install npm_).
- Tout **mettre à jour** (_sudo apt-get update_ puis _sudo apt-get upgrade_).
- **Installer nodemon** (_sudo npm install --save-dev nodemon_).
- **Récupérer le fichier package.json** de la branche Etape1 (version avec la commande "devstart": "nodemon server.js").
- Si le serveur NodeJS est lancé, **l'arrêter**.
- **Relancer** le serveur NodeJS avec la commande _npm run devstart_.
- **Vérifier** que le serveur se **relance** bien à chaque modification + sauvegarde du code.