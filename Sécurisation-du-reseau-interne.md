# Sécurisation du réseau ERP 

## HTTPS : 

Pour la sécurisation du réseau interne ERP nous avons réalisé la même manipulation que pour la sécurisation du web que vous pouvez retrouver [ici ](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/S%C3%A9curisation-du-WEB#solutions-mises-en-place) 

Par contre pour la deuxième partie du soa et du dns interne il existe des risque supplémentaire :  

### Spoofing et cache poisoning 
Cela va être utiliser afin de rediriger les utilisateurs vers un autres site internet permettant au pirates de voler les données personnelles des utilisateurs.

=> le DNSSEC permet de signer les données DNS pour garantir à l'utilisateur qu'il est sur le bon site web 

### DDoS (Denis of Service)
Cela consiste envoyer une multitude de requêtes simultanément au serveur DNS afin de le surcharger et donc de le rendre hors service.

=> anti ddos OVH : une protection anti-ddos est disponible avec le vps 