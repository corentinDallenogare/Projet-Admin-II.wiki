# Maintenance du VPS

## Création des utilisateurs : 

Afin de créer un utilisateur sur le vps, il faut utiliser la commande suivante : 

      sudo adduser nomUtilisateur

Ensuite, il faut lui donner les privilèges. Pour cela, utilisez la commande suivante : 

      sudo adduser nomUtilisateur sudo

Veillez également à créer un utilisateur "vvandens". Il servira en cas de problème avec votre vps.

## Sécurisation avec une clef

Afin de protéger au mieux notre vps, nous pouvons implémenter la connexion avec une clef. Pour se faire, il faut générer une paire de clefs avec putty. 
Nous allons ensuite garder la clef privée pour nous même. La cléf publique vas quand à elle etre copiée dans le fichier "authorized_keys" sur le vps.
L'ajout d'une paraphrase est recommandé. Elle permet d'ajouter une sécuritée en plus.

Ajoutez également la clef pour l'utilisateur "vvandens" celle-ci est disponible [à l'adresse suivante](https://moodle.ephec.be/mod/resource/view.php?id=153446)


## Sécurisation avec fail to ban

Afin d'éviter les attaques de brut force, un fail to ban est indispensable. 
Pour ce faire, il faut l'ajouter avec cette commande : 

      apt-get install fail2ban
Ensuite, il faut utiliser cette commande : 

      cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

Vous pouvez parametrer différentes options dans le fichier de configuration. Nous reglerons ici le nombre de tentatives de connexion à 3. 
Afin de voir la liste des personnes bannies, vous pouvez utiliser la commande suivante : 

      sudo fail2ban-client status sshd

Si vous vous êtes auto-banni, il faut demander à une personne de vous débannir. Cette personne doit avoir une adresse ip différente de la vôtre et doit se connecter avec vos identifiants sur votre vps. Elle doit ensuite utiliser cette commande pour vous débannir :
 
      sudo fail2ban-client set sshd unbanip ipADebannir

## Supression de la connexion root via SSH
Afin de désactiver la connexion en ssh root, il faut utiliser cette commande : 

      nano sshd_config
Ensuite, vous devez modifier la ligne "permitrootlogin". La valeur doit être mise sur "no"

## Mises à jour

Afin de garder votre vps à jour, utilisez les commandes : 

      apt-get update
      apt-get upgrade -y

# Débuter avec Docker

## Installation de docker-compose
Afin d'utiliser l'utilitaire docker-compose, il faut installer celui-ci. Suivez ces différentes étapes afin de pouvoir l'utiliser correctement.

1. Installation : 

       sudo curl -L "https://github.com/docker/compose/releases/download/1.29.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

2. Gestion des droits : 

       sudo chmod +x /usr/local/bin/docker-compose
       sudo chmod 666 /var/run/docker.sock

3. Vérification de l'installation : 

       docker-compose --version    

4. Ajout d'un utilisateur à docker-compose : 

       sudo usermod -aG docker monUtilisateur

## Utiliser docker-compose 

Afin d'utiliser docker-compose, vous aurez besoin d'un fichier "docker-compose.yml". Celui-ci contiendra les différentes directives pour lancer votre container docker. Il permet également de connecter ceux-ci entre eux facilement à l'aide de "réseaux" virtuels. La syntaxe de ce fichier est très importante. L'indentation doit être scrupuleusement respectée afin que le fichier soit bien interprété.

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

Vous pouvez retrouver les différentes informations sur les champs de ce fichier [à l'adresse suivante](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Documentation-Docker#docker-composeyml)

## Utiliser le fichier docker-compose
### Afin de lancer votre fichier docker-compose, suivez les étapes suivantes : 

1. Avec la commande cd , rendez vous dans le dossier de votre fichier
2. Effectuez la commande "docker-compose up -d" afin de lancer la lecture du fichier

### Arreter les services docker
Pour arreter les services dockers (conteneurs et images), il faut d'abord identifier ceux en cours d'exécution. 

Utiliser la commande "docker ps -a" afin d'observer les processus docker en fonctionnement
![docker ps -a](https://github.com/corentinDallenogare/Projet-Admin-II/blob/main/images/dockerps-a.PNG)
Utiliser la commande "docker images" afin d'observer les images utilisées
![docker images](https://github.com/corentinDallenogare/Projet-Admin-II/blob/main/images/dockerimages.PNG)

Après avoir identifié ceci, vous pouvez ensuite utiliser les commandes permettant de supprimer un conteneur docker. Suivez ces étapes : 
1. docker stop nomProcessus
2. docker rm nomProcessus
3. docker rmi nomImage


# Architecture de nos fichiers

Nous avons développé notre architecture de fichier afin d'implémenter plus facilement nos différents conteneur. 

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

A la racine se trouve le fichier docker-compose.ylm. Ensuite des ous dossiers représentent différents services. Ces dossiers contiennent les directives nécéssaires à la création de nos conteneurs

# Transfert de fichiers

Afin d'éviter tout types de problèm liés à la perte de nos données, nous avons décidé d'éditer nos fichiers directment sur notre machine. L'inconvénient est qu'il faut ensuite les transférer sur le vps. 
Afin de faire ce transfert rapidement et facilement, nous avons opté pour l'utilisation d'un logiciel. Notre choix s'est porté sur [Filezilla](https://filezilla-project.org/) car celui-ci est gratuit, intuitif et performant. 

Afin de vous connecter à votre vps, remplissez les champs comme suit : 
![se connecter à filezilla](https://github.com/corentinDallenogare/Projet-Admin-II/blob/main/filezilla.PNG)

* Hote : sftp://monip
* Identifiant : votre identifiant utilisé pour vous connecter à votre vps
* Mot de passe : le mot de passe de votre identifiant
* Port : le 22 

⚠ Attention, il faut que votre vps autorise la connexion via mot de passe. Votre mot de passe doit donc être sécurisé.

# Commandes utiles 

* docker ps -a : Permet de voir les conteneurs en cours d'exécution
* docker images : Permet de voir les images en cours d'exécution
* docker stop nomConteneur : Permet de stopper un conteneur
* docker rm nomConteneur : Permet de supprimer un conteneur (ps : doit être exécuté lorsque le conteneur est arrêté)
* docker rmi nomImage : Permet de supprimer une image Docker
* clear : Permet d'effacer la console
* docker network ls : Permet de voir les réseaux Dockers
* docker network rm nomDuRéseau : Permet de supprimer un réseau Docker
* docker network inspect nomDuRéseau : Permet d'afficher les information d'un réseau
* docker exec -ti nomConteneur /bin/bash : Permet de rentrer dans un conteneur Docker
* docker-compose up -d : Permet d'exécuter le fichier docker-compose
