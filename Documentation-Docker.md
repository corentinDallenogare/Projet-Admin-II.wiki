# Description 

Docker est un outil nous permettant de créer et déployer une architecture d'application en utilisant le principe de conteneur.
Afin de créer un conteneur, on créer une image Docker. Celle ci permet de configurer l'environement de développement. Nous pouvons par exemple choisir une image ubuntu, mysql, apache, ect. La déclaration des paramètre de ces images se fait dans un dichier "Dockerfile". Celui-ci est interpreté par notre machine qui va donc créer notre conteneur.

# Architecture

Nous avons développer notre architecture de fichier afin d'implémenter plus facilement nos différents conteneur. La synthaxe de ce fichier est très importante. L'indentation doit être scrupuleusement respectée afin que le fichier soit bien interpreté.

Voici une représentation de celle-ci

    Projet/
            
	    docker-compose.yml
		| _ répertoire service 1/
	                | _ information suplémentaire/
                           | _ fichier.conf
		        | _ Dockerfile
                    | _ fichier.conf

            | _ répertoire service 2/
	                | _ information suplémentaire/
                           | _ fichier.conf
		        | _ Dockerfile
                    | _ fichier.conf

## Docker-compose.yml

Docker Compose est un outil qui permet le déploiement et la gestion de plusieurs conteneurs. Il permet également de connecter ceux-ci entre eux facilement à l'aide de "réseaux" virtuels. 

Voici un exemple basique de docker-compose : 
     version: "2"

     services:

       web:
          build: ./web/.
          ports:
             - "5000:5000"
          networks:
             reseau1:
                  ipv4_address: 192.168.7.1
          volumes:
             -./fichier.conf:chemin/fichier.conf

       soa:
          build: ./web/.
          .
          .
          .
     networks:
       reseau1:
          ipam:
             config:
                 - subnet: 192.168.7.0/24
                   gateway:  192.168.7.254

* version: 

      Décrit la version du fichier docker-compose

* services: 

      Cette balise regroupe les différents conteneur docker a créer. 
      C'est dans celle-ci que nous allons déclarer et décrire ceux-ci.

* web: ou soa:

      Il s'agit de balises contenant les informations d'un service défini. 
      Ici la balise web contient les information du conteneur web, et la balise soa contient les information du conteneur soa. 
      
* build: 

      C'est à coté de cette balise que nous allons spécifier le chemin de notre Dockerfile

* ports: 

      Cela nous permet de spécifier des ports précis pour l'utilisation du conteneur

* networks: (si il est englobé dans la balise "service")

      Cela nous permet de spécifier un réseau ainsi qu'une adresse ip a utiliser

* volumes: 

      Dans cette balide, nous allons spécifier le chemin d'un fichier de configuration. 
      Ensuite nous allons spécifier le chemin de destination du fichier.  
      Synthaxe :  - ./cheminDuFichier/Fichier.conf:/cheminDeDestination/fichier.conf
      Lors de la lecture du docker-compose, le fichier à gauche va être copier dans le nouveau conteneur à l'adresse du chemin de destination. 
      Cela va nous permettre de spécifier différentes configurations à notre conteneur. 
      Par exemple : 

         * Un fichier de zone pour un soa
         * Le fichier de configuration d'apache2
         * Un fichier contenant un script SQL

      Il est donc très important de ne pas se tromper dans le nom ou le chemin du fichier.

* networks: (en dehors de la balise services)

      Cela nous permet de créer un réseau sur notre machine. Ce réseau peut prendre différents paramètres tel que : 

          * Un nom de réseau
          * un type de driver 
          * Un subnet
          * Une gateway

## Dockerfile

Le dockerfile nous permet de définir une image docker. Un dockerfile correspond a un conteneur.

Voici un exemple de dockerfile : 

	FROM php:7.2.6-apache
	RUN apt-get update && apt-get install -y 
	RUN apt-get install nano

	COPY b2b/index.php /var/www/b2b/index.php
	COPY www/index.html /var/www/index.html
	COPY apache2.conf /etc/apache2/apache2.conf

* La ligne "FROM ....." 
      Elle permet de définir quelle image choisir. Ici il s'agit d'apache avec PHP. 
      Vous pouvez également utiliser des images ubuntu, python, ect.

* Les lignes "RUN ....." 
      Elles permetent d'exécuter des commandes. Vous pouvez par exemple installer des applications tel que curl, nano, bind.
      Le choix s'effectuera en fonction de vos besoins. 

* Les lignes "COPY ....." 
      Elles permetent de copier le fichier de configuration dans le nouveau conteneur
      Veillez a ne pas vous tromper dans le nom ou le chemin

## Les fichiers de configurations 

Ceux ci reprennent la configuration de vos différents conteneur. Ils reprennent par exemple la configuration de BIND ou de apache. Il faut donc que leurs synthaxe soit adaptée en fonction du type d'image choisie.

## Utilisation des réseaux docker

Afin d'atteindre au mieux notre objectif, nous avons décidé de mettre en place des réseaux docker. En effet, ceux ci permettent facilement de faire communiquer différents conteneurs entre eux.
Nous avons créé différents réseaux : 
* interne : il sert pour le réseau de la zone interne
* reseau_dmz : il sert pour le réseau de la zone DMZ
* reseau_entreprise : il sert pour le réseau des différents postes de l'entreprise

Chaque conteneur est donc lié a son réseau qui lui est spécifique. Il dispose d'une adresse ip qui lui est propre et qui est définie dans le docker-compose.

## Commandes utiles 

* docker ps -a : Permet de voir les conteneurs en cours d'exécution
* docker images : Permet de voir les images en cours d'exécution
* docker stop nomConteneur : Permet de stopper un conteneur
* docker rm nomConteneur : Permet de supprimer un conteneur (ps : doit être exécuté lorsque le conteneur est arreté)
* docker rmi nomImage : Permet de supprimer une image Docker
* clear : Permet d'effacer la console
* docker network ls : Permet de voir les réseaux Dockers
* docker network rm nomDuRéseau : Permet de supprimer un réseau Docker
* docker network inspect nomDuRéseau : Permet d'afficher les information d'un réseau
* docker exec -ti nomConteneur /bin/bash : Permet de rentrer dans un conteneur Docker
* docker-compose up -d : Permet d'exécuter le fichier docker-compose

## Informations utiles

* Après la modification d'un fichier de configuration d'un conteneur, il faut relancer celui-ci