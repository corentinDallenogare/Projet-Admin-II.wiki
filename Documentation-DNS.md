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
Afin de rajouter un nouveau resource record, nous l'indicons comme ceci dans le fichier : 

     mail           IN        A       135.125.101.227
Il faut indiquer le nom du service, le type d'adresse ainsi que l'adresse ip de notre machine effectuant la résolution DNS.
Après modification, un redémarrage du service DNS est nécéssaire

Voici une lise de différents enregistrements DNS : 
* Enregistrement de type A (Address)
    
      Cet enregistrement fait correspondre une adresse IP à un nom de machine
    
      Synthaxe : www      IN    A      1.2.3.4
* Enregistrement de type CNAME (Alias)

      Utilisé pour créer un alias depuis un enregistrement de type A
      synthaxe : mail     IN    CNAME  www
                 www      IN    A      1.2.3.4
* Enregistrement MX (Mail Exchange)

      Utilisé pour définir vers quel serveur de la zone un email à destination du domaine doit être envoyé, et avec quelle priorité 
      synthaxe : @     IN    MX  10  mikvdw.ddns.net.
                 @     IN    MX  20  audevdw.ddns.net.
* Enregistrement NS (Name Server)
  
      Utilisé pour définir quels serveurs répondent pour cette zone. C'est ici que le serveur maître et les esclaves sont définis.
              IN    NS     ns.ubuntu-fr.lan.
        [...]
      ns      IN    A      1.2.3.4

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

# Maintenance

### Afin de mettre à jour le système, utilisez la commande suivante : 
       sudo apt-get update && sudo apt-get upgrade -y

### Afin de rajouter un poste utilisateurs, rajoutez une ligne comme décrit dans la section[l1-6.ephecti.be](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Documentation-DNS#l1-6ephectibe)

### Afin de supprimer un poste utilisateur, supprimer la ligne correspondante dnas le fichier l1-6.ephecti.be


### Si le service ne fonctionne pas correctment, différentes possibilitées s'offfrent à vous. 
* Aller regarder les fichiers de log : 
     Vous pouvez les retrouver au chemin suivant : "/var/log". Afin d'afficher le contenu du fichier, utilisez la commande "cat"
* Effectuer un ping afin de voir si l'hote est joignable
* Utiliser l'outil "dig" afin de voir si vous reçevez une réponse du SOA

# Aide à la configuration 

Pour vous aider dans la configuration des fichiers. Vous pouvez utiliser différentes commandes : 
* named-checkzone nomDeZone nomDeZone : cela va vous permettre de vous indiquer si votre fichier de zone est valable
* named-checkconf nomDuFichierDeConfiguration : cela va vous permettre de vous indiquer si votre fichier de configuration est valable

