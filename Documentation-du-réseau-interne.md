# Configuration

Cette rubrique reprendra toutes les configurations et étapes afin de démarrer le réseau interne et le terminer sans soucis. Ainsi que des aides pour la maintenance de ce service.

## Organisation des fichiers 

### Resolveur

	Projet/

    		| _ resolveur/
	        	      | _ Dockerfile
                	      | _ named.conf

### Soa


	Projet/

    		| _ soa/
			| _ soa_externe/
                		| _ zone/
                       		     | _ 8.168.192.in-addr.arpa
                       		     | _ intranet
                       		     | _ intranet.ephecti.be
	        	| _ Dockerfile
                	| _ named.conf
                	| _ resolv.conf

### Web 

	Projet/

    		| _ erp/
		                | _ datas/
                		          | _ myDB.sql
	                        | _ www/
                       		          | _ index.php
                	        | _ .htaccess
                	        | _ Dockerfile
                            | _ apache2.conf




## Commandes de test des services
### Commandes au démarrage du service réseau interne

Nous utilisons un docker compose. C'est un outil qui permet de définir et d'exécuter des applications docker multi-conteneurs.
Le fichier est au format XML, il permet de configurer les différents services de l'applications. 
C'est très simple puisque après l'avoir créer, il suffit d'une commande pour créer et démarrer tout les services de la configuration.
La commande permettant de lancer notre fichier de configuration pour le service réseau interne est : > 
> `docker-compose up -d`

### Commandes pour l'arrêt du service réseau interne 

Pour l'arrêt des services du réseau interne, nous avons opté pour un script shell automatisé.
Cela est très pratique car ça permet de stopper les services voulus en une seule ligne de commande. Pour cela, il suffit d'être dans le bon répertoire (celui qui contient le script stop.sh) et d'appeler le script en lui même:
> `./stop.sh`

Pour plus d'informations sur notre automatisation , vous pouvez vous renseignez sur [la page dédié](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Automatisation) à cela.

# Maintenance 

Veuillez consulter votre développeur où nous contacter pour une maintenance complète des services réseau interne ! 
Tout de même voici quelques liens et explications pour une maintenance simplifié.
### Mise à jour des logiciels

* Apache 2 :

Veuillez introduire ses lignes de code dans l'invité de commande ubuntu

`sudo add-apt-repository ppa:ondrej/apache2 `

`sudo apt update`

`sudo apt install apache2`
* BIND9 :

`apt update`

`apt-get install --only-upgrade bind9`


### Ajout d'un nouvel utilisateur de la base de données :
Voici les commandes à mettre dans mysql pour ajouter un utilisateur et de lui donner tout les droits dessus(dans le cas d'un nouvel employé par exemple)
* `CREATE USER 'name_user'@'adresse_ip_user' IDENTIFIED WITH mysql_native_password BY 'password';`
* `GRANT ALL ON example_database.* TO 'name_user'@'adresse_ip_user';`
### Supprimer un utilisateur de la base de données :

* `DROP USER 'name_user'@'adresse_ip_user'`

### Ajout d'un poste utilisateur :

Il faut modifier le serveur DNS pour le nouveau poste utilisateur : 
* Aller dans le fichier de configuration du resolveur `soa/resolv.conf`
* rajouter l'ip local dans le fichier du resolveur `nameserver 'iplocal' `


# Troubleshooting

Si vous avez des problèmes avec le réseau interne, la première chose à faire est consulter le fichier des logs du:
* SOA 
> `/var/log/apt`
* BIND9 (commande pour montrer le contenu du fichier log) 
> `cat history.log`
* Apache 

> `var/log/apache2/error.log`

et le fichier qui contient tout les évenements qui se sont passés (requète)

> `var/log/apache2/acess.log`


Ensuite en cas de dysfonctionnement vous pouvez effectuer plusieurs commandes de base :

* Effectuer des requètes DNS pour vérifier son fonctionnement avec 
> `dig [server] [name] [type]`

[server] – The hostname or IP address the query is directed to

[name] – The DNS (Domain Name Server) of the server to query

[type] – The type of DNS record to retrieve. By default (or if left blank), dig uses the A record type

exemple : `dig www.woodytoys.be`
***
* Vérifier si la connexion entre deux IP est établie : 
> `ping [IP adress/hostname]`

* Vérifier si les ports sont bel et bien ouvert : 
> `nmap [ip adress] `

Si tout fonctionne, il faut vérifier le différents fichiers de configurations : 

### Resolveur 

* vérification du fichier named.conf 

`named-checkconf etc/projet/resolveur/named.conf`

### SOA
* vérification du fichier named.conf 
 `named-checkconf etc/projet/soa/named.conf`

### Web

* vérifier l'état du serveur apache
`sudo systemctl status apache2`
ou
`sudo service apache2 status`
* vérifier la config apache 
`sudo vi /etc/projet/erp/apache2.conf`



# Erreurs fréquentes à ne pas faire 

### BIND 

L'erreur la plus fréquente ici est l'oublie de rendre le service bind accessible en ligne 
(erreur affichée => connection timed out; no server could be reached)
Pour résoudre ce problème il suffit de rendre l'écoute sur le port 53 ainsi :  
`listen-on port 53 { any; };`

### Apache2

L'erreur la plus fréquente est l'oubli du démarrage du serveur apache2

Il faut bien faire attention à démarrer son serveur si il est éteint.
Nous vous conseillez de toujours vérifier son statut avant de travailler.

Pour redémarrer le serveur apache il suffit d'entrer cette commande : 

`sudo service apache2 restart`

Pareil pour le service PHP :  
` service php7.4-fpm restart`



Il faut bien configurer son firewall!

https://www.installerunserveur.com/configuration-bind9


