# Identification des risques
Nous rencontrons différent types d'attaques sur les serveurs dns.

## Cache Poisoning : 

Un hacker parvient à s'introduire dans le serveur. Il peut donc modifier l'adresse correspondant à b2b.l1-6.ephec-ti.be par l'IP d'un serveur lui appartenant

Lorsque l'utilisateur entre l'adresse b2b.l1-6.ephec-ti.be, il est dirigé vers le serveur DNS pour récupérer l'adresse IP correspondante. Le serveur DNS lui renvoie l'adresse introduite par le hacker. 

Le pirate renvoie donc l'utilisateur vers une page ressemblant à b2b.l1-6.ephec-ti.be, par exemple pour obtenir ses données personnelles.

On appelle ça du phishing.

## DNS ID spoofing
L'objectif est de rediriger des internautes vers des sites pirates. Pour cela, ceux-ci redirigent les utilisateurs vers l'ip voulue

## Attaque par amplification DNS (DDoS)
L’attaquant utilise un réseau d’ordinateurs infectés par des logiciels malveillants pour envoyer de grandes quantités de trafic vers un serveur DNS. Le but est de le surcharger afin de le ralentir ou de l’arreter.


# Contre-mesures contrant les risques identifiés
Afin de réduire le risques liées aux attaques, différentes options s'offrent à vous : 

* Mettre à jour BIND et masquer la version utilisée
* Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité
* Bien paramétrer les restrictions et les autorisations des requêtes des client
* Limiter les transferts de zone DNS
* Mettre en place DNSSEC : 

      DNSSEC permet de sécuriser l’authenticité de la réponse fournie par le serveur DNS. Il garanti aux internautes qu’ils consultent le site Web qu’ils souhaitent réellement voir. Un hacker ne peux donc pas modifier l’adresse IP de votre nom de domaine. En effet, au moment de la résolution, le serveur refuserait les requêtes car elles ne seraient pas authentifiées.

# Choix des contre-mesures et justification.

Nous avons décider de mettre en place différentes solutions : 


## Mise à jour de BIND. 
### Afin de mettre à jour le système, utilisez les commandes suivante : 
       sudo apt-get update && sudo apt-get upgrade -y
       sudo apt-get install bind9 bind9-doc dnsutils

## Limiter les transferts de zone DNS
Afin de n'autoriser aucun transfert de zone, nous avons rajouté cette ligne dans le fichier named.conf.options :
      allow-transfer { none; };

De cette façon à ce aucun serveur inconnu ne peut lire nos fichiers de zones.

## Mettre en place DNSSEC
Afin d'empacher le Cache Poisoning nous avons installer DNSSEC sur notre serveur BIND. 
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

### Paramètrage de named.conf.local
Ajoutez les lignes suivantes afin d'indiquer le fichier de zone signé : 

      file “db.irrashai.net.signed”;

### redémarrer docker
Utilisez la commande suivante :

      docker restart soa_externe

# Identification des risques résiduels (non-couverts par des contre-mesures)