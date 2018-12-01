**Principe**

Un service, pour transmettre des informations au contrôleur, doit pouvoir effectuer des requêtes vers la partie modèle et les bases de données.

Ainsi, il faut prévoir un mécanisme de redirection des demandes vers les différentes BDD.

**Dans le projet**

Pour créer une route du service vers une base de données, il faut suivre les étapes suivantes:

1. Ajouter une fonction dans le service:

this.method = function(param)

{

	return $http
	.post('http://localhost:3131/newRoute', {'paramPost': param})
	.then(function(response)
        {
            return response;
        });
};

Cette méthode effectue une requête HTTP POST vers l'adresse _http://localhost:3131/newRoute_ avec un paramètre _paramPost_.

2. Créer le fichier route _newRoute.js_. Dedans, gérer la connexion à la base concernée + requête (cf. fichiers existants pour les détails).

3. Mettre à jour le fichier _server.js_:
     - Ajouter la ligne var newRoute = require('./CERIGame/app/routes/newRoute'); //Import fichier newRoute.js
     - Ajouter la ligne app.use('/newRoute', newRoute) //Utilise la variable newRoute (importation newRoute.js)