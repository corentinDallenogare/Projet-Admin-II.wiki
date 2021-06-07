#  Configuration du mail  : 

## Organisation des fichiers du mail

	Projet/

    		| _ dmz/
	        	      | _ mail/
                                              |postfix/
                                                           |main.cf
                                                           |master.cf
                                                           |mysql-virtual-mailbox-domains.cf
                                                           |mysql-virtual-mailbox-maps.cf
                                                           |generic
                                              |dovecot/
                                                           |10-mail.conf
                                                           |10-auth.conf
                                                           |10-master.conf
                                                           |10-ssl.conf
                                                           |20-lmtp.conf
                                                           |default.sieve
                                                           |dovecot.conf
                                                           |dovecot-sql.conf.ext
                                                           |auth-sql.conf.ext
                                              |sql
                                                           |create_maildb.sql
                                                           |create-usersdb.sql
                                              |certifications
                                                           |l1-6.ephec-ti.be.crt
                                                           |l1-6.ephec-ti.be.key
                                              |spamAssasin
                                                           |local.cf
                                                           |spamassasin
                                              |Dockerfile

                	      | _ soa_externe
                	      | _ web



J'ai décider de créer un dossier pour chaque partie de la configuration afin d'avoir plus de clarté dans la disposition des fichiers.
Seul le fichier dockerfile se retrouve avec les dossier car il permet de lancer le conteneur.

* Le dossier postfix reprend la configuration du serveur postfix de base et son protocole SMTP
* Le dossier Dovecot reprend la configuration du module ajouté au serveur mail postfix pour les protocoles POP et IMAP
* le dossier sql reprend les fichier de configuration et de creation de la DB pour le serveur mail
* Un dossier certification est disponible avec les clés de certifications pour le serveur mail
* Un dossier spamAssasin pour les fichiers de configuration de l'anti-spam du serveur mail

Cette arborescence permet d'avoir un travail détaillé et propre.

# Guide de maintenance 

## Organisation des fichiers pour la maintenance 

### Ici vas vous être décris tout les fichiers et leurs utilités pour facilité la maintenance de ce service : 

**Postfix :** 

* `main.cf` :
Ce fichier est le fichier principal de configuration Postfix, il permet de préciser notre nom de domaine, notre base de donnée utilisée pour les mails
* `master.cf` :
Rien à modifier en terme de maintenance. Il y a juste eu une suppression de ligne de code pour l'envoie de mail à l'extérieur, et l'ajout d'une ligne pour l'utilisation de SpamAssassin
* `mysql-virtual-mailbox-domains.cf` :
Fichier qui permet à Postfix de faire des requêtes vers la db à l'aide du nom de domaine
* `mysql-virtual-mailbox-maps.cf` :
Fichier qui permet à Postfix de faire une requête pour récupérer les adresses mail qu'elle contient
* `generic` :
Fichier permettant de modifier l'adresse e-mail lors de l'envoie d'un email depuis le serveur mail en "no-reply"


**Dovecot:**

* `10-mail.conf`
Fichier précisant où se trouve la boîte mail
* `10-master.conf`
Définition du protocole utilisé et permet de faire le lien entre Dovecot et le serveur Postfix
* `10-ssl.conf` :
Définition de l'utilisation de SSL et chemin vers les clés SSL
* `20-lmtp.conf` :
Précision sur le fait qu'on utilise un plugin nommé "sieve" basé sur le lmtp(local mail transfert protocol)
* `auth-sql.conf.ext` :
Fichier utilisé pour préciser à Dovecot l'utilisation d'une base de donnée sql
* `dovecot-sql.conf.ext` :
Fichier contenant toutes les informations pour se connecter à la base de donnée
Indique que les mot de passes sont cryptés
* `dovecot.conf` :
Fichier principal Dovecot permettant la configuration de dovecot

**MySQL :**

* `create_maildb.sql` : 
Script sql permettant la création de la base de donnée pour le mail, ainsi que ces tables 
* `create-usersdb.sql` : 
Script sql utilisé pour la création de la table qui va contenir les utilisateurs et les utilisateurs ci dessous.

**SpamAssasin**

