# L'avenir d'HTTP

# Introduction : 

HTTP est un protocole permettant le transfert différents documents sur internet, tel que des documents HTML. 

Il permet de localiser ses différents documents grâce à une chaîne de caractères appelée URL entre un client et un serveur Web.
HTTP décrit la formes des messages qui doivent être transférés, il n'influence pas sur les moyens de transfert de ces messages.

L'acronyme HTTP signifie "Hypertext Transfert Protocol". La première version de ce protocole a été créée par Tim Berners-Lee en mai 1996. Il est actuellement le protocole le plus utilisé sur Internet depuis 1990 et est la base de tous échanges sur internet.

# Versions d'HTTP

Actuellement nous sommes à la version 3 d'HTTP. 

## HTTP 0.9
Le protocole HTTP était extrêmement simple. Il fonctionnait de cette façon : 

* Connexion du client HTTP
* Envoi d'une requête de méthode GET
* Réponse du serveur HTTP
* Le serveur ferme la connexion pour signaler la fin de la réponse.

## HTTP 1.0

Le protocole HTTP 1.0 prévoit l'utilisation d'en-têtes. La gestion de la connexion reste identique à HTTP 0.9 : le client établit la connexion, envoie une requête, le serveur répond et ferme immédiatement la connexion.

Une requête HTTP présente le format suivant :

     Ligne de commande (Commande, URL, Version de protocole)
     En-tête de requête
     [Ligne vide]
     Corps de requête

Nous verrons également apparaitre la version d'HTTP dans l'URI de la requête http.

### Schéma d'une requête en HTTP 1 : 

![schéma requète http 1](https://miro.medium.com/max/750/1*mxYdkCxS5MPFBDaHeFS8JQ.png)

Points faible : 

* Le nombre important de connexions lors du chargement d'une page complexe (ouverture d'une connexion à chaque requête)
* Le temps d'ouverture d'une connexion entre client et serveur

## HTTP 1.1
La différence avec HTTP 1.0 est que celui-ci gère mieux le cache. L'en-tête Host devient également obligatoire dans les requêtes.

Il prend maintenant en charge les connexions persistantes, c'est à dire que la connexion n'est pas immédiatement fermée après une requête. Celle-ci reste disponible pour une nouvelle requête.

HTTP prend également en charge le pipelining, celui-ci permet à un client d'envoyer plusieurs requêtes sans attendre les réponses.
![pipelining](https://lh3.googleusercontent.com/proxy/kaHUeM_rdpAfieME4xR-jR2qCNb14M_LjmGR3kx832wPYkPSQFnlrWTdz4Hg5PjQx87waqXH6FYitq7WoH_AMqz5wL7uYcYvHG_ha2LzyrO9GSjUSoRk-nNmK7kIdFH4Quo)

Cette version fut utilisée pendant près de 15 ans. 

## HTTP 2
Le protocole HTTP/2 apporte plusieurs changements par rapport à HTTP/1.1 :

* Il est encodé en binaire plutôt qu'en texte. Il ne peut donc plus être lu ou écrit à la main.
* C'est un protocole multiplexé. Plusieurs requêtes en parallèle peuvent être gérées au sein de la même connexion.
* Il compresse les en-têtes, cela supprime ainsi la duplication et l'échange inutiles des données similaires.
* Il permet au serveur de remplir le cache du client avant qu'il ne soit demandé par celui-ci.

Il est devenu un standard officiel en mai 2015. En janvier 2018, 23.9% des sites web utilisent HTTP/2.

# Fonctionnement d'une requète
La requête HTTP est constituée de plusieurs lignes. Celle-ci est envoyée a un serveur afin de demander un fichier spécifique. 

Elle comprend différentes informations : 

* Une ligne de requête: 

      Cela précise : 
           l'URL, 
           la méthode qui doit être appliquée
           la version du protocole utilisée. 

* Les champs d'en-tête de la requête: 

      Il s'agit d'un ensemble de lignes facultatives permettant de donner des informations supplémentaires sur la requête et/ou le client 

# La réponse HTTP

Il s'agit d'un ensemble de ligne reçue par le client. Elle comprend différentes informations : 

* Une ligne de statut comprenant :

      La version du protocole utilisé
      Le code de statut
      La signification du code

* Les champs d'en-tête de la réponse
* Le corps de la réponse: il contient le document demandé

# Le futur d'HTTP

## QUIC
QUIC est un protocole expérimental créé par google. Le nom signifie "Quick UDP Internet Connections". Ce protocole permet l'envoi de paquet rapidement via le protocole UDP. 

QUIC a été développer afin  de proposer une alternative aux solutions de sécurité TCP, HTTP/2 et TLS/SSL. Ce protocole veut réduire le délai de connexion et de transport tout en assurant la même protection qu'avec les solutions ci-dessus.

### Fonctionnement 

QUIC contrôle lui-même sa connexion. Lors du premier échange entre le client et le serveur, ceux - ci échangent les certificats et les clés nécessaires pour chiffrer les datagrammes envoyés. 

Ce protocole utilise également le multiplexage. Il n'y a donc qu'une seule connexion entre le client et le serveur, ce qui réduit le temps de chargement.


## HTTP 3

La principale grande évolution d’HTTP3 est le changement de couche de transport. En effet, en passant de TCP à UDP, cela va permettre de diminuer considérablement la latence des requêtes.

HTTP 3 va intégrer la solution "QUIC" proposé par google. Cette solution va permettre de gagner en rapidité tout en gardant une haute sécurité. 

En effet, le protocole QUIC utilise TLS 1.3 , qui assure une connexion sécurisée entre le client et le serveur.

# Conclusion

Nous pouvons voir qu'HTTP a bien évolué depuis ses débuts. Le protocole HTTP 3 vient d'être officialisé et repose sur les recherches de google. 

En effet, ce dernier participe depuis des années au développement du protocole HTTP, ce qui est une bonne chose pour le futur d'internet. 

Actuellement HTTP 3 est utilisé par 19.3 % des sites web. Il s'agit donc d'une belle réussite.
HTTP est voué à rester un protocole très important sur internet. 


# Sources : 
* https://edutechwiki.unige.ch/fr/Le_fonctionnement_du_protocole_HTTP#:~:text=Le%20but%20du%20protocole%20HTTP,httpd%20sur%20les%20machines%20UNIX).
* https://fr.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Versions
* https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/Evolution_of_HTTP
* https://www.commentcamarche.net/contents/520-le-protocole-http#introduction-au-protocole-http
* https://www.ionos.fr/digitalguide/hebergement/aspects-techniques/quic/
* https://www.jesuisundev.com/comprendre-http3-en-5-minutes/
* https://w3techs.com/technologies/details/ce-http3
