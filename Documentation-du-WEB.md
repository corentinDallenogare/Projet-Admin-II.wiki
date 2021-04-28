# Description de la solution utilisée 

Afin de mettre en place nos sites web, nous avons décider d'utiliser [apache2 ](https://httpd.apache.org/). 
Vous pouvez retrouver l'analyse complète de ce service [à l'adresse suivante](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Analyse-service-WEB).

# Organisation des fichiers de configurations 

Nous avons décidé d'utiliser une architecture simple. Dans la DMZ se trouve les différents services présents dans celle-ci. Le dossier "web" contient tous les fichiers nécessaires au fonctionnement de nos sites. Un sous-dossier "b2b" contient la page html et php de notre site dynamique.  Un sous-dossier "www" contient la page html de notre site statique.
Vous pouvez retrouver la description des différents fichiers un peu plus bas.


    Projet/

	    | _ dmz/
		| _ web/
	                | _ www/
                           | _ index.html
                        | _ b2b/
                           | _ index.php
		        | _ Dockerfile
                    | _ apache2.conf
                   
            | _ docker-compose.yml

# Description des Fichiers
## index.html
Il s'agit du fichier de notre site web statique. Il contient uniquement une page html

## index.php
Il s'agit du fichier de notre site web dynamique. Celui-ci fait appel à notre base de donnée en utilisant du php

## Dockerfile
Ce fichier permet la déclaration de notre conteneur docker. Il va permettre de choisir l'image utiliser ainsi que les applications à installer. 
Ici, nous utilisons l'image php-apache et nous installons les applications suivantes : 
* nano , qui permet la modification de fichiers dans la console linux
* mysqli, qui permet d'utiliser du langage mysql
Nous effectuons également les dernières mises à jour de notre image afin d'éviter tout problèmes d'incompatibilité. 

## apache2.conf
Ce fichier contient les directive permettant de configurer notre serveur apache. 

# Maintenance

### Afin de mettre à jour le système, utilisez les commandes suivante : 
       sudo apt-get update && sudo apt-get upgrade -y
       sudo apt-get install bind9 bind9-doc dnsutils

### Afin de rajouter un hote, rajoutez une ligne comme décrit dans la section [l1-6.ephecti.be](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Documentation-DNS#l1-6ephectibe)

### Afin de supprimer un poste utilisateur, supprimer la ligne correspondante dans le fichier l1-6.ephecti.be

### Si le service ne fonctionne pas correctment, différentes possibilitées s'offfrent à vous. 
* Aller regarder les fichiers de log (présent dans le conteneur soa_externe): 
     Vous pouvez les retrouver au chemin suivant : "/var/log/apt". Le fichier pour les logs de bind se nomme "history.log". Afin d'afficher le contenu du fichier, utilisez la commande "cat history.log"
* Effectuer un ping afin de voir si l'hote est joignable
* Utiliser l'outil "dig" afin de voir si vous reçevez une réponse du SOA

# Aide à la configuration 

Pour vous aider dans la configuration des fichiers. Vous pouvez utiliser différentes commandes : 
* named-checkzone nomDeZone nomDeZone : cela va vous indiquer si votre fichier de zone est valable
* named-checkconf nomDuFichierDeConfiguration : cela va vous indiquer si votre fichier de configuration est valable

# Erreurs fréquentes : 

Les erreurs les plus fréquentes sont celles-ci : 

1. Mauvaise configuration dans le fichier de zone : 
     -> utilisez l'outils named-checkzone afin de trouver l'erreur. Celui-ci vous indiquera la ligne ou l'erreur est présente. Les erreurs fréquentes sont les suivantes : 

       * Oubli d'un "."
       * Une tabulation de trop
       * Adresse ip eronnée
       * Erreur dans le nom du service 
Lors de l'utilisation de l'outil dig, vous pouvez obtenir une réponse différente de celle attendue. En effet, ovh a déjà mis en place un service DNS. il faut donc que votre zone soit valide afin d'obtenir les bonnes réponses

2. Mauvaise configuration des fichiers named.conf / named.conf.option / named.conf.local : 
     -> utilisez l'outils named-checkconf afin de trouver l'erreur. Celui-ci vous indiquera la ligne ou l'erreur est présente. Les erreurs fréquentes sont les suivantes : 

       * L'interface d'écoute est mal définie -> si nous laissons "127.0.0.1", le soa écoute sur lui-même
       * La récurion est activée -> celle-ci doit être désactivée lors de la configuration de bind en tant que soa externe
       * La zone est mal indiquée -> La synthaxe de la déclaration de zone est incorracte ( vérifier s'il ne manque pas des " ou des .)  

3. Mauvaise configuration du fichier Dockerfile/docker-compose : 
     -> Lancez le docker-compose et regardez les erreurs (pour ce faire il ne faut pas mettre le "-d" à la fin de la commande"

       * Les fichiers sont mal copiers -> le chemin du fichier est peut être erronné
       * Les fichiers ne sont pas copier à l'endroit adéquat
       * Le port est erroné
4. Mauvaise configuration du firewall : 

       * Le firewall bloque automatiquement le port 53
5. Le port est déjà utilisé: 
     -> Si le port est déjà utilisé, le service ne sera pas accessible   

       * Utilisez la commande "netstat -a" afin d'identifié les ports utilisés sur votre machine. 
       * Fermez le processus utilisant le port. Utilisez pour cela la commande "kill"









