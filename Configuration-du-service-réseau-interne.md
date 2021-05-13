# Organisation des fichiers 

## Resolveur

	Projet/

    		| _ resolveur/
	        	      | _ Dockerfile
                	      | _ named.conf

### named.conf 
Il s'agit du fichier de configuration de BIND. C'est dans celui-ci que nous allons décrire le fonctionnement de notre dns interne. 

## Soa


	Projet/

    		| _ soa/
			| _ soa_externe/
                		| _ zone/
                       		     | _ 8.168.192.in-addr.arpa
                       		     | _ intranet
	        	| _ Dockerfile
                	| _ named.conf
                	| _ resolv.conf

### 8.168.192.in-addr.arpa et intranet
Il s'agit des fichiers de zone du soa interne. Il contiennent les informations nécéssaire au fonctionnement du serveur DNS interne de notre entreprise. 
Dans ces fichiers, on y déclare les différents ressources records liés aux différents services de notre zone interne ainsi que les différentes informations pour la zone reverze.

### named.conf 
Il s'agit du fichier de configuration de BIND. C'est dans celui-ci que nous allons décrire le fonctionnement de notre dns interne. 

## erp 

	Projet/

    		| _ erp/
		                | _ datas/
                		          | _ myDB.sql
	                        | _ www/
                       		          | _ index.php
                	        | _ .htaccess
                	        | _ Dockerfile
                            | _ apache2.conf


### index.php
Il s'agit du fichier de notre site web dynamique. Celui-ci fait appel à notre base de données en utilisant du php

### myDB.sql 
Il s'agit du fichier contenant les informations de la base de donnée.

### .htaccess
Il s'agit du fichier contenant les acces à notre web interne

### apache2.conf
Ce fichier contient les directives permettant de configurer notre serveur apache. Vous pouvez retrouver le fichier [https://github.com/corentinDallenogare/Projet-Admin-II/blob/main/erp/apache2.conf](ici), ainsi que les commentaires associés aux différentes directives.