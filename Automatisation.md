Afin d'automatiser au plus notre infrastructure, nous avons mis en places différents outils d'automatisation. 

# Solutions mises en place 

* Mise en place d'un fichier docker-compose :  
      Afin de ne pas devoir exécuter les fichiers Dockerfile un a un, nous avons opté pour la création d'un fichier DockerFile. 
      Vous pouvez retrouver une documentation à son sujet [ici](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Documentation-Docker#docker-composeyml). Le docker-compose nous permet également une gestion plus facile des réseaux. En effet, il est possible de directement définir nos réseaux dans le fichier. 
      Ce qui réduit donc la charge de travail.

* Mise en place de scripts d'arret:
      Afin d'arreter facilement notre infrastructure, nous avons créer des script d'arret. 
      Voici les différents scripts permettant d'arreter les différents coneneurs : 

         *  `stop.sh` : permet de tout arreter
         *  `dnsInt.sh` : permet d'arreter les services lié au dns interne
         *  `entreprise.sh` : permet d'arreter les services liées à l'entreprise
         *  `erp.sh` : permet d'arreter le serveur apache ainsi que la base de donnée

* Mise en place d'un script permettant de voir les images et conteneurs fonctionnant : 
      Afin de regrouper deux commande en une seule, le script `dockerup.sh` a été créé

* Mise en place d'un script permettant de configurer les accès entre les réseaux : 
     Afin de faciliter l'accès à l'ERP pour les employes de l'entreprise, nous avons mit en place un script pour automatiser la configuration des accès entre les différents réseaux :  `iptable.sh`



# Rajouter un script

Si vous souhaitez rajouter un script, il vous faut suivre les étapes suivantes : 

1. nano nonDuFicher.sh
2. mettez la ligne #!/bin/bash au début du fichier
3. Mettez vos commandes 
4. ctrl + x pour enregistrer
5. Appuyer sur yes puis enter
6. Donnez les droits d'exécution à votre fichier avec la commande "chmod +x nomDuFichier.sh"

# Exécuter un script

Pour exécuter un scripts suivez les étapes suivantes : 
1. Assurez vous d'être dans le même dossier que votre fichier .sh
2. Effectuer la commande suivante : "./NomDuFichier.sh"
3. Attendez la fin de l'exécution du script