* `local.vf ` : fichier de configuration de spamAssasin
* `spamassassin` : fichier pour l'activation de spamAssasin sur le serveur mail

## Procédure pour ajouté/supprimer/modifier des éléments d'une configuration 

### Modifier le service mail 

Il faudra exécuter les commandes dans l'ordre pour pouvoir modifier les fichiers du service mail

`docker stop nomContainer`

`docker rm nomContainer`

`docker rmi nomContainer`

Après ça vous pouvez faire vos modifications dans les différents fichiers postfix, dovecot, spam,..

db
Et ensuite après le travail réalisé il faudra redémarrer le conteneur mail avec le dockercompose : 

Il aller dans la directory /dmz avant d'éxécuter la commande ! 

`docker-compose up -d`

### Modifier la base de données 

Il faudra rentrer dans le conteneur docker avec la commande : 

`docker exec -ti maildb /bin/bash`

Et ensuite rentrer dans les lignes de commandes SQL : 

`mysql -r root -p`
Le mot de passe sera donné dans un fichier sécurisé. 

Et ensuite vous pouvez par exemple rajouter des adresses mail pour un nouvel employé : 

* INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('6', '1', ENCRYPT('contact007', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'example@l1-6.ephec-ti.be', 'l1-6.ephec-ti.be/example/');

Et par la suite supprimer une adresse mail de la base de donnée il faudra: 

* Regarder l'id du mail que vous voulez supprimez : 
`select * from virtual_users`

* Supprimer la ligne de l'adresse email : 
`DELETE FROM virtual_users where id="idDuMail";`

Vous pouvez ajouter un utilisateur de la DB: 

* Ajouter l'utilsateur via cette commande : 
`create user 'exampleUser'@'localhost' identified by 'password'`

* Lui ajouter les privilège que vous voulez sur toutes les tables :  `GRANT ALL PRIVILEGES ON maildb.* TO 'exampleUser'@'localhost';`
 NB : Vous pouvez changer "all privileges" en un privilège en particulier (ex : select, drop, insert , ..)

* Valider l'ajout avec cette commande : `FLUSH PRIVILEGES;`

* Vérifier les changements d'utilsateurs pendant la manipulation : `select * from mysql.user;`


Vous pouvez supprimer un utilisateur de la db : `drop user 'exampleUser'@'localhost';`

* Vérifier les changements d'utilsateurs pendant la manipulation : `select * from mysql.user;`

### Lancer le conteneur mail si il crash par exemple: 

Aller dans la directory /dmz avant d'éxécuter la commande ! 

`docker-compose up -d`

## Mise à jour des services 

Veuillez introduire ces lignes de commandes pour mettre à jour le service voulu :  


### Mettre à jour postfix


Pour mettre à jour postfix il faudra stopper le service postfix :
`service postfix stop`

* Télécharger les mises à jours : 
`apt-get update`

* Mettre à jour le packages postfix:
`apt-get upgrade postfix`

* Relancer le service:
`service postfix start`

### Mettre à jour dovecot


* Pour mettre à jour dovecot il faudra stopper le service dovecot:
`service dovecot stop`

* Télécharger les listes de packages à partir des référentiels:
`apt-get update`

* Mettre à jour le packages dovecot:
`apt-get upgrade dovecot`

* Relancer le service:
`service dovecot start`


## Troobleshooting 

Si certaines erreurs apparaissaient comme mail non envoyé ou impossibilité d'envoyer un mail par exemple, vous pouvez debugger ces erreurs avec les fichiers de logs de chaque service.

### Postfix

Pour trouver les logs d'éventuelles erreurs vous pouvez vous rendre ici : 

`/var/log/maillog`

### Dovecot 

Pour trouver les logs d'éventuelles erreurs vous pouvez vous rendre ici : 

`/var/log/dovecot.log`



## Erreurs fréquentes 

* Fournisseur internet qui bloque le port 25

Parfois certains fournisseurs internet bloque le port 25, dans ce cas la il faudra changer les port du serveur sortant pour un autre port par exemple le 465 (surtout avec ssl activé)


* Je ne reçois plus de mail 

Vérifier si la mailbox n'est pas remplie 
