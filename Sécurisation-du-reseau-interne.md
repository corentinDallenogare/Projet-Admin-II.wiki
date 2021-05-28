# Sécurisation du réseau interne 

## HTTPS : 

Pour la sécurisation du réseau interne ERP nous avons réalisé la même manipulation que pour la sécurisation du web que vous pouvez retrouver [ici ](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/S%C3%A9curisation-du-WEB#solutions-mises-en-place) 

Par contre pour la deuxième partie du soa et du dns interne il existe des risque supplémentaire :  

### Spoofing et cache poisoning 
Cela va être utiliser afin de rediriger les utilisateurs vers un autres site internet permettant au pirates de voler les données personnelles des utilisateurs.

=> le DNSSEC permet de signer les données DNS pour garantir à l'utilisateur qu'il est sur le bon site web 

### DDoS (Denis of Service)
Cela consiste envoyer une multitude de requêtes simultanément au serveur DNS afin de le surcharger et donc de le rendre hors service.

=> anti ddos OVH : une protection anti-ddos est disponible avec le vps 



## Mettre en place DNSSEC
Afin d'empêcher le Cache Poisoning nous avons installé DNSSEC sur notre serveur interne.
Pour le DNSSEC nous avions déjà mit en place une solution pour la sécurisation DNS, la configuration à été reprise et adapté pour le dns interne 

Voici les étapes à suivre pour le mettre en place : 

### Génération des clés 
Utilisez les commandes suivantes afin de générer deux paires de clés : 

      dnssec-keygen -a RSASHA256 -b 2048 -f KSK l1-6.ephec-ti.be
      dnssec-keygen -a RSASHA256 -b 1280 l1-6.ephec-ti.be
### Paramètrage de named.conf.option
Ajoutez les lignes suivantes afin d'activer DNSSEC : 

      dnssec-enable yes;
      dnssec-validation auto;

### Renommez vos ficher contenant vos clés 

      mv ... l1-6.ephec-ti.be.ksk.key
      mv ... l1-6.ephec-ti.be.ksk.private

      mv ... l1-6.ephec-ti.be.zsk.key
      mv ... l1-6.ephec-ti.be.zsk.private

### Paramètrage du fichier de zone 
Indiquez qu'il faut inclure les clés dans la zone dns  : 

      $INCLUDE l1-6.ephec-ti.be.ksk.key
      $INCLUDE l1-6.ephec-ti.be.zsk.key

### Signez votre zone dns 
Utilisez la commande suivante : 

      dnssec-signzone -o l1-6.ephec-ti.be -N INCREMENT -t -k l1-6.ephec-ti.be.ksk.key db.l1-6.ephec-ti.be l1-6.ephec-ti.be.zsk.key

### Paramétrage de named.conf.local
Ajoutez les lignes suivantes afin d'indiquer le fichier de zone signé : 

      file “db.irrashai.net.signed”;

### redémarrer docker
Utilisez la commande suivante :

      docker restart soa_interne
