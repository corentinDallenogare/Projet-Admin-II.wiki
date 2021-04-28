# Description de la solution utilisée 

Afin de mettre en place nos sites web, nous avons décidé d'utiliser [apache2 ](https://httpd.apache.org/). 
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

# Description des fichiers
## index.html
Il s'agit du fichier de notre site web statique. Il contient uniquement une page html

## index.php
Il s'agit du fichier de notre site web dynamique. Celui-ci fait appel à notre base de données en utilisant du php

## Dockerfile
Ce fichier permet la déclaration de notre conteneur docker. Il va permettre de choisir l'image utiliser ainsi que les applications à installer. 
Ici, nous utilisons l'image php-apache et nous installons les applications suivantes : 
* nano , qui permet la modification de fichiers dans la console linux
* mysqli, qui permet d'utiliser du langage mysql
Nous effectuons également les dernières mises à jour de notre image afin d'éviter tout problème d'incompatibilités. 

## apache2.conf
Ce fichier contient les directives permettant de configurer notre serveur apache. Vous pouvez retrouver le fichier [https://github.com/corentinDallenogare/Projet-Admin-II/blob/main/dmz/web/apache2.conf](ici), ainsi que les commentaires associés aux différentes directives.

## docker-compose.yml
Afin d'automatiser notre conteneur docker, nous utilisons un fichier docker-compose. Celui-ci a la syntaxe suivante : 

      web:
        build: ./web/.
        ports:
          - "80:80"
        networks:
          reseau_dmz:
              ipv4_address: 192.168.7.1
        volumes:
          - ./web/www:/var/www/html/
          - ./web/b2b:/var/www/b2b/
          - ./web/apache2.conf:/etc/apache2/apache2.conf

        container_name: web 

Vous pouvez retrouver la documentation liée au fichier docker-compose [ici](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Documentation-Docker#docker-composeyml). 


### Mise en place de virtual hosting. 

Afin d'héberger plusieurs sites web sur un seul serveur apache, nous avons eu recours au virtual hosting. 
Voici un exemple de déclaration d'un hôte virtuel : 

	<VirtualHost *:80>
		#nom du serveur
		ServerName b2b.l1-6.ephec-ti.be
		ServerAdmin he201885@students.ephec.be
		#répertoire de stockage des fichiers
		DocumentRoot /var/www/b2b

		#stockage des logs 
		CustomLog ${APACHE_LOG_DIR}/access.log combined
		ErrorLog ${APACHE_LOG_DIR}/error.log
		
		<Directory /var/www/b2b>
			Options -Indexes +FollowSymLinks
			AllowOverride All
		</Directory>

	</VirtualHost>

* ServerName = l'url de notre hôte virtuel
* ServerAdmin = l'administrateur de l'hôte virtuel
* DocumentRoot = le chemin de stockage de nos pages web pour notre hôte virtuel
* CustomLog /ErrorLog = le chemin de stockage de nos fichiers de logs
* <Directory > </Directory> = les directives appliquées à notre répertoire

### Rajouter un site web 
Afin de rajouter un nouveau site web, il vous faut créer un nouveau virtual host. L'ajout d'un virtual host se fait dans le fichier "apache2.conf". Suivez l'exemple ci-dessus afin d'obtenir le résultat souhaité.

Il faut ensuite créer votre page html. Celle-ci doit être enregistreé à l'endroit spécifié dans la directive "DocumentRoot". Afin que celle-ci s'affiche automatiquement lorsque vous rentrez votre url, nommez la "index.html" ou index.php".

Il faut également rajouter les directives permettant de copier les fichiers dans notre serveur apache. Pour cela rajoutez la ligne 

      COPY chemin/index.html /var/www/html/index.html
dans le dockerfile.
 Il faut également rajouter un volume dans notre fichier docker-compose : 

      volumes:
          - ./chemin:/var/www/html/

Pour finir, il faut rajouter le nom du service dans notre fichier de zone de notre soa. Pour cela, rendez-vous a [cette page](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Documentation-DNS#l1-6ephectibe)

### Supprimer un site web 

Pour supprimer un site web, supprimer toutes les directives faisant appel à lui. Voici la liste des fichiers contant les directives : 

* Dockerfile (la ligne COPY)
* docker-compose (la ligne dans le volume)
* apache2.conf (la partie virtual hosting)
* l1-6.ephec-ti.be (la déclaration dans le DNS)
* Les fichiers du site web (html/php)

# Maintenance

### Afin de mettre à jour apache, utilisez les commandes suivantes : 
       sudo apt-get update && sudo apt-get upgrade -y
       $ sudo apt install apache2

### Si le service ne fonctionne pas correctement, différentes possibilitées s'offrent à vous. 
* Aller regarder les fichiers des logs (présent dans le conteneur web): 
     Vous pouvez les retrouver au chemin suivant : "/var/log/apache2". 

        * error.log : 
             Regroupe les erreurs liées au traitement des directives du serveur. 
             Il notamment contient des informations lorsque le serveur a un problème au démarrage

        * acces.log : 
             Regroupe les événements liés au serveur. Chaque lignes correspond a une requête. 
             Les informations stockées sont diverses : IP, date, heure, ressource demandée, code de réponse etc.

* Effectuer un ping afin de voir si le site est joignable.
* Utiliser l'outil "curl" afin de voir si vous reçevez une réponse du serveur web

# Erreurs fréquentes : 

Les erreurs les plus fréquentes sont celles-ci : 

1. Mauvaise configuration des directives d'apache : 
     -> lancez la commande "docker-compose up" sans mettre le "-d". Cela vous indiquera la faute présente dans le fichier apache2.conf :

       * Oubli d'un "."
       * Une tabulation de trop

2. Mauvaise configuration des hôtes virtuels : 
     -> lancez la commande "docker-compose up" sans mettre le "-d". Cela vous indiquera la faute présente dans le fichier apache2.conf :  

       * Le ServerName est mal défini -> Il doit correspondre a l'url que vous allez utiliser
       * Le DocumentRoot est mal défini -> Il doit indiquer le bon endroit et commencer par un "/"
       * La balise <Directory> contient des directives fausses -> Il faut que les clients aient accès aux dossiers de l'hôte virtuel

3. Mauvaise configuration du fichier Dockerfile/docker-compose : 
     -> Lancez le docker-compose et regardez les erreurs (pour ce faire il ne faut pas mettre le "-d" à la fin de la commande")

       * Les fichiers sont mal copiers -> le chemin du fichier est peut-être erroné
       * Les fichiers ne sont pas copiés à l'endroit adéquat
       * Le port est erroné
4. Mauvaise configuration du firewall : 

       * Le firewall peut bloquer le port 80
5. Le port est déjà utilisé: 
     -> Si le port est déjà utilisé, le service ne sera pas accessible   

       * Utilisez la commande "netstat -a" afin d'identifier les ports utilisés sur votre machine. 
       * Fermez le processus utilisant le port. Utilisez pour cela la commande "kill"









