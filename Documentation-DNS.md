# Description de la solution utilisée 

Afin de mettre en place notre résolution DNS externe, nous avons décider d'utiliser [BIND 9 ](https://doc.ubuntu-fr.org/bind9). 
Vous pouvez retrouver l'analyse complète de ce service [à l'adresse suivante](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Analyse-service-DNS).

# Organisation des fichiers de configurations 

    Projet/

	    | _ dmz/
		| _ soa_externe/
	                | _ zone/
                           | _ l1-6.ephecti.be
		        | _ Dockerfile
                    | _ named.conf

# Description des Fichiers
## l1-6.ephecti.be
Il s'agit du fichier de zone du soa externe. Il contient les informations nécéssaire au fonctionnement du serveur DNS de notre entreprise. 
Dans ce fichier, on y déclare les différents ressources records liés aux différents services de notre dmz ainsi que les différentes informations utilisées pour la délégation.

## Dockerfile
Ce fichier permet la déclaration de notre conteneur docker. Il va permettre de choisir l'image utiliser ainsi que les applications à installer. 
Ici, nous utilisons l'image Ubunu et nous installons les applications suivantes : 
* curl , qui permet d'aficher une page html dans la console linux
* BIND 9, qui est le système qui gère la résolution DNS de la zone
Nous effectuons également les dernières mises à jour de notre image afin d'éviter tout problèmes d'incompatibilité. 

## named.conf
Il s'agit du fichier de configuration de BIND. C'est dans celui-ci que nous allons décrire le fonctionnement de celui-ci. 
Différentes options sont disponibles tel que : 
* listen-on {} : permet de configurer sur quelles ip on écoute
* allow-query {} : permet d'autoriser des hotes spécifique a utiliser le serveur DNS
* allow-transfer {} 
* pid-file "/var/run/named/named.pid"; : permet de déclarer le chemin du fichier pid
* allow-recursion {} : Permet d'autoriser la recurion

Il faut également définir la zone a utiliser dans ce fichier. 
Pour se faire, nous effectuons la déclaration suivante : 

    zone "l1-6.ephecti.be" IN{                                         
             type master ;                                                  
             file "/etc/bind/master/l1-6.ephecti.be";                
            allow-update { key rndc-key; };     
    };  
Nous indiquons donc le nom de la zone, le chemin ou la trouver, ainsi que le type de la zone. 

