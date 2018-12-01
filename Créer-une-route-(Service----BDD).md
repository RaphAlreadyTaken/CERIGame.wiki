**Principe**

Un service, pour transmettre des informations au contrôleur, doit pouvoir effectuer des requêtes vers la partie modèle et les bases de données.

Ainsi, il faut prévoir un mécanisme de redirection des demandes vers les différentes BDD.

**Dans le projet**

Pour créer une route du service vers une base de données, il faut suivre les étapes suivantes:

1. Ajouter une fonction dans le service:

this.isLoggedIn = function()

{

	return $http

	.post('http://localhost:3131/checkLog', {'id': userId})

	.then(function(response)

        {

                return response;

 	});

};