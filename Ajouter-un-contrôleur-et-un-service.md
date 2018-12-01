**Principe**

Chaque nouveau type d'élément à afficher dans les vues doit être associé à un contrôleur et à un service (modèle MVC).

Par exemple, pour gérer les quizz, on va créer un contrôleur _quizzController_, qui va contenir des méthodes et variables permettant de gérer les quizz.

Les méthodes et variables seront appelées par la vue (angularJS), et feront elles-mêmes appel à un ou plusieurs services associés.

Pour les quizz, on va donc créer un service _quizzService_. Le service va s'occuper du backend, faire les requêtes BDD, aller chercher les informations dans les classes (pas vraiment applicable ici) et les renvoyer au contrôleur.

Le contrôleur, enfin, va renvoyer les informations mises à jour à la vue pour affichage frontend.

**Dans le projet**

Il faut suivre quelques étapes pour créer un contrôleur et un service associé:

1. Créer le fichier **trucController.js** dans le répertoire _controllers_.
2. Dans le fichier _app.js_ -> Ajouter la ligne app.controller('trucController', trucController)
3. Dans les fichiers _index.html_ et _login.html_ -> Ajouter la ligne <script src="/controllers/trucController.js"></script>
4. Créer le fichier **trucService.js** dans le répertoire _services_.
5. Dans le fichier _app.js_ -> Ajouter la ligne app.service('trucService', trucService)
6. Dans les fichiers _index.html_ et _login.html_ -> Ajouter la ligne <script src="/services/trucService.js"></script>


Une fois les fichiers créés, mettre les méthodes voulues dedans.